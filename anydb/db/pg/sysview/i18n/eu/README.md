# anydb_sysview

PostgreSQL 19ren sistema-direktorio birtuala: `pg_catalog` eta `information_schema` denbora errealean sintetizatzen ditu, diskoan ez du idazten, ez du kopiatzen, ez du sinkronizazioari eusten.

Horrek erakundeen arteko egoeretan sistema-taulen puztearen arazoa konpontzen du: milioi bat taulak ez du milioi bat erregistroko zerrenda fisikoa sortzen, eta bezeroak ikusten dituen objektuak beti bat datoz uneko zerrendarekin.

## Eskaneatzea

`VirtualSysTableScan`-ek ilarak blokeka eta fluxu bidez emititzen ditu. Zenbaketan memoria konstantea da; `oid = X`, `attrelid = X` edo `(relnamespace, relname)` predikatuak `SYS_META_OID`-ren puntu-bilaketa bakarra gisa analizatzen dira, eta ez dute izen-tarteko osoa zeharkatzen.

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

`SessionAuth`-ko `RoleScope`-k definitzen du fisikoki ikusgarri den eremua: biltegiko errolik soilik uneko biltegia irakur dezake, erakundeko administratzaileak erakunde osoa irakur dezake, eta klusterrako supererabiltzaileak erakundeen artean jardun dezake. Erakundeen arteko isolamendua ez da SQL-eko `WHERE`-n oinarritzen.

Zeinugai estatikoak konpilazio-fasean sortzen dira: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` eta abar; bilaketek ez dute pila-memoria esleitzen.

## Direktorioaren estaldura

- Nukleoko direktorioak PG 17/18/19ren zutabe-bilakaera biltzen du: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (taularen ilar-segurtasunaren etengailua adierazten du), `pg_attribute.attgenerated`, baita `tableoid` eta `xmin` implicituak ere.
- Segiden, mugen, balio lehenetsien, politikoen eta abiarazleen OIDak argazki-mailako banaketa-taula berean ordena finkoan sortzen dira: FNV-1a hasieratzailea eta bilaketa lineala erabiliz; lehenik gordetako OIDak gordetzen dira, eta objektu anitzek ez dute inoiz OID bera partekatzen.
- `pg_roles`, `pg_user`, `pg_authid` eta `pg_db_role_setting` erakundeko erol-zerrendatik sintetizatzen dira: konekzio-muga, balio-aldia eta baimen-adierazleak erolaren metadatatik hartzen dira; datu-basearen eta erolaren denbora-mugak, berriz, konfigurazio-erregistro gisa proiektatzen dira; iturriak erolaren metadaturik ematen ez badu, saioaren berezko erolera itzultzen da.
- `pg_database.datconnlimit`-ek base-datuaren konexio-muga adierazten du; `0` (ondorengotza/mugarik gabe) `-1`-ra mapatzen da.
- Monitorizazio-bistaek pgAdmin 4ko panelaren eta objektuen zuhaitzaren estaldura egiten dute: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` eta abar. `rolbypassrls`-ek errolaren benetako `BYPASSRLS` propietatea adierazten du; supererabiltzaileentzat, balioa `true`-ra itzultzen da.
- `information_schema` osoa: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` eta abar.
- `pg_trigger`-ek kanpo-klabeen bidez barneko abiarazle-ilarak sortzen ditu; `pg_policy`/`pg_policies`-ek politika-aginduak, modu leun edo murriztua eta erroleen zerrenda proiektatzen ditu; `pg_policies.schemaname` taularen eskupekoaren arabera analizatzen da. `information_schema.triggers` eta `information_schema.sequences` taula- eta segida-direktorioetatik denbora errealean sintetizatzen dira.

## Fakturazio-bista

`pg_stat_org_usage`（9001）eta `pg_billing_current`（9005）irakurketa-soilik diren ikuspegi birtualak dira, erakunde bakoitzeko biltegiratze-eskudiru nulua duela.

`storage_byte_sec`-k `u128` eta atzeratutako transferentzia erabiltzen ditu: inaktibo dauden biltegiek ez dute hutsik dagoen ontzirik idazten; irakurtzean, uneko tamaina logikoak igarotako segundoen biderkatzailea erabiltzen da. `pg_stat_org_usage`-k erakunde bereko ikusgarri dauden biltegi guztiak erregistro bakar batean biltzen ditu; `pg_billing_current`-eko `storage_gb_month` eta `storage_gib_month` ere transferitutako byte-segundoen oinarritzean kalkulatzen dira.

## Sistema-funtzioak

`SysFuncEval`-ek `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, baimen- eta deskribapen-funtzioak eta abar ebaluatzen ditu. Trakatzaileak, arauak eta partizio-deskribatzaileak `MetaSource`-ko metodo aukerakoen bidez OIDaren arabera bilatzen dira; indizeen eta murriztapenen bilaketa saioaren ikusgarritasun-eremua hartzen du barne (erakundeko administratzaileek eta klusterrako supererabiltzaileek biltegien artean bilatu dezakete), eta ez badira, «aurkitu ezina» errorea itzultzen da. `pg_get_viewdef`-ek ikuspegi baten OIDa ere onartzen du; `pg_database_size`-ek uneko ikusgarri dagoen biltegian bilatzen du, eta indizeen byteak ere kontuan hartzen ditu. `set_config`-ek egindako aldaketak saio berean ikusgarriak dira.
