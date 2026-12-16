# AnyDB

AnyDB යනු සම්පූර්ණයෙන්ම Rust භාෂාවෙන් ලිවූ ව්‍යාප්තික, බහු-ප්‍රොටෝකෝල දත්ත සමුදායකි. [TiKV](https://github.com/tikv/tikv) යතුරු-අගය ගබඩාව සහ තාල්පය-මුක්ත කෝර-ප්‍රතිකේන්ද්‍රීය කාලසූචීකරණය මත ගොඩනැගූ මෙය, වර්තමානයේ ප්‍රධාන මාර්ගය ලෙස PostgreSQL (PG) සහ Valkey (Redis) සපයන අතර, පොදු සංවිධානය, කැටලොගය, ගනුදෙනු, දර්ශක සහ අපද්‍රව්‍ය-එකතරණ පදනම ද නිරන්තරයෙන් ශක්තිමත් කරයි. MariaDB (MySQL) සහ Oracle (IvorySQL) සඳහා ක්‍රියානුපේක්ෂණ සහ පරීක්ෂණ පවත්වා ගෙන යන නමුත්, ඒවා ඩිෆෝල්ට්ව අක්‍රිය කර මාර්ගෝපායට මාරු කර ඇත.

එය බහු ප්‍රොටෝකෝලයන් එකම ව්‍යාප්තික ගබඩා, බහු-ඉඩකඩ සහ මිනුම් පදනමක් යටතේ ඒකාබද්ධ කරන බැවින්, විවිධ එන්ජින සඳහා වෙනම ක්ලස්ටර් පවත්වාගෙන යාමේ අවශ්‍යතාව ඉවත් කරයි. එමෙන්ම, දස-ලක්ෂ පරිමාණය දක්වා සුමට ක්ෂිතිජ පරිමාණනයක් සහ ලක්ෂ ගණනක නිෂ්ක්‍රිය සම්බන්ධතා පැවැත්වීමට ද මෙයට හැකිය.

ස්වාධීන ප්‍රාථමික දත්ත සමුදායක් ලෙස ක්‍රියා කිරීමට අමතරව, AnyDB වර්තමාන PostgreSQL (PG) හෝ Valkey (Redis) ප්‍රාථමික දත්ත සමුදායක පිටපතක් ලෙස සෘජුවම සම්බන්ධ කළ හැකිය. එමඟින් දුරස්ථ පිටපත් සුරැකීම, කියවීමට පමණක් වූ විශ්ලේෂණ බර අවම කිරීම සහ ක්‍රමානුකූල සංක්‍රමණය සිදු කළ හැකිය. MariaDB සහ Oracle සඳහා ද එම හැකියාවන් මාර්ගෝපායේ පවතී.

## ප්‍රොටෝකෝල සහාය

PostgreSQL සහ Valkey ඩිෆෝල්ට්ව සේවාදායකයේ සක්‍රිය වන අතර, Cargo විශේෂාංග සංඥා භාවිතයෙන් තෝරාගෙන ඉවත් කළ හැකිය. MariaDB සහ Oracle ඩිෆෝල්ට් විශේෂාංග කට්ටලයට අයත් නොවන බැවින්, පැහැදිලිව සක්‍රිය කිරීම අවශ්‍ය වේ. සෑම ප්‍රොටෝකෝලයක්ම වෙනම වරායක් සවන්දෙන අතර, සැකසිය හැකි පූර්වපදයක් භාවිතයෙන් තමන්ගේම Keyspace වෙන් කරයි. එමඟින් එකම TiKV ක්ලස්ටරයක් කිසිදු අන්තරායකින් තොරව AnyDB උදාහරණ කිහිපයක් පැවැත්විය හැකිය.

| ප්‍රොටෝකෝලය | ඩිෆෝල්ට් වරාය | විශේෂාංග සංඥාව | ඩිෆෝල්ට් තත්ත්වය | අනුකූලතාව සහ පිටපත්කරණ පරාසය |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | සක්‍රිය | PostgreSQL 19 ප්‍රොටෝකෝලය සහ `pgoutput` හරහා ද්විමාර්ගී තාර්කික පිටපත්කරණය |
| Valkey(Redis) | `6379` | `valkey` | සක්‍රිය | Valkey 9.2 ප්‍රොටෝකෝලය (ඩිෆෝල්ට්ව RESP2, `HELLO 3` හරහා RESP3 වෙත අප්ග්‍රේඩ්), Lua 5.1/Function (ඩිෆෝල්ට්ව RESP2, `setresp(3)` හරහා RESP3 සක්‍රිය), සහ `PSYNC2`/AOF පිටපත්කරණය |
| MariaDB(MySQL) | `3306` | `mariadb` | අක්‍රිය, මාර්ගෝපායේ | MariaDB 11.8 ප්‍රොටෝකෝලය සහ ද්විමාර්ගී Binlog පිටපත්කරණය |
| Oracle(IvorySQL) | `1521` | `oracle` | අක්‍රිය, මාර්ගෝපායේ | [IvorySQL](https://github.com/IvorySQL/IvorySQL) මත පදනම් වූ අර්ථවිද්‍යාව, TNS ප්‍රොටෝකෝලය සහ තාර්කික වෙනස්කම් ප්‍රවාහ |

විවෘත මූලාශ්‍ර යෙදුම් සහ පරිපාලන මෙවලම් සමඟ මූලික ක්‍රියාවලි අනුකූලතාව ආවරණය කරන අගයෙන්-අගයට ප්‍රතිගමන පරීක්ෂණ [compat](https://atomgit.com/anydb/compat) තුළ ලබාගත හැකිය.

## පිටපත් සහ දුරස්ථ පිටපත් සුරැකීම

සෑම ප්‍රොටෝකෝලයකම දේශීය ප්‍රතිනිෂ්පාදන ප්‍රවාහය උරාගැනීමෙන්, AnyDB වෙත පවතින ප්‍රාථමික දත්ත සමුදා හෝ යෙදුම් කේතය වෙනස් නොකර, ප්‍රතිලිපිකයක් ලෙස දත්ත සමකරණය කළ හැකිය:

- දුරස්ථ ආපදා ප්‍රතිසාධන පිටපත්කරණය: දත්ත කේන්ද්‍ර හරහා ඉහළ ප්‍රාථමිකයකින් සිදුවන වෙනස්කම්වලට අදහස් කර, ඒවා එකම TiKV ක්ලස්ටරයක මධ්‍යස්ථව සුරකින්න.
- කියවීමට පමණක් සහ වාර්තාකරණ බර අවතැන් කිරීම: කියවීමට පමණක් වූ ව්‍යාපාරික ප්‍රශ්න, සංඛ්‍යානීය අපනයන සහ පිටපත්කරණ ආදාන කළමනාකරණය කරමින් මූලාශ්‍ර ප්‍රාථමිකය මත ඇති වන බර අඩු කරන්න.
- ද්විමාර්ගී පුනරාවර්තන වැළැක්වීම සහ අදියරෙන් අදියරට මාරුවීම: ප්‍රතිනිෂ්පාදන පුනරාවර්තන වැළැක්වීමට ගනුදෙනු මුල් හඳුනාගැනීම් භාවිත කරන්න; සංක්‍රමණය අතරතුර ද්වි-ලේඛන සංසන්දන සහ මාරුවීම් පරීක්ෂණ සඳහා සහාය සපයන්න.

## බහු-භාවිතකරණය සහ පාලනය

- සංවිධාන සහ දත්ත සමුදා වෙන්කිරීම: `u64` සංවිධාන හඳුනාගැනීම් සහ `u64` දත්ත සමුදා හඳුනාගැනීම් සඳහා සහාය සපයයි. නිෂ්ක්‍රිය සංවිධානයක් මෙටාදත්තවලින් KB 1ක් පමණක් පරිභෝජනය කරන අතර, වෙන්කරන ලද තැනුම්කරුවන් හෝ හිස් කලාප වෙන් නොකරයි.
- සම්බන්ධතා කාලසූචීකරණය සහ ජලහරණය: [hio](https://crates.io/crates/hio) භාවිතයෙන් කෝර්-ප්‍රතිබිම්බ සහ තාලා-රහිත ජාල සිදුවීම් චක්‍ර ක්‍රියාත්මක කරයි. නිෂ්ක්‍රිය සම්බන්ධතා තත්ත්වය ජලහරණය කර නවත්වා තැබීමෙන් මතකයේ අවම මට්ටම පාලනය තුළ තබාගත හැකිය.
- හතර-මට්ටම් කාලසීමා පාලනය: සංවිධාන, දත්ත සමුදා, පරිශීලක සහ සැසි මට්ටම්වලින් ලැබෙන කුඩාම ශුන්‍ය නොවන අගය කාලසීමා සීමාව ලෙස භාවිත කරන අතර, මන්දගාමී ප්‍රශ්න සහ දිගුකාලීන ගනුදෙනු සඳහා ඒකාකාර සීමා සපයයි.
- පරිභෝජන මිනුම සහ වියදම් වෙන්කිරීම: සංවිධාන, දත්ත සමුදා සහ පරිශීලක අනුව කියවීම් සහ ලේඛන, පරිගණන හා ගබඩා පරිභෝජනය පිළිබඳ සජීවී සංඛ්‍යාන සපයයි; එමඟින් බහු-සංවිධාන ගාස්තුකරණ පද්ධතියක් පහසුවෙන් ගොඩනඟාගත හැකිය.

## විශාල පරිමාණයේ පාත්‍ර සහ චීන වචන විභේදනය

- කෝටි ගණනක පාත්‍ර සඳහා ගබඩාව: Valkey (Redis) හි Hash, Set, ZSet, List, Stream සහ Bitmap පාත්‍ර සංස්කරණ-හඳුනාගත් උප-කී ලෙස බෙදා TiKV තුළ ගබඩා කරයි. විශාල පාත්‍ර සංස්කරණ මාරුවීම සහ අසමකාලීන පසුබිම් පිරිසිදු කිරීම මඟින් මකා දමන අතර, අවහිර කිරීමේ පෝලිම් සඳහා අවදි කිරීම් වෙනස්කම් ප්‍රවාහ සහ අන්තර්-කෝර් දැනුම්දීම් මඟින් පාලනය කෙරේ.
- චීන වචන විභේදනය සහ පූර්ණ-පෙළ සෙවීම: SQL පූර්ණ-පෙළ සෙවීම සහ Valkey Search යන දෙකම චීන වචන විභේදනය සඳහා [mcut](https://crates.io/crates/mcut) සහ වචන-රූප සාමාන්‍යකරණය සඳහා [lexf](https://crates.io/crates/lexf) භාවිත කර ප්‍රතිලෝම දර්ශක ගොඩනඟයි.

## මාර්ගෝපාය: MariaDB සහ Oracle

මෙම අදියරේ පරිශීලකයන්ට දිස්වන බෙදාහැරුම් පරාසය PostgreSQL, Valkey සහ පොදු පදනමයි. MariaDB සහ Oracle protocol, dialect, system-view, replication සහ compatibility suites පරිච්ඡේදනයේ සහ regression gate තුළ පවතින නමුත්, ඒවා ඩිෆෝල්ට් බෙදාහැරීමේ කොටසක් නොවේ:

- `app/srv` සහ `app/embed` හි ඩිෆෝල්ට් Cargo features අතර `pg`, `valkey`, `builtin_all` සහ `pg_abi` පමණක් ඇත; MariaDB හෝ Oracle ගොඩනැගීමට පැහැදිලිව `mariadb` හෝ `oracle` feature එකක් අවශ්‍ය වේ.
- Container සහ ප්‍රාදේශීය development configurations වල `mariadb.enabled` සහ `oracle.enabled` ඩිෆෝල්ට්ව `false` ලෙස සකසා ඇත; විශේෂ integration configurations මඟින් ඒවා නැවත සක්‍රිය කළ හැකිය.
- ඒවායේ task cards `issue/next/` යටතේ, compatibility suite, administration, replication, ecosystem applications සහ performance අනුව සමූහගත කර ඇත. වර්තමාන main line එක ඒවා සඳහා සමකාලීන lanes dispatch නොකරයි.
- `./test.sh` සහ `./sh/clippy.sh` දිගටම `--all-features` භාවිත කරන බැවින්, දෙමෙහෙයුම් සඳහා වූ පැරණි පරීක්ෂණ no-regression gate එකක් ලෙසම පවතින නමුත් වර්තමාන acceptance target එකක් නොවේ.

ඒවා නැවත සක්‍රිය කිරීමට PostgreSQL, Valkey සහ පොදු පදනමේ P0/P1 backlog එක අවසන් කිරීම, අවම වශයෙන් ප්‍රතිනිෂ්පාදනය කළ හැකි real-application acceptance path එකක් සැපයීම සහ ඒවා නැවත පොදු executor හෝ protocol paths භාර නොගන්නා බව තහවුරු කිරීම අවශ්‍ය වේ.

## මොඩියුල ව්‍යුහය

| Directory | වගකීම් |
| --- | --- |
| `core/` | Protocol-agnostic types, arithmetic coding, tuple serialization සහ vectorized expression evaluation |
| `codec/` | Binary encoding සහ code generation tools |
| `kv/` | TiKV gRPC transport layer, flow control, Keyspace handles සහ transaction coordination |
| `engine/` | Catalog metadata, AutoID, indexes, transactional storage, online DDL, partitioning සහ full-text search |
| `pg/` | PostgreSQL wire protocol, network ingress, SPI, logical replication සහ server |
| `sql/` | SQL parsing, optimizer, execution plan generation, system views, procedural languages සහ triggers |
| `plugin/` | Built-in extension plugins සහ PG C ABI compatibility adapters |
| `app/` | Embedded runtime, service daemon සහ command-line tools |
| `tests/` | Core compatibility evaluations සහ end-to-end validation test cases |

## Container මඟින් ඉක්මන් ආරම්භය

එක් ක්ලික් එකකින් demo cluster එකක් හෝ built-in console සහිත ප්‍රාදේශීය development environment එකක් ධාවනය කිරීමට standalone [AnyDB container deployment repository](https://github.com/anydb-run/docker) ක්ලෝන කරගන්න:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# අවම මූලික ක්ලස්ටරය (දත්ත ස්ථිරතාව ./data/pd සහ ./data/tikv හි සවි කර ඇත)
./up.js

# නැතහොත් රහස්පද රහිත pgAdmin 4 සහ phpMyAdmin කොන්සෝලය සහිත එක්-ක්ලික් දේශීය සංවර්දන පරිසරය ආරම්භ කරන්න
./dev.js
```

චීන ප්‍රධාන භූමියේ ජාල සඳහා, ඒ වෙනුවට AtomGit URL `https://atomgit.com/anydb/docker.git` භාවිතා කළ හැක; වින්යාස විකල්ප සහ පරාමිති පිළිබඳ වැඩිදුර තොරතුරු සඳහා [docker](https://atomgit.com/anydb/docker) බලන්න.

## ගොඩනැගීම සහ ක්‍රියාත්මක කිරීම

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

වින්යාස ගොනු [NestedText](https://nestedtext.org/) ආකෘතිය භාවිතා කරන අතර [serde_nt](https://crates.io/crates/serde_nt) මඟින් විශ්ලේෂණය කෙරේ:

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace නාමය.
- `auto_create_keyspace`: Keyspace එක නොමැති නම් PD හරහා එය ස්වයංක්‍රීයව නිර්මාණය කළ යුතු ද යන්න.
- `worker_core_cnt`: ශ්‍රමික කොර් සංඛ්‍යාව. CDC සහ GC සඳහා තවත් එක් යටිතල ව්‍යුහය කොරයක් ස්වයංක්‍රීයව වෙන් කරනු ලැබේ.
- `plain_listen`: සරල ටෙක්ස්ට් සේවා සඳහා සවිකර ඇති ලිශන් අඩ්‍රස්සය.
- `admin_listen`: පරිපාලන අතුරුමුහුණත සහ නිරීක්ෂණ මිනුම් අගයන් සඳහා සවිකර ඇති ලිශන් අඩ්‍රස්සය.
- `default_org_timeout`: නවයෙන් නිර්මාණය කළ සංවිධාන සඳහා මූලික කාලසීමා ආකෘතිය, මිලිතත්පර වලින් (`0` යනු සීමාවක් නැති බවින් අදහස් වේ).
- `tls_mode`: ප්‍රවාහන ආරක්ෂක ආකෘතිය; `disabled`, `allow`, සහ `require` සඳහා සහාය දක්වයි.
- `tikv.pd_endpoint_li`: PD නෝඩ් අඩ්‍රස්සවල කොමා වෙන් කළ ලැයිස්තුව.

කාර්යසාමර්ථතා ආතතිය පරීක්ෂා සහ සංසන්දනාත්මක ප්‍රතිඵල සඳහා [bench](https://atomgit.com/anydb/bench) බලන්න.
