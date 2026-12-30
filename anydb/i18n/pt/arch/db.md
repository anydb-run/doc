# Camada de banco de dados relacional

Acima da camada de armazenamento de objetos, um banco de dados relacional distribuído nativamente compatível com PostgreSQL, equilibrando leveza em instâncias únicas e capacidade de expansão horizontal.

## Compatibilidade com PostgreSQL

- Compatibilidade nativa de protocolo e ecossistema:

  Compatibilidade direta com o protocolo de linha do PostgreSQL, permitindo conectar-se perfeitamente com `psql` e drivers existentes em diversas linguagens, sem necessidade de reescrever o código de negócio.

  Súporte a transações completas, otimização de consultas, alteração de tabelas online e replicação lógica; além de operar como instância primária independente, também é possível assinar fluxos de replicação lógica do PostgreSQL existentes para backup, balanceamento de leitura ou migração suave.

- Plugins integrados prontos para uso:

  Reescrevemos em Rust os seguintes plugins comuns do PostgreSQL e os integramos diretamente ao motor, sem necessidade de instalar bibliotecas dinâmicas externas. Basta executar `CREATE EXTENSION` para ativá-los:

  - [pgvector](https://github.com/pgvector/pgvector): Armazenamento de vetores e busca por similaridade, usado para memória de agentes inteligentes e busca semântica.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tarefas agendadas integradas ao banco de dados, executando SQL periodicamente com a sintaxe padrão do Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Correspondência aproximada de texto e busca por similaridade baseadas em trigramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Funções comuns de criptografia, hash e resumo criptográfico.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Geração de UUIDs globalmente únicos em vários formatos padrão.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tipo de string que ignora maiúsculas e minúsculas, frequentemente usado para e-mails e nomes de usuário.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Remove acentos de caracteres multilíngues para facilitar buscas unificadas.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Calcula a distância de edição e a similaridade fonética entre strings.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Armazena coleções leves de pares chave-valor em uma única coluna.

  Além disso, o motor suporta nativamente busca em texto integral em chinês e outros idiomas, e oferece uma camada de compatibilidade para extensões nativas em C, permitindo carregar plugins externos do PostgreSQL conforme necessário.

## Motor de chave-valor construído sobre armazenamento de objetos

- Motor distribuído orientado a armazenamento de objetos (referência: [SlateDB](https://github.com/slatedb/slatedb)):

  Bancos de dados tradicionais escrevem tabelas e índices diretamente em arquivos locais, limitados pela capacidade de uma única máquina e pelo número de descritores de arquivo.

  Seguindo a abordagem do [SlateDB](https://github.com/slatedb/slatedb), o AnyDB constrói um motor LSM distribuído diretamente sobre a camada de armazenamento de objetos: as gravações são primeiro registradas em um log de pré-escrita e, após serem gravadas em disco, formam arquivos de dados imutáveis e ordenados, juntamente com um manifesto de versões, tudo armazenado na camada de armazenamento de objetos.

  Em comparação com bancos de dados distribuídos tradicionais com três réplicas (dados armazenados em três cópias, cada uma mesclada repetidamente), a implementação direta sobre armazenamento de objetos herda naturalmente as vantagens do código de apagamento e da compressão transparente, reduzindo o uso de disco em mais da metade e eliminando o desperdício adicional de escrita e poder computacional causado pela mesclagem repetida de múltiplas réplicas.

  A mesclagem de arquivos de dados e a coleta de lixo em segundo plano são executadas apenas uma vez e podem ser delegadas a um processo independente `anydb-compactd`, implantado em máquinas de baixo custo para conclusão assíncrona, sem competir pela CPU e largura de banda de disco das consultas online.

- Integração do armazenamento de objetos com o motor do banco de dados para eliminar custos de chamadas remotas:

  As soluções comuns de "banco de dados mais armazenamento de objetos em nuvem" exigem chamadas HTTPS a serviços S3 externos para cada gravação de log ou recuperação de dados frios. Essas chamadas passam por resolução de DNS, handshake criptográfico, autenticação por assinatura e encaminhamento por gateway, resultando em latência típica de 10 a 50 milissegundos por requisição, com caudas longas chegando a 50 a 150 milissegundos ou mais. Gravações de alta frequência também geram custos significativos com chamadas de API.

  O AnyDB integra o armazenamento de objetos e o motor do banco de dados em um único sistema, eliminando completamente a dependência do gateway S3 externo:

  Em máquinas únicas ou nós com computação e armazenamento combinados, o motor do banco de dados chama diretamente a camada de armazenamento de objetos dentro do mesmo processo, sem sobrecarga de serialização de rede, utilizando diretamente as operações de leitura/escrita NVMe locais, com tempo de ida e volta na ordem de 0,1 a 0,5 milissegundos.

  Em clusters com múltiplos nós, mesmo em leituras e escritas entre máquinas, a comunicação ocorre por meio de conexões binárias longas e leves QUIC (transmissão direta sem criptografia por padrão na rede interna, complementada por verificação CRC32C; criptografia TLS bidirecional ativada conforme necessário para tráfego público), resultando em tempos de ida e volta típicos de 0,5 a 2 milissegundos em redes locais.

  Com base em estimativas abrangentes, em comparação com arquiteturas que utilizam armazenamento de objetos em nuvem externo, o AnyDB pode reduzir a latência em 10 a 50 vezes (de dezenas de milissegundos para submilissegundos ou 1 a 2 milissegundos) nos dois caminhos principais — sincronização e gravação de logs de transação e recuperação de dados frios — além de eliminar completamente os custos por requisição do armazenamento de objetos externo.

  Em testes de benchmark YCSB com 8 núcleos, a latência mediana de consultas pontuais SQL de ponta a ponta foi de aproximadamente 0,13 milissegundos, e a latência mediana sob carga mista de leitura e escrita foi de cerca de 0,86 milissegundos, com resposta geral próxima à de um banco de dados local.

## Cache híbrido de dois níveis e leitura a frio sob demanda

- Cache híbrido de dois níveis com memória e disco local (referência: [foyer](https://github.com/foyer-rs/foyer)):

  Para combinar o baixo custo e a capacidade ilimitada do armazenamento de objetos com a baixa latência de um banco de dados local, o motor implementa um cache híbrido de dois níveis sem travas por núcleo, inspirado no [foyer](https://github.com/foyer-rs/foyer).

  O primeiro nível utiliza um cache `S3-FIFO` em memória, enquanto o segundo nível usa um cache de disco NVMe local. Um filtro de frequência garante que apenas blocos de dados acessados repetidamente sejam gravados no disco, evitando que varreduras ocasionais de tabelas grandes esgotem o cache quente.

  Requisições concorrentes para recuperar o mesmo bloco de dados são automaticamente mescladas e deduplicadas, prevenindo o colapso do cache causado pela invalidação simultânea de dados populares.

- Leitura a frio granular e sob demanda:

  Quando uma consulta a frio não encontra dados no cache, não é necessário baixar o arquivo de dados inteiro.

  Para consultas pontuais, os dados são recuperados com precisão em blocos de 16 KB (tamanho ajustável de 4 KB a 64 KB). Ao ler pela primeira vez a parte final de um arquivo frio, o índice e os filtros são recuperados em uma única operação de 64 KB.

  Para varreduras de intervalo, blocos adjacentes são automaticamente mesclados em leituras contínuas de até 1 MB, equilibrando a latência de inicialização a frio com o throughput sequencial.

## Computação sem estado e garantia de persistência

- A camada de computação é sem estado: escala para cima e para baixo a qualquer momento e falhas não trazem sobrecarga

  O gateway SQL, responsável pela conexão e execução de consultas, é totalmente sem estado, não armazena nenhum dado persistente localmente e permite adicionar ou remover nós conforme a demanda de tráfego.

  Os nós de computação de chave-valor que suportam leituras e escritas em fragmentos também não dependem de discos locais para armazenar dados autoritativos: buffers de escrita em memória e caches de dois níveis são apenas camadas de aceleração que podem ser descartadas a qualquer momento; os nós servem fragmentos exclusivamente por meio de direitos de exclusividade com lease.

  Caso qualquer nó de computação sofra queda de energia inesperada, seja encerrado ou retirado de linha, não é necessário resgate manual nem cópia do disco local.

  Após o vencimento do lease do nó antigo (padrão de 15 s, configurável conforme a necessidade) ou sua desativação planejada para transferência, os demais nós do cluster assumem automaticamente o fragmento: primeiro incrementam atomicamente o número de versão na camada de armazenamento de objetos para erguer uma barreira, rejeitando diretamente eventuais escritas atrasadas remanescentes do nó antigo e evitando a condição de cérebro dividido; em seguida, leem o manifesto mais recente do armazenamento de objetos e reexecutam os logs ainda não gravados em disco, restabelecendo o serviço rapidamente.

- Garantia de persistência (zero perda de transações já confirmadas):

  Todas as confirmações de transações no banco de dados relacional — seja em um único fragmento ou entre fragmentos — passam obrigatoriamente pelo caminho de confirmação síncrona em grupo: os logs de pré-escrita de várias transações concorrentes são agrupados em lotes e, somente após serem gravados de forma persistente na camada de armazenamento de objetos e receber a confirmação correspondente, o sucesso da confirmação é retornado ao cliente.

  Em clusters com múltiplos nós, os logs são gravados com redundância multi-máquina na camada inferior; desde que o cliente receba a confirmação de sucesso do `COMMIT`, mesmo que o nó de computação sofra queda de energia no milissegundo seguinte, os dados já confirmados jamais serão perdidos (zero perda de dados), enquanto as transações não confirmadas são revertidas automaticamente após a recuperação da falha.

  O motor de chave-valor subjacente também mantém um modo opcional de gravação em lote assíncrono, para que cenários de cache que toleram perda de dados em janelas extremamente curtas e buscam vazão máxima possam adotá-lo conforme a necessidade; as transações SQL padrão garantem, por padrão, gravação síncrona estrita.

## Implementação de transações distribuídas

- Sem sincronização central de horário e com instantâneos de múltiplas versões:

  O AnyDB não depende de um servidor centralizado de sincronização de horário independente, evitando o gargalo de ponto único central e as viagens de ida e volta adicionais para obter carimbos de data/hora entre nós.

  Cada nó utiliza um relógio lógico híbrido (HLC) para gerar carimbos de data/hora de versão globalmente monótonos e crescentes; todos os dados são armazenados em múltiplas versões, combinando a chave com o carimbo de data/hora, e as solicitações de leitura acessam diretamente a versão de instantâneo correspondente, sem que leituras e escritas se bloqueiem mutuamente.

- Buffers de escrita locais e pontos de salvamento leves:

  As modificações durante a execução de uma transação são primeiro armazenadas em cache em uma camada de sobreposição local, sem contaminar o armazenamento subjacente antes da confirmação.

  `SAVEPOINT` aninhados e reversões locais desfazem apenas as chaves modificadas pela própria subtransação; o custo é proporcional à quantidade de alterações da subtransação, o que é adequado para lógicas de negócio complexas e tratamento de exceções.

- Caminho rápido sem coordenação para fragmento único:

  A grande maioria das transações em banco único ou fragmento único não precisa iniciar o complexo processo de confirmação em duas fases.

  Durante a confirmação, se todas as modificações pertencerem ao mesmo fragmento, o motor verifica sequencialmente conflitos de escrita e pré-condições dentro do fragmento; com uma única gravação síncrona em grupo no log, a transação torna-se efetiva de forma atômica, sem registros adicionais de estado da transação nem custos de coordenação entre nós.

- Confirmação em duas fases sob demanda para múltiplos fragmentos:

  Quando uma transação modifica simultaneamente múltiplos fragmentos, é automaticamente elevada a uma confirmação em duas fases que utiliza a chave primária como ponto único de confirmação atômica:

  Primeira fase (preparação): são gravados simultaneamente em todos os fragmentos participantes travas de intenção persistentes (registrando a posição da chave primária e o tempo de expiração) e registros pendentes, com gravação síncrona em disco; caso qualquer fragmento detecte um conflito, a operação é imediatamente abortada e as travas de intenção são removidas.

  Segunda fase (confirmação atômica pela chave primária): o estado de confirmado e o carimbo de data/hora da confirmação são gravados no fragmento que contém a chave primária, com gravação síncrona em disco. Uma vez concluída com sucesso esta etapa, a transação distribuída inteira é declarada efetiva de forma atômica; mesmo que o nó de coordenação falhe nesse momento, solicitações posteriores que encontrarem travas de intenção residuais consultarão automaticamente o estado da chave primária para prosseguir com a confirmação ou remover as travas expiradas.

  Terceira fase (efetivação nos fragmentos secundários): as travas de intenção nos demais fragmentos participantes são convertidas em versões de dados oficiais e os registros de trava são removidos.

- Níveis de isolamento completos e travas pessimistas de linha:

  Suporte nativo aos padrões do PostgreSQL `READ COMMITTED` (padrão; cada instrução lê o instantâneo mais recente já confirmado), `REPEATABLE READ` (isolamento por instantâneo em nível de transação) e `SERIALIZABLE` distribuído (verifica o conjunto de leitura e a versão do predicado na confirmação para prevenir desvios de escrita).

  Suporta também travas pessimistas de linha com `SELECT ... FOR UPDATE` e `FOR SHARE`; atualizações em linhas quentes com alta contenda são enfileiradas diretamente para aquisição de trava, evitando ciclos ociosos por novas tentativas otimistas.

## Bancos de dados e tabelas ilimitados

No PostgreSQL nativo, a cada criação de banco ou tabela, novos diretórios, múltiplos arquivos físicos e cópias dos diretórios do sistema são gerados no sistema de arquivos, ocupando alguns MB de disco e uma quantidade considerável de memória residente e descritores de arquivo; chegar a dezenas de milhares deles pode sobrecarregar o nó.

No AnyDB, cada organização, banco de dados e tabela é apenas um prefixo numerado e leve dentro de um espaço de chaves unificado e ordenado; todos os dados de linha, índices e diretórios do sistema são armazenados por meio de uma codificação unificada de chave-valor.

A criação de bancos e tabelas não gera arquivos físicos, nem aloca processos independentes ou pools de memória fixos: criar uma organização vazia ou um banco de dados vazio adiciona apenas cerca de 1 KB de metadados no disco; criar uma tabela vazia adiciona apenas algumas centenas de bytes de metadados de estrutura de tabela.

Metadados e blocos de dados em execução são carregados sob demanda e removidos automaticamente quando ociosos. Mesmo que milhões de bancos de dados e tabelas criados por agentes inteligentes permaneçam inativos por longos períodos no cluster, o consumo de memória é praticamente nulo quando não há solicitações; quando surgem solicitações, a resposta é imediata, e em caso de pico de carga, o mesmo mecanismo de fragmentação subjacente realiza expansão horizontal automaticamente.

## Planejamento de longo prazo

Futuramente, serão estendidos o suporte aos protocolos Valkey, MariaDB e Oracle sobre a mesma base.

Isso não se trata simplesmente de agrupar múltiplos bancos de dados no mesmo processo, mas deriva de um projeto desacoplado na camada inferior:

- Desacoplamento entre protocolo e execução de armazenamento:

  O armazenamento de objetos, o sistema de chave-valor para transações distribuídas, os índices, a busca em texto integral, bem como os planejadores e executores genéricos de consultas SQL, estão todos desacoplados dos protocolos de linha específicos de cada banco de dados.

  Para integrar um novo protocolo de banco de dados, basta implementar a adaptação correspondente ao protocolo de rede e ao dialeto sintático, reutilizando diretamente o núcleo de armazenamento e execução já validado.

- Isolamento unificado de multilocatários e de espaço de chaves:

  A escuta de rede, o isolamento entre organizações, a verificação de permissões e a medição de uso em tempo real foram abstraídos desde o início conforme o tipo de motor; diferentes protocolos armazenam dados em prefixos de espaço de chaves independentes, sem interferência mútua.

  Ao habilitar múltiplos protocolos de banco de dados no futuro, ainda será necessário manter apenas um único cluster de armazenamento e um único sistema de operação, sem necessidade de implantar e fazer backup separadamente para cada tipo de banco de dados.

## Próximos passos

- [Tempo de execução de funções e serviços de extensão](./runtime.md): conheça as funções serverless no mesmo processo, as tarefas agendadas e a infraestrutura de backend de sites.
- [Provisionamento e permissões do PostgreSQL](../pg/provision.md): crie organizações, bancos de dados e funções e habilite extensões integradas.
- [Conexão e uso diário](../pg/usage.md): use o `psql`, drivers de linguagem, busca vetorial, tarefas agendadas e consulta de faturas.
- [Cluster em produção](../deploy/cluster.md): implante um cluster de alta disponibilidade com três nós ou um cluster com separação de computação e armazenamento.
