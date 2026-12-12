# anydb_cli

`anydb` ang pinagsamaang command-line entry point para sa anydb: isa itong interactive na PostgreSQL v3 client na ganap na Rust ang implementasyon, at isa ring all-in-one na tool para sa operasyon ng mga tenant, database, role, replication, at billing. Ang binary ay `anydb`, ang crate ay `anydb_cli`. Deliberadong hindi ito umaasa sa `app/embed`, kaya maaari itong i-build nang sabay sa embedded engine.

Ang protocol layer ay direktang nagsasama ng framing at TLS transport mula sa [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pati startup packet, SCRAM-SHA-256, at `RowDescription` at `DataRow` codec mula sa [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Ang mga keyspace at health-check command ay ina-access sa PD HTTP API v2, kaya hindi kailangang i-launch ang TiKV client runtime.

## Mga feature

- Single-core na `hio` runtime; ang koneksyon, TLS, at PD HTTP request ay isinasagawa lahat sa kasalukuyang core, walang shared state sa pagitan ng thread.
- Ang `clap_args` ang responsable sa pag-parse ng command line; sumusuporta sa awtomatikong `--version` / `--help`; bawat subcommand ay may sariling help page.
- Binabasa ng `serde_nt` ang NestedText config; ang priority ay bukas: command line > environment variable > `.nt` > default value.
- Sinusuportahan ng authentication ang cleartext, MD5, at SCRAM-SHA-256 (RFC 5802 / 7677).
- Kinokontrol ng `--sslmode disable|allow|prefer|require|verify-ca|verify-full` at `--no-tls` ang transport security; ang `--no-tls` ang may pinakamataas na priority.
- Ang mga resulta ay inilalabas bilang aligned table, CSV, o JSON; sa JSON, pinapanatili ang native type ng integer, float, at boolean, ang iba ay inilalabas bilang string.
- Kapag ibinalik ng server ang `42501`, mag-e-exit ang process na non-zero exit code at magpi-print ng actionable na HINT.

## Pag-build at pagpapatakbo

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Maaari ring direktang patakbuhin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Mga global option

| Option | Deskripsyon |
| --- | --- |
| `--host <HOST>` | Address ng PostgreSQL / anydbd, default `127.0.0.1` |
| `--port <PORT>` | Port, default `5432` |
| `--user <USER>` | Role para sa login; maaaring isulat bilang `role@tenant` |
| `--password <PASSWORD>` | Password; kung wala, babasahin ang `PGPASSWORD` |
| `--database <DATABASE>` | Target na database |
| `--tenant <TENANT>` | Session tenant; mas may priority kaysa sa tenant sa `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefix ng keyspace para sa API v2, default `anydb` |
| `--pd <PD>` | PD HTTP address, default `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Pilitin ang cleartext, balewalain ang `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, default `table` |
| `--config <PATH>` | Basahin ang `.nt` config file |

Ang tahasang ibinigay na `--keyspace-prefix` ay ipapadala bilang `keyspace` startup parameter sa anydbd, at gagamitin din ng `keyspace` / `doctor` subcommand para i-access ang PD API v2.

Ang login routing ay naka-align sa `pg/server`:

1. Ang `--tenant` ay ipinapasa sa pamamagitan ng `tenant` startup parameter at `options=-c tenant=...`.
2. Ang `--user role@tenant` ay direktang ipinapasa ang composite role name sa server para i-parse.
3. Ang TLS SNI ay gumagamit ng `--host`; kapag ang certificate ay sumasakop sa domain ayon sa `<tenant>.domain` convention, kukunin ng server ang tenant gamit ang pinakakaliwang label.

## Configuration file

Halimbawa ng NestedText configuration:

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

Ang `default_tenant_timeout` ay ginagamit lamang bilang fallback na `statement_timeout` kapag walang timeout parameter na tahasang ibinigay sa `tenant create` / `tenant set-timeout`. Hindi magpapataw ang CLI ng global hard limit; ang huling limitasyon ay kukunin bilang pinakamababang non-zero value mula sa apat na layer: tenant, database, role, at session.

## Mga subcommand

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Maaaring ulitin ang `-c`. Sa interactive mode, tinatapos ang statement gamit ang `;`, at lumalabas gamit ang `\q`, `quit`, o `exit`. Direktang pino-parse ng protocol layer ang `RowDescription` at `DataRow`; sa table mode, kinokolekta ang mga row para kalkulahin ang column width. Sinusuportahan din ng CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Ang `load` ay naglo-load lamang sa default; kung wala, idadagdag ang `--auto-create` para tumawag ng `POST /pd/api/v2/keyspaces`. Magbabalik ang `state` ng non-zero exit code kung ang estado ay hindi `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

Ang `tenant use` ay nagpapatakbo ng `SET anydb.tenant` sa kasalukuyang session, ngunit hindi ito mananatili pagkatapos mag-exit ang process; para sa mga susunod na command, tahasang ipasa ang `--tenant acme`.

Sinusuportahan ng mga timeout parameter ang mga suffix na `ms`, `s`, `m`, `h`, at `d`, at bubuo ito ng `CREATE TENANT ... WITH (...)` o `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kapag lumampas ang `SET` sa limit ng kasalukuyang tenant o itinakda ang limit sa loob ng tenant sa `0`, ibabalik ng server ang `42501`; ipapakita ito ng CLI nang buo at magre-rekomenda na bawasan ang value o makipag-ugnayan sa `TenantAdmin`. Sa `RESET`, muling mamanahin ng sub-layer ang limit ng tenant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Nakalagay ang mga role sa `SYS_META_ROLE` (physical table 14) at inihihiwalay ayon sa tenant; ang role na may parehong pangalan ay hindi makikita sa ibang tenant. Ang `--conn-limit` at mga timeout limit ay napapailalim din sa ceiling ng tenant.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Ginagamit ng `verify-sync` ang keyset pagination ayon sa `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), at sunud-sunod na kinakalkula ang 256-bit na deterministic XOF hash (`ihash`) sa pamamagitan ng stream; O(1) lang ang memory usage. Sa bawat block, ikinukumpara ang bilang ng mga row at ang hash; sa unang pagkakaiba, ilalabas ang bilang ng naberipikang row at magbabalik ng non-zero exit code. Sabay na may epekto sa magkabilang dulo ang `--sslmode` / `--no-tls`.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Mga read-only na query sa `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, at `pg_billing_usage_daily`. Kapag `table` ang global format ng `export`, awtomatiko itong gagamit ng CSV; maaaring gamitin ang `--format json` para mag-export ng JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sunud-sunod na sinusuri ang bersyon ng PD, estado ng keyspace ng API v2, bilang ng mga Region, listahan ng mga Store (kasama ang `slow_score` kung ibinibigay ng PD), at ang cleartext connectivity at `SSLRequest` response ng PostgreSQL port. Magbabalik ng non-zero exit code kung mabigo ang pag-detect sa PD, TiKV (bilang ng Region o estado ng Store), o PostgreSQL, o kung kulang o hindi naka-enable ang keyspace, offline ang Store, may tombstone, o mas mataas sa 1 ang `slow_score`; buo pa ring ilalabas ang resulta ng diagnosis.

## Mga paliwanag sa TLS

- `disable`: `StartupMessage` lang sa cleartext ang ipinapadala.
- `allow`: Una, ipinapadala ang cleartext `StartupMessage`; kung tanggapin ng server (halimbawa, `28000`), muling kumokonekta at nag-a-upgrade sa TLS sa pamamagitan ng `SSLRequest`. Katulad ito ng libpq.
- `prefer`: Una, ipinapadala ang `SSLRequest`; kung tanggapin ng server, mag-a-upgrade sa TLS, at kung tanggihan o mabigo ang handshake, babalik sa cleartext.
- `require`: Kinakailangan ang pag-upgrade sa TLS, pero hindi ini-verify ang certificate (katulad ng semantika ng libpq).
- `verify-ca`: Ini-verify ang certificate chain pero hindi ang hostname; `verify-full`: Ini-verify ang parehong certificate chain at hostname. Unang kukunin ang root certificate mula sa `SSL_CERT_FILE`; kung wala, susubukin ang mga karaniwang system bundle (mga path sa Debian, RHEL, Alpine, atbp.), at sa huli ay babalik sa `SSL_CERT_DIR` directory.

## Mga kilalang limitasyon

- Ang output ng `repl slot-status` ay ang orihinal na LSN mula sa `pg_replication_slots`; para sa end-to-end latency ng `pgoutput` at sa `ResolvedTs` ng TiKV, kailangan ng direktang koneksyon sa TiKV/CDC runtime, at hindi ito ginagawa ng CLI na ito.
- Ang `doctor` ay nagrereport ng PD, keyspace, kabuuang bilang ng Region, kalusugan ng Store (kasama ang `slow_score` na inilalabas ng PD), at kung maabot ang PG port; para sa distribusyon ng Region at mga hotspot sa bawat table, kailangan ng karagdagang PD statistics interface.

## Pagsubok

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Saklaw ng pagsubok:

- Pagsasalin ng `clap_args`, priority ng configuration ng `serde_nt`, `--sslmode` / `--no-tls`, at pag-format ng target na `role@tenant`.
- Pagbuo ng SQL, pagsasalin ng tagal, pag-format ng JSON/CSV, at lohika ng paghahati ng hash sa mga block.
- Isang magaan na mock PG Wire responder na binuo gamit ang `pg/net` listener: cleartext at SCRAM-SHA-256 authentication, `shell -c`, `billing current`, `tenant create` DDL na direktang naberipika, at pag-passthrough ng `42501`.
- Kapag naka-set ang `sslmode=allow`, muling kumokonekta at nag-a-upgrade sa TLS matapos tanggihan ang cleartext sa `28000`; kahit may error sa `hash_page`, maaari pa ring gamitin muli ang koneksyon.
- Ini-simulate ang mga endpoint ng PD at PG para kumpirmahing magbabalik ang `doctor` ng non-zero exit code kapag offline o overloaded ang Store, kulang ang bilang ng Region, o tinanggihan ang kinakailangang TLS.
