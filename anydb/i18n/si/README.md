<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/si/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/si/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/si/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/si/mobile.24.svg" width="100%" alt="AnyDB බහු-ප්‍රොටෝකෝල ව්‍යාප්ත දත්ත සමුදාය අත්හදා බැලීමට ක්ලික් කරන්න" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB යනු Rust භාෂාවෙන් සම්පූර්ණයෙන් ලියන ලද බහු-ප්‍රොටෝකෝල දත්ත සමුදායක් වන අතර, එය ඒකාබද්ධ key-value ගබඩා අතුරුමුහුණතක්, තනි-කෝර් බෙදාගත් lock-free රන්ටයිම් එකක් සහ දේශීය ඉහළ-ඝනත්ව ගබඩා එන්ජිමක් මත පදනම්ව ගොඩනඟා ඇත.

එය බහු ප්‍රොටෝකෝල ඒකාබද්ධ ගබඩා එන්ජිමක්, බහු-හිමිකරු සහ භාවිත මිනුම් පදනමක් මත ඒකාබද්ධ කරන බැවින්, වෙනත් එන්ජින සඳහා වෙනම ඉන්ස්ටන්ස් පවත්වාගෙන යාම අවශ්‍ය නොවේ. සුමට ප්‍රසාරණය සහ මිලියන ගණනක් නිෂ්ක්‍රිය සම්බන්ධතා ජල-හිද්මනයෙන් සිරකිරීමට සහාය වේ.

ස්වාධීන ප්‍රධාන දත්ත සමුදායක් ලෙස ක්‍රියා කිරීමට අමතරව, AnyDB වර්තමාන PostgreSQL (PG) හෝ Valkey (Redis) ප්‍රධාන දත්ත සමුදායක පිටපතක් ලෙස සෘජුවම සවි කළ හැකිය; එය දුරස්ථ ආරක්ෂිත පිටපත්, කියවීමට පමණක් වූ විශ්ලේෂණ බර අවතැන් කිරීම සහ අනුක්‍රමික සංක්‍රමණ සඳහා භාවිත කළ හැකිය. MariaDB සහ Oracle සඳහා සමාන හැකියාවන් තවමත් මාර්ග සටහනේ පවතී.

## ප්‍රොටෝකෝල සහාය

PostgreSQL සහ Valkey සේවා-පැත්තේ ඩිෆෝල්ට්වයෙන් සක්‍රිය වන අතර, Cargo feature flags මඟින් අවශ්‍යතාව අනුව කපා හැරිය හැක. MariaDB සහ Oracle ඩිෆෝල්ට් feature set එකට අයත් නොවන බැවින් ඒවා පැහැදිලිව සක්‍රිය කළ යුතුය. සෑම ප්‍රොටෝකෝලයක්ම වෙනම port එකක් සවන්දර් කරන අතර, key-space prefix මඟින් එහි විශේෂ දත්ත පරාසය වෙන් කරයි. එමඟින් එකම ඉන්ස්ටන්සයක් එකිනෙකට බාධා නොකර වැඩ-ඉඩම් කිහිපයක් සත්කාරය කළ හැක.

- PostgreSQL (`pg`, ඩිෆෝල්ට්වයෙන් සක්‍රිය, ඩිෆෝල්ට් port `5432`): PostgreSQL 19 ප්‍රොටෝකෝලය සහ `pgoutput` මත පදනම් වූ ද්විමාර්ග තාර්කික පිටපත් කිරීම.
- Valkey (`valkey`, ඩිෆෝල්ට්වයෙන් සක්‍රිය, ඩිෆෝල්ට් port `6379`): Valkey 9.2 ප්‍රොටෝකෝලය (ඩිෆෝල්ට් RESP2, `HELLO 3` මඟින් RESP3 දක්වා upgrade කළ හැක), Lua 5.1/functions (ඩිෆෝල්ට් RESP2, `setresp(3)` මඟින් RESP3 සක්‍රිය කළ හැක) සහ `PSYNC2`/AOF පිටපත් කිරීම.
- MariaDB (`mariadb`, ඩිෆෝල්ට්වයෙන් අක්‍රිය, roadmap, ඩිෆෝල්ට් port `3306`): MariaDB 13.2 ප්‍රොටෝකෝලය සහ ද්විමාර්ග Binlog පිටපත් කිරීම.
- Oracle (`oracle`, ඩිෆෝල්ට්වයෙන් අක්‍රිය, roadmap, ඩිෆෝල්ට් port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) අර්ථවිද්‍යාව, TNS ප්‍රොටෝකෝලය සහ තාර්කික වෙනස්කම් ප්‍රවාහය.

මූලාශ්‍ර විවෘත යෙදුම් හා කළමනාකරණ මෙවලම්වල ප්‍රධාන කාර්ය ප්‍රවාහ සමඟ අනුකූලතාව ආවරණය කරන අන්ත-අන්ත ප්‍රතිපරීක්ෂණ, [compat](https://atomgit.com/anydb/compat) බලන්න.

## පිටපත් සහ දුරස්ථ ආරක්ෂිත පිටපත්

සෑම ප්‍රොටෝකෝලයකම මුල් පිටපත්කරණ ප්‍රවාහ භාරගැනීමෙන්, AnyDB වර්තමාන ප්‍රධාන දත්ත සමුදාය හෝ යෙදුම් කේතය වෙනස් නොකර පිටපතක් ලෙස දත්ත සමකරණය කළ හැකිය:

- දුරස්ථ disaster-recovery backup: දත්ත-කේන්ද්‍ර හරහා ඉහළ-පෙළ primary database එකේ වෙනස්කම් subscribe කර, ඒවා ඒකාබද්ධ key-value ගබඩාව තුළ ස්ථිරව ගබඩා කරයි.
- කියවීමට පමණක් වූ හා වාර්තා බර අවතැන් කිරීම: කියවීමට පමණක් වූ ව්‍යාපාරික ප්‍රශ්න, සංඛ්‍යාන අපනයන සහ ආරක්ෂිත පිටපත් ලබාගැනීම් සැලකිල්ලට ගෙන, මූල ප්‍රධාන සමුදායේ බර අඩු කිරීම.
- ද්විමාර්ග වෘත්ත ප්‍රතිරෝධය සහ අදියරෙන් අදියරට මාරුවීම: ගනුදෙනු මූලාශ්‍ර හඳුනාගැනීම් භාවිතයෙන් පිටපත්කරණ වෘත්ත වැළැක්වීම, සංක්‍රමණ කාලයේ ද්වි-ලේඛන සංසන්දනය සහ මාරු පරීක්ෂණ සහාය කිරීම.

## බහු-වාසස්ථාන සහ පාලනය

- සංවිධාන සහ database isolation: `u64` සංවිධාන identifier සහ `u64` database identifier සඳහා සහාය වේ. නිෂ්ක්‍රිය සංවිධාන metadata KB 1ක් පමණක් වැය කරන අතර, විශේෂ thread හෝ empty regions වෙන් නොකරයි.
- සම්බන්ධතා කාලසටහන සහ තත්ත්ව ජලහරණය: [hio](https://crates.io/crates/hio) භාවිතයෙන් සෑම කොරයකටම බැඳීම සහ තාල්ප නොමැති ජාල සිදුවීම් චක්‍ර සාක්ෂාත් කිරීම. නිෂ්ක්‍රිය සම්බන්ධතා තත්ත්වය ජලහරණය කර නැවතුමට තැබිය හැකි බැවින්, මතක පාදක මට්ටම සාධාරණ පරාසයක තබාගත හැකිය.
- මට්ටම් හතරක කාලසීමා කළමනාකරණය: සංවිධාන, දත්ත සමුදා, පරිශීලක සහ සැසි මට්ටම්වලින් කුඩාම �
- පරිබාහූ මිනුම සහ වියදම් බෙදාහැරීම: සංවිධාන, දත්ත සමුදාය සහ පරිශීලකයන් අනුව කියවීම්/ලිවීම්, ගණනය කිරීම් සහ ගබඩා පරිබාහූ මිනුම් සැබෑ කාලයේ සංඛ්‍යාගත කර, බහු-සංවිධාන ගාස්තුකරණ පද්ධති ගොඩනැගීමට පහසුකම් සලසයි.

## අතිවිශාල පරිමාණයේ කොන්ටේනර් සහ චීන වචන විභේදනය

- අතීය-පරිමා container storage: Valkey (Redis) තුළ ඇති Hash, Set, ZSet, List, Stream සහ Bitmap containers versioned sub-keys ලෙස split කර key-value ගබඩාවට ගබඩා කෙරේ. විශාල containers version switching සහ async background cleanup ඒකාබද්ධ කර ඉවත් කරන අතර, blocking queue wake-up වෙනස්කම් ප්‍රවාහය සහ inter-core notifications මඟින් drive කරයි.
- චීන වචන විභේදනය සහ සම්පූර්ණ-පාඨ සෙවීම: SQL සම්පූර්ණ-පාඨ සෙවීම සහ Valkey Search යන දෙකම චීන වචන විභේදනය සඳහා [mcut](https://crates.io/crates/mcut) භාවිත කරන අතර, ඉවෘත්ත දර්ශක ගොඩනැගීම සඳහා [lexf](https://crates.io/crates/lexf) භාවිතයෙන් වචන ආකාර සමානීකරණය කෙරේ.

## මාර්ග සටහන: MariaDB සහ Oracle

මෙම අදියරේ පරිශීලකයන්ට සැපයෙන පරාසයට PostgreSQL, Valkey සහ පොදු මූලික සංරචක ඇතුළත් වේ. MariaDB සහ Oracle ප්‍රොටෝකෝල, උපභාෂා, පද්ධති දෘෂ්‍ය, ප්‍රතිවලිත කිරීම සහ අනුකූලතා කට්ටල තවමත් කේත ගබඩාවේ සහ ප්‍රතිවලිත පරීක්ෂණ සීමාවන් තුළ තබාගෙන ඇති නමුත්, පෙරනිමි නිකුතුවට ඇතුළත් නොවේ:

- `app/srv` සහ `app/embed` සඳහා පෙරනිමි Cargo විශේෂාංග අතර `pg`, `valkey`, `builtin_all` සහ `pg_abi` පමණක් ඇතුළත් වේ; MariaDB හෝ Oracle ගොඩනැගීමට `mariadb` හෝ `oracle` විශේෂාංග පැහැදිලිව සක්‍රිය කළ යුතුය.
- කොන්ටේනර් සහ ප්‍රාදේශීය සංවර්ධන වින්‍යාස පෙරනිමියෙන් `mariadb.enabled` සහ `oracle.enabled` `false` ලෙස සකසයි; විශේෂිත ඒකාබද්ධ වින්‍යාස මඟින් ඒවා නැවත සක්‍රිය කළ හැකිය.
- අදාළ කාර්ය කාඩ්පත් `issue/next/` නිෂ්පාදන පෙට්ටිය තුළ පිහිටා ඇති අතර, අනුකූලතා කට්ටල, කළමනාකරණය, ප්‍රතිවලිත කිරීම, පරිසර පද්ධති යෙදුම් සහ කාර්යසාධනය වැනි කාණ්ඩ අනුව සමූහගත කර ඇත. වත්මන් ප්‍රධාන ශාඛාවේ ඒවා සඳහා සමාන්තර සංවර්ධන නාලිකා තවමත් වෙන් කර නැත.
- `./test.sh` සහ `./sh/clippy.sh` තවමත් `--all-features` භාවිත කරන බැවින්, එන්ජිම් දෙකට අදාළ වත්මන් පරීක්ෂණ ප්‍රතිවලිත පරීක්ෂණ සීමාවන් ලෙසම පවතින අතර, වර්තමාන පිළිගැනීමේ ඉලක්ක නොවේ.

ඒවා නැවත සක්‍රිය කිරීමට පෙර PostgreSQL, Valkey සහ පොදු මූලික සංරචකවල P0/P1 පැටවුණු කාර්යයන් අවසන් කර, නැවත නිෂ්පාදනය කළ හැකි සැබෑ යෙදුම් පිළිගැනීමේ මාර්ගයක් අවම වශයෙන් සපයා, ඒවා නැවත පොදු ක්‍රියාකාරී යන්ත්‍ර හෝ ප්‍රොටෝකෝල මාර්ග භාවිත නොකරන බව තහවුරු කළ යුතුය.

## මොඩියුල ව්‍යුහය

- `core/`: ප්‍රොටෝකෝලයෙන් ස්වාධීන මූලික types, arithmetic encoding, tuple serialization, full-text මූලික ව්‍යුහ සහ vectorized expression evaluation.
- `net/`: ප්‍රොටෝකෝල හරහා පොදු network primitives සහ listener assembly.
- `kv/`: ඒකාබද්ධ storage interface (`spi`), compact formats, දේශීය LSM engine, MVCC transactions, sharding/routing, RPC සහ async compression.
- `engine/`: directory metadata, AutoID, indexes, transaction storage, online DDL, partitioning, full-text search, organization directory, usage metering සහ change capture.
- `sql/`: SQL dialects, IR (intermediate representation), plan optimization, executor, virtual machine සහ triggers.
- `db/pg/`: PostgreSQL protocol, parsing, binding, network access, engine, system views සහ logical replication.
- `db/valkey/`: Valkey protocol, storage, server, replication, queues, Lua, JSON සහ search.
- `db/mariadb/`, `db/oracle/`: roadmap-හි ඇති MariaDB සහ Oracle protocols සහ implementations.
- `plugin/`: built-in extension plugins සහ PG C ABI-compatible adapters.
- `app/`: embedded runtime, service daemon, management interface සහ command-line tools.
- `dev/`: test stubs සහ development helper runtime.
- `tests/`: core compatibility evaluation සහ end-to-end verification test cases.

## කොන්ටේනර් භාවිතයෙන් ඉක්මන් ආරම්භය

[AnyDB container deployment repo](https://github.com/anydb-run/docker) එකෙන් ස්වාධීන clone ගෙන, single-click වලින් local single-node හෝ built-in console සහිත dev environment එකක් start කළ හැක:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# අවම තනි-නෝඩ් සේවාව (දත්ත ස්ථිරව ./data/anydb වෙත mount කෙරේ)
./up.js

# නැතහොත් password-free pgAdmin 4, phpMyAdmin සහ DbGate console ඇතුළත් one-click local dev environment මඟින් start කරන්න
./dev.js
```

චීන මහා ඛණ්ඩයේ ජාල සඳහා, AtomGit ලිපිනය වන `https://atomgit.com/anydb/docker.git` භාවිතා කළ හැකිය; වින්‍යාස විකල්ප සහ පරාමිති පිළිබඳ වැඩිදුර තොරතුරු සඳහා [docker](https://atomgit.com/anydb/docker) බලන්න.

## ගොඩනැගීම සහ ඉදිරි-ගෙන-යාම

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### පරීක්ෂණ ක්‍රියාත්මක කිරීම

භාණ්ඩාගාරයේ මූල ඩිරෙක්ටරියේ `./test.sh` ක්‍රියාත්මක කරන්න; සියලුම විශේෂාංග සක්‍රීය කර සාමාන්‍ය පරීක්ෂණ ක්‍රියාත්මක කර අපසු සාරාංශ කරයි. සංවර්ධනයේදී `-p` භාවිතයෙන් පැකේජයත් `--test` භාවිතයෙන් පරීක්ෂණ කණ්ඩායමත් තෝරාගෙන, අදාළ නොවන පරීක්ෂණ සංකලනය වළකින්න. අවසානයේ අවස්ථා නාමයේ කොටසක් එකතු කළ හැකිය.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey හි අවසර, විධි, ජාල, පයිප්ලයින් සහ ගබඩා අවස්ථා පිළිවෙළින් `access`、`command`、`network`、`pipeline` සහ `storage` යටතේ පිහිටයි. නව අවස්ථා අදාළ ඩිරෙක්ටරියට ඇතුළත් කර `main.rs` හි මොඩියුලය ලියාපදිංචි කරන්න. ස්වාධීන සමස්ත වෙන්කරන්නෙකු අවශ්‍ය පරීක්ෂණ වෙනම සංකලනය කරන්න.

කළමනාකරණ අතුරුමුහුණතට ස්වාධීන කාර්ය ප්‍රදේශයක් ඇත; ප්‍රාදේශීය අවසර සහ පරිභෝජන කියවීම්-ලිවීම් පරීක්ෂා කිරීමට `./app/admin/test.sh` ක්‍රියාත්මක කරන්න. `--all` එකතු කළ විට සැබෑ දත්ත සමුදා, ගණනය කිරීමේ කණ්ඩායම් සහ මිනුම් ක්‍රියාවලිද එකවර සත්‍යාපනය කළ හැක, නමුත් මුලින්ම `anydbd` ගොඩනැගිය යුතුය.

### වින්‍යාසය

වින්‍යාස ගොනුව [NestedText](https://nestedtext.org/) ආකෘතිය භාවිතා කරන අතර [serde_nt](https://crates.io/crates/serde_nt) මඟින් විශ්ලේෂණය කෙරේ:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: සෑම engine එකක්ම share කරන key-space prefix.
- `node_id`: globally unique node අංකය.
- `auto_create_keyspace`: key-space නොපවතී නම් එය auto-create කළ යුතුද යන්න.
- `worker_core_cnt`: ක්‍රියාකාරී කෝර් සංඛ්‍යාව. පද්ධතිය CDC සහ GC සඳහා අමතර යටිතල පහසුකම් කෝරයක් ස්වයංක්‍රීයව වෙන් කරයි.
- `admin_listen`: කළමනාකරණ අතුරුමුහුණත සහ නිරීක්ෂණ මිනුම් සඳහා සවන් දෙනා ලිපිනය.
- `default_org_timeout`: නව සංවිධානයක් සඳහා ඉතිරි වේලාවේ උදාහරණය; ඒකකය මිලිතත්පර වේ (`0` යනු සීමාවක් නොමැති බවයි).
- `tls_mode`: ප්‍රවාහන ආරක්ෂණ ආකෘතිය; `disabled`、`allow` සහ `require` සඳහා සහාය දක්වයි. අවසන් දෙක සඳහා `tls_cert` සහ `tls_key` යන දෙකම වින්‍යාස කළ යුතුය.
- `pg`、`mariadb`、`oracle`、`valkey`: එන්ජින් සෑම එකක් සඳහාම ස්වාධීන වින්‍යාස කොටසක්; `enabled` සවන් දෙනා සක්‍රීය/අක්‍රීය පාලනය කරන අතර `plain_listen` පැහැදිලි පෙළ සවන් දෙනා ලිපිනය වින්‍යාස කරයි.
- `valkey.inline_value_max_byte`: අගය අන්තර්ගතව සංරක්ෂණය කළ හැකි උපරිම බයිට් සංඛ්‍යාව; මෙය ඉක්මවූ විට කොටස් මාර්ගයට මාරු වේ.

## පූර්ව-සංකේතන නිකුත් කිරීම සහ බහු-ප්ලැට්ෆෝම් ගොඩනැගීම

`pg-v*` ලේබලයක් සෑම පුෂ් කිරීමකදීම, වර්ක්ෆ්ලෝ Linux කොන්ටේනරයක Linux, macOS සහ Windows (MSVC) යන ඉලක්ක හය සඳහා නිකුත් කිරීමේ පැකේජ (`anydb.pg-<os>-<arch>.tar.zst` සහ `SHA256SUMS.txt`) සමකාලීනව ගොඩනඟා, GitHub Releases වෙත නිකුත් කරයි.

ස්ථානීය පූර්ව-පරීක්ෂණ ගොඩනැගීම, සත්‍යාපනය සහ එක්-ක්ලික් නිකුත් කිරීමේ ක්‍රියාවලිය:

```bash
# ස්ථානීය Docker භාවිතයෙන් සියලු ඉලක්ක සඳහා ක්‍රොස්-සංකේතනය සහ සත්‍යාපනය කිරීම (පෙරනිමියෙන් ci/env/local.env ඉමේජ් මූලාශ්‍රය භාවිත කරයි)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# පූර්ව-පෙනුම හෝ එක්-ක්ලික් නිකුත් කිරීම ක්‍රියාත්මක කිරීම (VERSION යාවත්කාලීන කිරීම, කොමිට් කිරීම, ලේබලයක් තැබීම සහ SSH හරහා GitHub වෙත පුෂ් කිරීම)
./dist.js --dry-run
./dist.js
```

ස්තරගත පරිසර විචල්‍ය (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), නියමිත ඉමේජ් යාවත්කාලීන කිරීම් සහ වර්ක්ෆ්ලෝ ස්ක්‍රිප්ට් පිළිබඳ විස්තර සඳහා [බහු-ප්ලැට්ෆෝම් නිකුත් කිරීම සහ නිරන්තර ඒකාබද්ධ කිරීම](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) බලන්න.

කාර්යසාධන පීඩන පරීක්ෂණ සහ සංසන්දන ප්‍රතිඵල පිළිබඳ වැඩිදුර තොරතුරු සඳහා [bench](https://atomgit.com/anydb/bench) බලන්න.
