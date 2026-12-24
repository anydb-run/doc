# anydb_sysview

Virtuele systeemcatalogus van PostgreSQL 19: synthetiseert `pg_catalog` en `information_schema` in realtime, zonder opslag op schijf, zonder kopiëren en zonder te wachten op synchronisatie.

Het lost het probleem van opblazende systeemtabellen in multi-organisatiescenario's op: een miljoen tabellen genereren niet een miljoen rijen in de fysieke catalogus, en de objecten die de client ziet, komen altijd overeen met de huidige catalogus.

## Scannen

`VirtualSysTableScan` geeft regels gestreamd per blok uit. Tijdens het enumereren blijft het geheugengebruik constant; de predicaat `oid = X`, `attrelid = X` of `(relnamespace, relname)` wordt geanalyseerd tot een enkele `SYS_META_OID`-lookup, zonder de volledige namespace te doorlopen.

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

De `RoleScope` van `SessionAuth` bepaalt het fysieke zichtbaarheidsbereik: rollen op databaseniveau hebben alleen leesrechten op de huidige database, organisatiebeheerders lezen de hele organisatie, en supergebruikers op clusterniveau spannen organisaties over. Isolatie tussen organisaties is niet afhankelijk van een SQL-`WHERE`.

Statische woordenboeken worden tijdens de compileertijd gegenereerd: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` enzovoort. Queries alloceren geen heapgeheugen.

## Catalogusdekking

- De kerncatalogus omvat de kolom-evolutie van PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (dat de rijbeveiligingsschakelaar van een tabel weergeeft), `pg_attribute.attgenerated`, evenals de impliciete `tableoid` en `xmin`.
- De OID's van sequenties, beperkingen, standaardwaarden, beleidsregels en triggers worden door dezelfde snapshot-gebaseerde toewijzingstabel in een vaste volgorde gegenereerd: FNV-1a-seed met lineaire probing. Eerst worden reeds opgeslagen OID's gereserveerd, zodat meerdere objecten nooit een duplicaatnummer krijgen.
- `pg_roles`, `pg_user`, `pg_authid` en `pg_db_role_setting` worden samengesteld uit de catalogus van organisatierollen: de limiet voor verbindingen, de geldigheidsduur en de machtigingsvlaggen worden uit de rolmetagegevens gehaald, terwijl de time-outlimieten voor databases en rollen respectievelijk worden geprojecteerd als instellingsrijen; als de bron geen rolmetagegevens levert, wordt teruggevallen op de eigen rol van de sessie.
- `pg_database.datconnlimit` geeft het maximaal aantal verbindingen per database weer; `0` (geërfd/onbeperkt) wordt gemapt naar `-1`.
- De monitoringsviews dekken het dashboard en de objectboom van pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` enzovoort. `rolbypassrls` geeft de werkelijke `BYPASSRLS`-eigenschap van een rol weer; voor supergebruikers wordt teruggevallen op `true`.
- De volledige `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` enzovoort.
- `pg_trigger` genereert interne triggerregels op basis van vreemde sleutels. `pg_policy`/`pg_policies` projecteert de policy-commando's, de soepele of beperkte modus en de rollenlijst; `pg_policies.schemaname` wordt afgeleid uit het schema waartoe de tabel behoort. `information_schema.triggers` en `information_schema.sequences` worden in realtime gesynthetiseerd uit de tabel- en sequentiecatalogi.

## Factureringsviews

`pg_stat_org_usage`（9001） tot en met `pg_billing_current`（9005） zijn alleen-lezen virtuele views met per organisatie nul opslag.

`storage_byte_sec` gebruikt `u128` en uitgestelde verrekening: inactieve databases schrijven geen lege buckets, en bij het lezen wordt de huidige logische grootte vermenigvuldigd met het aantal verstreken seconden. `pg_stat_org_usage` voegt alle zichtbare databases binnen dezelfde organisatie samen in één rij; `storage_gb_month` en `storage_gib_month` in `pg_billing_current` worden eveneens berekend op basis van de verrekende byte-seconden.

## Systeemfuncties

`SysFuncEval` evalueert `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, functies voor machtigingen en beschrijvingen, enzovoort. Beschrijvingen van triggers, regels en partities worden via optionele methoden van `MetaSource` op basis van OID opgehaald; zoekopdrachten naar indexen en beperkingen bestrijken het zichtbare bereik van de sessie (organisatiebeheerders en supergebruikers op clusterniveau kunnen databases overschrijden), en bij afwezigheid wordt een niet-gevonden-fout geretourneerd. `pg_get_viewdef` accepteert tevens de OID van een view; `pg_database_size` zoekt binnen de momenteel zichtbare database en houdt rekening met de bytes van indexen. Wijzigingen door `set_config` zijn binnen dezelfde sessie zichtbaar.
