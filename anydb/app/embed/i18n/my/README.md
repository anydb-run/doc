# anydb

`anydb` သည် AnyDB အတွင်းသွင်းအင်ဂျင် တပ်ဆင်မှုနှင့် ပရိုတိုကောဝင်ပေါက် ပက်ကေ့ဂျ်ဖြစ်သည်။ `anydb_runtime`၊ `anydb_pg_engine` နှင့် `anydb_pg_server` တို့အပေါ် အခြေခံ၍ သန့်စင်သော စတေတစ်ခွဲဝေမှုပုံစံဖြင့် `PgModule` မော်ဂျူးမှတ်ပုံတင်မှုနှင့် `PgProtocolServer` ပရိုတိုကောဝန်ဆောင်မှုတပ်ဆင်မှုတို့ကို ပံ့ပိုးပေးပြီး၊ ဒီမွန်းပရိုဆက် `anydb_srv` နှင့် ပရိုဆက်အတွင်းမှ ခေါ်ဆိုသူများ အတူတကွအသုံးပြုနိုင်သည်။

ပရိုတိုကောနှင့်မဆိုင်သော မြင်ကွင်းငါးမျိုး ကီးစပေ့စ်၊ ထိန်းချုပ်မှုမျက်နှာပြင် ဒိုင်ရက်တိုရီ၊ CDC အသုံးပြုမှုပျက်သွားသော စာရင်းသွင်းမှုများ၊ ကုန်ကျစရိတ်တွက်ချက်မှုနှင့် GC ဘေးကင်းမှုအမှတ်များ ညှိနှိုင်းမှုတို့ကို `anydb_runtime`（`CoreClusterRuntime`၊ `CoreKeyspaceSet`၊ `AnyDbConfig`）က ဆောင်ရွက်သည်။ PostgreSQL 19 အင်ဂျင် အကြောင်းအရာ၊ SQL ဆက်သွယ်မှုများနှင့် လော့ဂျစ်ကူးယူမှု နောက်ခံပိုင်းတို့ကို `anydb_pg_engine`（`EngineCtx`၊ `SessionHandle`၊ `EmbedSqlSession`၊ `EmbedReplBackend`၊ `PgOrgAuth`၊ `KvOpener`၊ `AnyDbBuilder`၊ `AnyDbInstance`）က ဆောင်ရွက်ပြီး၊ သိုလှောင်မှုဝင်ရောက်မှုများကို `anydb_spi_kv::KvStore` စတေတစ်အင်တာဖေ့စ်မှတစ်ဆင့် တစ်သမတ်တည်း ချိတ်ဆက်သည်။

## မော်ဂျူးနှင့် ပရိုတိုကောတပ်ဆင်မှု

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## အဓိကတင်ပြထားသော အစိတ်အပိုင်းများ

- `PgModule`：`anydb_pg_engine` မှ ရရှိသော PostgreSQL ပရိုတိုကော မော်ဂျူးဖော်ပြချက်ဖြစ်ပြီး၊ ပုံမှန်ပေါက်နံပါတ်မှာ `5432` ဖြစ်ကာ ကီးစပေ့စ်နောက်ဆက်တွဲမှာ `"pg"` ဖြစ်သည်။
- `EngineModuleDesc`：`engine: EngineId`၊ `default_port: u16` နှင့် `keyspace_suffix: &'static str` တို့ပါဝင်ပြီး၊ `module_desc::<M>()` မှ ပရိုဂျက်ရှင်းပြုလုပ်ကာ `module_li()` တွင် လက်ရှိကွန်ပိုင်းထားသော မော်ဂျူးများကို စာရင်းပြုစုသည်။
- `module_addr`：ပေးထားသော နားထောင်လိပ်စာ `base` နှင့် `EngineModuleDesc::default_port` အပေါ် အခြေခံ၍ မော်ဂျူးနားထောင်လိပ်စာကို ဖန်တီးသည်။
- `PgProtocolServer<B, C = BackgroundCdcFeed>`：`PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` အပေါ် အခြေခံသော စတေတစ်ခွဲဝေမှု ပရိုတိုကောဝန်ဆောင်မှုအမျိုးအစားဖြစ်ပြီး `anydb_spi_net::ProtocolServerSpi` ကို အကောင်အထည်ဖော်သည်။
- `open_protocol_server`：`Rc<EngineCtx<B>>`၊ ရွေးချယ်နိုင်သော ပုံမှန်တင်းနန်း `default_org`၊ `ServerCfg` နှင့် `NetCfg` တို့ဖြင့် `PgProtocolServer<B, C>` ကို တပ်ဆင်သည်။
- `server_module_set`：`PgModule` ပါဝင်သော ကွန်ပိုင်းချိန်ကာလ စတေတစ် `ServerModuleSet` ကို ဖန်တီးသည်။

## လုပ်ဆောင်ချက်ဖွင့်/ပိတ်များ

လက်ရှိပက်ကေ့ဂျ်သည် PostgreSQL အတွင်းသွင်း အတိုးချဲ့များနှင့် ABI ဖွင့်/ပိတ်များကိုသာ ဖော်ပြထားသည်（ပုံမှန်အားဖြင့် `default = ["builtin_all", "pg_abi"]` ဖွင့်ထားသည်）：

- `builtin_all`：`pg_trgm`၊ `pgcrypto`၊ `uuid_ossp`၊ `citext`၊ `unaccent`၊ `fuzzystrmatch`၊ `pgvector`၊ `hstore` နှင့် `pgext` တို့ကို တစ်ပြိုင်နက် ဖွင့်ပေးသည်။
- `pg_abi`：`anydb_pg_engine/pg_abi` ကို တိုက်ရိုက်ဖွင့်ပေးသည်။

## ကိန်းရှင်နှင့် သိုလှောင်မှုဖွဲ့စည်းပုံ

အတွင်းသွင်းနှင့် အလုပ်လုပ်ချိန် ကိန်းရှင် `AnyDbConfig` ကို `anydb_runtime`（နှင့် `anydb_pg_engine` မှ ပြန်လည်တင်ပြထားသည်）က သတ်မှတ်ပြီး၊ ဒေသဆိုင်ရာ ဒေတာဒိုင်ရက်တိုရီ `data_dir`၊ နိုဒ်များစွာအကြား ညီမျှဆက်သွယ်မှုအဆုံး `peer_endpoint_li`၊ ကီးစပေ့စ်ရှေ့ဆက်တွဲ `keyspace`၊ အဓိကစီမံခန့်ခွဲမှု `worker_core_cnt` / `pin_cpu_li`၊ အော်ပရေတာမော်မိုရီ `work_mem` နှင့် စာမျက်နှာခွဲမှု ဝင်းဒိုး `paging_min` / `paging_max`၊ ပုံမှန်အချိန်ကြာမြင့်မှု စံနမူနာ `default_org_timeout`၊ AutoID ကက်ရှ် `autoid`၊ `on_conflict_defer_autoid`၊ TLS နားထောင်မှုမူဝါဒ（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）နှင့် တိုင်းတာမှုရေးသားမှု ပါရာမီတာများ `usage_flush_interval_ms` / `usage_hourly_retention_day` တို့ကို ဖုံးကွယ်ထားသည်။

ကီးစပေ့စ် မြင်ကွင်းအားလုံးနှင့် ဂရိတ်စာရင်း ဖတ်ရေးမှုများကို `anydb_spi_kv::KvStore` စတေတစ်ဂျီနရစ်မှတစ်ဆင့် ဝင်ရောက်သည်：

- ထုတ်လုပ်မှုဒီမွန်းပရိုဆက်တွင် `anydb_srv` က ဖွဲ့ခွဲမှုငှားခံမှုများနှင့် အရာဝတ္ထုသိုလှောင်မှုလမ်းကြောင်း（`ShardMgr` + `KvRpcClient` + `ObjStore`）မှတစ်ဆင့် `KvStore` ကို လိုက်ဖက်ညှိသည်။
- စမ်းသပ်မှုနှင့် အတွင်းသွင်းအတည်ပြုမှုများတွင် `KvStore` ကို အကောင်အထည်ဖော်ထားသော သိုလှောင်မှုအစီအစဉ်（ဥပမာ `anydb_mock_kv::spi::ScopedMemKvStore`）ကို တိုက်ရိုက်ထည့်သွင်းနိုင်ပြီး၊ `EngineCtx::from_backend`၊ `SessionHandle` သို့မဟုတ် `AnyDbBuilder` တို့နှင့် ပေါင်းစပ်၍ တစ်ကိုယ်ရည် သို့မဟုတ် ကိုယ်ရည်များပါဝင်သော တိုပိုလိုဂျီကို တည်ဆောက်နိုင်သည်။

အဓိကကိန်းရှင် ကန့်သတ်ချက်များ：

- `default_org_timeout` သည် `CREATE ORG` ဖြင့် တင်းနန်းတည်ဆောက်သည့်အခါ ပုံမှန်စံနမူနာအဖြစ်သာ အသုံးပြုပြီး၊ ပုံမှန်တန်ဖိုး `0` သည် ကန့်သတ်မှုမရှိကြောင်း ဖော်ပြသည်။ ဆက်သွယ်မှု၏ အသက်ရှည်ကာလအတွက် အချိန်ကြာမြင့်မှုမှာ တင်းနန်း၊ ဒေတာဘေ့စ်၊ အခန်းကဏ္ဍနှင့် ဆက်သွယ်မှုဟူ၍ အဆင့်လေးဆင့်ရှိသော သုညမဟုတ်သည့် ကိန်းရှင်များအနက် အနည်းဆုံးတန်ဖိုးကို ရွေးချယ်သည်။
- `tls_mode` ၏ ပုံမှန်တန်ဖိုးမှာ `TlsMode::Disabled` ဖြစ်သည်။ `tls_cert` / `tls_key` တို့ကိုသာ ကိန်းရှင်ထားခြင်းဖြင့် TLS ကို အလိုအလျောက်မဖွင့်ပေးဘဲ၊ `TlsMode::Require` အတွက်မူ သက်သေခံလက်မှတ်နှင့် ကိုယ်ရေးသော့ချက်တို့ နှစ်မျိုးစလုံး ပေးထားရမည်။
- `worker_core_cnt` သည် `1` ထက် မနည်းရပြီး၊ `paging_min` သည် `paging_max` ထက် မကျော်လွန်ရ။
