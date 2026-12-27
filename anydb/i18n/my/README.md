<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/my/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/my/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/my/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/my/mobile.24.svg" width="100%" alt="AnyDB မျိုးစုံပရိုတိုက် ဖြန့်ဝေထားသော ဒေတာဘေ့စ်ကို စမ်းသုံးရန် နှိပ်ပါ" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB သည် Rust ဖြင့်သာ ရေးသားထားသော မျိုးစုံပရိုတိုက် ဒေတာဘေ့စ်ဖြစ်ပြီး၊ ပေါင်းစည်း Key-Value Storage Interface၊ Single-Core Shared Lock-Free Runtime နှင့် Local High-Density Storage Engine တို့အပေါ် အခြေခံတည်ဆောက်ထားသည်။

၎င်းသည် ပရိုတိုက်အမျိုးမျိုးကို Unified Storage Engine၊ Multi-Tenant နှင့် Usage Metering အခြေခံတစ်ခုတည်းအပေါ် ပေါင်းစပ်ထားသဖြင့် Engine တစ်ခုစီအတွက် သီးခြား Instance များကို ထိန်းသိမ်းစရာမလိုပေ။ Smooth Scaling နှင့် Idle Connection သန်းပေါင်းများစွာကို Dehydrate Suspend လုပ်နိုင်စွမ်းကို ပံ့ပိုးသည်။

Standalone primary database အနေဖြင့် လည်ပတ်သည့်အပြင် AnyDB ကို existing PostgreSQL (PG) သို့မဟုတ် Valkey (Redis) primary database များ၏ replica အဖြစ် တိုက်ရိုက် mount လုပ်နိုင်ပြီး remote backup၊ read-only analytics offloading နှင့် incremental migration အတွက် အသုံးပြုနိုင်ပါသည်။ MariaDB နှင့် Oracle ၏ အလားတူ လုပ်ဆောင်ချက်များသည် roadmap တွင် ယခုအခိုက်အရင်း မှာ ရှိနေသေးပါသည်။

## Protocol Support

PostgreSQL နှင့် Valkey တို့ကို Server-Side တွင် Default Enable လုပ်ထားပြီး Cargo Feature Flag များဖြင့် လိုအပ်သလို ဖြတ်တောက်နိုင်သည်။ MariaDB နှင့် Oracle တို့မှာ Default Feature Set တွင် မပါဝင်သဖြင့် Explicit Enable လုပ်ရမည်။ ပရိုတိုက်တစ်ခုစီသည် သီးခြား Port တစ်ခုစီကို Listen လုပ်ပြီး Key Space Prefix များဖြင့် ၎င်းတို့၏ သီးသန့် Data Region ကို သီးခြားထားသဖြင့် Instance တစ်ခုတည်းတွင် Workspace အများအပြားကို အပြန်အလှန် မထိခိုက်ဘဲ Host လုပ်နိုင်သည်။

- PostgreSQL（`pg`၊ Default Enable၊ Default Port `5432`）：PostgreSQL 19 Protocol နှင့် `pgoutput` အပေါ်အခြေခံသော Bidirectional Logical Replication။
- Valkey（`valkey`၊ Default Enable၊ Default Port `6379`）：Valkey 9.2 Protocol（Default RESP2၊ `HELLO 3` ဖြင့် RESP3 သို့ Upgrade）、Lua 5.1/Function（Default RESP2၊ `setresp(3)` ဖင့် RESP3 Enable）နှင့် `PSYNC2`/AOF Replication။
- MariaDB（`mariadb`၊ Default Disable၊ Roadmap၊ Default Port `3306`）：MariaDB 13.2 Protocol နှင့် Bidirectional Binlog Replication။
- Oracle（`oracle`၊ Default Disable၊ Roadmap၊ Default Port `1521`）：[IvorySQL](https://github.com/IvorySQL/IvorySQL) ၏ Semantics၊ TNS Protocol နှင့် Logical Change Stream အပေါ် အခြေခံသည်။

Open-source applications နှင့် management tools ၏ core workflow compatibility ကို ဖုံးကွယ်ထားသော end-to-end regression tests, အသေးစိတ် [compat](https://atomgit.com/anydb/compat) ကို ကြည့်ပါ။

## Replica နှင့် Remote Backup

Protocol တစ်ခုတစ်ခု၏ native replication stream များကို ingest လုပ်ခြင်းဖြင့် AnyDB သည် replica mode ဖင့် data ကို sync လုပ်နိုင်ပြီး existing primary database သို့မဟုတ် application code များကို ပြင်ဆင်ရန် မလိုအပ်ပါ -

- Remote Disaster Recovery Backup：Data Center များကို ဖြတ်သန်းသော Upstream Primary Database ၏ Change များကို Subscribe လုပ်ပြီး Unified Key-Value Storage တွင် Persist လုပ်သည်။
- Read-only နှင့် reporting workload offloading - Read-only business queries၊ statistics export နှင့် backup pulls ကို handle လုပ်ပြီး source primary ၏ load ကို လျှော့လှျော့သည်။
- Bidirectional loop prevention နှင့် phased cutover - Transaction source identifiers ဖင့် replication loops ကို ရှောင်ကြဉ်ပြီး migration ကြားတွင် dual-write comparison နှင့် cutover drills ကို ပံ့ပိုးသည်။

## မှူလ်တီနန့်နှင့် အုပ်ချုပ်ရေး

- Organization နှင့် Database Isolation：`u64` Organization ID နှင့် `u64` Database ID များကို ပံ့ပိုးသည်။ Idle Organization တစ်ခုစီသည် Metadata 1 KB ခန့်သာ သုံးစွဲပြီး Dedicated Thread သို့မဟုတ် Free Area များကို မအပ်ပေးပေ။
- Connection scheduling နှင့် state dehydration - [hio](https://crates.io/crates/hio) ဖင့် per-core binding နှင့် lock-free network event loop များကို implement လုပ်နိုင်သည်။ Idle connection states များကို dehydrate လုပ်ပြီး suspend လုပ်ကာ memory baseline ကို reasonable range အတွင်း ထိန်းသိမ်းနိုင်သည်။
- Four-level timeout governance - Organization, database, user နှင့် session layer များထဲမှ အငယ်ဆုံး non-zero value ကို timeout upper bound အဖြစ် take လုပ်ပြီး slow queries နှင့် long transactions တွင် unified constraint များကို apply လုပ်သည်။
- Usage metering နှင့် cost allocation - Organization, database နှင့် user အလိုက် read/write, compute နှင့် storage usage များကို real-time တွက်ချက်ပြီး multi-organization billing systems များကို build လုပ်ရန် အကူအညီ ပြုလေ့လာသည်။

## Ultra-large-scale Containers နှင့် Chinese Word Segmentation

- Hundred-Millions-Level Container Storage：Valkey (Redis) ထဲရှိ Hash၊ Set၊ ZSet၊ List၊ Stream နှင့် Bitmap Container များကို Version ပါသော Sub-Key များအဖြစ် ခွဲထုတ်ပြီး Key-Value Storage ထဲသို့ သိမ်းဆည်းသည်။ Large Container များကို Version Switch နှင့် Async Background Cleanup ပေါင်းစပ်၍ ဖျက်သိမ်းပြီး Blocking Queue များကို Wake Up လုပ်ခြင်းမှာ Change Stream နှင့် Inter-Core Notification တို့ဖြင့် မောင်းနှင်သည်။
- Chinese word segmentation နှင့် full-text search - SQL full-text search နှင့် Valkey Search သင်တူညီစွာ [mcut](https://crates.io/crates/mcut) ဖင့် Chinese word segmentation ပြုလုပ်ပြီး [lexf](https://crates.io/crates/lexf) ဖင့် word normalization ပြုလုပ်ကာ inverted index များကို build လုပ်သည်။

## Roadmap - MariaDB နှင့် Oracle

ဤ stage တွင် user-facing delivery scope သည် PostgreSQL, Valkey နှင့် shared foundation components များကို ပါဝင်သည်။ MariaDB နှင့် Oracle ၏ protocols, dialects, system views, replication နှင့် compatibility suites များသည် codebase နှင့် regression test gates တွင် မှန်ကန်စွာ ထားရှိနေဆဲဖြစ်ပြီး default release များတွင် မပါဝင်ပါ -

- `app/srv` နှင့် `app/embed` ၏ default Cargo features များသည် `pg`, `valkey`, `builtin_all` နှင့် `pg_abi` များသာ ပါဝင်ပြီး MariaDB သို့မဟုတ် Oracle ကို build လုပ်ရန် `mariadb` သို့မဟုတ် `oracle` feature များကို explicit ဖင့် enable လုပ်ရပါမည်။
- Container နှင့် local development configurations များသည် `mariadb.enabled` နှင့် `oracle.enabled` ကို default ဖင့် `false` အဖြစ် set လုပ်ထားပြီး dedicated integration configurations များဖြင့် ၎င်းတို့ကို re-enable လုပ်နိုင်ပါသည်။
- Associated task cards များသည် `issue/next/` directory တွင် ရှိပြီး compatibility suites, management, replication, ecosystem applications နှင့် performance စသည်တို့ အမျိုးအစားဖြင့် group လုပ်ထားသည်။ Current mainline တွင် ၎င်းတို့အတွက် parallel development channels များကို မ assign ထားသေးပါ။
- `./test.sh` နှင့် `./sh/clippy.sh` သည် `--all-features` ကို ဆက်လက်အသုံးပြုနေသဖြင့် engine နှစ်ခုအတွက် existing test များသည် regression test gates အဖြစ် ဆက်လက်ရှိနေပြီး current acceptance targets မဟုတ်ပါ။

၎င်းတို့ကို re-enable လုပ်ရန် အရင်သတူ PostgreSQL, Valkey နှင့် shared foundation components များ၏ P0/P1 backlog tasks များကို ပြီးစီးစေရန်၊ reproducible real application acceptance path အနည်းဆုံး တစ်ခုကို provide လုပ်ရန်၊ နှင့် shared executor သို့မဟုတ် protocol paths များကို ပြန်လည် occupy မလုပ်ကြောင်း confirm လုပ်ရပါမည်။

## Module Structure

- `core/`：Protocol-Independent Basic Types၊ Arithmetic Encoding၊ Tuple Serialization၊ Full-Text Base Structure နှင့် Vectorized Expression Evaluation။
- `net/`：Protocol အားလုံးတွင် အသုံးပြုသော Network Primitive များနှင့် Listener Assembly။
- `kv/`：Unified Storage Interface（`spi`）、Compact Format၊ Local LSM Engine၊ MVCC Transaction၊ Sharding Routing၊ RPC နှင့် Async Compression။
- `engine/`：Directory Metadata၊ AutoID၊ Index၊ Transaction Storage၊ Online DDL၊ Partition၊ Full-Text Search၊ Organization Directory၊ Usage Metering နှင့် Change Capture။
- `sql/`：SQL Dialect များ၊ Intermediate Representation၊ Plan Optimization၊ Executor၊ Virtual Machine နှင့် Trigger များ။
- `db/pg/`：PostgreSQL Protocol၊ Parsing၊ Binding၊ Network Access၊ Engine၊ System Views နှင့် Logical Replication။
- `db/valkey/`：Valkey Protocol၊ Storage၊ Server၊ Replication၊ Queue၊ Lua၊ JSON နှင့် Search။
- `db/mariadb/`၊ `db/oracle/`：Roadmap တွင်ပါဝင်သော MariaDB နှင့် Oracle Protocol များနှင့် Implementation များ။
- `plugin/`：Built-in Extension Plugins နှင့် PG C ABI-Compatible Adapters။
- `app/`：Embedded Runtime၊ Service Daemon၊ Management Interface နှင့် Command-Line Tools။
- `dev/`：Test Stubs နှင့် Development Helper Runtime။
- `tests/`：Core Compatibility Assessments နှင့် End-to-End Validation Test Cases။

## Container သုံးပြီးအမြန်စတင်နည်း

သီးခြား [AnyDB Container Deployment Repository](https://github.com/anydb-run/docker) ကို Clone လုပ်ခြင်းဖြင့် Local Single-Node သို့မဟုတ် Built-in Console ပါသော Development Environment ကို တစ်ချက်နှိပ်၍ စတင်နိုင်သည်-

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# အနည်းဆုံး Single-Node Service（ဒေတာ Persistent Mount ကို ./data/anydb သို့ လုပ်ပါ）
./up.js

# သို့မဟုတ် တစ်ချက်နှိပ် Local Development Environment ဖြင့် စတင်နိုင်ပြီး ၎င်းတွင် Password မလိုသော pgAdmin 4၊ phpMyAdmin နှင့် DbGate Console များ ပါဝင်သည်
./dev.js
```

China mainland network များအတွက် AtomGit address `https://atomgit.com/anydb/docker.git` ကိုအစားသုံးနိုင်ပါတယ်။ Configuration options နှင့် parameters အကြောင်းအသေးစိတ်များကို [docker](https://atomgit.com/anydb/docker) ထဲကြည့်ရှုပါ။

## တည်ဆောက်ပြီး အလုပ်လုပ်ခြင်း

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Test များ run လုပ်ခြင်း

Repository root directory မှာ `./test.sh` ကို run လုပ်ရင် features အပြည့် activate လုပ်ကာ conventional tests အားလုံး run လုပ်ပြီး failed item များကို summary လုပ်ပါတယ်။ Development တစ်လျှောက် `-p` နဲ့ package select၊ `--test` နဲ့ test group select လုပ်ပြီး unrelated tests compile မလုပ်ဘဲရှောင်နိုင်ပါတယ်။ နောက်ဆုံးမှာ test case name fragment ထည့်လို့ရပါတယ်။

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey ရဲ့ permission၊ command၊ network၊ pipeline နှင့် storage test cases များကို `access`၊ `command`၊ `network`၊ `pipeline` နှင့် `storage` တွေအောက်မှာခွဲထားပါတယ်။ New test cases များကို corresponding directory ထဲထည့်ပြီး `main.rs` မှာ module register လုပ်ပါ။ Standalone global allocator လိုအပ်တဲ့ test များကို separately compile လုပ်ရပါမယ်။

Admin interface မှာ independent workspace ပါပြီး `./app/admin/test.sh` run လုပ်ရင် local permissions နှင့် usage read/write များကို check လုပ်နိုင်ပါတယ်။ `--all` ထည့်ရင် real database opening၊ computation group နှင့် metering workflow တွေကိုလည်း verify လုပ်နိုင်ပြီး `anydbd` ကိုရှင်က build လုပ်ထားဖို့လိုပါတယ်။

### Configuration

Configuration file ကို [NestedText](https://nestedtext.org/) format နဲ့ရေးပြီး [serde_nt](https://crates.io/crates/serde_nt) နဲ့ parse လုပ်ပါတယ်:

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

- `keyspace_prefix`：Engine အားလုံး အတူတကွ အသုံးပြုသော Key Space Prefix။
- `node_id`：Global တစ်ခုတည်းသော Node ID။
- `auto_create_keyspace`：Key Space မရှိပါက Auto Create လုပ်မည်/မလုပ်မည်။
- `worker_core_cnt` - Worker core count။ System က CDC နှင့် GC အတွက် infrastructure core တစ်ခုကို automatically extra allocate လုပ်ပါတယ်။
- `admin_listen` - Admin interface နှင့် monitoring metrics အတွက် listen address။
- `default_org_timeout` - အသစ် create လုပ်တဲ့ organization အတွက် default timeout template၊ millisecond ယူနစ်နဲ့ (`0` မှာ unlimited ဆိုလိုတာ)။
- `tls_mode` - Transport security mode; `disabled`၊ `allow`၊ `require` များကို support လုပ်ပြီး နောက်နှစ်ခုအတွက် `tls_cert` နှင့် `tls_key` တွေကိုလည်း config လုပ်ထားဖို့လိုပါတယ်။
- `pg`၊ `mariadb`၊ `oracle`၊ `valkey` - Engine တစ်ခုချင်းစီအတွက် independent configuration section၊ `enabled` က listen switch ကို control လုပ်ပြီး `plain_listen` က plaintext listen address ကို config လုပ်ပါတယ်။
- `valkey.inline_value_max_byte` - Value inline storage limit၊ limit ကျော်ရင် chunked path ကိုသွားပါတယ်။

## ကြိုတင်ဖြန့်ချိမှုနှင့် ပလက်ဖောင်းစုံ တည်ဆောက်မှု

`pg-v*` tag ကို push တိုင်းတိုင်း workflow သည် Linux container ထဲတွင် Linux, macOS, Windows (MSVC) အတွက် release package ခြစ်ခုလုံး (`anydb.pg-<os>-<arch>.tar.zst` နှင့် `SHA256SUMS.txt`) ကို တစ်ပြိုင်နက်တည်း build လုပ်ပြီး GitHub Releases သို့ ဖြန့်ချိသည်။

ဒေသတွင်း ကြိုတင်စမ်းသပ် build၊ စစ်ဆေးမှုနှင့် တစ်ချက်တည်းဖြင့် ဖြန့်ချိမှု လုပ်ငန်းစဉ်:

```bash
# ဒေသတွင်း Docker ဖြင့် cross-compile လုပ်ကာ ပစ်မှတ်အားလုံးကို စစ်ဆေးပါ (ပုံမှန်အားဖြင့် ci/env/local.env မှ mirror source ကို အသုံးပြုသည်)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# တစ်ချက်တည်းဖြင့် ဖြန့်ချိမှုကို ကြိုတင်ကြည့်ရှုခြင်း သို့မဟုတ် အကောင်အထည်ဖော်ခြင်း (VERSION ကို update, commit, tag တင်ပြီး SSH မှတစ်ဆင့် GitHub သို့ push လုပ်သည်)
./dist.js --dry-run
./dist.js
```

အလွှာခွဲ environment variables (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`)၊ အချိန်သတ်မှတ် mirror update များနှင့် workflow script ရှင်းလင်းချက်များကို [ပလက်ဖောင်းစုံဖြန့်ချိမှုနှင့် ဆက်တိုက်ပေါင်းစပ်ခြင်း](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) တွင် ကြည့်ပါ။

Performance stress test နှင့် comparison results အကြောင်း [bench](https://atomgit.com/anydb/bench) ကိုကြည့်ရှုပါ။
