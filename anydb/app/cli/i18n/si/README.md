# anydb_cli

`anydb` යනු anydb සඳහා ඒකාබද්ධ කමාන්ඩ්-ලයින් ප්‍රවේශ ලක්ෂ්‍යයයි: එය PostgreSQL v3 සඳහා ශුද්ධ-Rust අන්තර්ක්‍රියාකාරී පාරිභෝගිකයක් වන අතර, සංවිධාන, දත්ත සමුදා, භූමිකා, ප්‍රතිවලිතකරණය සහ ගාස්තුකරණය සඳහා එක්-ස්ථානීය සංවෘතීය මෙවලමක් ද වේ. බයිනරියේ නම `anydb` වන අතර ක්‍රේට් එකේ නම `anydb_cli` වේ. ඇතුළත් එන්ජිම සමඟ සමාන්තරව ගොඩනඟාගත හැකි පරිදි, එය අදහස්පූර්වව `app/embed` මත රඳා නොපවතී.

ප්‍රොටෝකෝල ස්තරය [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) හි ෆ්‍රේමින් සහ TLS ප්‍රවාහනය ද, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) හි ආරම්භක පැකට්, SCRAM-SHA-256, `RowDescription` සහ `DataRow` කේතනය/විකේතනය ද සෘජුවම යළි භාවිත කරයි. කීස්පේස් සහ සෞඛ්‍ය-පරීක්ෂණ කමාන්ඩ PD HTTP API v2 හරහා ප්‍රවේශ කරගනු ලබන අතර, TiKV පාරිභෝගික රන්ටයිම ආරම්භ කිරීම අවශ්‍ය නොවේ.

## විශේෂාංග

- එක-කෝර් `hio` රන්ටයිමයකදී, සම්බන්ධතා, TLS සහ PD HTTP ඉල්ලීම් සියල්ල වත්මන් කෝරය මත කළමනාකරණය කරන අතර, තැරුණ අතර පොදු තත්ත්වයක් නොමැත.
- `clap_args` කමාන්ඩ්-ලයින් විශ්ලේෂණය කළමනාකරණය කරන අතර, ස්වයංක්‍රීය `--version` / `--help` සහාය දක්වයි; සෑම උපකමාන්ඩයකටම තමන්ටම වෙන් වූ උපදේශ පිටුවක් ඇත.
- `serde_nt` NestedText වින්‍යාස කියවයි; ප්‍රමුඛතාව කමාන්ඩ් ලයින් > පරිසර විචල්‍ය > `.nt` > පෙරනිමි ලෙස නියත කර ඇත.
- සත්‍යාපනය පැහැදිලි-පෙළ, MD5 සහ SCRAM-SHA-256 (RFC 5802 / 7677) සඳහා සහාය දක්වයි.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` සහ `--no-tls` ප්‍රවාහන ආරක්ෂාව පාලනය කරයි; `--no-tls` වැඩිම ප්‍රමුඛතාව දරයි.
- ප්‍රතිඵල සමාන ලෙස පෙළගැස්වූ වගු, CSV හෝ JSON ලෙස නිකුත් කෙරේ; JSON හි පූර්ණ සංඛ්‍යා, දශම සංඛ්‍යා සහ බූලීය අගයන් තම මුල් වර්ග පවත්වාගෙන යන අතර, අනෙකුත් සියලු අගයන් පෙළ ලෙස නිකුත් කෙරේ.
- සර්වරය විසින් `42501` ආපසු ලබා දෙන විට, ක්‍රියාවලිය ශුන්‍ය නොවන කේතයක් සහිතව අවසන් වන අතර ක්‍රියාත්මක කළ හැකි HINT එකක් මුද්‍රණය කරයි.

## ගොඩනැගීම සහ ක්‍රියාත්මක කිරීම

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ඔබට එය කෙළින්ම ක්‍රියාත්මක කළ හැකිය:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## සමස්ත විකල්ප

| විකල්පය | විස්තරය |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ලිපිනය, පෙරනිමි `127.0.0.1` |
| `--port <PORT>` | තොටුපොළ, පෙරනිමි `5432` |
| `--user <USER>` | පිවිසුම් භූමිකාව, `role@org` ලෙස ලිවිය හැකිය |
| `--password <PASSWORD>` | රහස්පදය; සපයා නොමැති නම් `PGPASSWORD` කියවයි |
| `--database <DATABASE>` | ඉලක්ක දත්ත සමුදාය |
| `--org <ORG>` | සැසි සංවිධානය; `role@org` හි ඇති සංවිධානයට වඩා ප්‍රමුඛතාවක් දරයි |
| `--keyspace-prefix <PREFIX>` | API v2 කීස්පේස් පූර්වපදය, පෙරනිමි `anydb` |
| `--pd <PD>` | PD HTTP ලිපිනය, පෙරනිමි `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` නොසලකා, පැහැදිලි පෙළ පමණක් භාවිත කිරීමට බල කරයි |
| `--format <FORMAT>` | `table`, `json`, `csv`; පෙරනිමියෙන් `table` |
| `--config <PATH>` | `.nt` වින්යාස ගොනුවක් කියවයි |

ස්පූෂ්ටව සපයන ලද `--keyspace-prefix` කුරුලු කුටියට `keyspace` ආරම්භක පරාමිතිය ලෙස anydbd වෙත යවන අතර, `keyspace` / `doctor` උප-අණුකම්වලට PD API v2 වෙත ප්‍රවේශ වීමට ද එය භාවිත කෙරේ.

පිවිසුම් මාර්ගගත කිරීම `pg/server` සමඟ සමපාත වේ:

1. `--org` යනු `org` ආරම්භක පරාමිතිය හා `options=-c org=...` හරහා යවනු ලැබේ.
2. `--user role@org` යනු සංයුක්ත භූමිකා නාමය කෙළින්ම සර්වරයට විසඳීම සඳහා යවයි.
3. TLS SNI සඳහා `--host` භාවිත කෙරේ; සහතිකයක් `<org>.domain` සම්මුතිය ඉක්මවා ගිය විට, සර්වරය වම් පැත්තේ ප්‍රථම ලේබලයෙන් org විසඳයි.

## වින්යාස ගොනු

NestedText වින්යාස උදාහරණය:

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

`default_org_timeout` යනු `org create` / `org set-timeout` තුළ කාලසීමා පරාමිති ස්පූෂ්ටව සඳහන් නොකළ විට පමණක් `statement_timeout` සඳහා විකල්පයක් ලෙස ක්‍රියා කරයි. CLI එක සමස්ත දැඩි උපරිමයක් පනවන්නේ නැත; ක්‍රියාත්මක සීමාව වන්නේ org, දත්ත සමුදාය, භූමිකාව සහ සැසි තට්ටු හතරේ ශුන්‍ය නොවන අගයන් අතරින් කුඩාම අගයයි.

## උප-අණුකම්

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` නැවත නැවත භාවිත කළ හැකිය. අන්තර්ක්‍රියාකාරී මාදිලියේදී, ප්‍රකාශ `;` වෙතින් අවසන් වන අතර `\q`, `quit` හෝ `exit` මඟින් සැසිය අවසන් කෙරේ. `RowDescription` සහ `DataRow` ප්‍රොටෝකෝල තට්ටුව මඟින් කෙළින්ම විශ්ලේෂණය කෙරේ; වගු මාදිලිය තීරු පළල් ගණනය කිරීමට පේළි එකතු කරයි; CSV / JSON ද සහාය දක්වයි.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` පෙරනිමියෙන් බාගත කිරීම පමණක් සිදු කරයි; keyspace එක නොමැති නම්, `POST /pd/api/v2/keyspaces` ඉල්ලීමක් යැවීමට `--auto-create` එක් කරන්න. `state` මඟින් තත්ත්වය `ENABLED` නොවන විට ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු ලබා දෙයි.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` වර්තමාන සැසිය තුළ `SET anydb.org` ක්‍රියාත්මක කරන අතර, ක්‍රියාවලිය අවසන් වූ පසු එය පවත්වා නොගනී; ඉන්පසු වන අණුකම්වලට `--org acme` ස්පූෂ්ටව සපයා යැවිය යුතුය.

ටයිම්අවුට් පරාමිති `ms`, `s`, `m`, `h` සහ `d` ප්‍රත්යයන් සඳහා සහාය දක්වන අතර, `CREATE ORG ... WITH (...)` හෝ `ALTER ORG ... SET (...)` ජනනය කරයි.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` මඟින් වත්මන් org සීමාව ඉක්මවා ගියහොත් හෝ org තුළ සීමාවක් `0` ලෙස සකස් කළහොත්, සර්වරය `42501` ආපසු යවයි; CLI එය එලෙසම පෙන්වා දී අගය අඩු කිරීමට හෝ `OrgAdmin` සම්බන්ධ වීමට යෝජනා කරයි. `RESET` මඟින් ළඳුල් ස්තරය org සීමාව නැවත උරුම කරගනී.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

භූමිකා `SYS_META_ROLE` (භෞතික වගුව 14) තුළ ගබඩා කරන අතර ඒවා org අනුව වෙන් කර ඇත; එකම නමක් සහිත භූමිකාවක් වෙනත් org වල පෙනෙන්නේ නැත. `--conn-limit` සහ ටයිම්අවුට් සීමා ද org උපරිමයට අනුව සීමා කෙරේ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` මඟින් `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) භාවිතයෙන් යතුරු කට්ටල පිටුගණනය සිදු කරන අතර, O(1) මතකයක් සහිතව පේළි පාදයෙන් පේළි පාදයට 256-බිටු නියතිත XOF හැෂ් (`ihash`) ධාරාගතව ගණනය කරයි. සෑම බ්ලොක් එකක්ම පේළි සංඛ්‍යාව සහ හැෂ් එක සංසන්දනය කරයි; පළමු විෂමතාව සඳහා සත්‍යාපිත පේළි සංඛ්‍යාව ප්‍රත්‍යාරෝපණය කර ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු යවයි. `--sslmode` / `--no-tls` දෙපැත්තටම එකවර අදාළ වේ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` සහ `pg_billing_usage_daily` වෙත කියවීමට පමණක් ප්‍රවේශ විය හැකි ප්‍රශ්න. සමස්ත ආකෘතිය `table` වන විට `export` ස්වයංක්‍රීයව CSV වෙත ආපසු හැරේ; JSON ලෙස අපනයනය කිරීමට `--format json` භාවිතා කරන්න.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD අනුවාදය, API v2 keyspace තත්ත්වය, Region ගණනය, Store ලැයිස්තුව (`slow_score` PD විසින් සපයා ඇත්නම් ඇතුළුව), සහ PostgreSQL පෝට් මත plaintext සම්බන්ධතාව සහ `SSLRequest` ප්‍රතිචාරය පිළිවෙළින් පරීක්ෂා කරයි. PD, TiKV (Region ගණනය හෝ Store තත්ත්වය), හෝ PostgreSQL පරීක්ෂණ අසාර්ථක වූ විට, keyspace එකක් නොමැති හෝ අක්‍රිය වූ විට, Store එකක් offline හෝ tombstoned වූ විට, හෝ `slow_score` 1 ඉක්මවන විට ශුන්‍ය නොවන exit code එකක් ආපසු ලැබේ; එසේ වුවත් සම්පූර්ණ රෝගනිරීක්ෂණ ප්‍රතිදානය නිකුත් කෙරේ.

## TLS සටහන්

- `disable`: plaintext `StartupMessage` එකක් පමණක් යවයි.
- `allow`: පළමුව plaintext `StartupMessage` එකක් යවයි; සර්වරය එය ප්‍රතික්ෂේප කළහොත් (උදා. `28000`), නැවත සම්බන්ධ වී `SSLRequest` හරහා TLS වෙත අප්ග්‍රේඩ් කරයි. libpq සමඟ අනුකූලයි.
- `prefer`: පළමුව `SSLRequest` යවයි; සර්වරය එය පිළිගත් විට TLS වෙත අප්ග්‍රේඩ් කරයි, ප්‍රතික්ෂේප කරන විට හෝ handshake අසාර්ථක වන විට plaintext වෙත ආපසු යයි.
- `require`: TLS අප්ග්‍රේඩ් කිරීම අනිවාර්ය වේ, නමුත් සහතිකය සත්‍යාපනය නොකෙරේ (libpq අර්ථවිද්‍යාවට අනුකූලයි).
- `verify-ca`: සහතික දාමය සත්‍යාපනය කරන නමුත් hostname එක නොකරයි; `verify-full`: දාමය සහ hostname යන දෙකම සත්‍යාපනය කරයි. මූල සහතිකය පළමුව `SSL_CERT_FILE` වෙතින් කියවනු ලැබේ; එසේ නොමැති විට, පොදු පද්ධති බන්ඩල් (Debian, RHEL, Alpine සහ අනෙකුත් පථ) පිළිවෙළින් පරීක්ෂා කරන අතර, අවසාන fallback එක `SSL_CERT_DIR` නිර්දේශය වේ.

## දන්නා සීමා

- `repl slot-status` විසින් `pg_replication_slots` වෙතින් raw LSN එක ප්‍රතිදානය කරයි; `pgoutput` සහ TiKV `ResolvedTs` සඳහා end-to-end latency ලබාගැනීමට TiKV/CDC runtime වෙත සෘජු සම්බන්ධතාවක් අවශ්‍ය වන අතර, මෙම CLI එක එවැනි සම්බන්ධතාවක් ස්ථාපිත නොකරයි.
- `doctor` විසින් PD, keyspace, සමස්ත Region ගණනය, Store සෞඛ්‍යය (PD විසින් හෙළි කරන `slow_score` ඇතුළුව), සහ PG පෝට් ප්‍රවේශ්‍යතාව වාර්තා කරයි; වගුව අනුව Region ව්‍යාප්තිය සහ hotspot හඳුනාගැනීම සඳහා අමතර PD සංඛ්‍යාන අතුරුමුහුණත් අවශ්‍ය වේ.

## පරීක්ෂණ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

පරීක්ෂණ ආවරණය:

- `clap_args` parsing, `serde_nt` configuration priority, `--sslmode` / `--no-tls`, සහ `role@org` target formatting.
- SQL generation, duration parsing, JSON/CSV formatting, සහ hash chunking logic.
- `pg/net` listener එකක් මත ඉදිකරන ලද සැහැල්ලු mock PG Wire responder එකක්: cleartext සහ SCRAM-SHA-256 authentication, `shell -c`, `billing current`, `org create` DDL pass-through validation, සහ `42501` passthrough.
- `sslmode=allow` යනු plaintext එක `28000` සමඟ ප්‍රතික්ෂේප වූ පසු නැවත සම්බන්ධ වී TLS වෙත අප්ග්‍රේඩ් කරයි; `hash_page` දෝෂයක් ඇති වූ පසුත් සම්බන්ධතාව නැවත භාවිත කළ හැක.
- Store එකක් ඔෆ්ලයින් හෝ ධාවන සීමාව ඉක්මවා ඇති විට, Region ගණන අහිමි වූ විට, හෝ අවශ්‍ය TLS ප්‍රතික්ෂේප වූ විට `doctor` ශූන්‍ය නොවන පිටවීම් කේතයක් ආපසු ලබා දෙන බව තහවුරු කිරීම සඳහා PD සහ PG අන්ත ලක්ෂ්‍ය සමාකරණය කරයි.
