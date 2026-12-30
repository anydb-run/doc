# Referência de arquivo de configuração

O AnyDB utiliza configuração baseada em diretórios com [NestedText](https://nestedtext.org/) (`.nt`); todos os campos passam por validação em modo estrito na inicialização, e erros de digitação ou campos desconhecidos resultam na recusa imediata da inicialização.

A prioridade de resolução do diretório de configuração é: argumento de linha de comando `--conf-dir` > variável de ambiente `ANYDB_CONF_DIR` > caminho padrão `/etc/anydb`.

O arquivo `node.nt` no diretório é obrigatório; os demais arquivos `.nt` podem ser incluídos conforme a necessidade para habilitar o papel correspondente, ou pode-se declarar explicitamente `enabled: false` no arquivo para desativá-lo.

## Obrigatório: node.nt

`node.nt` define a identidade do nó, endereços de escuta, número de núcleos, segurança de transporte, topologia de consenso e parâmetros compartilhados de tempo de execução.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Campos comuns de nível superior:

- `node_id`：identificador único do nó no cluster; o `anydbd` exige um inteiro não negativo, e o `anydb-compactd` também aceita texto não vazio.
- `worker_core_cnt`：número de núcleos de trabalho.
- `pin_cpu_li`：opcional, lista de núcleos de CPU para fixação, separada por vírgulas (ex.: `"1,2,3,4"`).
- `data_dir`：diretório de persistência em disco para dados e metadados locais.
- `keyspace_prefix`：prefixo de isolamento do espaço de chaves lógicas, compartilhado entre os motores.
- `admin_listen`：endereço de escuta para administração e sonda via HTTP, que fornece `/livez`, `/healthz`, `/metrics` e interfaces de administração; em produção, recomenda-se vinculá-lo a um endereço de rede interna ou local.
- `admin_uds`：caminho do soquete Unix local para administração (usado em comandos de inicialização e recuperação).
- `node_key`：caminho do arquivo de chave de assinatura HMAC do nó.
- `uds_dir`：diretório dos soquetes Unix de protocolo local.
- `peer_listen`：endereço principal de escuta QUIC entre nós.
- `peer_listen_li`：opcional, lista de endereços adicionais de escuta entre nós (não pode estar vazia nem conter duplicatas).
- `advertise_endpoint_li`：lista de endpoints multiplane anunciados externamente por este nó (cada item suporta `addr`, `net_class` opcional com valor `private` ou `public`, `planes` opcional com valor `control` / `data` / `bulk` / `all`, `nic_group` opcional, `weight` opcional com padrão `100`); `endpoint_li` é um alias de versão anterior, e os dois não podem conflitar.
- `peer_endpoint_li`：string de endereços dos pares do cluster, separada por vírgulas.
- `shutdown_grace_ms`：janela de espera para esvaziamento na parada graciosa (em milissegundos).
- `kv_enabled`：quando `--roles` não é informado, controla explicitamente se o papel KV está habilitado.
- `consensus_enabled`：quando `--roles` não é informado, controla explicitamente se o papel de consenso está habilitado.
- `kv_peer_li`：lista de endereços de pares KV para roteamento entre nós.
- `obj_peer_li`：lista de endereços de pares de armazenamento de objetos para roteamento entre nós.

Campo de segurança de transporte `tls` (pode ser herdado por cada módulo de protocolo e sobrescrito conforme a necessidade):

- `tls.mode`：nível TLS, valores `disabled`, `allow` ou `require`; `tls_mode` no nível superior é um alias, e os dois não podem conflitar.
- `tls.cert`：caminho do arquivo da cadeia de certificados PEM; `tls_cert` no nível superior é um alias.
- `tls.key`：caminho do arquivo da chave privada PEM; `tls_key` no nível superior é um alias.
- `tls.peer_ca_cert`：caminho do arquivo CA para validação da cadeia de certificados, usado no TLS mútuo QUIC entre nós.
- `tls.peer_cert`：caminho do arquivo da cadeia de certificados para comunicação entre nós.
- `tls.peer_key`：caminho do arquivo da chave privada para comunicação entre nós.
- Os três campos `peer_*` acima devem ser configurados simultaneamente ou omitidos simultaneamente; é proibido configurar apenas parte dos campos ou deixá-los vazios; quando houver endpoints anunciados acessíveis pela rede pública e a validação estiver habilitada, os três campos são obrigatórios.

Subcampo de consenso e fragmentação `consensus`:

- `cluster_id`：identificador de cluster globalmente único, distinto de zero.
- `seed_li`：lista de endereços de nós-semente usados na inicialização ou adesão ao cluster.
- `witness_li`：lista de endereços de nós testemunha (`node_id@ip:port` ou `ip:port`).
- `consensus_peer_li`：lista de membros de consenso (`node_id@ip:port`).
- `learner`：se iniciar como aprendiz não votante.
- `lease_ttl_ms`：tempo de vida do lease do nó líder (em milissegundos).
- `heartbeat_ms`：intervalo de heartbeat do consenso (em milissegundos).
- `election_timeout_ms`：tempo de espera para eleição (em milissegundos).
- `shard_count`：número de fragmentos na inicialização de bootstrap.
- `init_shard_li`：lista de números de fragmentos gerenciados explicitamente na inicialização.

Outros subcampos opcionais de tempo de execução:

- `storage`：contém `data_dir` e `peer_endpoint_li` separados por vírgulas.
- `autoid`：ajuste de cache de identificadores autoincrementais, contém `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`：persistência de medição e política de retenção, contém `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Armazenamento de objetos: obj.nt

Define caminhos NVMe físicos locais, pools de armazenamento com código de eliminação iniciais e endereços de nós remotos de objetos.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Descrição dos campos:

- `enabled`：se o papel de armazenamento de objetos está habilitado; o padrão é `true` quando o arquivo existe.
- `nvme_li`：lista de diretórios NVMe físicos locais ou dispositivos de blocos brutos; cada item contém o campo obrigatório `path`, além dos opcionais `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` e `ec_m` devem ser preenchidos em pares ou omitidos simultaneamente; quando omitidos, herdam os parâmetros geométricos do primeiro pool de armazenamento).
- `pool_li`：lista de pools de armazenamento iniciais; os nomes dos pools não podem estar vazios nem se repetir; cada item contém：
  - `name`：nome do pool de armazenamento.
  - `ec`：proporção de código de eliminação `K+M` (`K >= 1`, escrita direta em nó único é `1+0`); por padrão, requer `K + M <= 32`.
  - `allow_wide_ec`：se permite código de eliminação de proporção larga com mais de 32 fragmentos (máximo `K + M <= 255`).
  - `stripe_byte`: número de bytes da unidade de faixas, deve ser maior que `0`, padrão `65536`.
  - `weight`: peso de agendamento de escrita, deve ser maior que `0`, padrão `100`.
  - `tier`: rótulo de hierarquia de armazenamento, não pode ser vazio, padrão `standard`.
- `obj_peer_li`: lista de endereços de nós adicionais de armazenamento de objetos remotos.

## Protocolo PostgreSQL: pg.nt

Ativa a escuta do protocolo de fio PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Descrição dos campos:

- `enabled`: se o gateway PostgreSQL está habilitado, padrão `true` quando o arquivo existe.
- `plain_listen`: endereço de escuta TCP em texto plano.
- `tls_listen`: endereço de escuta TLS independente; após configuração, exige modo TLS efetivo `allow` ou `require` com `cert` e `key`.
- `uds_dir`: substitui o diretório de soquete Unix de `node.nt`.
- `tls`: seção de sobreposição TLS independente, herda a configuração padrão `tls` de `node.nt`.
- `default_org_timeout`: limite superior de tempo limite padrão para instruções (ms).

## Gateway de armazenamento de objetos S3: s3.nt

Ativa o gateway HTTP de armazenamento de objetos compatível com S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Descrição dos campos:

- `enabled`: se o gateway S3 está habilitado, padrão `true` quando o arquivo existe.
- `listen`: endereço de escuta HTTP do S3 (sinônimo de `plain_listen`; se ambos configurados, não podem conflitar).
- `plain_listen`: endereço de escuta em texto plano explícito.
- `virtual_host_domain_li`: lista de domínios no modo de hospedeiro virtual; o gateway embutido atual suporta no máximo 1 domínio não vazio.

Os campos abaixo foram incluídos na definição do esquema de configuração, mas ainda não são suportados pelo gateway S3 embutido atual; valores não vazios inseridos serão rejeitados na inicialização: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subitens incluem `name`, `pool`, `ec`, `allow_wide_ec`).

## Compactação em segundo plano: compact.nt

Ativa o papel de mesclagem LSM e recuperação de arquivos órfãos em segundo plano, sem estado.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Descrição dos campos:

- `enabled`: se o papel de compactação está habilitado, padrão `true` quando o arquivo existe.
- `work_dir`: opcional, diretório temporário local para ordenação de subcompactação (não pode ser vazio se preenchido).
- `poll_ms`: intervalo de verificação de tarefas (ms), deve ser maior que `0`, padrão `1000`.
- `heartbeat_ms`: intervalo de heartbeat de locação (ms), deve ser maior que `0`, padrão `2000`.
- `lease_timeout_ms`: tempo de expiração da locação (ms), deve ser estritamente maior que `heartbeat_ms`, padrão `10000`.
- `gc_grace_ms`: período de tolerância para recuperação segura de SSTs expirados (ms), deve ser maior que `0`, padrão `60000`.
- `max_job_cnt`: número máximo de tarefas de compactação concorrentes por ciclo, deve ser maior que `0`, padrão `4`.
- `bottommost_level`: nível LSM mais baixo alvo de compactação, deve ser maior que `0`, padrão `6`.

## Runtime de funções serverless: worker.nt

Configura os guardas de recursos para instâncias isoladas de funções serverless.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Descrição dos campos:

- `enabled`: se o runtime de funções está habilitado, padrão `true` quando o arquivo existe.
- `max_workers`: número máximo de instâncias concorrentes por núcleo, deve ser maior que `0`, padrão `8`.
- `mem_limit_mb`: limite de memória por instância (MiB), deve ser maior que `0`, padrão `64`.
- `timeout_ms`: limite de tempo máximo para execução individual (ms), deve ser maior que `0`, padrão `30000`.

## Tarefas agendadas: cron.nt

Configura os parâmetros do loop de agendamento de tarefas distribuídas.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Descrição dos campos:

- `enabled`: se o agendador de tarefas está habilitado, padrão `true` quando o arquivo existe.
- `tick_ms`: passo de verificação do loop de agendamento (ms), deve ser maior que `0`, padrão `1000`.
- `max_concurrent`: número máximo de tarefas de gatilho concorrentes por instância, deve ser maior que `0`, padrão `16`.

## Resolução autoritativa de nomes de domínio: dns.nt

Ativa o serviço embutido de resolução autoritativa de nomes de domínio UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Descrição dos campos:

- `enabled`: se o serviço de resolução de nomes de domínio está habilitado, padrão `true` quando o arquivo existe.
- `listen_addr`: endereço IP de escuta.
- `listen_port`: porta de escuta.
- `max_udp_payload`: número máximo de bytes de payload de resposta UDP.
- `rrl_per_sec`: limite de taxa de respostas (por segundo).
- `cache_max_byte`: limite de memória do cache (bytes).
- `soa_mname`: nome do servidor de nomes primário do SOA.
- `soa_rname`: domínio de e-mail do administrador do SOA.
- `soa_serial`: número de série do SOA.
- `soa_refresh`: intervalo de atualização do SOA (segundos).
- `soa_retry`: intervalo de nova tentativa do SOA (segundos).
- `soa_expire`: tempo de expiração do SOA (segundos).
- `soa_minimum`: tempo de vida mínimo do cache de respostas negativas do SOA (segundos).
- `root_base`: prefixo de referência para o domínio raiz.

## Serviço de e-mail: mail.nt

Ativa os pontos de interface HTTP para recebimento, envio e encaminhamento de e-mails.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Descrição dos campos:

- `enabled`: se o serviço de e-mail está habilitado, padrão `true` quando o arquivo existe.
- `hostname`: nome do host de e-mail anunciado externamente.
- `port_li`: portas de escuta, aceita um único valor em texto ou lista de textos (sinônimo `ports`), cada item deve ser um número de porta válido.
- `max_msg_byte`: tamanho máximo em bytes por mensagem de e-mail.
- `auth_cache_ttl_ms`: tempo de vida do cache de autenticação (ms).
- `auth_cache_max_byte`: limite do cache de autenticação (bytes).
- `outbound_concurrency`: número máximo de entregas simultâneas de saída.
- `tls_cert_path`: caminho do certificado TLS do serviço de e-mail.
- `tls_key_path`: caminho da chave privada TLS do serviço de e-mail.
- `tls_enabled`: se o TLS está habilitado (string booleana).
- `mem_budget_byte`: limite do orçamento de memória (bytes).
- `max_received_hops`: limite máximo de saltos no cabeçalho `Received`.
- `strict_dmarc_temp_err`: se os erros temporários do DMARC devem ser tratados como estritos (string booleana).
- `fbl_local_parts`: lista de endereços locais do loop de feedback (aceita string única ou lista de strings).
- `trusted_fbl_domains`: lista de domínios de loop de feedback confiáveis (aceita string única ou lista de strings).
- `bucket_resource_id`: identificador de recurso do bucket associado.
- `forward_http_listen`: endereço de escuta do serviço de encaminhamento HTTP (deve ser um endereço de soquete válido).
- `forward_http_trust_proxy`: se o encaminhamento HTTP deve confiar em cabeçalhos de proxy reverso (string booleana).
- `public_base_url`: URL raiz para acesso externo (deve começar com `http://` ou `https://`).

## Variáveis de ambiente comuns

- `ANYDB_CONF_DIR`: especifica o caminho do diretório de configuração; tem efeito quando `--conf-dir` não é fornecido na linha de comando; se não definido, o valor padrão é `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: define a senha do superusuário padrão do PostgreSQL.
- A interface HTTP de administração não lê mais a variável de ambiente de token estático; use o token `adb1` emitido por `anydb init` ou `anydb recover-root`, passando-o via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
