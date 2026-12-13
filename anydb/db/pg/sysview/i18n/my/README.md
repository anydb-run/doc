# anydb_sysview

PostgreSQL 19 ၏ virtual system catalog များ- `pg_catalog` နှင့် `information_schema` တို့ကို အချိန်နှင့်တစ်ပြေးညီ ဖန်တီးပေးပြီး disk တွင် မသိမ်းဆည်း၊ copy မလုပ်၊ synchronization ကိုလည်း မစောင့်ပါ။

၎င်းက multi-tenant ပတ်ဝန်းကျင်များတွင် system table များ များပြားဝန်းရံလာမှုပြဿနာကို ဖြေရှင်းပေးသည်- ဇယားတစ်သန်းရှိခြင်းက ရုပ်ပိုင်းဆိုင်ရာ catalog တွင် row တစ်သန်း မဖြစ်ပေါ်စေဘဲ၊ client များမြင်ရသော object များသည် လက်ရှိ catalog နှင့် အမြဲ ကိုက်ညီနေသည်။

## စကင်ဖတ်ခြင်း

`VirtualSysTableScan` သည် ဘလောက်အလိုက် stream လုပ်ကာ row များကို ထုတ်ပေးသည်။ Enumeration လုပ်စဉ် memory သုံးစွဲမှု တည်ငြိမ်နေပြီး၊ `oid = X`၊ `attrelid = X` သို့မဟုတ် `(relnamespace, relname)` ကဲ့သို့ predicate များကို `SYS_META_OID` တစ်ချက်တည်း ရှာဖွေမှုတစ်ကြိမ်အဖြစ် parse လုပ်သဖြင့် namespace တစ်ခုလုံးကို မလှည့်ရှာပါ။

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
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

`SessionAuth` ၏ `RoleScope` က ရုပ်ပိုင်းဆိုင်ရာ မြင်နိုင်သည့်နယ်ပယ်ကို ဆုံးဖြတ်သည်- database အဆင့် role များသည် လက်ရှိ database ကိုသာ ဖတ်နိုင်ပြီး၊ tenant admin များက tenant တစ်ခုလုံးကို ဖတ်နိုင်ကာ၊ cluster superuser များက tenant များကို ဖြတ်ကျော်နိုင်သည်။ Tenant များကြား ခွဲခြားမှုသည် SQL `WHERE` ပေါ် မမှီခိုပါ။

Static dictionary များကို compile လုပ်စဉ်တွင် ဖန်တီးသည်- `pg_type`၊ `pg_proc`၊ `pg_operator`၊ `pg_am`၊ `pg_cast`၊ `pg_language`၊ `pg_collation`၊ `pg_tablespace` စသည်တို့ဖြစ်ပြီး၊ query များအတွက် heap memory ကို allocate မလုပ်ပါ။

## Catalog လွှမ်းခြုံမှု

- အဓိက catalog များတွင် PG 17/18/19 ၏ column ဆင့်ကဲပြောင်းလဲမှုများ ပါဝင်သည်- `pg_constraint.contype = 'n'`၊ `conenforced`၊ `conperiod`၊ `pg_database.datlocale`၊ `pg_class.relallfrozen`၊ ဇယား၏ row security ဖွင့်/ပိတ်အခြေအနေကို ထင်ဟပ်စေသော `pg_class.relrowsecurity`၊ `pg_attribute.attgenerated` နှင့် implicit `tableoid`၊ `xmin` တို့ဖြစ်သည်။
- Sequence၊ constraint၊ default value၊ policy နှင့် trigger များ၏ OID များကို snapshot အဆင့် ခွဲဝေမှုပုံစံတစ်ခုတည်းမှ သတ်မှတ်အစဉ်အတိုင်း ဖန်တီးသည်- FNV-1a seed နှင့် linear probing ကို အသုံးပြုပြီး၊ သိမ်းဆည်းထားပြီးသော OID များကို ဦးစွာထိန်းသိမ်းကာ object အများအပြားတွင် နံပါတ်ထပ်ခြင်း ဘယ်တော့မှ မဖြစ်စေပါ။
- `pg_roles`၊ `pg_user`၊ `pg_authid` နှင့် `pg_db_role_setting` တို့ကို tenant role catalog မှ ဖန်တီးသည်- ချိတ်ဆက်မှုအကန့်အသတ်၊ သက်တမ်းကုန်ဆုံးချိန်နှင့် permission flag များကို role metadata မှ ရယူပြီး၊ database နှင့် role တို့၏ timeout limit များကို setting row များအဖြစ် သီးသန့်ဖော်ပြပေးသည်။ ရင်းမြစ်က role metadata မပေးထားပါက session ၏ ကိုယ်ပိုင် role သို့ fallback လုပ်သည်။
- `pg_database.datconnlimit` က database ချိတ်ဆက်မှုအကန့်အသတ်ကို ထင်ဟပ်စေပြီး၊ `0` (အမွေဆက်ခံ/အကန့်အသတ်မရှိ) ကို `-1` အဖြစ် ပြောင်းလဲဖော်ပြသည်။
- စောင့်ကြည့်မှု view များက pgAdmin 4 dashboard နှင့် object tree ကို လွှမ်းခြုံသည်- `pg_stat_activity`၊ `pg_stat_gssapi`၊ `pg_stat_ssl`၊ `pg_stat_database`၊ `pg_stat_all_tables`၊ `pg_statio_all_*`၊ `pg_statio_all_sequences`၊ `pg_stat_replication`၊ `pg_stat_subscription`၊ `pg_stat_subscription_stats` စသည်တို့ဖြစ်သည်။ `rolbypassrls` က role ၏ အမှန်တကယ် `BYPASSRLS` attribute ကို ထင်ဟပ်စေပြီး၊ superuser များအတွက် true သို့ fallback လုပ်သည်။
- အပြည့်အစုံ `information_schema`- `tables`၊ `columns`၊ `views`၊ `schemata`၊ `table_constraints`၊ `key_column_usage`၊ `routines`၊ `parameters`၊ `triggers`၊ `sequences` စသည်တို့ဖြစ်သည်။
- `pg_trigger` က foreign key များအတွက် internal trigger row များကို ထုတ်ပေးပြီး၊ `pg_policy`/`pg_policies` က policy command များ၊ permissive သို့မဟုတ် restrictive mode များနှင့် role စာရင်းများကို ဖော်ပြပေးကာ၊ `pg_policies.schemaname` ကို ဇယားတည်ရှိသော schema မှ ဆုံးဖြတ်ရယူသည်။ `information_schema.triggers` နှင့် `information_schema.sequences` တို့ကို table နှင့် sequence catalog များမှ အချိန်နှင့်တစ်ပြေးညီ ဖန်တီးသည်။

## ငွေတောင်းခံမှုဆိုင်ရာ View များ

`pg_stat_tenant_usage` (9001) မှ `pg_billing_current` (9005) အထိသည် read-only virtual view များဖြစ်ပြီး၊ tenant တစ်ခုချင်းစီအတွက် storage လုံးဝမလိုအပ်ပါ။

`storage_byte_sec` က `u128` နှင့် နောက်မှစုဆောင်းတွက်ချက်ခြင်းစနစ်ကို အသုံးပြုသည်- အလုပ်မလုပ်နေသော database များအတွက် bucket ဗလာများ မရေးထည့်ဘဲ၊ ဖတ်ရှုစဉ်တွင် လက်ရှိ logical size ကို ကုန်လွန်ခဲ့သော စက္ကန့်အရေအတွက်နှင့် မြှောက်တွက်သည်။ `pg_stat_tenant_usage` က tenant တစ်ခုတည်း၏ မြင်နိုင်သော database အားလုံးကို row တစ်ခုတည်းအဖြစ် စုစည်းပေးပြီး၊ `pg_billing_current` ၏ `storage_gb_month` နှင့် `storage_gib_month` တို့ကိုလည်း စုဆောင်းပြီးသော byte-second များအပေါ် အခြေခံတွက်ချက်သည်။

## System Function များ

`SysFuncEval` က `version()`၊ `current_database()`၊ `current_setting()`၊ `set_config()`၊ `format_type()`၊ `pg_get_expr()`၊ `pg_get_viewdef()`၊ `pg_get_triggerdef()`၊ `pg_get_ruledef()`၊ `pg_get_partkeydef()`၊ `pg_get_partbounddef()`၊ `pg_size_pretty()`၊ permission နှင့် description function များ စသည်တို့ကို တွက်ချက်အကဲဖြတ်သည်။ Trigger၊ rule နှင့် partition descriptor များကို `MetaSource` ၏ optional method များမှတဆင့် OID အလိုက် ရှာဖွေပြီး၊ index နှင့် constraint ရှာဖွေမှုများက session ၏ မြင်နိုင်သည့်နယ်ပယ်ကို လွှမ်းခြုံသည် (tenant admin များနှင့် cluster superuser များက database များကို ဖြတ်ကျော်နိုင်သည်)။ မတွေ့ရှိပါက မတွေ့ရှိသည့် error ကို ပြန်ပေးသည်။ `pg_get_viewdef` က view OID ကိုလည်း လက်ခံသည်။ `pg_database_size` က လက်ရှိမြင်နိုင်သော database များအတွင်း ရှာဖွေပြီး index byte များကိုလည်း ထည့်သွင်းတွက်ချက်သည်။ `set_config` ၏ ပြောင်းလဲမှုများကို session တစ်ခုတည်းအတွင်း မြင်နိုင်သည်။
