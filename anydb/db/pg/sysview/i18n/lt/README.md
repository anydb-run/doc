# anydb_sysview

PostgreSQL 19 virtualieji sistemos katalogai: realiuoju laiku sudaro `pg_catalog` ir `information_schema`, nerašo į diską, nekopijuoja ir nelaukia sinchronizavimo.

Tai išsprendžia sistemos lentelių pertekliaus problemą kelių organizacijų aplinkoje: milijonas lentelių nesukuria milijono fizinių katalogo eilučių, o klientui matomi objektai visada atitinka dabartinį katalogą.

## Skanavimas

`VirtualSysTableScan` eilutes pateikia srautiniu būdu po blokus. Per perimetrimą atminties apimtis pastovi; predikatai `oid = X`, `attrelid = X` arba `(relnamespace, relname)` suprantami kaip vienas `SYS_META_OID` taškinis užklausos veiksmas, todėl visoje erdvėje pavadinimų neperžengiama.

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

`SessionAuth` `RoleScope` nustato fizinį matomumo diapazoną: duomenų bazės lygio vaidmuo gali skaityti tik dabartinę duomenų bazę, organizacijos administratorius – visą organizaciją, o klasterio supernaudotojas – kelias organizacijas. Izoliacija tarp organizacijų nepriklauso nuo SQL `WHERE`.

Statinis žodynas generuojamas kompiliacijos metu: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ir kt. Užklausoms krūvos atmintis neskiriama.

## Katalogo aprėptis

- Pagrindiniame kataloge atspindimi PG 17/18/19 stulpelių evoliucijos pokyčiai: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` atspindi lentelės eilučių saugumo jungiklį, `pg_attribute.attgenerated`, taip pat paslėpti `tableoid` ir `xmin`.
- Sekų, apribojimų, numatytųjų reikšmių, politikų ir trigerių OID generuojami iš tos pačios momentinės nuotraukos lygio priskyrimo lentelės nustatyta tvarka: FNV-1a sėkla ir tiesinis zondavimas; pirmiausia išsaugomos jau saugomos OID, todėl keli objektai niekada negauna to paties numerio.
- `pg_roles`, `pg_user`, `pg_authid` ir `pg_db_role_setting` sudaromi iš organizacijos vaidmenų katalogo: jungčių limitas, galiojimo laikas ir leidimų žymenys imami iš vaidmens metaduomenų, o duomenų bazės bei vaidmens laiko limitai atskirai projektuojami kaip nustatymų eilutės; jei šaltinis nepateikia vaidmens metaduomenų, grįžtama prie pačios sesijos vaidmens.
- `pg_database.datconnlimit` atspindi duomenų bazės ryšių limitą; `0` (paveldima / neribota) atitinka `-1`.
- Stebėjimo vaizdai apima pgAdmin 4 prietaisų skydą ir objektų medį: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ir kt. `rolbypassrls` atspindi tikrąjį vaidmens `BYPASSRLS` atributą; supernaudotojui grąžinama `true`.
- Visas `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ir kt.
- `pg_trigger` iš išorinių raktų generuoja vidinių trigerių eilutes; `pg_policy`/`pg_policies` projektuoja politikos komandas, atlaidų arba griežtą režimą bei vaidmenų sąrašą, o `pg_policies.schemaname` nustatomas pagal lentelės schemą; `information_schema.triggers` ir `information_schema.sequences` realiuoju laiku sudaromi iš lentelių ir sekų katalogų.

## Apmokestinimo vaizdai

`pg_stat_org_usage` (9001) iki `pg_billing_current` (9005) – tai tik skaitymo virtualieji vaizdai, kuriems kiekvienai organizacijai nereikia saugyklos.

`storage_byte_sec` naudoja `u128` ir atidėtą perskaičiavimą: nenaudojamos duomenų bazės neužrašo tuščių kibirų, o skaitant dabartinis loginis dydis dauginamas iš praėjusių sekundžių skaičiaus. `pg_stat_org_usage` visas matomas tos pačios organizacijos duomenų bazes sujungia į vieną eilutę; `pg_billing_current` reikšmės `storage_gb_month` ir `storage_gib_month` taip pat apskaičiuojamos remiantis perskaičiuotais baitsekundžiais.

## Sistemos funkcijos

`SysFuncEval` vertina `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, leidimų ir aprašų funkcijas bei kitas funkcijas. Trigerių, taisyklių ir skaidinių aprašai pagal OID užklauso naudojami pasitelkiant neprivalomus `MetaSource` metodus, o indeksai ir apribojimai ieškomi visame sesijai matomame diapazone (organizacijos administratoriai ir klasterio supernaudotojai gali ieškoti per kelias duomenų bazes); jei duomenų nėra, grąžinama klaida, kad objektas nerastas. `pg_get_viewdef` taip pat priima vaizdo OID; `pg_database_size` ieško dabartinėje matomoje duomenų bazėje ir įtraukia indeksų baitus. `set_config` atlikti pakeitimai matomi toje pačioje sesijoje.
