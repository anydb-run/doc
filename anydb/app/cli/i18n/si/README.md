# anydb_cli

`anydb` යනු anydb සඳහා එක්සත් කමාන්ඩ්-ලයින් ප්‍රවේශයයි: එය පිරිසිදු Rust භාවිතයෙන් ක්‍රියාත්මක PostgreSQL v3 අන්තර්ක්‍රියාකාරී ක්ලයන්ට් එකක් වන අතර, ටෙනන්ට්, දත්ත සමුදා, භූමිකා, පිටපත්කරණ සහ ගාස්තුකරණය සඳහා සම්පූර්ණ මෙහෙයුම් මෙවලමක් ද වේ. බයිනරි නම `anydb` වන අතර crate නම `anydb_cli` වේ. එය හිතාමතාම `app/embed` මත රඳා නොපවතින බැවින්, ඇතුළත් කළ එන්ජිම සමඟ සමාන්තරව ගොඩනඟාගත හැකිය.

ප්‍රොටෝකෝල ස්තරය [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) හි ෆ්‍රේම් බෙදීම සහ TLS ප්‍රවාහනයත්, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) හි ආරම්භක පැකට්, SCRAM-SHA-256, `RowDescription` සහ `DataRow` කේතනය/විකේතනයත් සෘජුවම ප්‍රයෝජනයට ගනී. keyspace සහ පරීක්ෂණ කමාන්ඩ් PD HTTP API v2 හරහා ප්‍රවේශ කරන බැවින් TiKV ක්ලයන්ට් රන්ටයිම් ආරම්භ කිරීම අවශ්‍ය නොවේ.

## විශේෂාංග

- එක-කෝර් `hio` රන්ටයිමයක්; සම්බන්ධතා, TLS සහ PD HTTP ඉල්ලීම් සියල්ල වත්මන් කෝරය තුළම සම්පූර්ණ වන අතර ත්‍රෙඩ් අතර පොදු තත්ත්වයක් නොමැත.
- `clap_args` කමාන්ඩ්-ලයින් විශ්ලේෂණය සම්භාලන අතර, ස්වයංක්‍රීය `--version` / `--help` සඳහා සහාය දක්වයි; සෑම උප-කමාන්ඩයකටම වෙනම උදව් පිටුවක් ඇත.
- `serde_nt` NestedText විනිශ්චය කියවයි; ප්‍රමුඛතා පෙළ නිශ්චිත: කමාන්ඩ්-ලයින් > පරිසර විචල්‍ය > `.nt` > ඩිෆෝල්ට් අගය.
- ප්‍රමාණීකරණය cleartext, MD5 සහ SCRAM-SHA-256 (RFC 5802 / 7677) සඳහා සහාය දක්වයි.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` සහ `--no-tls` ප්‍රවාහන ආරක්ෂාව පාලනය කරයි; `--no-tls` වැඩිම ප්‍රමුඛතාව දරයි.
- ප්‍රතිඵල සම්මතව පෙළගැස්වූ වගුවක්, CSV හෝ JSON ලෙස නිකුත් කෙරේ; JSON තුළ පූර්ණ සංඛ්‍යා, පාවෙන-බින්දු සහ බූලීය අගයන් තම මුල් වර්ගයේ තබාගනී, අනෙක් සියල්ල පෙළ ලෙස නිකුත් වේ.
- `42501` සේවාදායකයෙන් ආපසු ලැබෙන විට, ක්‍රියාවලිය ශුන්‍ය නොවන පිටවීම් කේතයකින් නිම වන අතර ක්‍රියාත්මක කළ හැකි HINT එකක් මුද්‍රණය කරයි.

## ගොඩනැගීම සහ ක්‍රියාත්මක කිරීම

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

සෘජුවම මෙසේ ක්‍රියාත්මක කළ හැකිය:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## සමස්ත විකල්ප

| විකල්පය | විස්තරය |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ලිපිනය, ඩිෆෝල්ට් `127.0.0.1` |
| `--port <PORT>` | පෝට්, ඩිෆෝල්ට් `5432` |
| `--user <USER>` | පිවිසෙන භූමිකාව, `role@tenant` ලෙස ලිවිය හැකිය |
| `--password <PASSWORD>` | රහස්පදය; සපයා නොමැති විට `PGPASSWORD` වෙතින් කියවයි |
| `--database <DATABASE>` | ඉලක්ක දත්ත සමුදාය |
| `--tenant <TENANT>` | සැසි ටෙනන්ටය; `role@tenant` තුළ ඇති ටෙනන්ටයට වඩා ප්‍රමුඛතාව දරයි |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace පෙරපෙළ, ඩිෆෝල්ට් `anydb` |
| `--pd <PD>` | PD HTTP ලිපිනය, ඩිෆෝල්ට් `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | පැහැදිලි පෙළට බලහත්කාරයෙන් මාරු කර `sslmode` නොසලකා හරියි |
| `--format <FORMAT>` | `table`, `json`, `csv`, ඩිෆෝල්ට් `table` |
| `--config <PATH>` | `.nt` විනිශ්චය කොන්ෆිගරේෂන් ගොනුව කියවයි |

පැහැදිලිව සඳහන් කළ `--keyspace-prefix` ආරම්භක පරාමිතිය `keyspace` ලෙස anydbd වෙත යවන අතර, `keyspace` / `doctor` උප-කමාන්ඩ්වලට PD API v2 ප්‍රවේශ කිරීමට ද භාවිත වේ.

පිවිසුම් මාර්ගගත කිරීම `pg/server` සමඟ පෙළගැස්වේ:

1. `--tenant` ආරම්භක පරාමිතිය `tenant` සහ `options=-c tenant=...` හරහා සම්ප්‍රේෂණය කෙරේ.
2. `--user role@tenant` සංයුක්ත භූමිකා නාමය සෘජුවම සේවාදායකයට විශ්ලේෂණය කිරීමට පවරයි.
3. TLS SNI සඳහා `--host` භාවිත වේ; සහතික `<tenant>.domain` සම්මුතියට අනුව ආවරණය වන විට, සේවාදායකය වම්පසම වැඩිම ලේබලයෙන් ටෙනන්ටය ලබාගනී.

## විනිශ්චය ගොනුව

NestedText විනිශ්චය උදාහරණය:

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

`default_tenant_timeout` යනු `tenant create` / `tenant set-timeout` තුළ කිසිදු ටයිම්අවුට් පරාමිතියක් පැහැදිලිව සඳහන් නොකළ විට පමණක් `statement_timeout` සඳහා අනුපූරක සීමාවක් ලෙස ක්‍රියා කරයි. CLI කිසිදු සමස්ත දෘඪ ඉහළ සීමාවක් යොදන්නේ නැත; අවසාන සීමාව ටෙනන්ට්, දත්ත සමුදා, භූමිකා සහ සැසි යන ස්තර හතරෙන් ශුන්‍ය නොවන අගයන්ගෙන් අවම අගය ලෙස තෝරාගනී.

## උප-කමාන්ඩ්

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` නැවත නැවත භාවිත කළ හැකිය. අන්තර්ක්‍රියාකාරී මාදිලියේදී `;` වාක්‍යය අවසන් කරන අතර `\q`, `quit`, `exit` මඟින් පිටවේ. `RowDescription` සහ `DataRow` ප්‍රොටෝකෝල ස්තරය විසින් සෘජුවම විශ්ලේෂණය කෙරේ; වගු මාදිලියේදී තීරු පළල ගණනය කිරීමට පේළි එකතු කරයි; CSV / JSON ද සමානව සහාය වේ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ඩිෆෝල්ට්වයෙන් ප්‍රවේශ කිරීම පමණක් කරයි; එය නොමැති විට `--auto-create` එකතු කර `POST /pd/api/v2/keyspaces` ක්‍රියාත්මක කරයි. තත්ත්වය `ENABLED` නොවන විට `state` ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු ලබා දෙයි.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` වත්මන් සැසිය තුළ `SET anydb.tenant` ක්‍රියාත්මක කරයි; ක්‍රියාවලිය නිම වූ පසු එය සුරැකෙන්නේ නැත. පසුකාලීන කමාන්ඩ් සඳහා `--tenant acme` පැහැදිලිව සපයන්න.

කාල ඉක්මවීම් පරාමිති `ms`, `s`, `m`, `h`, `d` ප්‍රත්‍යයන් සඳහා සහාය දක්වන අතර, `CREATE TENANT ... WITH (...)` හෝ `ALTER TENANT ... SET (...)` ජනනය කරයි.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` මඟින් වත්මන් ටෙනන්ට් සීමාව ඉක්මවා ගියහොත් හෝ ටෙනන්ට් තුළ ඇති සීමාව `0` ලෙස සකස් කළහොත්, සේවාදායකය `42501` ආපසු යවයි; CLI එය එලෙසම පෙන්වා, අගය අඩු කිරීමට හෝ `TenantAdmin` අමතන්නට යෝජනා කරයි. `RESET` මඟින් උප ස්තරයට ටෙනන්ට් සීමාව නැවත උරුම කර ගැනීමට සලස්වයි.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

භූමිකා `SYS_META_ROLE` (භෞතික වගුව 14) තුළ ගබඩා කර ඇති අතර, ඒවා ටෙනන්ට් අනුව වෙන් කර ඇත; එකම නමැති භූමිකා වෙනත් ටෙනන්ට් සඳහා නොපෙනේ. `--conn-limit` සහ කාල ඉක්මවීම් උඩු සීමාව ද ටෙනන්ට් උඩු සීමාවට යටත් වේ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` අනුව keyset පිටපත්කරණය සිදු කරයි (`WHERE (pk...) > (last_pk...)`); පේළි පාදයෙන් පාදයට 256-බිටු නිශ්චිත XOF හැෂ් (`ihash`) ගණනය කරන අතර, මතක භාවිතය O(1) වේ. සෑම කොටසක් සඳහා පේළි සංඛ්‍යාව සහ හැෂ් සංසන්දනය කරන අතර, පළමු වෙනස සොයාගත් විට පරීක්ෂා කරන ලද පේළි සංඛ්‍යාව ප්‍රතිදානය කර ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු දෙයි. `--sslmode` / `--no-tls` දෙපැත්තටම එකවර බලපායි.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ප්‍රවේශ-පමණක් ප්‍රශ්න `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` සහ `pg_billing_usage_daily` වේ. `export` සමස්ත ආකෘතිය `table` වන විට ස්වයංක්‍රීයව CSV වෙත මාරු වන අතර, JSON අපනයනය සඳහා `--format json` භාවිත කළ හැක.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

පිළිවෙළින් PD අනුවාදය, API v2 keyspace තත්ත්වය, Region සංඛ්‍යාව, Store ලැයිස්තුව (`slow_score` ඇතුළුව, PD එය සපයන්නේ නම්), සහ PostgreSQL පෝර්ටයේ පැහැදිලි-පෙළ සම්බන්ධතාව සහ `SSLRequest` ප්‍රතිචාර පරීක්ෂා කරයි. PD, TiKV (Region සංඛ්‍යාව හෝ Store තත්ත්වය) හෝ PostgreSQL අනාවරණය අසාර්ථක වූ විට, keyspace අඩු, සක්‍රිය නොව, Store ඔෆ්ලයින්, මවුතූනු හෝ `slow_score` 1 ඉක්මවන විට ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු දෙයි; කෙසේ වෙතත්, රෝගනිරීක්ෂණ ප්‍රතිඵල සම්පූර්ණයෙන්ම ප්‍රතිදානය කරයි.

## TLS පැහැදිලි කිරීම

- `disable`: පැහැදිලි-පෙළ `StartupMessage` පමණක් යවයි.
- `allow`: පළමුව පැහැදිලි-පෙළ `StartupMessage` යවයි; සේවාදායකය ප්‍රතික්ෂේප කළහොත් (උදා. `28000`), නැවත සම්බන්ධ වී `SSLRequest` මඟින් TLS වෙත අප්‍ග්‍රේඩ් කරයි. libpq සමඟ එකම වේ.
- `prefer`: පළමුව `SSLRequest` යවයි; සේවාදායකය පිළිගත් විට TLS වෙත අප්‍ග්‍රේඩ් කරන අතර, ප්‍රතික්ෂේප කළහොත් හෝ අත්සාක්ෂා අසාර්ථක වූහොත් පැහැදිලි-පෙළ වෙත ආපසු හැරෙයි.
- `require`: TLS වෙත අප්‍ග්‍රේඩ් කිරීම අනිවාර්ය වන නමුත් සහතික පරීක්ෂා නොකරයි (libpq අර්ථයට අනුකූල).
- `verify-ca`: සහතික දාමය පරීක්ෂා කරන නමුත් පුරවැසි නාමය පරීක්ෂා නොකරයි; `verify-full`: සහතික දාමය සහ පුරවැසි නාමය යන දෙකම පරීක්ෂා කරයි. මූලික සහතික සඳහා පළමුව `SSL_CERT_FILE` කියවනු ලබන අතර, එය නොමැති විට පොදු පද්ධති bundle (Debian, RHEL, Alpine වැනි මාර්ග) පිළිවෙළින් සොයා බලයි; අවසානයේ `SSL_CERT_DIR` නිර්දේශයට ආපසු හැරෙයි.

## දන්නා සීමා

- `repl slot-status` විසින් `pg_replication_slots` හි මූලික LSN ප්‍රතිදානය කරයි; `pgoutput` අන්තයෙන් අන්තය දක්වා ප්‍රමාදය සහ TiKV හි `ResolvedTs` සඳහා TiKV/CDC ක්‍රියාකාරී අවධියට සෘජු සම්බන්ධතාවක් අවශ්‍ය වන අතර, මෙම CLI එවැනි සම්බන්ධතාවක් නිර්මාණය නොකරයි.
- `doctor` විසින් PD, keyspace, Region සමස්ත සංඛ්‍යාව, Store සෞඛ්‍යය (PD විසින් නිකුත් කරන `slow_score` ඇතුළුව) සහ PG පෝර්ට ප්‍රවේශය වාර්තා කරයි; සෑම වගුවක් සඳහා Region ව්‍යාප්තිය සහ උණුසුම් ලක්ෂ්‍ය සඳහා අමතර PD සංඛ්‍යාන අන්තරායා අවශ්‍ය වේ.

## පරීක්ෂණ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

පරීක්ෂණ විෂය පථය:

- `clap_args` විශ්ලේෂණය, `serde_nt` වින්‍යාස ප්‍රමුඛතාව, `--sslmode` / `--no-tls` සහ `role@tenant` ඉලක්ක ස්වරූපකරණය.
- SQL ජනනය, කාලය විශ්ලේෂණය, JSON/CSV ස්වරූපකරණය සහ හැෂ් කොටුකරණ තර්කය.
- `pg/net` ශව්තකාරකය භාවිතයෙන් ගොඩනඟන ලද සැහැල්ලු mock PG Wire ප්‍රතිචාරකයක්: පැහැදිලි-පෙළ සහ SCRAM-SHA-256 සත්‍යාපනය, `shell -c`, `billing current`, `tenant create` DDL මුල් ස්වරූපයෙන්ම පරීක්ෂා කිරීම, සහ `42501` පාරාන්විත කිරීම.
- `sslmode=allow` පැහැදිලි-පෙළ `28000` විසින් ප්‍රතික්ෂේප කළ පසු නැවත සම්බන්ධ වී TLS වෙත අප්‍ග්‍රේඩ් කරයි; `hash_page` දෝෂයක් සිදු වූ පසුද සම්බන්ධතාව නැවත භාවිත කළ හැක.
- PD සහ PG අන්තස්ථාන අනුකරණය කර, ඔෆ්ලයින් හෝ අධික බර ඇති Store, අඩු Region සංඛ්‍යාව, අනිවාර්ය TLS ප්‍රතික්ෂේප වීම වැනි අවස්ථාවලදී `doctor` ශුන්‍ය නොවන පිටවීම් කේතයක් ආපසු දෙන බව සත්‍යාපනය කරයි.
