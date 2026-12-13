# AnyDB

AnyDB သည် Rust သက်သက်ဖြင့် ရေးသားထားသော distributed multi-protocol database ဖြစ်ပြီး [TiKV](https://github.com/tikv/tikv) key-value storage နှင့် core တစ်ခုလျှင် lock-free scheduling ပေါ်တွင် တည်ဆောက်ထားသည်။ PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) နှင့် Valkey(Redis) protocol လေးမျိုးကို native ခံနိုင်ခြင်းရှိသည်။

Protocol အမျိုးမျိုးကို distributed storage, multi-tenant နှင့် metering နềnပေါ်တစ်ခုတည်းသို့ ပေါင်းစည်းပေးပြီး engine အလိုက် cluster သီးသန့် maintain လုပ်ရမှုကို ဖြေရှင်းပေးသည်။ တစ်ပြေးတည်း ကိုးသိန်းနှင့်အောက် scale အတွက် smooth horizontal scaling နှင့် သိန်းချီ idle connection များကို host လုပ်နိုင်သည်။

Primary database အနေဖြင့် သီးသန့် အလုပ်လုပ်ခြင်းသာမဟုတ်ဘဲ AnyDB ကို existing PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) primary database များ၏ replica အဖြစ် တိုက်ရိုက် attach လုပ်နိုင်ပြီး cross-region backup, read-only analytics offloading နှင့် progressive migration အတွက် သုံးနိုင်သည်။

## Protocol Support

Server အတွက် default ဖြင့် protocol အားလုံး enable ချထားပြီး Cargo feature flag များဖြင့် လိုအပ်သလို trim လုပ်နိုင်သည်။ Protocol တစ်ခုတည်းသို့ dedicated port တစ်ခု listen လုပ်ပြီး configurable prefix ဖြင့် Keyspace ကို သီးခြားခွဲကာ TiKV cluster တစ်ခုတည်းဖြင့် interference မရှိသည့် AnyDB instance များစွာကို host လုပ်နိုင်သည်။

| ပရိုတိုကိုယ် | ကနဦး ပေါ်တစ် | ဖှီရှ် ဖလဲဂ် | ကွက်စည်းနှိုင်းစမတ်နှင့် ပြန်ပေးခြင်း ပိုင်းခြား |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protocol နှင့် `pgoutput` bidirectional logical replication |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protocol နှင့် Binlog bidirectional replication |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantics, TNS protocol နှင့် logical change stream နှင့်အညီ |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protocol (default RESP2, `HELLO 3` ဖြင့် RESP3 သို့ upgrade လုပ်နိုင်)၊ Lua 5.1/Function (default RESP2, `setresp(3)` ဖြင့် RESP3 enable လုပ်နိုင်) နှင့် `PSYNC2`/AOF replication |

Primary flow compatibility နှင့် open-source apps, management tools အတွက် end-to-end regression tests များကို [compat](https://atomgit.com/anydb/compat) တွင် တွေ့နိုင်သည်။

## ရီပါလီကာနှင့် ဒေသခြား ပုံသိမ်းခြင်း

Protocol အလိုက် native replication stream ကို ဝင်ဆက်ခြင်းဖြင့် AnyDB သည် existing business primary database နှင့် application code ကို မပြောင်းလဲဘဲ replica အနေဖြင့် data sync လုပ်နိုင်သည်-

- Cross-region disaster recovery backup: Data center ကြားတွင် upstream primary database changes ကို subscribe လုပ်ကာ TiKV cluster တစ်ခုတည်းသို့ centralized persistence လုပ်သည်။
- Read-only & report offloading: Business read-only queries, statistical exports နှင့် backup retrieval များကို ကိုင်တွယ်ပြီး source primary database ဖိအားကို လျှော့ချပေးသည်။
- Bidirectional loop prevention & canary switchover: Transaction origin identifier ဖြင့် loop replication ကို ကာကွယ်ပြီး migration period ထဲတွင် dual-write comparison နှင့် switchover drill support လုပ်ပေးသည်။

## မှူလ်တီနန့်နှင့် အုပ်ချုပ်ရေး

- Tenant & database isolation: `u64`-level tenant နှင့် `u64`-level database identifier ကို support လုပ်သည်။ Idle tenant သည် metadata ခန့်မှန်း 1 KB သာသုံးပြီး dedicated thread သို့မဟုတ် empty Region မဖြန့်ဝေပါ။
- Connection scheduling & dehydration: [hio](https://crates.io/crates/hio) ပေါ်တွင် core-per-binding နှင့် lock-free network event loop ကို implement လုပ်ထားပြီး idle connection state များကို dehydrate လုပ်ကာ memory floor ကို ထိန်းချုပ်သည်။
- Four-level timeout governance: Tenant, database, user, session လေးအဆင့်အလိုက် minimum non-zero value ကို timeout limit အဖြစ်ယူပြီး slow queries နှင့် long transactions များကို unified constraint လုပ်သည်။
- Usage billing: Tenant, database, user အလိုက် real-time read/write, compute နှင့် storage usage များကို aggregate လုပ်ပြီး multi-tenant billing system တည်ဆောက်ရန် လွယ်ကူစေသည်။

## အလွန်ကြီးမားသော ကွန်တိန်နာများနှင့် တရုတ်စာ အသုံးခွဲခြင်း

- Billion-scale container storage: Valkey(Redis) ထဲက Hash, Set, ZSet, List, Stream, Bitmap များကို versioned sub-key ဖြင့် TiKV တွင် store လုပ်ထားသည်။ Large container deletion သည် version switching နှင့် background async cleanup ဖြင့် ပြီးဆုံးပြီး blocking queue များကို change stream နှင့် inter-core notification ဖြင့် wake up လုပ်သည်။
- Chinese word segmentation & full-text search: SQL full-text search နှင့် Valkey search သည် [mcut](https://crates.io/crates/mcut) Chinese word segmentation နှင့် [lexf](https://crates.io/crates/lexf) lemma normalization ကို shared use လုပ်ကာ inverted index တည်ဆောက်သည်။

## Module Structure

| Directory | Responsibility |
| --- | --- |
| `core/` | Protocol-agnostic types, arithmetic encoding, tuple serialization နှင့် vectorized expression evaluation |
| `codec/` | Binary encoding နှင့် code generation tools |
| `kv/` | TiKV gRPC transport layer, flow control, Keyspace handle နှင့် transaction coordination |
| `engine/` | Catalog metadata, AutoID, indexes, transactional storage, online DDL, partitioning နှင့် full-text search |
| `pg/` | PostgreSQL wire protocol, network access, SPI, logical replication နှင့် server |
| `sql/` | SQL parsing, optimizer, execution plan generation, system views, procedural language နှင့် triggers |
| `plugin/` | Built-in extension plugins နှင့် PG C ABI compatibility adapter |
| `app/` | Embedded runtime, service daemon နှင့် command-line tools |
| `tests/` | Core compatibility evaluation နှင့် end-to-end verification test cases |

## ကွန်တိန်နာကို လျင်မြန်စွာ စတင်ခြင်း

ကိုယ်ပိုင်လွတ်လပ်သော [AnyDB ကွန်တိန်နာ တပ်ဆင်ရေး ရီပိုသို](https://github.com/anydb-run/docker) ကို ကလုန်းယူလိုက်ရုံဖြင့် ဒီမိုစထရက်စ် ကလပ်စတား သို့မဟုတ် အတွင်းပိုင်း ကွန်ဆိုးလ် ပါဝင်သော ဒေသခံ ဖွံ့ဖြိုးရေး ပတ်ဝန်းကျင်ကို တစ်ချက်တည်းဖြင့် စမ်းသပ်နိုင်သည်

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# အနည်းဆုံး ဒီမိုစထရက်စ် ကလပ်စတား (ဒေတာကို ./data/pd နှင့် ./data/tikv တွင် ထာဝရသိမ်းဆည်းထားသည်)
mkdir -p data/pd data/tikv && docker compose up -d

# သို့မဟုတ် ဝှက်စာမလိုသော pgAdmin ကွန်ဆိုးလ် ပါဝင်သည့် ဒေသခံ တစ်ချက်တည်း ဖွံ့ဖြိုးရေး ပတ်ဝန်းကျင်ကို စတင်မည်
cd dev && ./up.js
```

တရုတ်ပြည်အတွင်းက ကွန်ရက်များတွင် AtomGit လိပ်စာ `https://atomgit.com/anydb/docker.git` ကို အစားထိုးအသုံးပြုနိုင်သည်။ ပိုမိုသော ချိန်ညှိမှုများနှင့် ပါရာမီတာရှင်းလင်းချက်များကို [docker](https://atomgit.com/anydb/docker) တွင် တွေ့နိုင်သည်။

## တည်ဆောက်ပြီး အလုပ်လုပ်ခြင်း

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Configuration file သည် [NestedText](https://nestedtext.org/) format ကို သုံးပြီး ([serde_nt](https://crates.io/crates/serde_nt) ဖြင့် parse လုပ်သည်)-

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace အမည်။
- `auto_create_keyspace`: Keyspace မရှိပါက PD ဖြင့် auto-create လုပ်မလား။
- `worker_core_cnt`: Worker core အရေအတွက်၊ CDC နှင့် GC ကို တာဝန်ယူသည့် infrastructure core 1 ကို additional အဖြစ် auto-allocate လုပ်သည်။
- `plain_listen`: ပလင်းတက်စ် ဝန်ဆောင်မှု အသားကိုင် လိပ်စာ။
- `admin_listen`: Admin နှင့် monitoring metrics listen address။
- `default_tenant_timeout`: New tenant default timeout template (milliseconds, `0` သည် no limit ကို ပြသည်)။
- `tls_mode`: Transport security mode, `disabled`, `allow`, `require` support လုပ်သည်။
- `tikv.pd_endpoint_li`: ကော်မာဖြင့် ခွဲထားသော PD နျုတ် လိပ်စာစာရင်း။

Performance benchmark နှင့် comparison results များကို [bench](https://atomgit.com/anydb/bench) တွင် တွေ့နိုင်သည်။
