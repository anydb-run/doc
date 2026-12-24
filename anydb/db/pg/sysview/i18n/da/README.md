# anydb_sysview

PostgreSQL 19s virtuelle systemkataloger: synteserer `pg_catalog` og `information_schema` i realtid – uden at skrive til disk, kopiere eller vente på synkronisering.

Den løser problemet med ekspansion af systemtabeller i scenarier med flere organisationer: En million tabeller genererer ikke en million fysiske katalogrækker, og de objekter, klienten ser, stemmer altid overens med det aktuelle katalog.

## Scanning

`VirtualSysTableScan` streamer rækker i blokstørrelsesektioner. Hukommelsesforbruget forbliver konstant under enumerering; præsikter som `oid = X`, `attrelid = X` eller `(relnamespace, relname)` løses som ét enkelt `SYS_META_OID`-punktlookup uden at scanne hele navnerummet.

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

`RoleScope` i `SessionAuth` afgør det fysiske synlighedsområde: Roller på databaseniveau kan kun læse den aktuelle database, organisationsadministratorer kan læse hele organisationen, og superbrugere på klusterniveau kan tilgå data på tværs af organisationer. Isoleringen mellem organisationer afhænger ikke af SQL-`WHERE`.

Statiske ordbøger genereres i kompileringstid: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` m.fl. Forespørgsler allokere ikke heap-hukommelse.

## Katalogdækning

- Det kernekatalog indeholder kolonneudvikling fra PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (som afspejler tabellens række-sikkerhedsskift), `pg_attribute.attgenerated` samt de implicitte `tableoid` og `xmin`.
- OIDs til sekvenser, begrænsninger, standardværdier, politikker og triggers genereres i fast rækkefølge fra et enkelt snapniveau-allokeringsregister: FNV-1a-seed med lineær probing. Eksisterende gemte OIDs bevareres først, og flere objekter modtager aldrig duplikerede OIDs.
- `pg_roles`, `pg_user`, `pg_authid` og `pg_db_role_setting` syntetiseres ud fra organisationens rollekatalog: Begrænsninger på antal forbindelser, gyldighedsperiode og tilladelsesflag hentes fra rollemetadata, mens tidsgrænser for databaser og roller projiceres som respektive indstillingsrækker. Hvis kilden ikke tilvejebringer rollemetadata, falder systemet tilbage på sessionens egen rolle.
- `pg_database.datconnlimit` afspejler databases forbindingsgrænse; `0` (arvet/ubegrænset) mapper til `-1`.
- Overvågningsvisninger dækker pgAdmin 4-dashboard og objekttræ: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` m.fl. `rolbypassrls` afspejler rollens faktiske `BYPASSRLS`-attribut; for superbrugere er standardværdien sand.
- Det fulde `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` m.fl.
- `pg_trigger` genererer interne trigger-rækker fra udeførte nøgler. `pg_policy`/`pg_policies` projicerer politikkommandoer, slappe eller begrænsede tilstande og rullister; `pg_policies.schemaname` afledes fra den schema, tabellen tilhører; `information_schema.triggers` og `information_schema.sequences` synteseres i realtid fra tabel- og sekvenskataloger.

## Belægningssvisninger

`pg_stat_org_usage` (9001) til `pg_billing_current` (9005) er skrivebeskyttede virtuelle visninger, som ikke kræver lagerplads pr. organisation.

`storage_byte_sec` bruger `u128` og forskydt opskrivning: Inaktive databaser skriver ikke tomme beholdere, og ved læsning multipliceres den aktuelle logiske størrelse med antallet af forsvundne sekunder. `pg_stat_org_usage` samler alle synlige databaser i den samme organisation i én række; `storage_gb_month` og `storage_gib_month` i `pg_billing_current` beregnes på samme måde ud fra de opskrevne byte-sekunder.

## Systemfunktioner

`SysFuncEval` evaluerer `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` samt funktioner til tilladelser og beskrivelser. Beskrivelsestekster for triggere, regler og partitioner hentes via de valgfrie metoder i `MetaSource` efter OID, mens søgning efter indekser og begrænsninger omfatter sessionens synlige områder (organisationsadministratorer og superbrugere på klusterniveau kan søge på tværs af databaser). Hvis objekter ikke findes, returneres en fejl om manglende fund. `pg_get_viewdef` accepterer desuden en visnings-OID; `pg_database_size` søger i den aktuelle synlige database og medregner indeksstørrelsen. Ændringer foretaget med `set_config` er synlige inden for den samme session.
