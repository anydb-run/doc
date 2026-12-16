# anydb_cli

`anydb` é o ponto de entrada unificado de linha de comando para o anydb: é tanto um cliente interativo em Rust puro para PostgreSQL v3 quanto uma ferramenta completa de operações para organizações, bancos de dados, funções, replicação e faturamento. O binário chama-se `anydb`, a crate chama-se `anydb_cli` e, deliberadamente, não depende de `app/embed`, de modo a poder ser compilado em paralelo com o motor embarcado.

A camada de protocolo reutiliza diretamente a estruturação e o transporte TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), bem como os pacotes de inicialização, SCRAM-SHA-256, `RowDescription` e a codificação/decodificação de `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Os comandos de keyspace e verificação de integridade são acessados por meio da API HTTP v2 do PD e não exigem a inicialização do tempo de execução do cliente TiKV.

## Recursos

- Em um tempo de execução `hio` de núcleo único, as conexões, o TLS e as requisições HTTP do PD são todos processados no núcleo atual, sem estado compartilhado entre as threads.
- `clap_args` cuida da análise da linha de comando e suporta automaticamente `--version` / `--help`; cada subcomando possui sua própria página de ajuda dedicada.
- `serde_nt` lê a configuração NestedText; a prioridade é fixa: linha de comando > variáveis de ambiente > `.nt` > valores padrão.
- A autenticação suporta texto simples, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controlam a segurança do transporte; `--no-tls` tem a maior prioridade.
- Os resultados são exibidos uniformemente como tabelas alinhadas, CSV ou JSON; no JSON, inteiros, números de ponto flutuante e booleanos mantêm seus tipos nativos, enquanto todos os outros valores são emitidos como strings.
- Quando o servidor retorna `42501`, o processo encerra com um código diferente de zero e imprime uma DICA acionável.

## Compilação e Execução

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Você também pode executá-lo diretamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opções Globais

| Opção | Descrição |
| --- | --- |
| `--host <HOST>` | Endereço do PostgreSQL / anydbd, padrão `127.0.0.1` |
| `--port <PORT>` | Porta, padrão `5432` |
| `--user <USER>` | Função de login, que pode ser escrita como `role@org` |
| `--password <PASSWORD>` | Senha; se não for fornecida, lê `PGPASSWORD` |
| `--database <DATABASE>` | Banco de dados de destino |
| `--org <ORG>` | Organização da sessão; tem precedência sobre a organização em `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefixo de keyspace da API v2, padrão `anydb` |
| `--pd <PD>` | Endereço HTTP do PD, padrão `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Força o uso de texto simples, ignorando o `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; padrão `table` |
| `--config <PATH>` | Lê um arquivo de configuração `.nt` |

Um `--keyspace-prefix` fornecido explicitamente é enviado ao anydbd como o parâmetro de inicialização `keyspace` e, simultaneamente, é utilizado pelos subcomandos `keyspace` / `doctor` para acessar a API v2 do PD.

O roteamento de login está alinhado com o `pg/server`:

1. `--org` é passado por meio do parâmetro de inicialização `org` e de `options=-c org=...`.
2. `--user role@org` passa o nome composto da função diretamente ao servidor para resolução.
3. O SNI do TLS utiliza `--host`; quando um certificado substitui a convenção `<org>.domain`, o servidor resolve a organização a partir do rótulo mais à esquerda.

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

`default_org_timeout` serve como fallback para `statement_timeout` apenas quando nenhum parâmetro de tempo limite é especificado explicitamente em `org create` / `org set-timeout`. A CLI não impõe um limite máximo global; o limite efetivo é o menor valor diferente de zero entre as camadas de organização, banco de dados, função e sessão.

## Subcomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` pode ser repetido. No modo interativo, as instruções terminam em `;`, e `\q`, `quit` ou `exit` encerram a sessão. `RowDescription` e `DataRow` são analisados diretamente pela camada de protocolo; o modo de tabela coleta as linhas para calcular as larguras das colunas; CSV / JSON também são suportados.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` realiza, por padrão, apenas um carregamento; se o keyspace não existir, adicione `--auto-create` para emitir uma requisição `POST /pd/api/v2/keyspaces`. `state` retorna um código de saída diferente de zero quando o estado não for `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executa `SET anydb.org` na sessão atual e não persiste após o encerramento do processo; os comandos subsequentes devem passar explicitamente `--org acme`.

Os parâmetros de tempo limite suportam os sufixos `ms`, `s`, `m`, `h` e `d`, gerando `CREATE ORG ... WITH (...)` ou `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quando `SET` ultrapassa o limite atual da organização ou define um limite intraorganização como `0`, o servidor retorna `42501`; a CLI exibe o valor como está e sugere reduzi-lo ou entrar em contato com o `OrgAdmin`. `RESET` faz com que a camada filha reherde o limite da organização.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

As funções são armazenadas em `SYS_META_ROLE` (tabela física 14) e são isoladas por organização; uma função com o mesmo nome fica invisível em outras organizações. `--conn-limit` e os limites de tempo limite são igualmente restringidos pelo teto da organização.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` realiza paginação por conjunto de chaves por meio de `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculando um fluxo de hash XOF determinístico de 256 bits (`ihash`) de forma incremental, linha a linha, com memória O(1). Cada bloco compara a contagem de linhas e o hash; a primeira discrepância exibe o número de linhas verificadas e retorna um código de saída não nulo. `--sslmode` / `--no-tls` aplicam-se simultaneamente a ambas as extremidades.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Consultas somente leitura contra `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. `export` recorre automaticamente ao CSV quando o formato global for `table`; use `--format json` para exportar em JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifica sequencialmente a versão do PD, o status do keyspace da API v2, a contagem de Regiões, a lista de Stores (incluindo `slow_score` se fornecido pelo PD) e a conectividade em texto simples, além da resposta `SSLRequest` na porta do PostgreSQL. Um código de saída diferente de zero é retornado quando as sondas do PD, TiKV (contagem de Regiões ou status das Stores) ou PostgreSQL falham, ou quando um keyspace está ausente ou desativado, uma Store está offline ou tombstoned, ou `slow_score` excede 1; a saída completa do diagnóstico ainda é produzida.

## Notas sobre TLS

- `disable`: Envia apenas uma `StartupMessage` em texto simples.
- `allow`: Envia primeiro uma `StartupMessage` em texto simples; se o servidor a rejeitar (por exemplo, com `28000`), reconecta e faz o upgrade para TLS via `SSLRequest`. Consistente com o libpq.
- `prefer`: Envia primeiro o `SSLRequest`; faz o upgrade para TLS se o servidor aceitar, e recua para texto simples se for rejeitado ou se o handshake falhar.
- `require`: O upgrade para TLS é obrigatório, mas o certificado não é validado (consistente com a semântica do libpq).
- `verify-ca`: Valida a cadeia de certificados, mas não o nome de host; `verify-full`: valida tanto a cadeia quanto o nome de host. O certificado raiz é lido primeiro a partir de `SSL_CERT_FILE`; caso contrário, os repositórios comuns do sistema (Debian, RHEL, Alpine e outros caminhos) são verificados sequencialmente, com um fallback final para o diretório `SSL_CERT_DIR`.

## Limitações conhecidas

- `repl slot-status` exibe o LSN bruto de `pg_replication_slots`; a latência de ponta a ponta para `pgoutput` e `ResolvedTs` do TiKV requer uma conexão direta com o tempo de execução do TiKV/CDC, que esta CLI não estabelece.
- `doctor` relata o status do PD, do keyspace, a contagem total de Regiões, a saúde das Stores (incluindo o `slow_score` exposto pelo PD) e a alcançabilidade da porta do PG; a distribuição de Regiões por tabela e a detecção de hotspots exigem interfaces adicionais de estatísticas do PD.

## Testes

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cobertura dos testes:

- Análise de `clap_args`, prioridade de configuração do `serde_nt`, `--sslmode` / `--no-tls` e formatação de alvos no estilo `role@org`.
- Geração de SQL, análise de duração, formatação em JSON/CSV e lógica de fragmentação por hash.
- Um respondente leve do protocolo PG Wire, construído sobre um listener `pg/net`: autenticação em texto simples e SCRAM-SHA-256, validação de passagem de DDL para `shell -c`, `billing current` e `org create`, e passagem transparente para `42501`.
- `sslmode=allow` reconecta e faz o upgrade para TLS após o texto simples ser rejeitado com `28000`; a conexão permanece reutilizável após um erro `hash_page`.
- Simula os endpoints PD e PG para verificar se o `doctor` retorna um código de saída diferente de zero quando um Store está offline ou sobrecarregado, a contagem de Regiões está ausente ou o TLS exigido é rejeitado.
