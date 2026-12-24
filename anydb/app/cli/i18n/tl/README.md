# anydb_cli

`anydb` ang pinag-isang command-line entry point ng anydb: ito ay parehong isang purong Rust na interactive client para sa PostgreSQL v3 at isang komprehensibong tool para sa operasyon at maintenance ng mga organisasyon, database, role, replication, at billing. Ang binary ay pinangalanang `anydb`, ang crate ay `anydb_cli`, at sinadyang iwasan ang pagdepende sa `app/embed` upang maaari itong i-build nang sabay sa embedded engine.

Ang protocol layer ay direktang muling ginamit ang frame format at TLS transport mula sa [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pati na rin ang startup packet, SCRAM-SHA-256, at encoding/decoding ng `RowDescription` at `DataRow` mula sa [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Ang key space at mga command para sa health check ay ina-access sa pamamagitan ng PD HTTP API v2 nang hindi kailangang simulan ang TiKV client runtime.

## Mga Tampok

- Sa ilalim ng single-core na `hio` runtime, ang mga koneksyon, TLS, at PD HTTP request ay pinoproseso lahat sa kasalukuyang core, at walang state na ibinabahagi sa pagitan ng mga thread.
- Ang `clap_args` ang responsable sa pag-parse ng command line at sumusuporta sa awtomatikong pagbibigay ng `--version` / `--help`; bawat subcommand ay may sariling pahina ng tulong.
- Ginagamit ang `serde_nt` para basahin ang NestedText configuration; ang priority ay palaging: command line > environment variable > `.nt` file > default value.
- Sinusuportahan ng authentication ang plaintext, MD5, at SCRAM-SHA-256 (RFC 5802 / 7677).
- Ang `--sslmode disable|allow|prefer|require|verify-ca|verify-full` at `--no-tls` ay ginagamit para kontrolin ang seguridad ng transportasyon; ang `--no-tls` ang may pinakamataas na priority.
- Ang mga resulta ay pare-parehong inilalabas sa format na aligned table, CSV, o JSON; sa JSON, pinapanatili ng mga integer, float, at boolean ang kanilang native na type, habang ang lahat ng iba pang value ay inilalabas bilang string.
- Kapag nagbalik ang server ng `42501`, matatapos ang proseso na may non-zero exit code at magpi-print ng isang HINT na maaaring aksyunan.

## Pag-build at Pag-run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Maaari mo ring direktang patakbuhin ang:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Mga Global Option

| Option | Deskripsyon |
| --- | --- |
| `--host <HOST>` | Address ng PostgreSQL / anydbd, default `127.0.0.1` |
| `--port <PORT>` | Port, default `5432` |
| `--user <USER>` | Role para mag-log in; maaaring isulat bilang `role@org` |
| `--password <PASSWORD>` | Password; kung hindi ibinigay, babasahin ang `PGPASSWORD` |
| `--database <DATABASE>` | Target na database |
| `--org <ORG>` | Organisasyon para sa session; mas mataas ang priority nito kaysa sa organisasyon sa `role@org` |
| `--keyspace-prefix <PREFIX>` | Key space prefix para sa API v2, default ay `anydb` |
| `--pd <PD>` | PD HTTP address, default `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Piliting gumamit ng plaintext transport, balewalain ang `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; default ay `table` |
| `--config <PATH>` | Nagbabasa ng `.nt` na configuration file |

Ang hayagang ibinigay na `--keyspace-prefix` ay ipapasa bilang `keyspace` startup parameter sa anydbd, at gagamitin din ng mga subcommand na `keyspace` / `doctor` para i-access ang PD API v2.

Ang routing para sa pag-log in ay nananatiling pareho sa `pg/server`:

1. Ang `--org` ay ipinapasa sa pamamagitan ng `org` startup parameter at `options=-c org=...`.
2. Ang `--user role@org` ay direktang ipinapasa ang pinagsamang pangalan ng role sa server para i-parse.
3. Ginagamit ang `--host` para sa TLS SNI; kapag sakop ng certificate ang `<org>.domain` convention, kukunin ng server ang org mula sa pinakakaliwang label.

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

Ang `default_org_timeout` ay ginagamit lamang bilang fallback value para sa `statement_timeout` kapag hindi hayagang tinukoy ang timeout parameter sa `org create` / `org set-timeout`. Walang global na mahigpit na limitasyon ang CLI; ang aktwal na limitasyong ipinapatupad ay ang pinakamaliit na non-zero value sa bawat antas ng org, database, role, at session.

## Mga Subcommand

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Maaaring ulitin ang `-c`. Sa interactive mode, ang mga statement ay nagtatapos sa `;`, at ang `\q`, `quit`, o `exit` ay maaaring magtapos sa session. Ang `RowDescription` at `DataRow` ay direktang pino-parse ng protocol layer; kinokolekta ng table mode ang mga row para kalkulahin ang lapad ng column; sinusuportahan din ang CSV / JSON format.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Ang `load` ay nagsasagawa lamang ng load operation bilang default; kung hindi umiiral ang keyspace, maaaring idagdag ang `--auto-create` para magpadala ng `POST /pd/api/v2/keyspaces` request. Kapag ang state ay hindi `ENABLED`, magbabalik ang `state` ng non-zero exit code.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Ang `org use` ay nagsasagawa ng `SET anydb.org` sa kasalukuyang session, ngunit hindi mapapanatili ang setting na ito pagkatapos magsara ang proseso; dapat hayagang ipasa ang `--org acme` sa mga susunod na command.

Sinusuportahan ng timeout parameter ang mga suffix na `ms`, `s`, `m`, `h`, at `d`, at bumubuo ng `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kapag lumampas ang `SET` sa kasalukuyang limitasyon ng organisasyon, o kapag itinakda ang internal limit ng organisasyon sa `0`, magbabalik ang server ng `42501`; ipapakita lang ng CLI ang error na iyon at magmumungkahi na bawasan ang value o makipag-ugnayan sa `OrgAdmin`. Sa `RESET`, muling mamanahin ng mga sublayer ang limitasyon ng organisasyon.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Nakaimbak ang mga role sa `SYS_META_ROLE` (physical table 14) at hiwalay ayon sa organisasyon; ang mga role na may parehong pangalan ay hindi makikita sa ibang organisasyon. Ang `--conn-limit` at mga timeout limit ay napapailalim din sa mga limitasyon ng organisasyon.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Ang `verify-sync` ay nagsasagawa ng key-set pagination gamit ang `ORDER BY <pk>` (ibig sabihin, `WHERE (pk...) > (last_pk...)`), at nagkalkula ng 256-bit deterministic XOF hash (`ihash`) nang row-by-row gamit ang O(1) na memorya. Ikinukumpara nito ang bilang ng mga row at hash value sa bawat block; sa unang pagkakataon na may matuklasang pagkakaiba, ilalabas nito ang bilang ng mga napatunayang row at magbabalik ng non-zero exit code. Ang `--sslmode` / `--no-tls` ay ipapahiwatig din sa magkabilang dulo.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Mga read-only na query para sa `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, at `pg_billing_usage_daily`. Kapag `table` ang global na format, awtomatikong babalik ang `export` sa CSV; gamitin ang `--format json` para mag-export bilang JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sunod-sunod na suriin ang bersyon ng PD, estado ng key space ng API v2, bilang ng Region, listahan ng Store (kung ibinigay ng PD ang `slow_score`, susurian din ito), pati ang plaintext connection at tugon sa `SSLRequest` sa port ng PostgreSQL. Kapag nabigo ang probe sa PD, TiKV (bilang ng Region o estado ng Store), o PostgreSQL, o kung wala/naka-disable ang key space, offline/naka-tombstone ang Store, o lumampas sa 1 ang `slow_score`, magbabalik ang programa ng non-zero exit code; ngunit ang buong diagnostic output ay bubuunin pa rin.

## Mga paliwanag ukol sa TLS

- `disable`: Magpadala lamang ng plaintext na `StartupMessage`.
- `allow`: Magpadala muna ng plaintext na `StartupMessage`; kung tinanggihan ng server (halimbawa, nagbalik ng `28000`), kukuwento ulit ang koneksyon at mag-a-upgrade sa TLS gamit ang `SSLRequest`. Katulad ito ng ugali ng libpq.
- `prefer`: Magpadala muna ng `SSLRequest`; kung tanggapin ng server, mag-a-upgrade sa TLS; kung tinanggihan o mabigo ang handshake, babalik sa plaintext connection.
- `require`: Kinakailangang mag-upgrade sa TLS, ngunit hindi i-verify ang certificate (katulad ng semantika ng libpq).
- `verify-ca`: I-verify ang certificate chain, ngunit hindi i-verify ang hostname; `verify-full`: I-verify ang parehong certificate chain at hostname. Una, kukuha ang root certificate mula sa `SSL_CERT_FILE`; kung hindi nahanap, susubukan nang sunod-sunod ang mga karaniwang system certificate bundle (Debian, RHEL, Alpine, at iba pang path), at sa huli ay magbabalik sa directory ng `SSL_CERT_DIR`.

## Mga kilalang limitasyon

- Ang output ng `repl slot-status` ay ang raw LSN mula sa `pg_replication_slots`; ang end-to-end na latency ng `pgoutput` at TiKV `ResolvedTs` ay nangangailangan ng direktang koneksyon sa TiKV/CDC runtime, na hindi itinatag ng CLI na ito.
- Uuulat ng `doctor` ang PD, key space, kabuuang bilang ng Region, kalusugan ng Store (kasama ang `slow_score` na ibinigay ng PD), at pag-abot ng PG port; ang distribusyon ng Region sa antas ng table at pag-detect ng hot spot ay nangangailangan ng karagdagang PD statistics interface.

## Mga test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Saklaw ng test coverage:

- Pag-parse ng `clap_args`, prayoridad ng configuration ng `serde_nt`, `--sslmode` / `--no-tls`, at format ng target na `role@org`.
- Pagbuo ng SQL, pag-parse ng duration, pag-format ng JSON/CSV, at lohika ng hash chunking.
- Isang magaan na PG Wire mock responder na binuo sa `pg/net` listener: sumusuporta sa plaintext at SCRAM-SHA-256 authentication, `shell -c`, `billing current`, DDL pass-through verification ng `org create`, at `42501` pass-through.
- Kapag tinanggihan ang plaintext connection dahil sa `28000` error sa `sslmode=allow`, kukuwento ulit ito at mag-a-upgrade sa TLS; kahit may `hash_page` error, maaari pa ring i-reuse ang koneksyon.
- Isimulasyon ng mga PD at PG endpoint upang i-verify kung magbabalik ang `doctor` ng non-zero exit code kapag offline o overloaded ang Store, wala ang bilang ng Region, o tinanggihan ang kinakailangang TLS.
