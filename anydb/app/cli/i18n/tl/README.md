# anydb_cli

Ang `anydb` ang pinagsamang command-line entry point para sa anydb: ito ay parehong isang pure-Rust na interactive client para sa PostgreSQL v3 at isang one-stop na tool ng operasyon para sa mga org, database, role, replication, at billing. Ang binary ay may pangalang `anydb`, ang crate ay may pangalang `anydb_cli`, at sadyang iniiwasan nitong umasa sa `app/embed` upang maaaring i-build nang sabay-sabay kasama ng embedded engine.

Ang protocol layer ay direktang muling ginagamit ang framing at TLS transport mula sa [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), at ang mga startup packet, SCRAM-SHA-256, `RowDescription`, at `DataRow` encoding/decoding mula sa [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Ang mga command para sa keyspace at health-check ay ina-access sa pamamagitan ng PD HTTP API v2 at hindi nangangailangan ng pagsisimula ng TiKV client runtime.

## Mga Feature

- Sa isang single-core na `hio` runtime, ang mga koneksyon, TLS, at PD HTTP request ay lahat hinahawakan sa kasalukuyang core, nang walang shared state sa pagitan ng mga thread.
- Ang `clap_args` ang humahawak sa command-line parsing at sumusuporta sa awtomatikong `--version` / `--help`; bawat subcommand ay may sarili nitong dedikadong help page.
- Binabasa ng `serde_nt` ang NestedText configuration; ang priority ay nakapirmi bilang command line > environment variables > `.nt` > defaults.
- Sinusuportahan ng authentication ang cleartext, MD5, at SCRAM-SHA-256 (RFC 5802 / 7677).
- Ang `--sslmode disable|allow|prefer|require|verify-ca|verify-full` at `--no-tls` ang kumokontrol sa transport security; ang `--no-tls` ang may pinakamataas na priority.
- Ang mga resulta ay inilalabas nang maayos bilang naka-align na table, CSV, o JSON; sa JSON, ang mga integer, floating-point number, at boolean ay nananatili sa kanilang native type, habang ang lahat ng ibang value ay inilalabas bilang string.
- Kapag ang `42501` ay ibinalik ng server, ang proseso ay lalabas na may non-zero code at magpapakita ng isang actionable na HINT.

## Pag-build at Pag-run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Maaari mo rin itong patakbuhin nang direkta:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Mga Global Option

| Option | Deskripsyon |
| --- | --- |
| `--host <HOST>` | Address ng PostgreSQL / anydbd, default `127.0.0.1` |
| `--port <PORT>` | Port, default `5432` |
| `--user <USER>` | Login role, na maaaring isulat bilang `role@org` |
| `--password <PASSWORD>` | Password; kung hindi ibinigay, babasahin ang `PGPASSWORD` |
| `--database <DATABASE>` | Target na database |
| `--org <ORG>` | Session org; mas may prayoridad kaysa sa org sa `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefix, default `anydb` |
| `--pd <PD>` | PD HTTP address, default `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Pilitin ang cleartext, hindi isinasaalang-alang ang `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; default ay `table` |
| `--config <PATH>` | Nagbabasa ng `.nt` na configuration file |

Ang tahasang ibinigay na `--keyspace-prefix` ay ipinapadala sa anydbd bilang `keyspace` startup parameter at kasabay na ginagamit ng mga subcommand na `keyspace` / `doctor` para ma-access ang PD API v2.

Ang pag-route ng login ay nakaayon sa `pg/server`:

1. Ang `--org` ay ipinapasa sa pamamagitan ng `org` startup parameter at `options=-c org=...`.
2. Ang `--user role@org` ay direktang ipinapasa ang pinagsamang pangalan ng role sa server para sa resolusyon.
3. Ginagamit ng TLS SNI ang `--host`; kapag may certificate na lumalabag sa kumbensyon na `<org>.domain`, nireresolba ng server ang org mula sa pinakakaliwang label.

## Mga Configuration File

Halimbawa ng NestedText configuration:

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

Ang `default_org_timeout` ay nagsisilbing fallback para sa `statement_timeout` kapag walang tahasang tinukoy na timeout parameter sa `org create` / `org set-timeout`. Walang ipinapataw na pangkalahatang hard cap ang CLI; ang epektibong limitasyon ay ang pinakamaliit na non-zero value sa mga layer ng org, database, role, at session.

## Mga Subcommand

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Maaaring ulitin ang `-c`. Sa interactive mode, nagtatapos ang mga statement sa `;`, at ang `\q`, `quit`, o `exit` ay nagtatapos sa session. Ang `RowDescription` at `DataRow` ay direktang sinusuri ng protocol layer; kinokolekta ng table mode ang mga row para kalkulahin ang lapad ng column; suportado rin ang CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Ang `load` ay nagsasagawa ng load-only bilang default; kung wala ang keyspace, idagdag ang `--auto-create` para magpadala ng `POST /pd/api/v2/keyspaces` request. Ang `state` ay nagbabalik ng non-zero exit code kapag ang state ay hindi `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Ang `org use` ay nagpapatakbo ng `SET anydb.org` sa kasalukuyang session at hindi ito nananatili pagkatapos magsara ang proseso; ang mga susunod na command ay dapat tahasang magpasa ng `--org acme`.

Sinusuportahan ng mga parameter ng timeout ang mga suffix na `ms`, `s`, `m`, `h`, at `d`, na lumilikha ng `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kapag lumampas ang `SET` sa kasalukuyang limitasyon ng org o itinakda nito ang limitasyon sa loob ng org sa `0`, ibinabalik ng server ang `42501`; ipinapakita nito ng CLI nang walang pagbabago at inaasikasan na babaan ang halaga o makipag-ugnayan sa `OrgAdmin`. Dahil sa `RESET`, muling pinamanahin ng child layer ang limitasyon ng org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Nakaimbak ang mga role sa `SYS_META_ROLE` (pisikal na talahanayan 14) at nakahiwalay ayon sa org; hindi makikita sa ibang org ang role na may parehong pangalan. Ang `--conn-limit` at mga limitasyon sa timeout ay limitado rin ng itinakdang hangganan ng org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Ang `verify-sync` ay nagsasagawa ng keyset pagination gamit ang `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), at kinakalkula ang isang 256-bit na deterministic XOF hash (`ihash`) nang sunud-sunod sa bawat row gamit ang O(1) na memorya. Ikinukumpara ng bawat block ang bilang ng row at hash; sa unang pagkakaiba, ilalabas nito ang bilang ng mga napatunayang row at magbabalik ng non-zero na exit code. Ang `--sslmode` / `--no-tls` ay sabay-sabay na ipinapatupad sa magkabilang dulo.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Mga read-only na query laban sa `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, at `pg_billing_usage_daily`. Awtomatikong babalik sa CSV ang `export` kapag `table` ang pandaigdigang format; gamitin ang `--format json` para mag-export bilang JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sunud-sunod na sinusuri ang bersyon ng PD, status ng keyspace ng API v2, bilang ng Region, listahan ng Store (kasama ang `slow_score` kung ibinigay ng PD), at ang plaintext connectivity kasama ang tugon ng `SSLRequest` sa port ng PostgreSQL. Ibinabalik ang non-zero exit code kapag nabigo ang mga probe sa PD, TiKV (bilang ng Region o status ng Store), o PostgreSQL, o kapag may kulang o naka-disable na keyspace, offline o tombstoned na Store, o lumampas sa 1 ang `slow_score`; gayunpaman, ilalabas pa rin ang buong diagnostic output.

## Mga tala tungkol sa TLS

- `disable`: Nagpapadala lamang ng plaintext na `StartupMessage`.
- `allow`: Una, nagpapadala ng plaintext na `StartupMessage`; kung tanggihan ito ng server (hal., `28000`), muling kumokonekta at nag-a-upgrade sa TLS sa pamamagitan ng `SSLRequest`. Katulad ng sa libpq.
- `prefer`: Una, nagpapadala ng `SSLRequest`; nag-a-upgrade sa TLS kung tatanggapin ng server, at nagbabalik sa plaintext kung tanggihan o mabigo ang handshake.
- `require`: Mandatory ang pag-upgrade sa TLS, ngunit hindi na-i-validate ang certificate (katulad ng semantika ng libpq).
- `verify-ca`: Na-i-validate ang certificate chain ngunit hindi ang hostname; `verify-full`: na-i-validate ang parehong chain at hostname. Unang babasahin ang root certificate mula sa `SSL_CERT_FILE`; kung hindi, sunud-sunod na susuriin ang mga karaniwang system bundle (Debian, RHEL, Alpine, at iba pang path), at sa huli ay may fallback sa direktoryo ng `SSL_CERT_DIR`.

## Mga kilalang limitasyon

- `repl slot-status`: Inilalabas ang raw LSN mula sa `pg_replication_slots`; ang end-to-end latency para sa `pgoutput` at `ResolvedTs` ng TiKV ay nangangailangan ng direktang koneksyon sa TiKV/CDC runtime, na hindi itinatag ng CLI na ito.
- `doctor`: Iniuulat ang PD, keyspace, kabuuang bilang ng Region, kalusugan ng Store (kasama ang `slow_score` na inilalabas ng PD), at reachability ng port ng PG; ang distribusyon ng Region bawat table at pag-detect ng hotspot ay nangangailangan ng mga karagdagang interface ng estadistika ng PD.

## Mga test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Coverage ng test:

- Pagsasala ng `clap_args`, prayoridad ng konfigurasyon ng `serde_nt`, `--sslmode` / `--no-tls`, at pag-format ng target na `role@org`.
- Pagbuo ng SQL, pagsasala ng tagal, pag-format ng JSON/CSV, at lohika ng hash chunking.
- Isang magaan na mock PG Wire responder na binuo sa isang `pg/net` listener: authentication gamit ang cleartext at SCRAM-SHA-256, `shell -c`, `billing current`, pag-validate ng DDL pass-through para sa `org create`, at `42501` passthrough.
- `sslmode=allow`: Muling kumokonekta at nag-a-upgrade sa TLS matapos tanggihan ang plaintext gamit ang `28000`; mananatiling magagamit ang koneksyon pagkatapos ng `hash_page` error.
- Simulates PD at PG endpoints para mapatunayan na magbabalik ang `doctor` ng non-zero exit code kapag offline o overloaded ang isang Store, kulang ang bilang ng Region, o tinanggihan ang kinakailangang TLS.
