# anydb_cli

`anydb` é a entrada de linha de comando unificada do anydb: funciona tanto como cliente interativo em Rust puro para PostgreSQL v3, quanto como ferramenta abrangente de administração para organizações, bancos de dados, papéis, replicação e cobrança. O binário é denominado `anydb`, o crate é denominado `anydb_cli`, e deliberadamente evita a dependência de `app/embed`, a fim de permitir a construção em paralelo com o mecanismo embutido.

A camada de protocolo reutiliza diretamente o formato de frames e a transmissão TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), bem como a codificação/descodificação do pacote de inicialização, SCRAM-SHA-256, `RowDescription` e `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Os keyspaces e os comandos de verificação de integridade são acedidos através da PD HTTP API v2, sem necessidade de iniciar o tempo de execução do cliente TiKV.

## Funcionalidades

- No runtime `hio` de núcleo único, as conexões, o TLS e os pedidos PD HTTP são todos processados no núcleo atual, sem partilha de estado entre threads.
- `clap_args` é responsável pela análise da linha de comandos e suporta a disponibilização automática de `--version` / `--help`; cada subcomando tem uma página de ajuda independente.
- `serde_nt` é usado para ler configurações NestedText; a prioridade é fixa: linha de comandos > variáveis de ambiente > ficheiro `.nt` > valores predefinidos.
- A autenticação suporta texto simples, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` são usados para controlar a segurança da transmissão; entre eles, `--no-tls` tem a prioridade mais alta.
- Os resultados são apresentados uniformemente em formato de tabela alinhada, CSV ou JSON; em JSON, inteiros, números de ponto flutuante e valores booleanos mantêm os seus tipos nativos, enquanto todos os restantes valores são apresentados como strings.
- Quando o servidor retorna `42501`, o processo termina com um código de saída diferente de zero e imprime uma dica

## Compilação e Execução

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Você também pode executar diretamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opções Globais

| Opção | Descrição |
| --- | --- |
| `--host <HOST>` | Endereço do PostgreSQL / anydbd, padrão `127.0.0.1` |
| `--port <PORT>` | Porta, padrão `5432` |
| `--user <USER>` | Papel de login; pode ser escrito no formato `role@org` |
| `--password <PASSWORD>` | Senha; se não fornecida, é lida de `PGPASSWORD` |
| `--database <DATABASE>` | Banco de dados de destino |
| `--org <ORG>` | Organização da sessão; tem prioridade sobre a organização em `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefixo do keyspace da API v2; padrão `anydb` |
| `--pd <PD>` | Endereço HTTP do PD, padrão `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Força o uso de transmissão em texto puro, ignorando `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; padrão `table` |
| `--config <PATH>` | Lê um arquivo de configuração `.nt` |

O `--keyspace-prefix` fornecido explicitamente é passado como parâmetro de inicialização `keyspace` ao anydbd e também é usado pelos subcomandos `keyspace` / `doctor` para acessar a API v2 do PD.

O roteamento de login é consistente com o de `pg/server`:

1. `--org` é passado via parâmetro de inicialização `org` e via `options=-c org=...`.
2. `--user role@org` envia o nome de papel composto diretamente ao servidor para análise.
3. O SNI do TLS usa `--host`; quando o certificado cobre a convenção `<org>.domain`, o servidor extrai o org do rótulo mais à esquerda.

## Arquivos de Configuração

Exemplo de configuração NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` só atua como valor de fallback para `statement_timeout` quando nenhum parâmetro de tempo limite é explicitamente especificado em `org create` / `org set-timeout`. A CLI não define um limite global rígido; a restrição efetivamente aplicada é o menor valor não nulo entre os níveis de org, banco de dados, papel e sessão.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` pode ser repetido. No modo interativo, as instruções terminam com `;` e `\q`, `quit` ou `exit` encerram a sessão. `RowDescription` e `DataRow` são analisados diretamente pela camada de protocolo; o modo de tabela coleta as linhas para calcular a largura das colunas; os formatos CSV / JSON também são suportados.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` executa apenas a operação de carregamento por padrão; se o keyspace não existir, é possível adicionar `--auto-create` para emitir a requisição `POST /pd/api/v2/keyspaces`. Quando o estado não é `ENABLED`, `state` retorna um código de saída não nulo.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executa `SET anydb.org` na sessão atual, mas essa configuração não é mantida após a saída do processo; os comandos subsequentes devem transmitir explicitamente `--org acme`.

Os parâmetros de tempo limite aceitam os sufixos `ms`, `s`, `m`, `h` e `d`, gerando `CREATE ORG ... WITH (...)` ou `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quando um `SET` excede o limite atual da organização ou define o limite interno da organização como `0`, o servidor retorna `42501`; a CLI exibe a mensagem de erro como está e sugere reduzir o valor ou entrar em contato com o `OrgAdmin`. Um `RESET` faz com que as camadas subordinadas herdem novamente o limite da organização.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Os papéis são armazenados em `SYS_META_ROLE` (tabela física 14) e isolados por organização; papéis com o mesmo nome não são visíveis em outras organizações. `--conn-limit` e os limites de tempo limite também estão sujeitos ao limite da organização.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` executa paginação por conjunto de chaves via `ORDER BY <pk>` (ou seja, `WHERE (pk...) > (last_pk...)`), calculando em streaming linha a linha, com memória O(1), um hash XOF determinístico de 256 bits (`ihash`). Cada bloco compara o número de linhas e o valor do hash; na primeira divergência encontrada, são exibidas as linhas já verificadas e é retornado um código de saída não nulo. `--sslmode` / `--no-tls` são aplicados simultaneamente a ambas as extremidades.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas somente leitura para `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. Quando o formato global for `table`, o `export` reverte automaticamente para CSV; use `--format json` para exportar em JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifica, em sequência, a versão do PD, o estado do espaço de chaves da API v2, a quantidade de Regions, a lista de Stores (e, se o PD fornecer `slow_score`, também o verifica), além da conexão em texto simples e da resposta ao `SSLRequest` na porta do PostgreSQL. Se a detecção do PD, do TiKV (quantidade de Regions ou estado das Stores) ou do PostgreSQL falhar, ou se o espaço de chaves estiver ausente/desativado, as Stores estiverem offline/obsoletas ou o `slow_score` exceder 1, o programa retorna um código de saída diferente de zero; ainda assim, a saída completa de diagnóstico é gerada.

## Observações sobre TLS

- `disable`: envia apenas a `StartupMessage` em texto simples.
- `allow`: envia primeiro a `StartupMessage` em texto simples; se o servidor a recusar (por exemplo, retornando `28000`), reconecta e faz o upgrade para TLS por meio do `SSLRequest`. Comportamento compatível com o libpq.
- `prefer`: envia primeiro o `SSLRequest`; se o servidor o aceitar, faz o upgrade para TLS; se for recusado ou se a negociação falhar, reverte para uma conexão em texto simples.
- `require`: o upgrade para TLS é obrigatório, mas os certificados não são verificados (semântica compatível com o libpq).
- `verify-ca`: verifica a cadeia de certificados, mas não o nome do host; `verify-full`: verifica tanto a cadeia de certificados quanto o nome do host. Primeiramente, lê os certificados raiz a partir de `SSL_CERT_FILE`; se não os encontrar, tenta sequencialmente pacotes de certificados comuns do sistema (Debian, RHEL, Alpine e outros caminhos) e, por fim, recorre ao diretório `SSL_CERT_DIR`.

## Limitações conhecidas

- `repl slot-status` exibe o LSN bruto de `pg_replication_slots`; a latência ponta a ponta do `pgoutput` e do `ResolvedTs` do TiKV exige uma conexão direta com o tempo de execução do TiKV/CDC, a qual esta CLI não estabelece.
- O `doctor` informa o estado do PD, do espaço de chaves, da quantidade total de Regions, da saúde das Stores (incluindo o `slow_score` fornecido pelo PD) e da acessibilidade da porta do PG; a distribuição de Regions em nível de tabela e a detecção de pontos críticos exigem interfaces estatísticas adicionais do PD.

## Testes

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura dos testes:

- Análise de `clap_args`, prioridade de configuração do `serde_nt`, `--sslmode` / `--no-tls` e formato de destino `role@org`.
- Geração de SQL, análise de durações, formatação em JSON/CSV e lógica de fragmentação por hash.
- Simulador de respostas PG Wire leve, construído com base no listener `pg/net`: suporta autenticação em texto simples e SCRAM-SHA-256, `shell -c`, `billing current`, verificação de repasse transparente de DDLs como `org create` e repasse transparente do erro `42501`.
- Com `sslmode=allow`, após uma conexão em texto simples ser recusada por erro `28000`, o programa reconecta e faz o upgrade para TLS; mesmo que ocorra um erro `hash_page`, a conexão ainda pode ser reutilizada.
- Simula os endpoints do PD e do PG para verificar se o `doctor` retorna um código de saída diferente de zero quando uma Store está offline ou sobrecarregada, quando falta a contagem de Regions ou quando o TLS exigido é recusado.
