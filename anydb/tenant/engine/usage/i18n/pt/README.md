# anydb_usage

Escrever em lote no TiKV as variações de tempo de CPU e armazenamento de diferentes organizações. As solicitações de plano de frente apenas encaminham os incrementos para a fila local. Os serviços PostgreSQL e Valkey usam `UsageReceiver::into_metered` e registram somente detalhes de faturamento e progresso de commit. Métricas diagnósticas como papel de login, tráfego de rede e contagem de leituras/escritas são mantidas na visão de memória do lado de administração.

## Agrupamento de CPU por usuário

Acumular nanossegundos reais de CPU de threads por organização, mecanismo, instância de banco de dados, hora UTC e identificador de usuário do banco. Quando múltiplas conexões, papéis e nós usam o mesmo identificador de usuário, os valores são agregados. Organizações, mecanismos ou instâncias de banco diferentes com o mesmo identificador são tratados separadamente. Solicitações sem identificador de usuário vinculado são listadas à parte. Solicitações do sistema e bancos de administração dedicados não são tarifados.

`TiKvUsageStore::cpu_usage` lê o intervalo horário completo de um banco via `UsagePeriod`, incluindo o ponto inicial e excluindo o final. Uma única leitura paginada por faixa de chave recupera os nanossegundos acumulados de todos os usuários; `None` no valor de retorno indica uso não atribuído. O total do banco inteiro é a soma de todos os detalhes, sem armazenamento ou cobrança adicional por banco. A conversão de unidades ocorre apenas na saída: duas instruções de 500 nanossegundos cada somam 1 microssegundo.

`cpu_usage`, `storage_usage` e `database_usage` são interfaces de verificação de baixo nível que utilizam o intervalo fornecido pelo chamador. A emissão de faturas usa `confirmed_usage`, validando simultaneamente o progresso persistente.

## Conciliação do banco inteiro

`TiKvUsageStore::database_usage` lê CPU e capacidade a partir do mesmo snapshot do TiKV. A CPU lê apenas o intervalo especificado. A capacidade lê a história de variações do banco por paginação de detentor e hora, usando a variação líquida anterior ao início do período para restabelecer o saldo. Entre páginas, é mantido apenas o estado de cálculo do detentor atual e as leituras de usuário já agregadas.

Por exemplo, se no mês anterior foram gravados 24 bytes e no primeiro dia do mês atual não houve nenhuma operação, ainda assim há 24 bytes·dias de ocupação ao longo do dia. A leitura em segundo plano calcula retroativamente esse período, sem necessidade de gravar registros horários para bancos inativos. As variações históricas também servem para recuperar o saldo inicial e devem ser mantidas integralmente até a introdução de registros de carreamento.

O valor de retorno diferencia `Share` por identificador de usuário. A CPU é atribuída ao executor; a capacidade, ao detentor. Itens não atribuídos são listados à parte. O uso de leitura não é gravado no TiKV; quanto mais variações históricas, mais leituras são necessárias para a recomputação.

## Descarga

- `UsageCollector::flush_in` retorna o tempo até o próximo commit. Quando o gravador registrado está ocioso, ele aguarda apenas a próxima hora cheia UTC, sem iniciar um temporizador separado por organização. Todas as organizações do mesmo coletor compartilham um único prazo de corte.
- Os detalhes e o progresso de gravação do PostgreSQL ficam em `<prefix>_pg`; os do Valkey, em `<prefix>_valkey`. As alterações de cada espaço de chaves de destino são ordenadas por chave e commitadas em blocos. Na repetição de lotes já commitados, os blocos concluídos são pulados. O intervalo de retry é o menor entre o período configurado e 5 segundos, sem necessidade de aguardar novas solicitações.
- Em implantações híbridas, o PostgreSQL e o Valkey agregam separadamente o uso de todos os núcleos de trabalho. Ambos compartilham a visão do lado de administração, mas registram o progresso de commit de forma independente. A visão de administração é apenas para observação e não pode ser contabilizada novamente.

Quando a fila está cheia, o PostgreSQL repete a tentativa antes da próxima medição. Se a fila permanecer cheia no retry, novas instruções são rejeitadas para evitar que um chamador embutido espere a si mesmo liberar a fila dentro da mesma tarefa. Ao trocar de identidade ou banco, o Valkey preserva a atribuição anterior e espera disponibilidade na fila antes de entregar. O tempo de espera não é contado como CPU. Em caso de falha de persistência com detalhes de CPU a gravar atingindo o limiar, o coletor pausa a retirada de novos dados da fila e reenvia os lotes originais. Na parada do PostgreSQL, `finish_input` esvazia os dados remanescentes da fila antes do commit do último lote. O retry de lotes só consegue recuperar registros ainda disponíveis e não pode resgatar dados em memória não commitados antes de uma saída anormal do processo.

## Registra apenas a variação do uso de armazenamento

Cada processo acumula independentemente as alterações de capacidade local. O uso de CPU é submetido em lote a cada minuto por padrão. Quando a variação líquida de armazenamento atingir 128 MB, o envio ocorre na fronteira do minuto. As demais alterações aguardam a próxima hora exata em UTC. Bancos de dados sem alterações não geram registros. Encerramento normal, atualização explícita e pressão de capacidade permitem envio antecipado.

## Deduplicação entre múltiplos nós

A deduplicação se aplica apenas a tentativas de reenvio do mesmo lote. Se dois nós consumam 5 milissegundos cada, o total deve ser 10 milissegundos, mesmo que os valores sejam idênticos. Se dois nós adicionarem 80 MB cada, os valores permanecem no próprio nó, aguardando a hora exata para envio, sem acionar consultas entre nós para verificar se o limite de 128 MB foi ultrapassado.

Se dois nós adicionarem 128 MB cada, o incremento total deve ser 256 MB. O TiKV lê em lote, em uma única transação, o progresso de envio e as linhas alteradas, combinando-os para uma escrita atômica. Retentativas por tempo limite reutilizam o número original do lote. Fragmentos já confirmados são ignorados; fragmentos com conflito são relidos. Cada ponto de escrita deve ter um identificador de nó exclusivo; uma mesma alteração de negócio é atribuída a um único ponto de escrita.

- A estimativa local utiliza a variação líquida reportada pela sessão, alocada por hora com base no momento da coleta. O PostgreSQL contabiliza provisoriamente apenas os dados das linhas; a exclusão de índices não dispõe do tamanho integral do valor original. A substituição de strings no Valkey calcula a diferença líquida com base no comprimento anterior lido pela transação de escrita; em configurações em lote de chaves com o mesmo nome, apenas o último valor é considerado. Capacidade de atribuição desconhecida é registrada em separado. Alterações que se anularam antes do reporte da sessão não podem ser reconstituídas.
- Quando for possível obter cada alteração individualmente, use `StorageBatch::record` para informar o detentor, o horário de envio e os bytes antes e depois da alteração. Chame `advance` com o minuto confirmado pela fonte e, em seguida, chame `flush` do coletor. Para um mesmo lote de alterações, selecione apenas uma fonte.
- `TiKvUsageStore::storage_usage` retorna a capacidade de fim de período e os milissegundos·byte acumulados com base na capacidade inicial e nos intervalos de horas exatas já confirmados. As consultas ignoram períodos inativos e calculam diretamente pelo saldo e pelo intervalo. Se 100 MB forem adicionados e liberados após meia hora e ambas as alterações tiverem sido reportadas, o total é de 50 MB·hora.

## Verificar se o reporte está completo

Cada nó de cada motor reutiliza uma linha de progresso de envio. Na inicialização do serviço, chame `register_writer` para registrar no TiKV o timestamp deste processo. Os núcleos de trabalho passam a aceitar requisições de negócio somente após a conclusão do registro. O número de série de lote é incrementado separadamente por espaço de chaves de destino; a reprodução não depende da ordem de processamento de outros motores. Durante uma atualização em camadas, cada ponto de escrita simultâneo precisa de um identificador de nó exclusivo.

A cada hora exata, `flush_metered` processa primeiro os dados já na fila e atualiza o progresso apenas após a confirmação de todos os fragmentos. Mesmo sem uso registrado no nó, apenas essa linha é atualizada. O coletor confirma com base nos incrementos entregues. CPU entregue após o fechamento de um período é alocada a uma hora ainda não fechada; a estimativa de capacidade é registrada no momento da coleta. Alterações ainda não emitidas ou já anuladas não podem ser reconstituídas.

`source_progress` retorna o identificador do nó e o estado. A hora é o valor limite não incluído no intervalo confirmado.

- `Starting` indica que o identificador do nó já está registrado e que a verificação dos horários de confirmação dos nós deste motor está em andamento. Nesta fase, não é possível registrar uso. Em caso de falha na verificação, a retentativa pode usar o mesmo identificador de nó, sem gerar lacunas indevidas.
- `Active` indica que a escrita já está liberada. Após a desconexão do nó, o progresso permanece no ponto da última confirmação.
- `Closed` indica que a submissão de desligamento foi concluída. Enquanto existirem pontos de escrita ativos, não é necessário aguardar os nós já encerrados. Quando todos estiverem encerrados, lê-se no máximo a última hora confirmada.
- `Gap` indica tomada de controle anômala, desligamento sem drenagem completa ou perda de registros de capacidade. A coleta pode continuar; uma reinicialização não elimina o gap automaticamente.
- `Unknown` indica a presença de escrituras não registradas. Na ausência de qualquer registro ou quando a origem é desconhecida, a confirmação é recusada.

`confirmed_usage` lê o uso de todos os nós do engine e o uso por banco de dados em um único snapshot do TiKV. O tempo de confirmação é o mínimo entre nós ativos e nós com falta de reporte. Nós registrados podem apenas restringir esse tempo, não provar isoladamente que o uso é zero. Um gap em qualquer nó impede que todas as organizações do mesmo engine publiquem períodos subsequentes. Na investigação, verificar primeiro o ID do nó, o horário e os detalhes brutos; preservar o progresso de submissão; suspender o fechamento dos períodos afetados. A reparação do gap e a reconfirmação ainda não estão integradas.

O formato binário do progresso de submissão foi ajustado nesta versão. O teste de integração do protótipo utiliza um espaço de chaves de teste vazio. A leitura do formato antigo retornará erro; não é possível simplesmente remover as linhas de progresso e reprocessar lotes antigos.

Dados em memória não submetidos, coleta duplicada do mesmo evento por múltiplos nós e replay com novo número de lote após reinicialização exigem calibração na origem. Dados estimados não são fechados diretamente.

## Exemplo de leitura

`examples/read_cpu.rs` demonstra uma leitura em segundo plano confiável de um intervalo confirmado. O exemplo apenas lê um espaço de chaves existente, sem criar recursos. Usuários downstream devem consultar por meio da interface de faturamento somente leitura autorizada; credenciais do TiKV não são distribuídas.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

A saída lista primeiro os itens de progresso de nós que começam com `source`; em seguida, cada linha contém, em ordem, o ID de usuário do banco de dados e os nanossegundos de CPU. O ID de usuário zero indica não atribuído. Os números de hora partem da época Unix; o tempo de confirmação no exemplo deve ser substituído pelo prazo de reporte efetivamente concluído pela origem.
