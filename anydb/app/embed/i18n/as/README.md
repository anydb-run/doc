# anydb

`anydb` হৈছে AnyDB এম্বেডেড ইঞ্জিনৰ এছেম্বলি আৰু প্ৰ’ট’ক’ল এণ্ট্ৰি পেকেজ: ই `anydb_runtime`, `anydb_pg_engine` আৰু `anydb_pg_server`-ৰ ওপৰত সম্পূৰ্ণ ষ্টেটিক ডিছ্পেচিংৰ ভিত্তিত `PgModule` মডিউল ৰেজিষ্ট্ৰেচন আৰু `PgProtocolServer` প্ৰ’ট’ক’ল সেৱা এছেম্বলি প্ৰদান কৰে, যিটো ডেমন প্ৰচেছ `anydb_srv` আৰু প্ৰচেছ-অন্তৰ্গত কলাৰ দুয়োপক্ষই যৌথভাৱে ব্যৱহাৰ কৰিব পাৰে।

প্ৰ’ট’ক’ল-নিৰপেক্ষ পাঁচটা ভিউৰ কী-স্পেচ, কণ্ট্ৰ’ল-প্লেন ডাইৰেক্টৰি, CDC-ৰ বাতিল সাবস্ক্ৰিপচন, বিলিং আৰু GC ছেফটি-পইণ্ট সমন্বয় `anydb_runtime`（`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`）-এ পৰিচালনা কৰে; PostgreSQL 19 ইঞ্জিন কন্টেক্স্ট, SQL ছেশ্যন আৰু লজিকেল ৰেপ্লিকেচন বেকএণ্ড `anydb_pg_engine`（`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`）-এ পৰিচালনা কৰে, আৰু ষ্ট’ৰেজ অ্যাক্সেছ একেবাৰে `anydb_spi_kv::KvStore`-ৰ ষ্টেটিক ইণ্টাৰফেচৰ জৰিয়তে সংযুক্ত কৰা হয়।

## মডিউল আৰু প্ৰ’ট’ক’ল এছেম্বলি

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

## মূল এক্সপ’ৰ্টসমূহ

- `PgModule`: `anydb_pg_engine`-ৰ পৰা পোৱা PostgreSQL প্ৰ’ট’ক’ল মডিউলৰ বিৱৰণ; ডিফ’ল্ট প’ৰ্ট `5432` আৰু কী-স্পেচ ছাফিক্স `"pg"`।
- `EngineModuleDesc`: ইয়াত `engine: EngineId`, `default_port: u16` আৰু `keyspace_suffix: &'static str` অন্তৰ্ভুক্ত; ইয়াক `module_desc::<M>()`-ৰ জৰিয়তে প্ৰজেক্ট কৰি `module_li()`-ত বৰ্তমান কম্পাইল কৰি সক্ৰিয় কৰা মডিউলসমূহ এনুমেৰেট কৰা হয়।
- `module_addr`: দিয়া লিছেনিং ঠিকনা `base`-ৰ IP আৰু `EngineModuleDesc::default_port`-ৰ ভিত্তিত মডিউলৰ লিছেনিং ঠিকনা সৃষ্টি কৰে।
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`-ৰ ভিত্তিত নিৰ্মিত ষ্টেটিক ডিছ্পেচিং প্ৰ’ট’ক’ল সেৱা টাইপ, যিয়ে `anydb_spi_net::ProtocolServerSpi` বাস্তৱায়ন কৰে।
- `open_protocol_server`: `Rc<EngineCtx<B>>`, অপচনেল ডিফ’ল্ট টেনেণ্ট `default_org`, `ServerCfg` আৰু `NetCfg`-ৰ সহায়ত `PgProtocolServer<B, C>` এছেম্বল কৰে।
- `server_module_set`: `PgModule` অন্তৰ্ভুক্ত কৰি কম্পাইল-সময়ৰ ষ্টেটিক `ServerModuleSet` নিৰ্মাণ কৰে।

## ফিচাৰ সুইচ

বৰ্তমান পেকেজটোৱে কেৱল PostgreSQL-ৰ অন্তৰ্নিহিত এক্সটেণচন আৰু ABI সুইচহে উপলব্ধ কৰায়（ডিফ’ল্টভাৱে `default = ["builtin_all", "pg_abi"]` সক্ৰিয়）:

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` আৰু `pgext`—সকলো একেলগে সক্ৰিয় কৰে।
- `pg_abi`: `anydb_pg_engine/pg_abi`-ক পাৰদৰ্শীভাৱে সক্ৰিয় কৰে।

## কনফিগাৰেচন আৰু ষ্ট’ৰেজ স্থাপত্য

এম্বেডেড আৰু ৰানটাইম কনফিগাৰেচন `AnyDbConfig` `anydb_runtime`（আৰু `anydb_pg_engine`-ৰ পৰা পুনঃএক্সপ’ৰ্ট কৰা）-এ সংজ্ঞায়িত কৰে; ইয়াত ল’কেল ডেটা ডাইৰেক্টৰি `data_dir`, মাল্টি-ন’ড পিয়াৰ এণ্ডপইণ্ট `peer_endpoint_li`, কী-স্পেচ প্ৰিফিক্স `keyspace`, মূল প্লেনিংৰ `worker_core_cnt` / `pin_cpu_li`, অপাৰেটৰ মেমৰি `work_mem` আৰু পেজিং ৱিণ্ড’ `paging_min` / `paging_max`, ডিফ’ল্ট টাইমআউট টেমপ্লেট `default_org_timeout`, AutoID কেছ `autoid`, `on_conflict_defer_autoid`, TLS লিছেনিং নীতি（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）আৰু মেজাৰমেণ্ট ফ্লাছ পেৰামিটাৰ `usage_flush_interval_ms` / `usage_hourly_retention_day` অন্তৰ্ভুক্ত।

সকলো কী-স্পেচ ভিউ আৰু ট্ৰেঞ্জেকচনৰ ৰিড-ৰাইট অ্যাক্সেছ `anydb_spi_kv::KvStore`-ৰ ষ্টেটিক জেনেৰিক ইণ্টাৰফেচৰ জৰিয়তে সংযুক্ত কৰা হয়:

- প্ৰডাকচন ডেমন প্ৰচেছত `anydb_srv`-এ শাৰ্ড লিজ আৰু অবজেক্ট ষ্ট’ৰেজ লিংক（`ShardMgr` + `KvRpcClient` + `ObjStore`）ৰ জৰিয়তে `KvStore` এডাপ্টেচন বাস্তৱায়ন কৰে;
- টেষ্টিং আৰু এম্বেডেড ভেৰিফিকেচনত `KvStore` বাস্তৱায়ন কৰা ষ্ট’ৰেজ ইনষ্টেন্স（যেনে `anydb_mock_kv::spi::ScopedMemKvStore`）পোনপটীয়াকৈ পাৰি দি, `EngineCtx::from_backend`, `SessionHandle` বা `AnyDbBuilder`-ৰ সৈতে একক-কোৰ বা মাল্টি-কোৰ টপ’লজি নিৰ্মাণ কৰিব পাৰি।

মূল কনফিগাৰেচন সীমাবদ্ধতাসমূহ:

- `default_org_timeout` কেৱল `CREATE ORG`-ৰ জৰিয়তে টেনেণ্ট সৃষ্টি কৰাৰ সময়ত ডিফ’ল্ট টেমপ্লেট হিচাপে ব্যৱহৃত হয়; ডিফ’ল্ট `0` অৰ্থ সীমা নথকা। ছেশ্যনৰ কাৰ্যকৰী টাইমআউট টেনেণ্ট, ডেটাবেছ, ৰ’ল আৰু ছেশ্যন—এই চাৰি স্তৰৰ শূন্যেতৰ কনফিগাৰেচনসমূহৰ মাজৰ সৰ্বনিম্ন মান লয়।
- `tls_mode`-ৰ ডিফ’ল্ট মান `TlsMode::Disabled`; কেৱল সনদৰ বাবে `tls_cert` / `tls_key` কনফিগাৰ কৰিলে TLS স্বয়ংক্ৰিয়ভাৱে সক্ৰিয় নহয়; `TlsMode::Require` ব্যৱহাৰ কৰিবলৈ সনদ আৰু প্ৰাইভেট কী—দুয়োটাই প্ৰদান কৰিব লাগিব।
- `worker_core_cnt`-ৰ মান `1`-তকৈ কম হ’ব নোৱাৰে, আৰু `paging_min`-এ `paging_max`-ক অতিক্ৰম কৰিব নোৱাৰে।
