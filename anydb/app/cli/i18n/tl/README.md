# anydb_cli

Ang `anydb` ay ang pinag-isang command-line entry point ng anydb: isa itong purong Rust na interactive client para sa PostgreSQL v3, at isa ring operational tool para sa mga organisasyon, database, role, replication, at billing. Ang binary file ay pinangalanang `anydb`, ang crate ay `anydb_cli`, at sinadyang iwasan ang pagdepende sa `app/embed` upang maaari itong i-build nang sabay sa embedded engine.

Direktang ginagamit ng protocol layer ang frame format at TLS transport mula sa [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pati na rin ang encoding/decoding ng startup packet, SCRAM-SHA-256, `RowDescription`, at `DataRow` mula sa [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Mga Tampok

- Sa ilalim ng single-core `hio` runtime, ang koneksyon at TLS handshake ay parehong pinoproseso sa kasalukuyang core, at walang state na ibinabahagi sa pagitan ng mga thread.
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

Maaari ring direktang patakbuhin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Mga Global Option

- `--host <HOST>`: address ng PostgreSQL / anydbd, default ay `127.0.0.1`
- `--port <PORT>`: port, default ay `5432`
- `--user <USER>`: login role; maaaring isulat sa format na `role@org`
- `--password <PASSWORD>`: password; kung hindi ibinigay, babasahin ang `PGPASSWORD`
- `--database <DATABASE>`: target na database
- `--org <ORG>`: organisasyon ng session; mas mataas ang prayoridad nito kaysa sa organisasyon sa `role@org`
- `--keyspace-prefix <PREFIX>`: key space prefix na pinagsasaluhan ng bawat engine, default ay `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: piliting gumamit ng plaintext transport, balewalain ang `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; default ay `table`
- `--config <PATH>`: basahin ang `.nt` configuration file

Ang tahasang ibinigay na `--keyspace-prefix` ay ipapasa bilang `keyspace` startup parameter sa anydbd.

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

Iniuulat nito ang naka-configure na key space prefix at ang napiling engine (`--engine`), at kapag naka-enable ang `pg`, sinusuri nito ang plaintext connectivity sa PostgreSQL port at ang tugon sa `SSLRequest`. Kapag hindi wasto ang value ng `--engine`, nabigo o nag-timeout ang pag-detect sa PostgreSQL, o tinanggihan ang kinakailangang TLS, magbabalik ito ng non-zero exit code; gayunpaman, bubuo pa rin ang kumpletong diagnostic output.

## Mga paliwanag ukol sa TLS

- `disable`: Magpadala lamang ng plaintext na `StartupMessage`.
- `allow`: Magpadala muna ng plaintext na `StartupMessage`; kung tinanggihan ng server (halimbawa, nagbalik ng `28000`), kukuwento ulit ang koneksyon at mag-a-upgrade sa TLS gamit ang `SSLRequest`. Katulad ito ng ugali ng libpq.
- `prefer`: Magpadala muna ng `SSLRequest`; kung tanggapin ng server, mag-a-upgrade sa TLS; kung tinanggihan o mabigo ang handshake, babalik sa plaintext connection.
- `require`: Kinakailangang mag-upgrade sa TLS, ngunit hindi i-verify ang certificate (katulad ng semantika ng libpq).
- `verify-ca`: I-verify ang certificate chain, ngunit hindi i-verify ang hostname; `verify-full`: I-verify ang parehong certificate chain at hostname. Una, kukuha ang root certificate mula sa `SSL_CERT_FILE`; kung hindi nahanap, susubukan nang sunod-sunod ang mga karaniwang system certificate bundle (Debian, RHEL, Alpine, at iba pang path), at sa huli ay magbabalik sa directory ng `SSL_CERT_DIR`.

## Mga kilalang limitasyon

- Ang inilalabas ng `repl slot-status` ay ang orihinal na LSN mula sa `pg_replication_slots`; para sa end-to-end latency ng `pgoutput` at ng replication watermark, kailangang direktang i-query ang replication runtime ng server.
- Sinusuri ng `doctor` ang node reachability, TLS negotiation, at engine switch configuration, ngunit hindi ito nagbibigay ng impormasyon tungkol sa table-level shard distribution.

## Mga test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Saklaw ng test coverage:

- Pag-parse ng `clap_args`, prayoridad ng configuration ng `serde_nt`, `--sslmode` / `--no-tls`, at format ng target na `role@org`.
- Pagbuo ng SQL, pag-parse ng duration, pag-format ng JSON/CSV, at lohika ng hash chunking.
- Isang magaan na PG Wire mock responder na binuo sa `pg/net` listener: sumusuporta sa plaintext at SCRAM-SHA-256 authentication, `shell -c`, `billing current`, DDL pass-through verification ng `org create`, at `42501` pass-through.
- Kapag tinanggihan ang plaintext connection dahil sa `28000` error sa `sslmode=allow`, kukuwento ulit ito at mag-a-upgrade sa TLS; kahit may `hash_page` error, maaari pa ring i-reuse ang koneksyon.
- Sinimula nito ang isang PostgreSQL TCP at `SSLRequest` endpoint upang i-verify kung magbabalik ang `doctor` ng non-zero exit code kapag hindi maabot ang port o tinanggihan ang kinakailangang TLS.
