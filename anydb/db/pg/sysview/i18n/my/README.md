# anydb_sysview

PostgreSQL 19 ၏ virtual system catalog များ- `pg_catalog` နှင့် `information_schema` တို့ကို အချိန်နှင့်တစ်ပြေးညီ ဖန်တီးပေးပြီး disk တွင် မသိမ်းဆည်း၊ copy မလုပ်၊ synchronization ကိုလည်း မစောင့်ပါ။

ထိုအရာသည် မဟာဌာန် အများစု ပါဝင်သော အခြေအနေများတွင် စနစ်ဇွဲ တိုးပွားခြင်း ပြဿနာကို ဖြေရှင်းသည် — တစ်သိန်း ကွန်ရက်များ သည် တစ်သိန်း ဖရီးခိုင်းစ် ကို မထုတ်လုပ်ပါ၊ ကရိယာနား ကြည့်ရှုသော အရာများ သည် လက်ရှိ ဖရီးခိုင်းစ် နှင့် အမြဲ တူညီပါသည်။

## စကင်ဖတ်ခြင်း

`VirtualSysTableScan` သည် ဘလောက်အလိုက် stream လုပ်ကာ row များကို ထုတ်ပေးသည်။ Enumeration လုပ်စဉ် memory သုံးစွဲမှု တည်ငြိမ်နေပြီး၊ `oid = X`၊ `attrelid = X` သို့မဟုတ် `(relnamespace, relname)` ကဲ့သို့ predicate များကို `SYS_META_OID` တစ်ချက်တည်း ရှာဖွေမှုတစ်ကြိမ်အဖြစ် parse လုပ်သဖြင့် namespace တစ်ခုလုံးကို မလှည့်ရှာပါ။

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` ၏ `RoleScope` သည် ဖရီးခိုင်းစ် ကြည့်ရှုနိုင်သော သမိုင်းကို ဆုံးဖြတ်သည် — ဇွဲအဆင့် role များ သည် လက်ရှိ ဇွဲကို သာ ပြတ်ရှုသည်၊ မဟာဌာန် admin သည် မဟာဌာန် တစ်ခုလုံးကို ပြတ်ရှုသည်၊ ကလပ်စပ် super user သည် မဟာဌာန်များ ကြားတွင် ပြတ်ရှုသည်။ မဟာဌာန်များ ကြား ကိုယ်ရေးကိုယ်တာ သည် SQL `WHERE` ပေါ် မမူဝါဒပါ။

Static dictionary များကို compile လုပ်စဉ်တွင် ဖန်တီးသည်- `pg_type`၊ `pg_proc`၊ `pg_operator`၊ `pg_am`၊ `pg_cast`၊ `pg_language`၊ `pg_collation`၊ `pg_tablespace` စသည်တို့ဖြစ်ပြီး၊ query များအတွက် heap memory ကို allocate မလုပ်ပါ။

## Catalog လွှမ်းခြုံမှု

- အဓိက catalog များတွင် PG 17/18/19 ၏ column ဆင့်ကဲပြောင်းလဲမှုများ ပါဝင်သည်- `pg_constraint.contype = 'n'`၊ `conenforced`၊ `conperiod`၊ `pg_database.datlocale`၊ `pg_class.relallfrozen`၊ ဇယား၏ row security ဖွင့်/ပိတ်အခြေအနေကို ထင်ဟပ်စေသော `pg_class.relrowsecurity`၊ `pg_attribute.attgenerated` နှင့် implicit `tableoid`၊ `xmin` တို့ဖြစ်သည်။
- Sequence၊ constraint၊ default value၊ policy နှင့် trigger များ၏ OID များကို snapshot အဆင့် ခွဲဝေမှုပုံစံတစ်ခုတည်းမှ သတ်မှတ်အစဉ်အတိုင်း ဖန်တီးသည်- FNV-1a seed နှင့် linear probing ကို အသုံးပြုပြီး၊ သိမ်းဆည်းထားပြီးသော OID များကို ဦးစွာထိန်းသိမ်းကာ object အများအပြားတွင် နံပါတ်ထပ်ခြင်း ဘယ်တော့မှ မဖြစ်စေပါ။
- `pg_roles`၊ `pg_user`၊ `pg_authid` နှင့် `pg_db_role_setting` များ သည် မဟာဌာန် role ဖရီးခိုင်းစ် မှ တွဲစိတ်ပါ — connection limit၊ သက်တမ်း နှင့် permission flag များ သည် role metadata မှ ယူယူ၊ ဇွဲ နှင့် role ၏ timeout limit များ သည် သီးသန့် setting row များအဖြစ် ပုံသေခတ်၊ source မှ role metadata မပေးပါက session ကိုယ်တိုင် role သို့ ပြန်သွားသည်။
- `pg_database.datconnlimit` က database ချိတ်ဆက်မှုအကန့်အသတ်ကို ထင်ဟပ်စေပြီး၊ `0` (အမွေဆက်ခံ/အကန့်အသတ်မရှိ) ကို `-1` အဖြစ် ပြောင်းလဲဖော်ပြသည်။
- စောင့်ကြည့်မှု view များက pgAdmin 4 dashboard နှင့် object tree ကို လွှမ်းခြုံသည်- `pg_stat_activity`၊ `pg_stat_gssapi`၊ `pg_stat_ssl`၊ `pg_stat_database`၊ `pg_stat_all_tables`၊ `pg_statio_all_*`၊ `pg_statio_all_sequences`၊ `pg_stat_replication`၊ `pg_stat_subscription`၊ `pg_stat_subscription_stats` စသည်တို့ဖြစ်သည်။ `rolbypassrls` က role ၏ အမှန်တကယ် `BYPASSRLS` attribute ကို ထင်ဟပ်စေပြီး၊ superuser များအတွက် true သို့ fallback လုပ်သည်။
- အပြည့်အစုံ `information_schema`- `tables`၊ `columns`၊ `views`၊ `schemata`၊ `table_constraints`၊ `key_column_usage`၊ `routines`၊ `parameters`၊ `triggers`၊ `sequences` စသည်တို့ဖြစ်သည်။
- `pg_trigger` က foreign key များအတွက် internal trigger row များကို ထုတ်ပေးပြီး၊ `pg_policy`/`pg_policies` က policy command များ၊ permissive သို့မဟုတ် restrictive mode များနှင့် role စာရင်းများကို ဖော်ပြပေးကာ၊ `pg_policies.schemaname` ကို ဇယားတည်ရှိသော schema မှ ဆုံးဖြတ်ရယူသည်။ `information_schema.triggers` နှင့် `information_schema.sequences` တို့ကို table နှင့် sequence catalog များမှ အချိန်နှင့်တစ်ပြေးညီ ဖန်တီးသည်။

## ငွေတောင်းခံမှုဆိုင်ရာ View များ

`pg_stat_org_usage` (9001) မှ `pg_billing_current` (9005) အထိ သည် ပြတ်ရှုခြင်းသာ ကြိုစခံ ဟန်ခိုင်း များ ဖြစ်ပြီး၊ မဟာဌာန် တစ်ခုလျှင် storage သုည ဖြစ်သည်။

`storage_byte_sec` သည် `u128` နှင့် lazy carry-over ကို အသုံးပြုသည် — အပိတ်သက် ဇွဲများ သည် empty bucket များကို မရေးပါ၊ ပြတ်ရှုသည့်အခါ လက်ရှိ logical size နှင့် ကြာမြင့်သော စက္ကန့်အရေအတွက် မျှလိုက်သည်။ `pg_stat_org_usage` သည် တစ်မဟာဌာန် တစ်ခု၏ ကြည့်ရှုနိုင်သော ဇွဲများအားလုံးကို row တစ်လျှင် အဖြစ် တွဲစိတ်သည်၊ `pg_billing_current` ၏ `storage_gb_month`၊ `storage_gib_month` များ သည် carry-over ပြီးနောက် byte-second ပေါ် အခြေခံ ချိတ်စည်းသည်။

## System Function များ

`SysFuncEval` သည် `version()`၊ `current_database()`၊ `current_setting()`၊ `set_config()`၊ `format_type()`၊ `pg_get_expr()`၊ `pg_get_viewdef()`၊ `pg_get_triggerdef()`၊ `pg_get_ruledef()`၊ `pg_get_partkeydef()`၊ `pg_get_partbounddef()`၊ `pg_size_pretty()`၊ permission နှင့် description function များကို တွက်ချက်သည်။ Trigger၊ rule နှင့် partition descriptor များ သည် `MetaSource` ၏ optional method များမှတစ်ဆင့် OID ဖြင့် တွေ့ရှုခြင်း ရှိပြီး၊ index နှင့် constraint ရှာဖွေမှု သည် session ၏ ကြည့်ရှုနိုင်သော scope ကို ခြုံသိမ်းသည် (မဟာဌာန် admin နှင့် ကလပ်စပ် super user သည် ဇွဲများ ကြားတွင် ရှာနိုင်သည်)၊ မရှိပါက not found error ပြန်လှည့်သည်။ `pg_get_viewdef` သည် view OID ကိုလည်း လက်ခံသည်၊ `pg_database_size` သည် လက်ရှိ ကြည့်ရှုနိုင်သော ဇွဲတွင် ရှာဖွေပြီး index byte များကို ချိတ်သည်။ `set_config` ၏ ပြောင်းလဲမှုများ သည် တစ် session တစ်ခုအတွင်း တွေ့ရှိနိုင်သည်။
