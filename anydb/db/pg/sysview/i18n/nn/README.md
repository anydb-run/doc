# anydb_sysview

Det virtuelle systemkatalogoppsettet i PostgreSQL 19: `pg_catalog` og `information_schema` syntetiserast i sanntid, utan å bli skrive til disk, kopierte eller vente på synkronisering.

Det løyser problemet med oppblåste systemtabellar i fleirorganisasjonsscenarior: éin million tabellar gjev ikkje éin million fysiske katalogpostar, og objekta klienten ser samsvarar alltid med den gjeldande katalogen.

## Skanning

`VirtualSysTableScan` skriv ut rekkjer som ein blokkstrøyming. Minnebruken held seg konstant under enumerering; predikata `oid = X`, `attrelid = X` eller `(relnamespace, relname)` blir tolka som éin enkelt `SYS_META_OID`-søk og gjer ikkje at heile namnerommet blir traversert.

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

`RoleScope` i `SessionAuth` avgjer det fysiske synlegheitsområdet: databaseroller les berre den noverande databasen, organisasjonsadministratorar les heile organisasjonen, og superbrukarar på klusternivå har tilgang på tvers av organisasjonar. Isolasjonen mellom organisasjonar er ikkje avhengig av `WHERE` i SQL.

Statiske ordbøker blir genererte under kompilering: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` og fleire. Førespurnader allokerer ikkje minne på haugen.

## Katalogdekning

- Kjernekatalogen omfattar endringar i kolonnene i PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` som speglar tabellens radtryggleiksbrytar, `pg_attribute.attgenerated`, i tillegg til implisitt `tableoid` og `xmin`.
- OID-ar for sekvensar, avgrensingar, standardverdiar, retningslinjer og utløysarar blir genererte frå same snapshot-nivå-allokeringstabell i fast rekkjefølgje: FNV-1a-frø med lineær probing. Først blir eksisterande OID-ar reserverte, slik at fleire objekt aldri får same OID.
- `pg_roles`, `pg_user`, `pg_authid` og `pg_db_role_setting` blir syntetiserte frå katalogen for organisasjonsroller: tilkoplingsgrenser, gyldigheitstid og tillatsflagg blir henta frå rollemetadata, medan tidsavbrotsgrensene for databasen og rolla blir projiserte som eigne innstillingsrekkjar; dersom kjelda ikkje oppgjev rollemetadata, blir rolla til sjølve økta brukt som fallback.
- `pg_database.datconnlimit` speglar talet på maksimale tilkoplingar til databasen. `0` (arva/utan grense) blir mappa til `-1`.
- Overvakingssyn overspelar instrumentpanelet og objekttreet i pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` og fleire. `rolbypassrls` speglar den faktiske `BYPASSRLS`-egenskapen til rolla; for superbrukarar blir verdien sett til sant.
- Heile `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` og fleire.
- `pg_trigger` genererer interne utløysarrekkjer frå ytre nøklar. `pg_policy`/`pg_policies` projiserer retningslinjeoppgåver, slakke eller strenge modusar og rolleristar, medan `pg_policies.schemaname` blir oppløyst frå mønstret tabellen høyrer til. `information_schema.triggers` og `information_schema.sequences` blir syntetiserte i sanntid frå tabell- og sekvenskatalogane.

## Faktureringssyn

Frå `pg_stat_org_usage` (9001) til `pg_billing_current` (9005) er berre-les-virtuelle visingar med null lagring per organisasjon.

`storage_byte_sec` brukar `u128` og utsett postering: inaktive databasar skriv ikkje tomme bøttar, og ved lesing blir den noverande logiske storleiken multiplisert med talet på sekund som har gått. `pg_stat_org_usage` slår saman alle synlege databasar i same organisasjon til éi rekkje; `storage_gb_month` og `storage_gib_month` i `pg_billing_current` blir òg rekna ut på grunnlag av dei overførte bytesekunda.

## Systemfunksjonar

`SysFuncEval` evaluerer `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` og funksjonar for tillatingar og skildringar. Utløysarar, reglar og partisjonsskildrar blir henta via dei valfrie metodane i `MetaSource` etter OID; søk etter indeksar og avgrensingar omfattar det synlege området til økta (organisasjonsadministratorar og superbrukarar på klusternivå kan søkje på tvers av databasar), og dersom noko manglar, blir det returnert ein feilmelding om at objektet ikkje vart funne. `pg_get_viewdef` tek òg imot OID-en til ein vising; `pg_database_size` søkjer i den noverande synlege databasen og tek med bytea til indeksane. Endringar utførte med `set_config` blir synlege i same økt.
