# anydb_sysview

PostgreSQL 19:s virtuella systemkataloger: syntetiserar `pg_catalog` och `information_schema` i realtid, utan att skriva till disk, kopiera eller vänta på synkronisering.

Den löser problemet med uppblåsta systemtabeller i miljöer med flera organisationer: en miljon tabeller genererar inte en miljon rader i den fysiska katalogen, och de objekt klienten ser överensstämmer alltid med den aktuella katalogen.

## Skanning

`VirtualSysTableScan` matar ut rader i strömmar per block. Minnesanvändningen förblir konstant under enumeration; predikaten `oid = X`, `attrelid = X` eller `(relnamespace, relname)` tolkas som en enskild `SYS_META_OID`-punktsökning och skannar inte hela namnrymden.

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

`SessionAuth`-egenskapen `RoleScope` bestämmer den fysiska synlighetsdomänen: roller på databasnivå kan endast läsa den aktuella databasen, organisationsadministratörer kan läsa hela organisationen och superanvändare på klusternivå har åtkomst över organisationer. Isolering mellan organisationer är inte beroende av SQL `WHERE`.

Statiska ordböcker genereras vid kompilering: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` m.m.; frågor allokerar inget heapminne.

## Katalogövertäckning

- Kärnkatalogen omfattar kolumnutvecklingen i PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` som återspeglar tabellens radssäkerhetsbrytare, `pg_attribute.attgenerated` samt implicita `tableoid` och `xmin`.
- OID:er för sekvenser, begränsningar, standardvärden, policyer och triggers genereras i fast ordning från samma ögonblicksbildsbaserade allokeringstabell: med FNV-1a-seed och linjär sondning, där redan lagrade OID:er bevaras så att flera objekt aldrig får samma nummer.
- `pg_roles`, `pg_user`, `pg_authid` och `pg_db_role_setting` syntetiseras från organisationsrollkatalogen: gränser för anslutningar, giltighetstid och behörighetsflaggor hämtas från rollmetadata, och tidsgränser för databaser respektive roller projiceras som inställningsrader. Om källan inte tillhandahåller rollmetadata används istället rollen för den aktuella sessionen.
- `pg_database.datconnlimit` återspeglar databasens anslutningsgräns; `0` (ärva/obegränsat) mappas till `-1`.
- Övervakningsvyer täcker pgAdmin 4:s instrumentpanel och objektträd: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` m.m. `rolbypassrls` återspeglar rollens faktiska `BYPASSRLS`-egenskap; för superanvändare återgår den till sant.
- Komplett `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` m.m.
- `pg_trigger` genererar interna triggerposter från yttre nycklar; `pg_policy`/`pg_policies` projicerar policykommandon, antingen strikt eller tillåtande läge samt en rollista, och `pg_policies.schemaname` tolkas från tabellens tillhörande schemalag. `information_schema.triggers` och `information_schema.sequences` syntetiseras i realtid från tabell- respektive sekvenskatalogen.

## Faktureringsvyer

`pg_stat_org_usage` (9001) till `pg_billing_current` (9005) är skrivskyddade virtuella vyer som inte kräver någon lagring per organisation.

`storage_byte_sec` använder `u128` och uppskjuten överföring: inaktiva databaser skriver inga tomma behållare, och vid läsning multipliceras den aktuella logiska storleken med antalet sekunder som har förflutit. `pg_stat_org_usage` sammanställer alla synliga databaser inom samma organisation till en enda rad; `pg_billing_current`-fälten `storage_gb_month` och `storage_gib_month` beräknas på samma sätt utifrån de överförda byte-sekunderna.

## Systemfunktioner

`SysFuncEval` utvärderar `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` samt funktioner för behörigheter och beskrivningar. Beskrivningar av triggers, regler och partitioner hämtas via valfria metoder i `MetaSource` med hjälp av OID. Sökning efter index och begränsningar omfattar den synliga domänen för sessionen (organisationsadministratörer och superanvändare på klusternivå kan söka över databaser); om inget hittas returneras ett felmeddelande om att objektet inte finns. `pg_get_viewdef` accepterar även en vy-OID. `pg_database_size` söker i den aktuella synliga databasen och inkluderar indexstorleken i beräkningen. Ändringar som görs med `set_config` blir synliga inom samma session.
