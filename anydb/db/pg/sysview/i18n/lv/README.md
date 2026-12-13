# anydb_sysview

PostgreSQL 19 virtuālie sistēmas katalogi: reāllaikā sintezē `pg_catalog` un `information_schema` — neieraksta diskā, nekopē un negaida sinhronizāciju.

Tas atrisina sistēmas tabulu izplešanās problēmu daudzīrnieku vidē: miljons tabulu nerada miljonu fizisku kataloga rindu, un klientam redzamie objekti vienmēr atbilst pašreizējam katalogam.

## Skenēšana

`VirtualSysTableScan` izved rindas bloku straumē. Pārrēķinot elementus, atmiņas patēriņš paliek nemainīgs; predikati `oid = X`, `attrelid = X` vai `(relnamespace, relname)` tiek interpretēti kā viena `SYS_META_OID` meklēšana, nevis tiek pārbaudīta visa nosaukumu telpa.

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

`SessionAuth` objektam `RoleScope` nosaka fiziski redzamo darbības jomu: datubāzes līmeņa lomas lasa tikai pašreizējo datubāzi, īrnieka administratori — visu īrnieku, bet klastera superlietotāji — pāri īrniekiem. Starpīrnieku izolācija nav atkarīga no SQL `WHERE`.

Statiskie vārdnīcas dati tiek ģenerēti kompilācijas laikā: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` u. c.; vaicājumi neallokē kaudzes atmiņu.

## Katalogu pārklāšana

- Galvenie katalogi ietver PG 17/18/19 kolonnu evolūciju: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` atspoguļo tabulas rindu drošības pārslēgu, `pg_attribute.attgenerated`, kā arī netiešos `tableoid` un `xmin`.
- Sekvenču, ierobežojumu, noklusējumu, politiku un trigeru OID tiek ģenerēti no viena momentuzņēmuma līmeņa piešķiršanas tabulas noteiktā secībā: FNV-1a sēklas vērtība ar lineāro meklēšanu; vispirms tiek saglabāti jau iepriekš piešķirtie OID, tāpēc vairākiem objektiem nekad netiek piešķirts tas pats numurs.
- `pg_roles`, `pg_user`, `pg_authid` un `pg_db_role_setting` tiek sintezēti no īrnieka lomu kataloga: savienojumu limiti, derīguma termiņi un atļauju karogus ņem no lomas metadatiem, bet datubāzes un lomas termiņu limiti tiek attiecīgi attēloti kā iestatījumu rindas; ja avots nesniedz lomas metadatus, tiek izmantota pašreizējās sesijas loma.
- `pg_database.datconnlimit` atspoguļo datubāzes savienojumu limitu; `0` (mantots/bez limita) tiek attēlots kā `-1`.
- Uzraudzības skati pārklāj pgAdmin 4 informācijas paneli un objektu koku: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` u. c. `rolbypassrls` atspoguļo lomas patieso `BYPASSRLS` īpašību; superlietotājiem tā tiek atgriezta kā `true`.
- Pilna `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` u. c.
- `pg_trigger` ģenerē iekšējos trigeru ierakstus no ārējo atslēgu informācijas; `pg_policy`/`pg_policies` attēlo politiku komandas, brīvo vai ierobežoto režīmu un lomu sarakstu, bet `pg_policies.schemaname` tiek noteikts no tabulas shēmas; `information_schema.triggers` un `information_schema.sequences` tiek reāllaikā sintezēti no tabulu un sekvenču katalogiem.

## Rēķināšanas skati

No `pg_stat_tenant_usage` (9001) līdz `pg_billing_current` (9005) ir tikai lasāmi virtuālie skati — katram īrniekam nulle krātuves.

`storage_byte_sec` izmanto `u128` un atliktu pārskaitīšanu: neaktīvas datubāzes neraksta tukšus konteinerus, bet lasīšanas laikā pašreizējo loģisko apjomu reizinās ar pagājušo sekunžu skaitu. `pg_stat_tenant_usage` apvieno visas redzamās šī īrnieka datubāzes vienā rindā; `pg_billing_current` rādītāji `storage_gb_month` un `storage_gib_month` arī tiek aprēķināti, pamatojoties uz pārskaitītajiem baitsekundēm.

## Sistēmas funkcijas

`SysFuncEval` novērtē `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, kā arī atļauju un apraksta funkcijas. Trigeru, noteikumu un sadaļu aprakstus pēc OID meklē, izmantojot `MetaSource` papildu metodes; indeksu un ierobežojumu meklēšana aptver sesijas redzamo darbības jomu (īrnieka administratori un klastera superlietotāji var meklēt starp datubāzēm), bet trūkuma gadījumā tiek atgriezta kļūda „nav atrasts". `pg_get_viewdef` pieņem arī skata OID; `pg_database_size` meklē pašreizējā redzamajā datubāzē un iekļauj indeksu baitus. `set_config` veiktās izmaiņas ir redzamas tajā pašā sesijā.
