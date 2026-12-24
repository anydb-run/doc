# anydb_sysview

PostgreSQL 19s virtuelle systemkataloger: syntetiserer `pg_catalog` og `information_schema` i sanntid – skrives ikke til disk, kopieres ikke, og det ventes ikke på synkronisering.

Den løser problemet med oppblåste systemtabeller i miljøer med flere organisasjoner: én million tabeller genererer ikke én million poster i den fysiske katalogen, og objektene klienten ser samsvarer alltid med den aktuelle katalogen.

## Skanning

`VirtualSysTableScan` strømmer rader blokk for blokk. Minnebruken er konstant under enumerering; predikater som `oid = X`, `attrelid = X` eller `(relnamespace, relname)` tolkes som ett enkelt `SYS_META_OID`-punktssøk og unngår fullstendig gjennomgang av navnerommet.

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

`RoleScope` i `SessionAuth` avgjør det fysiske synlighetsområdet: roller på databasenivå kan bare lese den aktuelle databasen, organisasjonsadministratorer leser hele organisasjonen, og superbrukere på klusternivå opererer på tvers av organisasjoner. Isolering på tvers av organisasjoner er ikke avhengig av SQL-`WHERE`.

Den statiske ordboken genereres ved kompileringsstadiet: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` m.fl. Spørringer allokerer ikke minne på heapen.

## Katalogdekning

- Kjernekatalogen omfatter kolonneutviklingen mellom PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` som gjenspeiler tabellens radtrygghetsbryter, `pg_attribute.attgenerated`, samt de implisitte `tableoid` og `xmin`.
- OID-ene for sekvenser, begrensninger, standardverdier, retningslinjer og utløsere genereres i fast rekkefølge fra én og samme øyeblikksbildd-tildelingstabell: FNV-1a-frø med lineær soning. Først reserveres allerede lagrede OID-er, slik at flere objekter aldri får samme nummer.
- `pg_roles`, `pg_user`, `pg_authid` og `pg_db_role_setting` syntetiseres fra organisasjonsrollekatalogen: grenser for antall tilkoblinger, gyldighetsperiode og tillatelsesflagg hentes fra rollemetadata, mens tidsavbruddsgrensene for databaser og roller projiseres som separate innstillinger. Hvis kilden ikke oppgir rollemetadata, brukes rollen til selve økten.
- `pg_database.datconnlimit` gjenspeiler databasens maksimale antall tilkoblinger; `0` (arvet/ubegrenset) mappes til `-1`.
- Overvåkingsvisningene dekker pgAdmin 4-instrumentpanelet og objekttrærne: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` m.fl. `rolbypassrls` gjenspeiler rollens faktiske `BYPASSRLS`-egenskap; for superbrukere tilbakestilles den til sant.
- Et komplett `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` m.fl.
- `pg_trigger` genererer interne utløserposter fra utenforstående nøkler; `pg_policy`/`pg_policies` projiserer retningslinjekommandoer, løst eller strengt modus samt en rolleliste; `pg_policies.schemaname` utledes fra tabellens tilhørende mønster. `information_schema.triggers` og `information_schema.sequences` syntetiseres i sanntid fra tabell- og sekvenskatalogene.

## Faktureringsvisninger

`pg_stat_org_usage` (9001) til `pg_billing_current` (9005) er bare-lese-virtuelle visninger uten lagring per organisasjon.

`storage_byte_sec` bruker `u128` og forsinket overføring: ledige databaser skriver ikke tomme beholdere, og ved lesing multipliseres den gjeldende logiske størrelsen med antall sekunder som har gått. `pg_stat_org_usage` samler alle synlige databaser i samme organisasjon i én oppføring; `storage_gb_month` og `storage_gib_month` i `pg_billing_current` beregnes på samme måte ut fra de overførte byte-sekundene.

## Systemfunksjoner

`SysFuncEval` evaluerer `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` samt funksjoner for tillatelser og beskrivelser. Beskrivere for utløsere, regler og partisjonering hentes via de valgfrie metodene i `MetaSource` etter OID; søk etter indekser og begrensninger omfatter øktens synlige virkeområde (organisasjonsadministratorer og superbrukere på klusternivå kan søke på tvers av databaser), og hvis noe mangler, returneres en feilmelding om at elementet ikke ble funnet. `pg_get_viewdef` godtar også en visnings-OID. `pg_database_size` søker i den aktuelle synlige databasen og inkluderer indekser i beregningen. Endringer gjort med `set_config` er synlige i samme økt.
