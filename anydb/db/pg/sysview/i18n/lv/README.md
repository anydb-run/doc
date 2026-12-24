# anydb_sysview

PostgreSQL 19 virtuālie sistēmas katalogi: reāllaikā sintezē `pg_catalog` un `information_schema` — neieraksta diskā, nekopē un negaida sinhronizāciju.

Tā risina sistēmu tabļu izplešanās problēmu daudzu organizāciju scenārijā: viens miljons tabelu nerada vienu miljonu fizisko katalogu rindiņu, un klients redzamie objekti vienmēr sakrīt ar pašreizējo katalogu.

## Skenēšana

`VirtualSysTableScan` izved rindas bloku straumē. Pārrēķinot elementus, atmiņas patēriņš paliek nemainīgs; predikati `oid = X`, `attrelid = X` vai `(relnamespace, relname)` tiek interpretēti kā viena `SYS_META_OID` meklēšana, nevis tiek pārbaudīta visa nosaukumu telpa.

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

`SessionAuth` `RoleScope` nosaka fizisko redzamības apgabalu: datu bāzes līmeņa loma lasa tikai pašreizējo datu bāzi, organizācijas administrators lasa visu organizāciju, klastra superlietotājs darbojas starp organizācijām. Starporganizāciju izolācija ir neatkarīga no SQL `WHERE`.

Statiskie vārdnīcas dati tiek ģenerēti kompilācijas laikā: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` u. c.; vaicājumi neallokē kaudzes atmiņu.

## Katalogu pārklāšana

- Galvenie katalogi ietver PG 17/18/19 kolonnu evolūciju: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` atspoguļo tabulas rindu drošības pārslēgu, `pg_attribute.attgenerated`, kā arī netiešos `tableoid` un `xmin`.
- Sekvenču, ierobežojumu, noklusējumu, politiku un trigeru OID tiek ģenerēti no viena momentuzņēmuma līmeņa piešķiršanas tabulas noteiktā secībā: FNV-1a sēklas vērtība ar lineāro meklēšanu; vispirms tiek saglabāti jau iepriekš piešķirtie OID, tāpēc vairākiem objektiem nekad netiek piešķirts tas pats numurs.
- `pg_roles`, `pg_user`, `pg_authid` un `pg_db_role_setting` tiek sintezēti no organizācijas lomu kataloga: savienojumu ierobežojumi, derīguma periods un piekļuves karogi ņemti no lomu metadatiem, datu bāzes un lomu laika limiti atsevišķi projektēti kā iestatījumu rindiņas; ja avots nesniedz lomu metadatus, notiek atpakaļgaita uz sesijas pašu lomu.
- `pg_database.datconnlimit` atspoguļo datubāzes savienojumu limitu; `0` (mantots/bez limita) tiek attēlots kā `-1`.
- Uzraudzības skati pārklāj pgAdmin 4 informācijas paneli un objektu koku: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` u. c. `rolbypassrls` atspoguļo lomas patieso `BYPASSRLS` īpašību; superlietotājiem tā tiek atgriezta kā `true`.
- Pilna `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` u. c.
- `pg_trigger` ģenerē iekšējos trigeru ierakstus no ārējo atslēgu informācijas; `pg_policy`/`pg_policies` attēlo politiku komandas, brīvo vai ierobežoto režīmu un lomu sarakstu, bet `pg_policies.schemaname` tiek noteikts no tabulas shēmas; `information_schema.triggers` un `information_schema.sequences` tiek reāllaikā sintezēti no tabulu un sekvenču katalogiem.

## Rēķināšanas skati

`pg_stat_org_usage` (9001) līdz `pg_billing_current` (9005) ir lasīšanas virtuāli skati, katras organizācijas krājumi ir nulle.

`storage_byte_sec` izmanto `u128` un atlikto pārskaitījumu: neaktīvās datu bāzes neraksta tukšos grozos, lasīšanas laikā pašreizējo loģisko izmēru reizina ar pārgājām sekundēm. `pg_stat_org_usage` apkopojas visas tās pašas organizācijas redzamās datu bāzes vienā rindiņā; `pg_billing_current` lauki `storage_gb_month` un `storage_gib_month` arī balstās uz pārskaitītajiem baibu sekundēm.

## Sistēmas funkcijas

`SysFuncEval` novērtē `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, piekļuves un apraksta funkcijas u. c. Trigeru, noteikumu un sadalītāju aprakstītāji tiek izsaukti pēc OID caur `MetaSource` izvēles metodēm; indeksu un ierobežojumu meklēšana aptver sesijas redzamības apgabalu (organizācijas administrators un klastra superlietotājs var pārkāpt starp datu bāzēm), trūkstot atgriež kļūdu, ka objekts nav atrasts. `pg_get_viewdef` pieņem arī skata OID; `pg_database_size` meklē pašreizējā redzamajā datu bāzē un ieskaita indeksu baibu skaitu. `set_config` izmaiņas redzamas tajā pašā sesijā.
