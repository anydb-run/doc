# anydb_sysview

PostgreSQL 19ren sistema-direktorio birtuala: `pg_catalog` eta `information_schema` denbora errealean sintetizatzen ditu, diskoan ez du idazten, ez du kopiatzen, ez du sinkronizazioari eusten.

Multitenantzia-egoeretan sistema-taulen hantura-ari erantzuten dio: milioi bat taulak ez ditu milioi bat ilara fisikoko direktorioa sortzen, eta bezeroek ikusten dituzten objektuak beti daude uneko direktorioarekin bat.

## Eskaneatzea

`VirtualSysTableScan`-ek ilarak blokeka eta fluxu bidez emititzen ditu. Zenbaketan memoria konstantea da; `oid = X`, `attrelid = X` edo `(relnamespace, relname)` predikatuak `SYS_META_OID`-ren puntu-bilaketa bakarra gisa analizatzen dira, eta ez dute izen-tarteko osoa zeharkatzen.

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

`SessionAuth`-eko `RoleScope`-k zehazten du fisiki ikusgarri den eremua: base-datu-mailako errolek base-datu unekoa soilik irakur dezakete, arrendatzailearen administratzaileak arrendatzaile osoa irakur dezake, eta klusterraren supererabiltzaileak arrendatzaileen artean ibil daiteke. Arrendatzaileen arteko isolamendua ez dago SQLko `WHERE`-ren mende.

Zeinugai estatikoak konpilazio-fasean sortzen dira: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` eta abar; bilaketek ez dute pila-memoria esleitzen.

## Direktorioaren estaldura

- Nukleoko direktorioak PG 17/18/19ren zutabe-bilakaera biltzen du: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (taularen ilar-segurtasunaren etengailua adierazten du), `pg_attribute.attgenerated`, baita `tableoid` eta `xmin` implicituak ere.
- Segiden, mugen, balio lehenetsien, politikoen eta abiarazleen OIDak argazki-mailako banaketa-taula berean ordena finkoan sortzen dira: FNV-1a hasieratzailea eta bilaketa lineala erabiliz; lehenik gordetako OIDak gordetzen dira, eta objektu anitzek ez dute inoiz OID bera partekatzen.
- `pg_roles`, `pg_user`, `pg_authid` eta `pg_db_role_setting` arrendatzailearen erroleko direktorioaren bidez sintetizatzen dira: konexio-muga, balio-aldia eta baimen-seinaleak erroleko metadatuetatik hartzen dira; base-datuaren eta erroleko denbora-mugak, berriz, ezarpen-ilar gisa proiektatzen dira banaka. Iturriak erroleko metadaturik ematen ez badu, saioaren berezko errolera itzultzen da.
- `pg_database.datconnlimit`-ek base-datuaren konexio-muga adierazten du; `0` (ondorengotza/mugarik gabe) `-1`-ra mapatzen da.
- Monitorizazio-bistaek pgAdmin 4ko panelaren eta objektuen zuhaitzaren estaldura egiten dute: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` eta abar. `rolbypassrls`-ek errolaren benetako `BYPASSRLS` propietatea adierazten du; supererabiltzaileentzat, balioa `true`-ra itzultzen da.
- `information_schema` osoa: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` eta abar.
- `pg_trigger`-ek kanpo-klabeen bidez barneko abiarazle-ilarak sortzen ditu; `pg_policy`/`pg_policies`-ek politika-aginduak, modu leun edo murriztua eta erroleen zerrenda proiektatzen ditu; `pg_policies.schemaname` taularen eskupekoaren arabera analizatzen da. `information_schema.triggers` eta `information_schema.sequences` taula- eta segida-direktorioetatik denbora errealean sintetizatzen dira.

## Fakturazio-bista

`pg_stat_tenant_usage` (9001) eta `pg_billing_current` (9005) irakurketa-soilik diren bista birtualak dira; arrendatzaile bakoitzeko zero biltegiratze-eskaera dute.

`storage_byte_sec`-ek `u128` eta transferentzia atzeratua erabiltzen ditu: aktibotasunik gabeko base-datuek ez dute ontzi hutsik idazten; irakurtzean, uneko tamaina logikoak igarotako segundoen bidez biderkatzen da. `pg_stat_tenant_usage`-k arrendatzaile bereko ikusgarri dauden base-datu guztiak ilar bakar batean biltzen ditu; `pg_billing_current`-eko `storage_gb_month` eta `storage_gib_month` ere transferitutako byte-segundoen oinarrian kalkulatzen dira.

## Sistema-funtzioak

`SysFuncEval`-ek `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` eta baimen- eta deskribapen-funtzioak ebaluatzen ditu. Abiarazleen, arauen eta partizioen deskribatzaileak `MetaSource`-ko metodo aukerakoen bidez bilatzen dira OIDaren arabera; indizeen eta mugeen bilaketek saioaren ikusgarritasun-eremua hartzen dute kontuan (arrendatzailearen administratzaileek eta klusterraren supererabiltzaileek base-daten artean ibil daitezke), eta falta direnean, «aurkitu gabe» errorea itzultzen da. `pg_get_viewdef`-ek bista-baten OIDa ere onartzen du; `pg_database_size`-ek uneko ikusgarri dagoen base-datuan bilatzen du, eta indizeen byteak ere kontuan hartzen ditu. `set_config`-ek egindako aldaketak saio berean ikusgarriak dira.
