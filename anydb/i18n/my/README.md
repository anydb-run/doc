<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB မျိုးစုံပရိုတိုကော ဖြန့်ဝေထားသော ဒေတာဘေ့စ်ကို စမ်းသုံးရန် နှိပ်ပါ" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB သည် Rust ဘာသာဖြင့် အပြည့်အဝ ရေးသားထားသော မျိုးစုံပရိုတိုကော ဒေတာဘေ့စ်တစ်ခုဖြစ်ပြီး၊ ပေါင်းစည်းထားသော key-value သိုလှောင်မှု အင်တာဖေ့စ်၊ single-core shared lock-free runtime နှင့် local high-density storage engine တို့အပေါ် အခြေခံထားသည်။

၎င်းသည် ပေါင်းစည်းထားသော သိုလှောင်မှု engine၊ multi-tenancy နှင့် usage metering အခြေခံအပေါ် ပရိုတိုကောများစွာကို ပေါင်းစပ်ထားသဖြင့် engine များအလိုက် separate instance များကို ထိန်းသိမ်းရန် မလိုအပ်တော့ပေ။ ၎င်းသည် millions of idle connection များကို smooth scaling နှင့် dehydration suspension လုပ်ဆောင်နိုင်စေသည်။

standalone primary database အဖြစ် လည်ပတ်နိုင်ရုံသာမက AnyDB သည် existing PostgreSQL (PG) သို့မဟုတ် Valkey (Redis) primary တစ်ခု၏ replica အဖြစ် တိုက်ရိုက် mount လုပ်နိုင်ပြီး ပြင်ပနေရာ အရန်သိမ်းဆည်းမှု၊ ဖတ်ရှုရုံသာ ခွဲခြမ်းစိတ်ဖြာမှုများကို offload လုပ်ခြင်းနှင့် အဆင့်လိုက် ရွှေ့ပြောင်းခြင်းတို့အတွက် အသုံးပြုနိုင်သည်။ MariaDB နှင့် Oracle အတွက် အလားတူစွမ်းဆောင်ရည်များကို roadmap တွင် ထည့်သွင်းထားဆဲဖြစ်သည်။

## ပရိုတိုကောထောက်ပံ့မှု

PostgreSQL နှင့် Valkey တို့ကို server တွင် default အဖြစ် enable လုပ်ထားပြီး Cargo feature flags မှတစ်ဆင့် လိုအပ်သလို ဖယ်ရှားနိုင်သည်။ MariaDB နှင့် Oracle တို့သည် default feature set တွင် ပါဝင်ခြင်းမရှိဘဲ အတိအလင်း enable လုပ်ရမည်။ ပရိုတိုကောတစ်ခုစီသည် ၎င်း၏ own port တွင် listen လုပ်ပြီး keyspace prefixes မှတစ်ဆင့် dedicated data range ကို isolate လုပ်ထားသဖြင့် single instance တစ်ခုတည်းဖြင့် များပြားသော workspace များကို အနှောင့်အယှက်မရှိဘဲ host လုပ်နိုင်သည်။

- PostgreSQL (`pg`, default အဖြစ် enable၊ default port `5432`): PostgreSQL 19 ပရိုတိုကောနှင့် `pgoutput` အပေါ် အခြေခံထားသော နှစ်လမ်းသွား logical replication။
- Valkey (`valkey`, default အဖြစ် enable၊ default port `6379`): Valkey 9.2 ပရိုတိုကော (default အဖြစ် RESP2၊ `HELLO 3` မှတစ်ဆင့် RESP3 သို့ upgrade လုပ်နိုင်)၊ Lua 5.1/functions (default အဖြစ် RESP2၊ `setresp(3)` မှတစ်ဆင့် RESP3 enable လုပ်နိုင်) နှင့် `PSYNC2`/AOF replication။
- MariaDB (`mariadb`, default အဖြစ် disabled၊ roadmap တွင်၊ default port `3306`): MariaDB 13.2 ပရိုတိုကောနှင့် နှစ်လမ်းသွား Binlog replication။
- Oracle (`oracle`, default အဖြစ် disabled၊ roadmap တွင်၊ default port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL)-အခြေပြု semantics၊ TNS ပရိုတိုကော နှင့် logical change stream များ။

အစမှအဆုံး regression tests များဖြင့် open-source applications နှင့် management tools များ၏ core workflows နှင့် compatibility ကို ပါဝင်စစ်ဆေးသည်; အသေးစိတ်အချက်အလက်များအတွက် [compat](https://atomgit.com/anydb/compat) ကို ကြည့်ပါ။

## Replication နှင့် Off-Site Backup

Protocol တစ်ခုချင်းစီ၏ native replication streams များကို ingest လုပ်ခြင်းဖြင့် AnyDB သည် existing primary databases သို့မဟုတ် application code များကို မပြောင်းလဲဘဲ replica အနေဖြင့် data များကို synchronize လုပ်နိုင်သည်:

- Cross-datacenter disaster recovery backup: data centers များကြားရှိ upstream primary databases များ၏ changes များကို subscribe ချပြီး unified key-value store ထဲသို့ persist ပေးသည်။
- Read-only and reporting offload: read-only business queries, statistics exports နှင့် backup pulls များကို ကိုင်တွယ်ဆောင်ရွက်ခြင်းဖြင့် source primary ပေါ်ရှိ load ကို လျှော့ချပေးသည်။
- Bidirectional loop prevention and phased cutover: transaction origin identifiers များကို အသုံးပြု၍ replication loops များကို တားဆီးပြီး migration အثناءတွင် dual-write comparison နှင့် cutover drills များကို ထောက်ပံ့ပေးသည်။

## အဖွဲ့အစည်းများစွာ အသုံးပြုမှုနှင့် စီမံခန့်ခွဲမှု

- Organization and database isolation: `u64` organization identifiers နှင့် `u64` database identifiers များကို ထောက်ပံ့ပေးသည်။ idle organization တစ်ခုသည် metadata ခန့် 1 KB ကိုသာ သုံးစွဲပြီး dedicated threads သို့မဟုတ် arenas များကို မallocate လုပ်ပါ။
- Connection scheduling and state dehydration: per-core binding နှင့် lock-free network event loops များကို [hio](https://crates.io/crates/hio) မှတစ်ဆင့် implement လုပ်ထားသည်။ idle connection state များကို dehydrate လုပ်ပြီး suspend ချနိုင်သဖြင့် memory baseline ကို သင့်လျော်သော အတိုင်းအတာအတွင်း ထိန်းသိမ်းနိုင်သည်။
- Four-level timeout governance: organization, database, user, session အဆင့်များအနက် အငယ်ဆုံး non-zero value ကို timeout ceiling အဖြစ် သတ်မှတ်ပြီး slow queries နှင့် long-running transactions များအပေါ် တစ်သမတ်တည်း constraint တစ်ရပ်ကို ချမှတ်ပေးသည်။
- Usage metering and cost allocation: read/write, compute, storage usage များကို organization, database, user တစ်ခုချင်းစီအလိုက် real-time ဖြင့် track လုပ်ထားသဖြင့် multi-organization billing systems များကို အဆင်ပြေစေသည်။

## Ultra-Large Containers နှင့် Chinese Word Segmentation

- Container storage at the scale of hundreds of millions: Valkey (Redis) ရှိ Hash, Set, ZSet, List, Stream, Bitmap container များကို versioned sub-keys အဖြစ် decompose လုပ်ပြီး key-value store ထဲတွင် သိမ်းဆည်းသည်။ Large containers များကို version switching နှင့် asynchronous background cleanup တို့ဖြင့် delete လုပ်ပြီး blocking queue wakeups များကို change streams နှင့် inter-core notifications များဖြင့် drive လုပ်သည်။
- Chinese word segmentation and full-text search: SQL full-text search နှင့် Valkey Search နှစ်ခုစလုံးသည် Chinese word segmentation အတွက် [mcut](https://crates.io/crates/mcut) ကို၊ lemmatization အတွက် [lexf](https://crates.io/crates/lexf) ကို အသုံးပြု၍ inverted indexes များကို build လုပ်သည်။

## Roadmap: MariaDB နှင့် Oracle

ဒီအဆင့်မှာ အသုံးပြုသူတွေရဲ့ လိုအပ်ချက်တွေနဲ့ ဆက်စပ်တဲ့ ပေးဆောင်မှုအကျယ်အဝန်းမှာ PostgreSQL၊ Valkey နဲ့ အတူတကွအသုံးပြုမယ့် အခြေခံအဆောက်အအုံတွေ ပါဝင်ပါတယ်။ MariaDB နဲ့ Oracle တို့ရဲ့ ပရိုတိုကောတွေ၊ ဘာသာစကားပုံစံတွေ၊ စနစ်မြင်ကွင်းတွေ၊ ပြန်လည်ကူးယူမှုနဲ့ ကိုက်ညီမှုစစ်ဆေးမှုအစုတွေကတော့ ကုဒ်ဘေ့စ်နဲ့ ပြန်လည်စစ်ဆေးမှုစစ်ဆေးရေးတံခါးတွေထဲမှာ ဆက်လက်ရှိနေပေမဲ့ ပုံမှန်ဖြန့်ဝေမှုထဲတော့ ထည့်သွင်းထားတာ မဟုတ်ပါဘူး:

- `app/srv` နဲ့ `app/embed` တို့အတွက် ပုံမှန် Cargo ဖီက်ချာတွေမှာ `pg`၊ `valkey`၊ `builtin_all` နဲ့ `pg_abi` တို့သာ ပါဝင်ပါတယ်။ MariaDB သို့မဟုတ် Oracle ကို တည်ဆောက်ဖို့ဆိုရင် `mariadb` သို့မဟုတ် `oracle` ဖီက်ချာကို ရှင်းလင်းစွာ ဖွင့်သုံးရန် လိုအပ်ပါတယ်။
- ကွန်တိန်နာနဲ့ ဒေသတွင်း ဖွံ့ဖြိုးတိုးတက်ရေး ကိန်းရှင်တွေမှာ `mariadb.enabled` နဲ့ `oracle.enabled` တို့ကို ပုံမှန်အားဖြင့် `false` အဖြစ် သတ်မှတ်ထားပါတယ်။ သီးသန့်ပေါင်းစပ်မှု ပရိုဖိုင်တွေကတော့ သူတို့ကို ပြန်လည်ဖွင့်သုံးနိုင်ပါတယ်။
- ဆက်စပ်တာစ်ကတ်တွေကို `issue/next/` အောက်မှာ တွေ့ရှိနိုင်ပြီး ကိုက်ညီမှုစစ်ဆေးမှုအစုတွေ၊ စီမံခန့်ခွဲမှု၊ ပြန်လည်ကူးယူမှု၊ အီကိုစစ်စတမ်းအသုံးခံအက်ပ်တွေနဲ့ စွမ်းဆောင်ရည်တို့လို အမျိုးအစားတွေအလိုက် ခွဲထားပါတယ်။ လက်ရှိ mainline မှာတော့ သူတို့အတွက် တစ်ပြိုင်နက်ဖွံ့ဖြိုးတိုးတက်ရေး လမ်းကြောင်းတွေကို သတ်မှတ်ပေးထားတာ မရှိပါဘူး။
- `./test.sh` နဲ့ `./sh/clippy.sh` တို့က `--all-features` ကို ဆက်လက်အသုံးပြုနေဆဲဖြစ်တာကြောင့် အင်ဂျင်နှစ်မျိုးစလုံးအတွက် ရှိနေပြီးသား စမ်းသပ်မှုတွေဟာ လက်ရှိ လက်ခံမှုစံနှုန်းတွေအဖြစ် မဟုတ်ဘဲ ပြန်လည်စစ်ဆေးမှု စစ်ဆေးရေးတံခါးတွေအဖြစ်ပဲ ဆက်လက်ရှိနေပါတယ်။

သူတို့ကို ပြန်လည်ဖွင့်သုံးနိုင်ဖို့အတွက် PostgreSQL၊ Valkey နဲ့ အတူတကွအသုံးပြုမယ့် အခြေခံအဆောက်အအုံတို့အတွက် P0/P1 နောက်ကျနေတဲ့ အလုပ်တွေကို အရင်ဆုံး ပြီးစီးရမယ်။ ထပ်တလဲလဲ လုပ်ဆောင်နိုင်တဲ့ လက်တွေ့အသုံးခံအက်ပ် လက်ခံမှုလမ်းကြောင်းတစ်ခုအနည်းဆုံး ပံ့ပိုးပေးရမယ်။ ထို့အပြင် သူတို့ဟာ အတူတကွအသုံးပြုမယ့် အကောင်အထည်ဖော်သူတွေ သို့မဟုတ် ပရိုတိုကောလမ်းကြောင်းတွေအတွက် ထပ်မံပြိုင်ဆိုင်မှု မရှိတော့ဘူးဆိုတာကိုလည်း အတည်ပြုရမယ်။

## Module ဖွဲ့စည်းပုံ

- `core/`: ပရိုတိုကောနဲ့ မသက်ဆိုင်တဲ့ မူလအမျိုးအစားတွေ၊ အရေအတွက်ဆိုင်ရာ ကုဒ်ပြောင်းခြင်း၊ တပ်လ်အစီအစဉ်ပြောင်းခြင်း၊ စာသားအပြည့်အစုံ အခြေခံအဆောက်အအုံနဲ့ ဗက်တာပုံစံဖြင့် ဖော်ပြချက်တွေ တွက်ချက်ခြင်း။
- `net/`: ပရိုတိုကောအမျိုးမျိုးအတွက် အတူတကွအသုံးပြုမယ့် ကွန်ရက်မူလအခြေခံတွေနဲ့ နားထောင်သူစနစ် တည်ဆောက်ခြင်း။
- `kv/`: စည်းလုံးသိမ်းဆည်းမှု အင်တာဖေ့စ် (`spi`)၊ ကျဉ်းမြောင်းသော ပုံစံတွေ၊ ဒေသတွင်း LSM အင်ဂျင်၊ MVCC လုပ်ငန်းစဉ်တွေ၊ ရှာ့ဒ်လမ်းကြောင်းရွေးချယ်မှု၊ RPC နဲ့ အချိန်မတန်းဖိသိပ်ခြင်း။
- `engine/`: ကတ်တလော့ဂ် မက်တာဒေတာ၊ AutoID၊ အညွှန်းများ၊ လုပ်ငန်းစဉ်ဆိုင်ရာ သိမ်းဆည်းမှု၊ အွန်လိုင်း DDL၊ အပိုင်းခွဲခြင်း၊ စာသားအပြည့်အစုံ ရှာဖွေခြင်း၊ အဖွဲ့အစည်းဒိုင်ရက်တိုရီ၊ အသုံးပြုမှု တိုင်းတာခြင်းနဲ့ အပြောင်းအလဲဒေတာ ဖမ်းယူခြင်း။
- `sql/`: SQL ဘာသာစကားပုံစံတွေ၊ အလယ်အလတ် ကိုယ်စားပြုမှု၊ အစီအစဉ် အကောင်းဆုံးဖြစ်အောင် ပြုပြင်ခြင်း၊ အကောင်အထည်ဖော်သူ၊ ဗီရ်ချွယ်မက်ရှင်းနဲ့ တြစ်ဂါတွေ။
- `db/pg/`: PostgreSQL ပရိုတိုကော၊ ဖတ်ဖြေခြင်း၊ ချိတ်ဆက်ခြင်း၊ ကွန်ရက်ဝင်ရောက်ခြင်း၊ အင်ဂျင်၊ စနစ်မြင်ကွင်းတွေနဲ့ လော့ဂျစ်က ပြန်လည်ကူးယူမှု။
- `db/valkey/`: Valkey ပရိုတိုကော၊ သိမ်းဆည်းမှု၊ ဆာဗာ၊ ပြန်လည်ကူးယူမှု၊ စာတိုက်တွေ၊ Lua၊ JSON နဲ့ ရှာဖွေခြင်း။
- `db/mariadb/`၊ `db/oracle/`: မြင်ကွင်းပြကတ်ပေါ်မှာ ရှိနေတဲ့ MariaDB နဲ့ Oracle ပရိုတိုကောများနဲ့ အကောင်အထည်ဖော်မှုများ။
- `plugin/`: အတွင်းပိုင်းတပ်ဆင်ထားတဲ့ တိုးချဲ့မှုပလပ်အင်းတွေနဲ့ PG C ABI နဲ့ ကိုက်ညီတဲ့ အဒက်တာတွေ။
- `app/`: တပ်ဆင်ထားတဲ့ အလုပ်လုပ်ချိန်၊ ဝန်ဆောင်မှု ဒိမွန်းတွေ၊ စီမံခန့်ခွဲမှု အင်တာဖေ့စ်တွေနဲ့ အမိန့်မျဉ်းကိရိယာတွေ။
- စမ်းသပ်မှုအတွက် အခြေခံကုဒ်များနှင့် ဖွံ့ဖြိုးတိုးတက်ရေးအတွက် အထောက်အကူပြု runtime များ။
- အဓိက compatibility အကဲဖြတ်မှုများနှင့် end-to-end စစ်ဆေးမှုအတွက် စမ်းသပ်မှု case များ။

## ကွန်တိန်နာများဖြင့် လျင်မြန်စွာ စတင်အသုံးပြုနည်း

တစ်ကြိမ်တည်း command ဖြင့် local single-node သို့မဟုတ် အတွင်းပါး console ဖွံ့ဖြိုးတိုးတက်ရေးပတ်ဝန်းကျင်ကို လည်ပတ်နိုင်ရန် standalone [AnyDB container deployment repository](https://github.com/anydb-run/docker) ကို clone လုပ်ပါ-

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# အနည်းဆုံး single-node service (data ကို ./data/anydb တွင် သိမ်းဆည်းထားသည်)
./up.js

# သို့မဟုတ် password မလိုအပ်သော pgAdmin 4၊ phpMyAdmin နှင့် DbGate console များ ပါဝင်သည့် one-click local ဖွံ့ဖြိုးတိုးတက်ရေးပတ်ဝန်းကျင်ကို စတင်ပါ
./dev.js
```

တရုတ်ပြည်မကြီးရှိ network များအတွက် AtomGit လိပ်စာ `https://atomgit.com/anydb/docker.git` ကို အစားထိုးအသုံးပြုနိုင်သည်။ configuration option များနှင့် parameter များအကြောင်း သိရှိလိုပါက [docker](https://atomgit.com/anydb/docker) ကို ကြည့်ပါ။

## ဆောက်လုပ်ခြင်းနှင့် လည်ပတ်ခြင်း

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### စမ်းသပ်မှုများ လည်ပတ်နည်း

Repository root တွင် `./test.sh` ကို လည်ပတ်၍ feature အားလုံးကို အသက်ဝင်စေပြီး ပုံမှန်စမ်းသပ်မှုများကို လုပ်ဆောင်ကာ မအောင်မြင်သည့်အချက်များကို အကျဉ်းချုပ်ပါ။ ဖွံ့ဖြိုးတိုးတက်ရေးအတွက် `-p` ဖြင့် package များကို ရွေးချယ်နိုင်ပြီး `--test` ဖြင့် စမ်းသပ်မှုအုပ်စုများကို ရွေးချယ်နိုင်သဖြင့် သက်ဆိုင်မှုမရှိသော စမ်းသပ်မှုများကို compile မလုပ်ရန် ရှောင်ရှားနိုင်သည်။ နောက်ဆုံးတွင် စမ်းသပ်မှု case နာမည်၏ အစိတ်အပိုင်းတစ်ခုကို ဆက်တင်နိုင်သည်။

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey ၏ permission၊ command၊ network၊ pipeline နှင့် storage စမ်းသပ်မှု case များသည် `access`၊ `command`၊ `network`၊ `pipeline` နှင့် `storage` တို့တွင် အသီးသီး ရှိသည်။ စမ်းသပ်မှု case အသစ်များကို သက်ဆိုင်ရာ directory တွင် ထည့်သွင်းပြီး `main.rs` တွင် module ကို မှတ်ပုံတင်ပါ။ သီးခြား global allocator လိုအပ်သော စမ်းသပ်မှုများကို သီးခြား compile လုပ်ရမည်။

စီမံခန့်ခွဲမှု interface တွင် ၎င်း၏ သီးခြား workspace ရှိသည်။ local permission များနှင့် အသုံးပြုမှု read/write ကို စစ်ဆေးရန် `./app/admin/test.sh` ကို လည်ပတ်ပါ။ `--all` ကို ထပ်ဆောင်းထည့်သွင်းခြင်းဖြင့် တကယ့် database ဖန်တီးမှု၊ compute group များနှင့် metering workflow များကိုလည်း စစ်ဆေးပေးသည်။ သို့သော် `anydbd` ကို ဦးစွာ build လုပ်ရမည်။

### Configuration

ချိန်ညှိမှုဖိုင်များသည် [NestedText](https://nestedtext.org/) ပုံစံကို အသုံးပြုပြီး [serde_nt](https://crates.io/crates/serde_nt) ဖြင့် ဖတ်ရှုသုံးသပ်သည်။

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

- `keyspace_prefix`: Engine အားလုံးအတွက် အတူတကွ အသုံးပြုသည့် keyspace prefix။
- `node_id`: ကမ္ဘာတစ်ဝန်းတွင် ထပ်တလဲလဲမရှိသော node identifier။
- `auto_create_keyspace`: Keyspace မရှိပါက အလိုအလျောက် ဖန်တီးမည်/မဖန်တီးမည်။
- `worker_core_cnt`: Worker core အရေအတွက်။ စနစ်သည် CDC နှင့် GC အတွက် infrastructure core တစ်ခုကို အလိုအလျောက် ခွဲဝေပေးသည်။
- `admin_listen`: စီမံခန့်ခွဲမှု interface နှင့် monitoring metric များအတွက် listen address။
- `default_org_timeout`: အသစ်ဖန်တီးထားသော အဖွဲ့အစည်းများအတွက် ပုံမှန်အချိန်ကန့်သတ်မှု မော်ဒယ်ဖြစ်ပြီး မီလီစက္ကန့်ဖြင့် ဖော်ပြထားသည် (`0` သည် အကန့်အသတ်မရှိဟု ဆိုလိုသည်)။
- `tls_mode`: သယ်ယူပို့ဆောင်ရေး လုံခြုံရေးပုံစံဖြစ်သည်။ `disabled`, `allow` နှင့် `require` တို့ကို ထောက်ပံ့ပြီး နောက်ဆုံးနှစ်မျိုးအတွက် `tls_cert` နှင့် `tls_key` နှစ်ခုစလုံးကို ချိန်ညှိထားရန် လိုအပ်သည်။
- `pg`, `mariadb`, `oracle`, `valkey`: အင်ဂျင်တစ်ခုစီအတွက် သီးခြားချိန်ညှိမှုအပိုင်းများဖြစ်သည်။ `enabled` သည် နားထောင်သူကို အသုံးပြုနိုင်/မသုံးနိုင်ကို ထိန်းချုပ်ပြီး `plain_listen` သည် plaintext နားထောင်လိပ်စာကို ချိန်ညှိပေးသည်။
- `valkey.inline_value_max_byte`: တန်ဖိုးများကို တိုက်ရိုက်ထည့်သွင်းနိုင်သည့် အကြီးဆုံးအရွယ်အစားဖြစ်သည်။ ဤကန့်သတ်ချက်ထက် ကျော်လွန်သော တန်ဖိုးများသည် အစိတ်စိတ်အမြွှာအမြွှာ သိမ်းဆည်းသည့် လမ်းကြောင်းသို့ သွားရောက်သည်။

## ကြိုတင်ဖွဲ့စည်းထားသော ထုတ်လုပ်မှုများနှင့် ပလက်ဖောင်းစုံဆိုင်ရာ ဆော့ဖ်ဝဲများ

`pg-v*` တက်ဂ်တစ်ခုကို တင်သွင်းသည့်အခါတိုင်း လုပ်ငန်းစဉ်သည် Linux၊ macOS နှင့် Windows (MSVC) တို့ပေါ်ရှိ ပစ်မှတ်ခြောက်မျိုးအတွက် ထုတ်လုပ်မှုပက်ကေ့ချ်များကို Linux ကွန်တိန်နာတစ်ခုအတွင်း တစ်ပြိုင်နက်ဖွဲ့စည်းပြီး (`anydb.pg-<os>-<arch>.tar.zst` နှင့် `SHA256SUMS.txt`) GitHub Releases သို့ ဖော်ပြပေးသည်။

ဒေသတွင်း စမ်းသပ်ဖွဲ့စည်းမှု၊ အတည်ပြုမှုနှင့် တစ်ချက်နှိပ်ဖြင့် ထုတ်လုပ်မှုလုပ်ငန်းစဉ်-

```bash
# Docker ဖြင့် ပစ်မှတ်အားလုံးကို ဒေသတွင်းတွင် ပလက်ဖောင်းစုံဆိုင်ရာ ဖွဲ့စည်းပြီး အတည်ပြုပါ (ပုံမှန်အားဖြင့် ci/env/local.env မီရာဆိုးစ်ကို အသုံးပြုသည်)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# တစ်ချက်နှိပ်ဖြင့် ထုတ်လုပ်မှုကို ကြိုတင်ကြည့်ရှုခြင်း သို့မဟုတ် အကောင်အထည်ဖော်ခြင်း (VERSION ကို အပ်ဒိတ်လုပ်၊ commit လုပ်၊ tag တင်ပြီး SSH မှတစ်ဆင့် GitHub သို့ တင်ပါ)
./dist.js --dry-run
./dist.js
```

အလွှာခွဲထားသော ပတ်ဝန်းကျင်ပြောင်းလဲနိုင်သည့်တန်ဖိုးများ (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`)၊ အချိန်ဇယားဖြင့် ပုံများအပ်ဒိတ်လုပ်ခြင်းနှင့် လုပ်ငန်းစဉ်စက်ပြုလုပ်ချက်များ၏ မှတ်စုများအတွက် [Cross-Platform Release and Continuous Integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) ကို ကြည့်ပါ။

စွမ်းဆောင်ရည် အပြင်းအထန်စမ်းသပ်မှုနှင့် နှိုင်းယှဉ်ရလဒ်များအတွက် [bench](https://atomgit.com/anydb/bench) ကို ကြည့်ပါ။
