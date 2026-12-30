# Runtime de Funções e Serviços de Extensão

Sobre a base de armazenamento de objetos e banco de dados relacional, o AnyDB integra no mesmo processo um runtime de funções serverless, tarefas agendadas distribuídas e a infraestrutura de comunicação e de domínio comumente usada em backends de sites.

## Camada de Runtime de Funções Serverless

Integra o engine open-source da Cloudflare, [workerd](https://github.com/cloudflare/workerd), como runtime de funções serverless, com suporte à execução direta de código JavaScript e WebAssembly, permitindo que agentes e desenvolvedores implantem lógica de negócio diretamente ao lado dos dados.

- Conexão direta no mesmo processo com banco de dados, armazenamento de objetos e e-mail:

  As funções executam no mesmo ecossistema de serviços do AnyDB e, por meio de bindings embutidos, acessam diretamente o banco de dados da organização (somente leitura ou leitura e escrita), os buckets de armazenamento de objetos e a capacidade de envio de e-mails.

  O código de negócio não precisa mais montar strings de conexão externas e uma série de chaves de API de terceiros, além de eliminar a latência extra de atravessar gateways de rede externa.

  Também oferece gerenciamento de chaves criptográficas, requisições padrão `fetch` e controle de políticas de rede de saída.

- Publicação atômica e disparo de eventos transacionais:

  Os pacotes de código são publicados e alternados de forma atômica por meio de um manifesto de versões; na implantação, a configuração das tarefas agendadas associadas é sincronizada automaticamente.

  Mecanismo embutido de disparo de eventos baseado na caixa de saída transacional do banco de dados: ao escrever no banco, o evento de disparo é registrado na mesma transação, garantindo consistência rigorosa entre o commit de dados e a invocação da função; falhas de entrega são reprocessadas automaticamente com backoff exponencial.

- Isolamento multitenant e barreiras de recursos:

  Executado em sandbox isolado do V8, com controle de instâncias concorrentes por núcleo e limites de memória por instância (padrão: 64 MB) e tempo limite de execução por invocação (padrão: 30 s), impedindo que scripts anômalos derrubem o nó.

## Camada de Tarefas Agendadas

Camada de agendamento unificada construída sobre a base de chave-valor distribuída; um único engine cobre simultaneamente tarefas periódicas do banco de dados e despertes agendados de funções serverless, eliminando a necessidade de implantar um sistema de agendamento externo.

- Compatibilidade com `pg_cron` e agendamento entre serviços:

  Compatibilidade nativa com `pg_cron` 1.6 no interior do banco de dados; tarefas recorrentes e de execução única podem ser gerenciadas com SQL padrão, com consulta de histórico de execuções.

  O mesmo mecanismo de agendamento também pode disparar diretamente funções serverless ou fluxos de eventos conforme o cronograma, sendo ideal para limpeza periódica de dados, relatórios agendados e despertar programado de agentes.

- Prevenção de reexecução distribuída e autorrecuperação de falhas:

  O estado de agendamento é persistido em shards de chave-valor distribuídos, com uso de barreiras de época por shard e locações de tarefa (padrão: 30 s) para assumir a execução.

  Cada tarefa vencida é assumida uma única vez, no mesmo instante, apenas pelo nó principal legítimo; se o nó de execução cair, a locação expira e outro nó assume automaticamente — sem perdas nem execuções duplicadas.

- Despertar orientado por eventos e controle de concorrência:

  O loop de agendamento dorme e acorda com precisão no próximo vencimento; a escrita de novas tarefas ou a troca de shard acionam resposta imediata, evitando polling vazio de alta frequência que consome CPU; o número máximo de concorrência por máquina é limitado para evitar que disparos concentrados sobrecarreguem os serviços downstream.

## E-mail, Certificados e Resolução de Domínios

Para o cenário de "colocar um site completo no ar com um único comando", basta ativar sob demanda os componentes de infraestrutura de rede e comunicação mais usados em backends de sites, compartilhando o mesmo sistema de armazenamento e controle de acesso multitenant:

- Serviço de e-mail: ative sob demanda as capacidades de recebimento (inbound) e envio (outbound), com integração para processar e-mails por meio de funções serverless.
- Solicitação automatizada de certificados: validação, armazenamento e distribuição centralizados de certificados TLS por domínio, simplificando a operação de HTTPS multi-domínio.
- Resolução autoritativa de domínios: serviço de DNS autoritativo UDP/TCP embutido que, em conjunto com o banco de dados e o armazenamento de objetos, oferece hospedagem de sites em um único local.

## Próximos Passos

- [Visão geral da arquitetura](./overview.md): revise a estrutura em camadas, a governança multitenant e os mecanismos de integração entre as camadas.
- [Ambiente de desenvolvimento](../deploy/dev.md): inicie rapidamente um nó único com Docker para uma experiência prática.
- [Referência de arquivos de configuração](../deploy/config.md): consulte as instruções de configuração de `worker.nt`, `cron.nt`, `mail.nt` e `dns.nt`.
- [Ativação e implantação do runtime de funções](../fn/provision.md): publique funções, configure expressões de agendamento e gerencie chaves.
- [Resolução de domínios](../dns/provision.md): zonas autoritativas, registros e registros dinamicamente sintetizados.
- [Automação de certificados](../cert/provision.md): emissão e renovação automáticas com recarga a quente sem reinício.
- [Serviço de e-mail](../mail/provision.md): ativação do serviço, verificação de domínio e configuração de contas de roteamento.
