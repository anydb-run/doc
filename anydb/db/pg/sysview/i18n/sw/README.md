# anydb_sysview

Makadirio ya mfumo bandia ya PostgreSQL 19: huunda `pg_catalog` na `information_schema` kwa wakati halisi, bila kuandika kwenye diski, bila kukuza, bila kusubiri usawazishaji.

Inatatua tatizo la kupanuka kwa jedwali la mfumo katika hali ya watumiaji kadhaa: jedwali milioni moja halizalishi mistari milioni moja ya makadirio ya kimwili, na vitu vinavyoonekana kwa mteja daima vinaendana na makadirio ya sasa.

## Kuskeni

`VirtualSysTableScan` hutolea mistari kwa mtiririko kwa vipande. Wakati wa kuorodhesha, kumbukumbu hubaki thabiti; masharti kama `oid = X`, `attrelid = X` au `(relnamespace, relname)` huchanganuliwa kuwa utafutaji mmoja wa `SYS_META_OID`, bila kuvuka nafasi nzima ya majina.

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

`RoleScope` ya `SessionAuth` huamua eneo linaloonekana kimwili: nafasi ya kiwango cha hifadhidata huangalia tu hifadhidata ya sasa, msimamizi wa mwenyeji huangalia mwenyeji mzima, na mtumiaji mkuu wa kundi huangalia mwenyeji mbalimbali. Kutenganisha mwenyeji mbalimbali hakutegemei `WHERE` ya SQL.

Kamusi tuli huundwa wakati wa uundaji: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` na nyinginezo; maombi hayagawii kumbukumbu ya heap.

## Ufunikaji wa makadirio

- Makadirio ya msingi yanajumuisha mabadiliko ya safu za PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` inayowakilisha swichi ya usalama wa mistari ya jedwali, `pg_attribute.attgenerated`, pamoja na `tableoid` na `xmin` zisizoonekana.
- OID za mfuatano, vikwazo, thamani chaguo-msingi, sera na vitendaji huundwa na jedwali moja la kiwango cha snapshot kwa mpangilio thabiti: chachu ya FNV-1a pamoja na uchunguzi wa mstari; OID zilizohifadhiwa hapo awali hushikiliwa, na vitu vingi havitarajiwi kushiriki namba ileile.
- `pg_roles`, `pg_user`, `pg_authid` na `pg_db_role_setting` huundwa kutoka kwa makadirio ya nafasi za mwenyeji: kikomo cha muunganisho, muda wa uhalali na alama za ruhusa hutolewa kutoka kwa metadeta ya nafasi; mipaka ya muda ya hifadhidata na nafasi huonyeshwa kama mistari ya mipangilio; metadeta ya nafasi isipopatikana, hudumu hutumia nafasi ya mkao mwenyewe.
- `pg_database.datconnlimit` huonyesha kikomo cha muunganisho cha hifadhidata; `0` (kurithi/kikomo hakijawekwa) hurekebishwa kuwa `-1`.
- Maoni ya ufuatiliaji yanafunika dashibodi na mti wa vitu vya pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` na nyinginezo. `rolbypassrls` huonyesha sifa halisi ya `BYPASSRLS` ya nafasi; kwa mtumiaji mkuu, hudumu kurejea kuwa kweli.
- `information_schema` kamili: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` na nyinginezo.
- `pg_trigger` huunda mistari ya ndani ya vitendaji kutokana na ufunguo wa kigeni; `pg_policy`/`pg_policies` huonyesha amri za sera, hali ya upole au ukali na orodha ya nafasi; `pg_policies.schemaname` huchanganuliwa kutoka kwa muundo unaomiliki jedwali; `information_schema.triggers` na `information_schema.sequences` huundwa kwa wakati halisi kutoka kwa makadirio ya jedwali na mfuatano.

## Maoni ya utoaji wa gharama

`pg_stat_tenant_usage` (9001) hadi `pg_billing_current` (9005) ni maoni bandia ya kusoma tu, na kila mwenyeji hutumia hifadhidata sifuri.

`storage_byte_sec` hutumia `u128` na uhamishaji uliochelewa: hifadhidata zisizotumika haziiandikii vijiko vya mtupu; wakati wa kusoma, ukubwa wa sasa wa kimantiki huzalishwa kwa sekunde zilizopita. `pg_stat_tenant_usage` hujumuisha hifadhidata zote zinazoonekana za mwenyeji huo katika mstari mmoja; `storage_gb_month` na `storage_gib_month` za `pg_billing_current` pia huhesabiwa kutokana na sekunde za byte zilizohamishwa.

## Funksioni za mfumo

`SysFuncEval` huchanganua `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, na funksioni za ruhusa na maelezo. Maelezo ya vitendaji, kanuni na sehemu hutafutwa kwa OID kupitia mbinu chaguo za `MetaSource`; utafutaji wa fahirisi na vikwazo unafunika eneo linaloonekana kwa mkao (wasimamizi wa mwenyeji na watumiaji wakuu wa kundi wanaweza kuvuka hifadhidata), na hitilafu ya kutopatikana hukuruzwa ikiwa haijapatikana. `pg_get_viewdef` pia inakubali OID ya mtazamo; `pg_database_size` hutafuta katika hifadhidata inayoonekana kwa sasa na kujumuisha byte za fahirisi. Mabadiliko ya `set_config` huonekana ndani ya mkao huo huo.
