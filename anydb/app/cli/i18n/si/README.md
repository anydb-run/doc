# anydb_cli

`anydb` යනු anydb සඳහා වූ ඒකාබද්ධ කමාන්ඩ්-ලයින් ප්‍රවේශයයි: එය PostgreSQL v3 සඳහා වූ පිරි Rust අන්තර්ක්‍රියාකාරී ක්ලයන්ට් එකක් වන අතර, සංවිධාන, දත්ත සමුදා, භූමිකා, පිටපත්කරණ සහ ගාස්තුකරණය සඳහා වූ මෙහෙයුම් මෙවලමක් ද වේ. මෙම බයිනරි එකේ නම `anydb` වන අතර crate එකේ නම `anydb_cli` වේ; ඇතුළත් කළ එන්ජිම සමඟ සමාන්තරව ගොඩනඟාගත හැකි වීමට `app/embed` මත රඳා නොසිටීමට හිතාමතාම ක්‍රියා කර ඇත.

ප්‍රොටෝකෝල ස්තරය [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) තුළ ඇති ෆ්‍රේම් ආකෘතිය සහ TLS ප්‍රවාහනය ද, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) තුළ ඇති ආරම්භක පැකට්, SCRAM-SHA-256, `RowDescription` සහ `DataRow` කේතනය/විකේතනය ද සෘජුවම ප්‍රයෝජනයට ගනී.

## විශේෂ ලක්ෂණ

- එක්-කෝර් `hio` රන්ටයිම් යටතේ, සම්බන්ධතා සහ TLS හැන්ඩ්ෂේක් දෙකම වර්තමාන කෝරය මත සැකසෙන අතර, ත්‍රෙඩ් එක් එක් අතර තත්ත්වය හුවමාරු නොවේ.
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

නිමිත්තෙන් මෙසේ ද ක්‍රියාත්මක කළ හැක:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## සමස්ත විකල්ප

- `--host <HOST>`: PostgreSQL / anydbd ලිපිනය; පෙරනිමි `127.0.0.1`
- `--port <PORT>`: පෝට්; පෙරනිමි `5432`
- `--user <USER>`: පිවිසෙන භූමිකාව; `role@org` ආකාරයෙන් ලිවිය හැක
- `--password <PASSWORD>`: රහස්පදය; සපයා නොමැති නම් `PGPASSWORD` වෙතින් කියවනු ලැබේ
- `--database <DATABASE>`: ඉලක්ක දත්ත සමුදාව
- `--org <ORG>`: සැසි සංවිධානය; `role@org` තුළ ඇති සංවිධානයට වඩා මෙයට ඉහළ ප්‍රමුඛතාවක් ඇත
- `--keyspace-prefix <PREFIX>`: සියලු එන්ජිම් එක්ව භාවිත කරන යතුරු-අවකාශ පූර්වප්‍රතිසංයෝජකය; පෙරනිමි `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: පැහැදිලි පෙළ ප්‍රවාහනයට බලහත්කාරයෙන් යොමු වී `sslmode` නොසලකා හරියි
- `--format <FORMAT>`: `table`, `json`, `csv`; පෙරනිමි `table`
- `--config <PATH>`: `.nt` වින්‍යාස ගොනුව කියවයි

ස්පෂ්ටව සපයන ලද `--keyspace-prefix` එක `keyspace` ආරම්භක පරාමිතිය ලෙස anydbd වෙත යවනු ලැබේ.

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

ක්‍රියාත්මක කර ඇති යතුරු-අවකාශ පූර්වප්‍රතිසංයෝජකය සහ තෝරාගත් එන්ජිම (`--engine`) වාර්තා කරයි; `pg` සක්‍රිය කර ඇති විට PostgreSQL පෝට් එකේ පැහැදිලි පෙළ සම්බන්ධතාව සහ `SSLRequest` ප්‍රතිචාරය පරීක්ෂා කරයි. `--engine` සඳහා අවලංගු අගයක් තිබීම, PostgreSQL හඳුනාගැනීම අසාර්ථක වීම හෝ කාලසීමාව ඉක්මවීම, හෝ අවශ්‍ය TLS එක ප්‍රතික්ෂේප වීම වැනි අවස්ථාවලදී ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු ලබා දේ; කෙසේ වෙතත් සම්පූර්ණ රෝගනිරෝධී ප්‍රතිදානය තවමත් නිපදවනු ලැබේ.

## TLS සම්බන්ධ විස්තර

- `disable`: පැහැදිලි-පෙළ `StartupMessage` පමණක් යවයි.
- `allow`: පළමුව පැහැදිලි-පෙළ `StartupMessage` යවයි; සර්වරය එය ප්‍රතික්ෂේප කළහොත් (උදාහරණයක් ලෙස `28000` ආපසු දුනහොත්), නැවත සම්බන්ධ වී `SSLRequest` හරහා TLS වෙත අප්ග්‍රේඩ් වේ. මෙය libpq හැසිරීමට අනුරූප වේ.
- `prefer`: පළමුව `SSLRequest` යවයි; සර්වරය එය පිළිගතහොත් TLS වෙත අප්ග්‍රේඩ් වේ, ප්‍රතික්ෂේප කළහොත් හෝ හැන්ඩ්ෂේක් අසාර්ථක වූහොත් පැහැදිලි-පෙළ සම්බන්ධතාවක් වෙත ආපසු හැරෙයි.
- `require`: TLS වෙත අප්ග්‍රේඩ් වීම අනිවාර්ය වන අතර, සහතික පරීක්ෂා නොකෙරේ (libpq අර්ථවිද්‍යාවට අනුරූප වේ).
- `verify-ca`: සහතික දාමය පරීක්ෂා කරන නමුත් පුරවැසි නාමය පරීක්ෂා නොකෙරේ; `verify-full`: සහතික දාමය සහ පුරවැසි නාමය යන දෙකම පරීක්ෂා කරයි. පළමුව `SSL_CERT_FILE` වෙතින් මූලික සහතික කියවයි; එය සොයාගත නොහැකි වූහොත්, පොදු පද්ධති සහතික පැකේජ (Debian, RHEL, Alpine සහ අනෙකුත් මාර්ග) පිළිවෙළින් උත්සාහ කර, අවසානයේ `SSL_CERT_DIR` නිර්දේශිකය වෙත ආපසු හැරෙයි.

## දන්නා සීමා

- `repl slot-status` විසින් ප්‍රදර්ශනය කරනු ලබන්නේ `pg_replication_slots` තුළ ඇති මුල් LSN එකයි; `pgoutput` සහ පිටපත්කරණ ජල මට්ටම අතර අන්තයෙන් අන්තයට ඇති ප්‍රමාදය සඳහා සර්වරයේ පිටපත්කරණ රන්ටයිම සෘජුවම විමසන්නට වේ.
- `doctor` විසින් නෝඩ් ප්‍රවේශයට හැකි බව, TLS සාකච්ඡාව සහ එන්ජිම් ස්විච් වින්‍යාසය පරීක්ෂා කරයි; කොටස් මට්ටමේ විසිරීම් තොරතුරු එය සපයන්නේ නැත.

## පරීක්ෂණ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

පරීක්ෂණ විෂය පථය:

- `clap_args` විශ්ලේෂණය, `serde_nt` වින්‍යාස ප්‍රමුඛතා, `--sslmode` / `--no-tls` සහ `role@org` ඉලක්ක ආකෘති.
- SQL නිර්මාණය, කාල අවධි විශ්ලේෂණය, JSON/CSV ආකෘතිකරණය සහ හැෂ් කොටුකරණ තර්කය.
- `pg/net` ශ්‍රවකය මත පදනම් වූ සැහැල්ලු PG Wire අනුකරණ ප්‍රතිචාරකයක්: පැහැදිලි-පෙළ සහ SCRAM-SHA-256 සත්‍යාපනය, `shell -c`, `billing current`, `org create` DDL පාරදෘශ්‍ය පරීක්ෂාව සහ `42501` පාරදෘශ්‍යතාව සහාය වේ.
- `sslmode=allow` යටතේ, පැහැදිලි-පෙළ සම්බන්ධතාවක් `28000` දෝෂයක් නිසා ප්‍රතික්ෂේප වූ පසු, එය නැවත සම්බන්ධ වී TLS වෙත අප්ග්‍රේඩ් වේ; `hash_page` දෝෂයක් සිදු වුවද සම්බන්ධතාව නැවත භාවිත කළ හැක.
- PostgreSQL TCP සහ `SSLRequest` අන්තස්ථාන අනුකරණය කරමින්, පෝට් එකට ප්‍රවේශ විය නොහැකි වීම හෝ අවශ්‍ය TLS එක ප්‍රතික්ෂේප වීමේදී `doctor` ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු ලබා දෙන්නේදැයි තහවුරු කරයි.
