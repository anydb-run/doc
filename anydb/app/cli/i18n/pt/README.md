# anydb_cli

O `anydb` é a interface de linha de comando unificada do anydb: é simultaneamente um cliente interativo do PostgreSQL v3 implementado em Rust puro e uma ferramenta de operações integrada para tenants, bancos, papéis, replicação e faturamento. O binário é chamado `anydb`, o crate é `anydb_cli`, e ele intencionalmente não depende de `app/embed`, podendo assim ser compilado em paralelo com o mecanismo incorporado.

A camada de protocolo reutiliza diretamente a segmentação em frames e a transmissão TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), os pacotes de inicialização, SCRAM-SHA-256, a codificação/descodificação de `RowDescription` e `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Os comandos de keyspace e inspeção são acessados pela API HTTP v2 do PD, sem necessidade de iniciar o runtime de cliente TiKV.

## Características

- Runtime `hio` de núcleo único: conexões, TLS e requisições HTTP do PD são concluídas no núcleo atual, sem estado compartilhado entre threads.
- O `clap_args` é responsável pela análise de linha de comando, com suporte automático a `--version` / `--help`; cada subcomando possui uma página de ajuda própria.
- O `serde_nt` lê configurações em NestedText; a precedência é fixa: linha de comando > variáveis de ambiente > `.nt` > valores padrão.
- A autenticação suporta cleartext, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controlam a segurança da transmissão; `--no-tls` tem a precedência mais alta.
- Os resultados são uniformemente exibidos como tabela alinhada, CSV ou JSON; no JSON, inteiros, números de ponto flutuante e valores booleanos mantêm seus tipos nativos, os demais são exibidos como strings.
- Quando `42501` é retornado pelo servidor, o processo termina com código não nulo e imprime um HINT acionável.

## Construção e execução

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Também é possível executar diretamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opções globais

| Opção | Descrição |
| --- | --- |
| `--host <HOST>` | Endereço do PostgreSQL / anydbd, padrão `127.0.0.1` |
| `--port <PORT>` | Porta, padrão `5432` |
| `--user <USER>` | Função de login, pode ser escrita como `role@tenant` |
| `--password <PASSWORD>` | Senha; se não for fornecida, lê a partir de `PGPASSWORD` |
| `--database <DATABASE>` | Banco de dados de destino |
| `--tenant <TENANT>` | Inquilino da sessão; tem prioridade sobre o inquilino em `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefixo do keyspace da API v2, padrão `anydb` |
| `--pd <PD>` | Endereço HTTP do PD, padrão `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Força texto simples, ignorando `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, padrão `table` |
| `--config <PATH>` | Lê o arquivo de configuração `.nt` |

O `--keyspace-prefix` fornecido explicitamente é enviado ao anydbd como parâmetro de inicialização `keyspace` e, ao mesmo tempo, fica disponível para que os subcomandos `keyspace` / `doctor` acessem a API v2 do PD.

O roteamento de login está alinhado com o `pg/server`:

1. `--tenant` é passado via parâmetro de inicialização `tenant` e `options=-c tenant=...`.
2. `--user role@tenant` envia diretamente o nome de função composto para o servidor o analisar.
3. O SNI do TLS utiliza `--host`; quando os certificados são sobrepostos conforme a convenção `<tenant>.domain`, o servidor obtém o inquilino pelo rótulo mais à esquerda.

## Arquivos de configuração

Exemplo de configuração NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` só atua como fallback para `statement_timeout` quando nenhum parâmetro de tempo limite é fornecido explicitamente em `tenant create` / `tenant set-timeout`. A CLI não impõe qualquer limite global rígido; o limite final é o menor valor não nulo entre as quatro camadas: inquilino, banco, função e sessão.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` pode ser repetido. No modo interativo, as instruções terminam com `;` e `\q`, `quit` ou `exit` encerram o programa. `RowDescription` e `DataRow` são analisados diretamente pela camada de protocolo; o modo de tabela coleta as linhas para calcular a largura das colunas. CSV / JSON também são suportados.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` carrega apenas por padrão; se o recurso não existir, adicione `--auto-create` para acionar `POST /pd/api/v2/keyspaces`. `state` retorna um código de saída não nulo quando o estado não for `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` executa `SET anydb.tenant` na sessão atual; o efeito não persiste após a saída do processo. Para comandos subsequentes, passe explicitamente `--tenant acme`.

Os parâmetros de tempo limite aceitam os sufixos `ms`, `s`, `m`, `h` e `d`, gerando `CREATE TENANT ... WITH (...)` ou `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quando um `SET` excede o limite do inquilino atual ou define o limite interno do inquilino como `0`, o servidor retorna `42501`; a CLI exibe a mensagem sem alterações e sugere reduzir o valor ou entrar em contato com o `TenantAdmin`. `RESET` faz com que as camadas inferiores herdem novamente o limite do inquilino.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

As funções são armazenadas em `SYS_META_ROLE` (tabela física 14), isoladas por inquilino; funções com o mesmo nome não são visíveis em outros inquilinos. `--conn-limit` e os limites de tempo limite também estão sujeitos ao teto definido pelo inquilino.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza paginação com keyset conforme `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculando em fluxo linha a linha um hash XOF determinístico de 256 bits (`ihash`), com uso de memória O(1). A cada bloco, compara o número de linhas e o hash; a primeira divergência exibe o número de linhas validadas e retorna um código de saída diferente de zero. `--sslmode` / `--no-tls` afetam simultaneamente ambos os lados.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas somente leitura a `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. Quando o formato global for `table`, `export` alterna automaticamente para CSV; use `--format json` para exportar em JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifica sequencialmente a versão do PD, o estado do keyspace da API v2, o número de Regions, a lista de Stores (incluindo `slow_score`, se o PD o fornecer) e a conectividade em texto simples e a resposta a `SSLRequest` na porta do PostgreSQL. Falhas na detecção do PD, TiKV (número de Regions ou estado das Stores) ou PostgreSQL, bem como keyspace ausente, desativado, Store offline, tombada ou com `slow_score` superior a 1, resultam em código de saída diferente de zero; os resultados do diagnóstico são exibidos integralmente.

## Observações sobre TLS

- `disable`: envia apenas o `StartupMessage` em texto simples.
- `allow`: primeiro envia o `StartupMessage` em texto simples; se o servidor rejeitar (por exemplo, com `28000`), reconecta e faz o upgrade para TLS por meio de `SSLRequest`. Comportamento compatível com o libpq.
- `prefer`: primeiro envia `SSLRequest`; se o servidor aceitar, faz o upgrade para TLS; caso rejeite ou a negociação falhe, retorna ao texto simples.
- `require`: exige o upgrade para TLS, mas não valida os certificados (semântica compatível com o libpq).
- `verify-ca`: valida a cadeia de certificados, mas não o nome do host; `verify-full`: valida tanto a cadeia de certificados quanto o nome do host. O certificado raiz é lido prioritariamente a partir de `SSL_CERT_FILE`; caso contrário, são verificados sequencialmente os bundles comuns do sistema (caminhos do Debian, RHEL, Alpine etc.) e, por fim, o diretório `SSL_CERT_DIR`.

## Limites conhecidos

- `repl slot-status` exibe o LSN original de `pg_replication_slots`; a latência ponta a ponta do `pgoutput` e o `ResolvedTs` do TiKV exigem uma conexão direta com o tempo de execução do TiKV/CDC, que esta CLI não estabelece.
- `doctor` informa o estado do PD, do keyspace, o número total de Regions, a integridade das Stores (incluindo o `slow_score` exposto pelo PD) e a acessibilidade da porta do PG; a distribuição de Regions por tabela e a identificação de pontos críticos exigem interfaces estatísticas adicionais do PD.

## Testes

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura dos testes:

- Análise de `clap_args`, prioridade de configuração do `serde_nt`, formatação de `--sslmode` / `--no-tls` e do destino `role@tenant`.
- Geração de SQL, análise de duração, formatação em JSON/CSV e lógica de divisão em blocos para hash.
- Servidor mock leve de resposta PG Wire montado com o listener `pg/net`: autenticação em texto simples e SCRAM-SHA-256, `shell -c`, validação literal de `billing current` e do DDL `tenant create`, além de repasse de `42501`.
- Com `sslmode=allow`, após a rejeição em texto simples com `28000`, a conexão é refeita e atualizada para TLS; mesmo após erro em `hash_page`, a conexão ainda pode ser reutilizada.
- Simulação dos endpoints do PD e do PG para verificar que `doctor` retorna código de saída diferente de zero em caso de Store offline ou sob alta carga, número ausente de Regions ou recusa de TLS obrigatório.
