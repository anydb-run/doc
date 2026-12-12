# anydb_cli

`anydb` je jedinstveni komandni ulaz za anydb: ujedno je interaktivni PostgreSQL v3 klijent implementiran u čistom Rust-u, ali i sveobuhvatan operativni alat za zakupce, baze podataka, uloge, replikaciju i naplatu. Binarna datoteka se zove `anydb`, a crate `anydb_cli`; namerno ne zavisi od `app/embed`, pa se može paralelno graditi sa ugrađenim pokretačem.

Protokolarni sloj direktno ponovo koristi fragmentaciju i TLS prenos iz [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kao i paket pokretanja, SCRAM-SHA-256, enkodiranje/dekodiranje `RowDescription` i `DataRow` iz [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace i komande za inspekciju pristupaju se preko PD HTTP API v2, bez potrebe za pokretanjem TiKV klijentskog runtime-a.

## Karakteristike

- Jednojezgrani `hio` runtime; veze, TLS i PD HTTP zahtevi rešavaju se na trenutnom jezgru, bez zajedničkog stanja između nitiju.
- `clap_args` zadužen je za analizu komandne linije, sa automatskim `--version` / `--help`; svaka podkomanda ima zasebnu stranicu pomoći.
- `serde_nt` čita NestedText konfiguraciju; prioritet je fiksiran: komandna linija > promenljive okruženja > `.nt` > podrazumevane vrednosti.
- Autentifikacija podržava cleartext, MD5 i SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` i `--no-tls` kontrolišu bezbednost prenosa; `--no-tls` ima najviši prioritet.
- Rezultati se ujedno izlazu kao poravnata tabela, CSV ili JSON; u JSON-u cele brojčane, pokretni-zarazne i bolean vrednosti zadržavaju izvorne tipove, a ostale se izlazu kao nizi.
- Kada server vrati `42501`, proces izlazi sa kodom koji nije nula i štampa akcionan HINT.

## Gradnja i pokretanje

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Može se i direktno pokrenuti:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalne opcije

| Opcija | Opis |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, podrazumevano `127.0.0.1` |
| `--port <PORT>` | Port, podrazumevano `5432` |
| `--user <USER>` | Uloga za prijavu, može se navesti kao `role@tenant` |
| `--password <PASSWORD>` | Lozinka; ako nije navedena, čita se iz `PGPASSWORD` |
| `--database <DATABASE>` | Ciljna baza podataka |
| `--tenant <TENANT>` | Kupaac sesije; ima prioritet nad kupcem iz `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefiks keyspace-a za API v2, podrazumevano `anydb` |
| `--pd <PD>` | PD HTTP adresa, podrazumevano `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forsira nešifrovani prenos, ignoriše `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, podrazumevano `table` |
| `--config <PATH>` | Čita `.nt` datoteku konfiguracije |

Eksplikatno navedeni `--keyspace-prefix` šalje se anydbd-u kao parametar pokretanja `keyspace`, a istovremeno služi podkomandama `keyspace` / `doctor` za pristup PD API v2.

Rutiranje prijavljivanja usklađeno je sa `pg/server`:

1. `--tenant` se prenosi preko parametra pokretanja `tenant` i `options=-c tenant=...`.
2. `--user role@tenant` direktno predaje složeno ime uloge serveru na razrešenje.
3. TLS SNI koristi `--host`; kada se sertifikati prekidaju po konvenciji `<tenant>.domain`, server preuzima kupca na osnovu najlevlje oznake.

## Datoteke konfiguracije

Primer NestedText konfiguracije:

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

`default_tenant_timeout` služi kao rezervna vrednost za `statement_timeout` samo kada se pri `tenant create` / `tenant set-timeout` ne navode eksplicitno ni parametri vremenskog ograničenja. CLI ne nameće nikakav globalni apsolutni limit; konačno ograničenje dobija se kao najmanja nenulta vrednost među četiri nivoa — kupac, baza podataka, uloga i sesija.

## Podkomande

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` se može ponavljati. Interaktivni režim završava izjavu sa `;`, a `\q`, `quit` i `exit` izlaze iz programa. `RowDescription` i `DataRow` direktno analizira protokolarni sloj; tabelarni režim skuplja redove radi izračunavanja širine kolona, a CSV / JSON takođe podržavaju ove funkcije.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` podrazumevano samo učitava; ako nedostaje, dodaje se `--auto-create` koji izvršava `POST /pd/api/v2/keyspaces`. `state` vraća kod izlaska koji nije nula kada stanje nije `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` u trenutnoj sesiji izvršava `SET anydb.tenant`; promena se ne zadržava nakon izlaska procesa, pa za naredne komande eksplicitno navedite `--tenant acme`.

Parametri vremenskog ograničenja podržavaju sufise `ms`, `s`, `m`, `h`, `d` i generišu `CREATE TENANT ... WITH (...)` ili `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kada `SET` pređe limit trenutnog kupca ili postavi limit unutar kupca na `0`, server vraća `42501`; CLI ga prikazuje nepromenjeno i savetuje da se smanji vrednost ili da se kontaktira `TenantAdmin`. `RESET` omogućava da podnivo ponasleduje limit kupca.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Uloge se čuvaju u `SYS_META_ROLE` (fizička tabela 14) i izolovane su po kupcu; istoimene uloge u drugim kupcima nisu vidljive. `--conn-limit` i vremenska ograničenja takođe podležu plafonu kupca.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` vrši keyset paгинацију по `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), ред по ред у стримингу израчунава детерминистички XOF хеш од 256 бита (`ihash`), уз меморијску потрошњу O(1). За сваки блок пореди се број редова и хеш; при првом одступању испише се проверени број редова и врати код излаза различит од нуле. `--sslmode` / `--no-tls` истовремено се примењују на оба краја.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Извршава се упити само за читање над `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. Команда `export` аутоматски пребацује на CSV када је глобални формат `table`; JSON се може извезти помоћу `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Заступљено проверава верзију PD-а, стање keyspace-а API-ja v2, број Region-а, листу Store-ова (укључујући `slow_score`, ако га PD обезбеђује), као и нешифровану доступност PostgreSQL порта и одговор на `SSLRequest`. Враћа се код излаза различит од нуле при неуспеху тестирања PD-а, TiKV-а (број Region-а или стање Store-ова) или PostgreSQL-а, као и када keyspace недостаје, није омогућен, Store је ван мреже, обележен је као затупљен или је `slow_score` већи од 1; дијагностички резултати се и даље у потпуности испишу.

## Објашњење о TLS-у

- `disable`: шаље само нешифрован `StartupMessage`.
- `allow`: најпре шаље нешифрован `StartupMessage`; ако сервер одбије (напр. `28000`), поново се повезује и преко `SSLRequest` надграђује TLS. У складу са libpq-ом.
- `prefer`: најпре шаље `SSLRequest`; ако сервер прихвати, надграђује TLS, а ако одбије или дође до неуспеха руковођења, враћа се на нешифровану везу.
- `require`: обавезно надграђује TLS, али не проверава сертификат (у складу са семантиком libpq-а).
- `verify-ca`: проверава ланац сертификата, али не и име домаћина; `verify-full`: истовремено проверава ланац сертификата и име домаћина. Коренски сертификат прво се учитава из `SSL_CERT_FILE`, у супротном последично се траже уобичајени системски бандлови (путање за Debian, RHEL, Alpine и сл.), након чега се враћа на директоријум `SSL_CERT_DIR`.

## Познате границе

- `repl slot-status` испишује сирови LSN из `pg_replication_slots`; одлагање крај-на-крај `pgoutput`-а и `ResolvedTs` у TiKV-у захтевају директну везу са TiKV/CDC runtime-ом, а овај CLI не успоставља ту везу.
- `doctor` даје податке о PD-у, keyspace-у, укупном броју Region-а, здрављу Store-ова (укључујући `slow_score` који обелодањује PD) и доступности PG порта; расподела Region-а по табелама и откривање врућих тачака захтевају додатне PD статистичке интерфејсе.

## Тестирање

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покривеност тестирања:

- Парсирање `clap_args`, приоритет конфигурације `serde_nt`, `--sslmode` / `--no-tls` и форматирање циља `role@tenant`.
- Генерисање SQL-а, парсирање трајања, форматирање JSON-а/CSV-а и логика раздвајања хеша на блокове.
- Лаки mock PG Wire одговарач изграђен на основу слушалице `pg/net`: нешифрована и SCRAM-SHA-256 аутентификација, `shell -c`, `billing current`, DDL `tenant create` који се проверава дословно, као и прослеђивање `42501`.
- `sslmode=allow`: након одбијања нешифроване везе кодом `28000`, поново се повезује и надграђује на TLS; након грешке у `hash_page` веза се и даље може поново користити.
- Моделују се крајње тачке PD-а и PG-а ради провере да ли `doctor` враћа код излаза различит од нуле када су Store-ови ван мреже или под великим оптерећењем, када недостаје број Region-а или када је обавезни TLS одбијен.
