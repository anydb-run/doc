# anydb_cli

`anydb` යනු anydb හි ඒකීය කමන්ඩ් රේඛා ප්‍රවේශ මංගතයයි: එය PostgreSQL v3 සඳහා පිරිසුදු Rust ඉන්ටරෑක්ටිව් ක්ලයින්ට් එකක් වන අතර, ආයතන, දත්ත ගබඩා, භූමිකා, පිළිබිඹුකරණය සහ ගිණුම්පත් සඳහා සමස්ත මෙහෙයුන-විනිවිදාන මෙවලමකි. බයිනරි එක `anydb` ලෙස නම් කර ඇති අතර, ක්‍රේට් එක `anydb_cli` ලෙස නම් කර ඇති අතර, එබ්බඩ් එන්ජින් සමඟ සමාන්තර ගොනු කිරීම සඳහා `app/embed` මත රඳා පවත්වා ගැනීම සැලසුම්පරව වැළකී ඇත.

ප්‍රවේශ මට්ටම සෘජුවම [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) හි ෆ්‍රේ ආකෘතිය සහ TLS සම්ප්‍රේෂණය, එසේම [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) හි ආරම්භක පාකට්, SCRAM-SHA-256, `RowDescription` සහ `DataRow` හි කෝඩිං/ඩිකෝඩිං නැවත භාවිතා කරයි. කී ඉඩකඩ සහ සෞඛ්‍ය පරීක්ෂණ විධාන PD HTTP API v2 හරහා ප්‍රවේශ වේ; TiKV ක්ලයින්ට් ධාවන විලාසතාවක් ආරම්භ කිරීම අවශ්‍ය නොවේ.

## විශේෂ ලක්ෂණ

- ඒක-කේරු `hio` ධාවන විලාසතාව යටතේ, සම්බන්ධතා, TLS සහ PD HTTP ඉල්ලීම් සියල්ලම දර්ශිත කේරුව මත සකසන අතර, ඊයම් අතර ආකෘතිය බෙදා ගනී නැත.
- `clap_args` කමන්ඩ් රේඛා විශ්ලේෂණය සඳහා වගකිවී, `--version` / `--help` ස්වයංක්‍රීයව ලබා දෙන අතර; ඕනෑම උප-විධානයට ස්වාධීන සහාය පිටුවක් ඇත.
- `serde_nt` NestedText සැකසුම් කියවීමට භාවිතා වේ; ප්‍රමුඛතාවය නිර්දිෂ්ට විය: කමන්ඩ් රේඛාව > පරිසර විචල්‍ය > `.nt` ගොනුව > පෙරණය අගය.
- නිර්දාූශීන පරීක්ෂාව සඳහා ප්‍රසිද්ධ පෙළ, MD5 සහ SCRAM-SHA-256 (RFC 5802 / 7677) අනුමත කර ඇත.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` සහ `--no-tls` සම්ප්‍රේෂණ ආරක්ෂාව පාලනය කිරීමට භාවිතා වේ; මෙහි `--no-tls` ඉහළම ප්‍රමුඛතාවය ගනී.
- ප්‍රතිඵල සියල්ලම සකසන ලද ටේබල්, CSV හෝ JSON ආකෘතියෙන් ප්‍රතිදානය කෙරේ; JSON හි, පූර්ණ සංඛ්‍යා, පාවෙන සංඛ්‍යා සහ බූලියන් අගයන් ඒවායේ ආවේණික වර්ග එනතුරුව ගෙන යන අතර, ඉතිරි අගයන් සියල්ල අකුරු තනතුර ආකෘතියෙන් ප්‍රතිදානය කරේ.
- සේවාදායකය `42501` ආපසු ඒදී විට, ක්‍රියාවලිය ශුන්‍ය-නොවන මුත්ත කේතයකින් අවසන් වන අතර, ක්‍රියාත්මක HINT අවවාදයක් මුද්‍රිත කරේ.

## ගොඩනැගීම සහ ක්‍රියාත්මක කිරීම

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ඔබ සෘජුවම ධාවනය කළ හැකිය:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## සමස්ත විකල්ප

| විකල්පය | විස්තරය |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ලිපිනය, පෙරනිමි `127.0.0.1` |
| `--port <PORT>` | තොටුපොළ, පෙරනිමි `5432` |
| `--user <USER>` | ප්‍රවේශ භූමිකාව, `role@org` ආකෘතියෙන් ලියා දැක්විය හැක |
| `--password <PASSWORD>` | පාස්වඉර්ඩ්; භාවිතා නොකළේ නම්, `PGPASSWORD` කියවේ |
| `--database <DATABASE>` | ඉලක්ක දත්ත සමුදාය |
| `--org <ORG>` | සංවාද ආයතනය; එහි ප්‍රමුඛතාවය `role@org` හි ආයතනයට වඩා ඉහළයි |
| `--keyspace-prefix <PREFIX>` | API v2 කී ඉඩකඩ පෙර-පිට, පෙරණය `anydb` |
| `--pd <PD>` | PD HTTP ලිපිනය, පෙරනිමි `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ප්‍රසිද්ධ පෙළ සම්ප්‍රේෂණය අනිවාර්යයෙන් භාවිතා කරයි, `sslmode` අකරණීය කරයි |
| `--format <FORMAT>` | `table`, `json`, `csv`; පෙරණය `table` |
| `--config <PATH>` | `.nt` වින්යාස ගොනුවක් කියවයි |

ස්පෘශ්ටව ලබා දෙන `--keyspace-prefix` anydbd වෙත `keyspace` ආරම්භක පරාමිතිය ලෙස සම්ප්‍රේෂණය වන අතර, එසේම `keyspace` / `doctor` උප-විධානවල PD API v2 ප්‍රවේශය සඳහා භාවිතා වේ.

ප්‍රවේශ මාර්ගය `pg/server` හි සමානව පවතී:

1. `--org` `org` ආරම්භක පරාමිතිය හා `options=-c org=...` හරහා සම්ප්‍රේෂණය කරේ.
2. `--user role@org` සංකීර්ණ භූමිකා නාමය සෘජුවම සේවාදායකයට විශ්ලේෂණය සඳහා යවයි.
3. TLS SNI `--host` භාවිතා කරයි; සහතිකය `<org>.domain` ප්‍රතිපත්තිය ආවරණය කර විට, සේවාදායකය වම්මා ආශ්ලේෂණයේ සිට org විශ්ලේෂණය කරේ.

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

`default_org_timeout` `org create` / `org set-timeout` හි සමයාන්තය පරාමිතිය ස්පෘශ්ටව නිශ්චිත නොකළ විට පමණක් `statement_timeout` හි පසුබෑම් අගය ලෙස ක්‍රියා කරයි. CLI හි ගෝලීය දැඩි ඉහළ සීමාවක් සැකසුව නොමැත; තාඉකාරීය බලපෑමෙන් ඇතිවන සීමාව org, දත්ත ගබඩාව, භූමිකාව සහ සංවාද මට්ටම් අතරින් කුඩාම ශුන්‍ය-නොවන අගයයි.

## උප-අණුකම්

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` නැවත භාවිතා කළ හැක. ඉන්ටරෑක්ටිව් මෝද් වලදී, ව්‍යාකෘතිය `;` නිම වන අතර, `\q`, `quit` හෝ `exit` සංවාදය අවසන් කරයි. `RowDescription` සහ `DataRow` ප්‍රවේශ මට්ටමින් සෘජුව විශ්ලේෂණය වේ; ටේබල් මෝද් එක පේළි රැස් කර තීරු පළල ගණනය කරයි; CSV / JSON ආකෘතීන් ද සහාය වේ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` පෙරණයෙන් භාර ගැනීමේ ක්‍රියාවලිය පමණක් ආචරණය කරයි; keyspace නොමැති විට, `POST /pd/api/v2/keyspaces` ඉල්ලීම පිටා කිරීමට `--auto-create` එකතු කළ හැක. ස්ථිතිය `ENABLED` නොවන විට, `state` ශුන්‍ය-නොවන මුත්ත කේතයක් ආපසු ඒදේ.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` දර්ශිත සංවාදය තුළ `SET anydb.org` ආචරණය කරයි, නමුත් ක්‍රියාවලිය මුත්ත වීමෙන් පසු එම සැකසුම රඳවා නොමැත; පසුකාලීන විධාන සඳහා `--org acme` ස්පෘශ්ටව සම්ප්‍රේෂණය කළ යුතුය.

සමයාන්තය පරාමිති `ms`, `s`, `m`, `h` සහ `d` පසු-පිට අනුමත කරයි, `CREATE ORG ... WITH (...)` හෝ `ALTER ORG ... SET (...)` නිර්මාණය කරයි.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` දර්ශිත ආයතන ඉහළ සීමාව ඉක්මවා ගිය විට හෝ ආයතන අභ්‍යන්තර ඉහළ සීමාව `0` ලෙස සැකසූ විට, සේවාදායකය `42501` ආපසු ඒදේ; CLI එම දෝෂය මුල් ආකෘතියෙන් ප්‍රදර්ශනය කර, අගය අඩු කිරීම හෝ `OrgAdmin` සමඟ සම්බන්ධ වීම ඉඩ සපර්ණ කරයි. `RESET` උප-මට්ටම් ආයතන ඉහළ සීමාව නැවත උරුම කර ගනී.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

භූමිකා `SYS_META_ROLE` (දෛශික ටේබල් 14) හි ගබඩා වන අතර, ආයතනය අනුව වෙන් කර ඇත; නාමය සමාන භූමිකා වෙනත් ආයතනවලදී නොපෙනේ. `--conn-limit` සහ සමයාන්තය ඉහළ සීමාව ද ආයතන ඉහළ සීමාවෙන් සීමා වේ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (එනම් `WHERE (pk...) > (last_pk...)`) හරහා කී-තැටි පිටුවර්ගීකරණය ආචරණය කරයි, O(1) මතකයෙන් පේළි-පේළි වාහිනිකව 256-බිට් නිර්ණායීක XOF හැෂ් (`ihash`) ගණනය කරයි. සෑම ඛණ්ඩයක්ම පේළි ගණන සහ හැෂ් අගය සංසන්දනය කරයි; ප්‍රථම වරට වෙනසක් හඳුනා ගත් විට, පරීක්ෂා කරන ලද පේළි ගණන ප්‍රතිදානය කර ශුන්‍ය-නොවන මුත්ත කේතයක් ආපසු ඒදේ. `--sslmode` / `--no-tls` දෙපිට ද අදාළ වේ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` සහ `pg_billing_usage_daily` සඳහා කියවීමට පමණක් වන ප්‍රශ්න. සමස්ත ආකෘතිය `table` වන විට, `export` ස්වයංක්‍රීයව CSV වෙත ආපසු හැරෙයි; JSON ආකෘතියක් ලෙස අපනයනය කිරීමට `--format json` භාවිත කරන්න.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

පිළිවෙළින් PD අනුවාදය, API v2 යතුරු-අවකාශ තත්ත්වය, Region සංඛ්‍යාව, Store ලැයිස්තුව (PD විසින් `slow_score` සපයනු ලැබේ නම් එයද පරීක්ෂා කරනු ලැබේ), සහ PostgreSQL පෝට් සඳහා පැහැදිලි-පෙළ සම්බන්ධතාව සහ `SSLRequest` ප්‍රතිචාර පරීක්ෂා කරනු ලැබේ. PD, TiKV (Region සංඛ්‍යාව හෝ Store තත්ත්වය) හෝ PostgreSQL සොයාගැනීම අසාර්ථක වූ විට, යතුරු-අවකාශය අඩු හෝ අක්‍රිය වූ විට, Store ඔෆ්ලයින් හෝ tombstone කර ඇති විට, හෝ `slow_score` අගය 1 ඉක්මවන විට, වැඩසටහන ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු දෙයි; එහෙත් සම්පූර්ණ රෝගනිරීක්ෂණ ප්‍රතිදානය තවමත් නිර්මාණය වේ.

## TLS සම්බන්ධ විස්තර

- `disable`: පැහැදිලි-පෙළ `StartupMessage` පමණක් යවයි.
- `allow`: පළමුව පැහැදිලි-පෙළ `StartupMessage` යවයි; සර්වරය එය ප්‍රතික්ෂේප කළහොත් (උදාහරණයක් ලෙස `28000` ආපසු දුනහොත්), නැවත සම්බන්ධ වී `SSLRequest` හරහා TLS වෙත අප්ග්‍රේඩ් වේ. මෙය libpq හැසිරීමට අනුරූප වේ.
- `prefer`: පළමුව `SSLRequest` යවයි; සර්වරය එය පිළිගතහොත් TLS වෙත අප්ග්‍රේඩ් වේ, ප්‍රතික්ෂේප කළහොත් හෝ හැන්ඩ්ෂේක් අසාර්ථක වූහොත් පැහැදිලි-පෙළ සම්බන්ධතාවක් වෙත ආපසු හැරෙයි.
- `require`: TLS වෙත අප්ග්‍රේඩ් වීම අනිවාර්ය වන අතර, සහතික පරීක්ෂා නොකෙරේ (libpq අර්ථවිද්‍යාවට අනුරූප වේ).
- `verify-ca`: සහතික දාමය පරීක්ෂා කරන නමුත් පුරවැසි නාමය පරීක්ෂා නොකෙරේ; `verify-full`: සහතික දාමය සහ පුරවැසි නාමය යන දෙකම පරීක්ෂා කරයි. පළමුව `SSL_CERT_FILE` වෙතින් මූලික සහතික කියවයි; එය සොයාගත නොහැකි වූහොත්, පොදු පද්ධති සහතික පැකේජ (Debian, RHEL, Alpine සහ අනෙකුත් මාර්ග) පිළිවෙළින් උත්සාහ කර, අවසානයේ `SSL_CERT_DIR` නිර්දේශිකය වෙත ආපසු හැරෙයි.

## දන්නා සීමා

- `repl slot-status` විසින් `pg_replication_slots` තුළ ඇති මුල් LSN එක ප්‍රදානය කෙරේ; `pgoutput` සහ TiKV `ResolvedTs` හි අන්තයෙන් අන්තය දක්වා ප්‍රමාදය සඳහා TiKV/CDC රන්ටයිම් වෙත සෘජු සම්බන්ධතාවක් අවශ්‍ය වන අතර, මෙම CLI එවැනි සම්බන්ධතාවක් ස්ථාපිත කර නොමැත.
- `doctor` විසින් PD, යතුරු-අවකාශ, Region සමස්ත සංඛ්‍යාව, Store සෞඛ්‍ය තත්ත්වය (PD විසින් සපයන `slow_score` ඇතුළුව) සහ PG පෝට් ප්‍රවේශ්‍යතාව වාර්තා කරයි; වගන්ති මට්ටමේ Region ව්‍යාප්තිය සහ උණුසුම් ස්ථාන හඳුනාගැනීම සඳහා අමතර PD සංඛ්‍යාන අතුරුමුහුණත් අවශ්‍ය වේ.

## පරීක්ෂණ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

පරීක්ෂණ විෂය පථය:

- `clap_args` විශ්ලේෂණය, `serde_nt` වින්‍යාස ප්‍රමුඛතා, `--sslmode` / `--no-tls` සහ `role@org` ඉලක්ක ආකෘති.
- SQL නිර්මාණය, කාල අවධි විශ්ලේෂණය, JSON/CSV ආකෘතිකරණය සහ හැෂ් කොටුකරණ තර්කය.
- `pg/net` ශ්‍රවකය මත පදනම් වූ සැහැල්ලු PG Wire අනුකරණ ප්‍රතිචාරකයක්: පැහැදිලි-පෙළ සහ SCRAM-SHA-256 සත්‍යාපනය, `shell -c`, `billing current`, `org create` DDL පාරදෘශ්‍ය පරීක්ෂාව සහ `42501` පාරදෘශ්‍යතාව සහාය වේ.
- `sslmode=allow` යටතේ, පැහැදිලි-පෙළ සම්බන්ධතාවක් `28000` දෝෂයක් නිසා ප්‍රතික්ෂේප වූ පසු, එය නැවත සම්බන්ධ වී TLS වෙත අප්ග්‍රේඩ් වේ; `hash_page` දෝෂයක් සිදු වුවද සම්බන්ධතාව නැවත භාවිත කළ හැක.
- Store ඔෆ්ලයින් හෝ අධිබර වූ විට, Region ගණන අඩු වූ විට, හෝ අවශ්‍ය TLS ප්‍රතික්ෂේප වූ විට `doctor` ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු දෙන්නේදැයි සත්‍යාපනය කිරීමට PD සහ PG අන්තබින්දු අනුකරණය කරයි.
