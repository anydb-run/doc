# anydb_sysview

PostgreSQL 19s virtuelle systemkataloger: synteserer `pg_catalog` og `information_schema` i realtid – uden at skrive til disk, kopiere eller vente på synkronisering.

Det løser problemet med systemtabel-bloat i multientant-scenarier: en million tabeller genererer ikke en million fysiske katalogrækker, og de objekter, klienter ser, er altid i overensstemmelse med det aktuelle katalog.

## Scanning

`VirtualSysTableScan` streamer rækker i blokstørrelsesektioner. Hukommelsesforbruget forbliver konstant under enumerering; præsikter som `oid = X`, `attrelid = X` eller `(relnamespace, relname)` løses som ét enkelt `SYS_META_OID`-punktlookup uden at scanne hele navnerummet.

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

`SessionAuth`s `RoleScope` bestemmer det fysiske synlighedsområde: database-niveaus roller kan kun læse den aktuelle database, tenant-administratorer kan læse hele tenanten, og klustersuperbrugere spænder over flere tenanter. Adskillelse mellem tenanter er ikke baseret på SQL `WHERE`.

Statiske ordbøger genereres i kompileringstid: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` m.fl. Forespørgsler allokere ikke heap-hukommelse.

## Katalogdækning

- Det kernekatalog indeholder kolonneudvikling fra PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (som afspejler tabellens række-sikkerhedsskift), `pg_attribute.attgenerated` samt de implicitte `tableoid` og `xmin`.
- OIDs til sekvenser, begrænsninger, standardværdier, politikker og triggers genereres i fast rækkefølge fra et enkelt snapniveau-allokeringsregister: FNV-1a-seed med lineær probing. Eksisterende gemte OIDs bevareres først, og flere objekter modtager aldrig duplikerede OIDs.
- `pg_roles`, `pg_user`, `pg_authid` og `pg_db_role_setting` synteseres fra tenantens rollkatalog: forbindingsgrænser, gyldighedsperioder og tilladelsesflags hentes fra rollemetadata, mens database- og rollespecifikke timeout-grænser projiceres som indstillingsrækker. Hvis kilden ikke leverer rollemetadata, bruges sessionens egen rolle i stedet.
- `pg_database.datconnlimit` afspejler databases forbindingsgrænse; `0` (arvet/ubegrænset) mapper til `-1`.
- Overvågningsvisninger dækker pgAdmin 4-dashboard og objekttræ: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` m.fl. `rolbypassrls` afspejler rollens faktiske `BYPASSRLS`-attribut; for superbrugere er standardværdien sand.
- Det fulde `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` m.fl.
- `pg_trigger` genererer interne trigger-rækker fra udeførte nøgler. `pg_policy`/`pg_policies` projicerer politikkommandoer, slappe eller begrænsede tilstande og rullister; `pg_policies.schemaname` afledes fra den schema, tabellen tilhører; `information_schema.triggers` og `information_schema.sequences` synteseres i realtid fra tabel- og sekvenskataloger.

## Belægningssvisninger

`pg_stat_tenant_usage` (9001) til `pg_billing_current` (9005) er skrivebeskyttede virtuelle visninger med nul opbevaring pr. tenant.

`storage_byte_sec` bruger `u128` og forsinket afvikling: inaktive databaser skriver ikke tomme bucket, og læsninger multiplicerer den aktuelle logiske størrelse med de forløbne sekunder. `pg_stat_tenant_usage` aggregerer alle synlige databaser i samme tenant til én række; `pg_billing_current`s `storage_gb_month` og `storage_gib_month` beregnes på tilsvarende måde ud fra de afviklede byte-sekunder.

## Systemfunktioner

`SysFuncEval` evaluere `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, tilladelses- og beskrivelsesfunktioner m.fl. Trigger-, regel- og partitioskriborer hentes efter OID via valgfrie metoder på `MetaSource`. Index- og begrænsningssøgninger dækker sessionens synlige omfang (tenant-administratorer og klustersuperbrugere kan søge tværgående over databaser); ved fravær returneres en "ikke fundet"-fejl. `pg_get_viewdef` accepterer også view-OID; `pg_database_size` søger i den aktuelt synlige database og inkluderer index-bytes. Ændringer via `set_config` er synlige inden for samme session.
