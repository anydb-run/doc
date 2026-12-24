# anydb_sysview

Directorul virtual de sistem al PostgreSQL 19: sintetizează în timp real `pg_catalog` și `information_schema`, fără a scrie pe disc, fără a copia și fără a aștepta sincronizarea.

Acesta rezolvă problema inflației tabelelor de sistem în scenarii cu mai multe organizații: un milion de tabele nu generează un milion de rânduri în directorul fizic, iar obiectele văzute de client corespund întotdeauna directorului curent.

## Scanare

`VirtualSysTableScan` emite rândurile în flux, bloc cu bloc. Memoria rămâne constantă în timpul enumerării; predicatele `oid = X`, `attrelid = X` sau `(relnamespace, relname)` sunt analizate ca o singură căutare punctuală `SYS_META_OID`, fără a parcurge întregul spațiu de nume.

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

`RoleScope` din `SessionAuth` determină domeniul fizic de vizibilitate: rolurile la nivel de bază de date citesc doar baza de date curentă, administratorii de organizație citesc întreaga organizație, iar superutilizatorii de cluster acționează la nivel inter-organizațional. Izolarea inter-organizațională nu se bazează pe clauza SQL `WHERE`.

Dicționarele statice sunt generate la compilare: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` etc.; interogările nu alocă memorie pe heap.

## Acoperire director

- Directorul de bază include evoluția coloanelor din PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` reflectă comutatorul de securitate la nivel de rând al tabelelor, `pg_attribute.attgenerated`, precum și `tableoid` și `xmin` implicite.
- OID-urile pentru secvențe, constrângeri, valori implicite, politici și declanșatoare sunt generate dintr-o singură tabelă de alocare la nivel de snapshot, într-o ordine fixă: sămânță FNV-1a plus sondare liniară; mai întâi sunt rezervate OID-urile deja stocate, astfel încât mai multe obiecte să nu aibă niciodată același număr.
- `pg_roles`, `pg_user`, `pg_authid` și `pg_db_role_setting` sunt sintetizate din directorul de roluri al organizației: limita de conexiuni, valabilitatea și indicatorii de permisiuni sunt preluate din metadatele rolului, iar limitele de expirare pentru baza de date și pentru rol sunt proiectate ca rânduri de configurare; dacă sursa nu furnizează metadate ale rolului, se revine la rolul propriei sesiuni.
- `pg_database.datconnlimit` reflectă limita de conexiuni a bazei de date; valoarea `0` (moștenire/nelimitat) este mapată la `-1`.
- Vederile de monitorizare acoperă panoul de bord și arborele de obiecte din pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` etc. `rolbypassrls` reflectă atributul real `BYPASSRLS` al rolului; pentru superutilizatori, valoarea este `true`.
- Set complet `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` etc.
- `pg_trigger` generează rânduri interne de declanșatoare din cheile externe; `pg_policy`/`pg_policies` proiectează comanda politicii, modul relaxat sau restricționat și lista de roluri; `pg_policies.schemaname` este rezolvat din schema căreia îi aparține tabelul; `information_schema.triggers` și `information_schema.sequences` sunt sintetizate în timp real din directoarele de tabele și secvențe.

## Vederi de facturare

De la `pg_stat_org_usage` (9001) la `pg_billing_current` (9005) sunt vederi virtuale doar pentru citire, cu stocare zero per organizație.

`storage_byte_sec` utilizează `u128` și o conversie amânată: bazele de date inactive nu scriu în containere goale, iar la citire se înmulțește dimensiunea logică curentă cu numărul de secunde scurse. `pg_stat_org_usage` agregă toate bazele de date vizibile din aceeași organizație într-un singur rând; `storage_gb_month` și `storage_gib_month` din `pg_billing_current` sunt, de asemenea, calculate pe baza secundelor de octeți după conversie.

## Funcții de sistem

`SysFuncEval` evaluează `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, precum și funcții de permisiuni și descriere. Descriitorii de declanșatori, reguli și partiții sunt interogați prin OID folosind metodele opționale ale `MetaSource`; căutarea pentru indici și constrângeri acoperă domeniul vizibil al sesiunii (administratorii de organizație și superutilizatorii de cluster pot accesa mai multe baze de date), iar în caz de lipsă se returnează o eroare „ne găsit". `pg_get_viewdef` acceptă, de asemenea, OID-ul unei vederi; `pg_database_size` caută în baza de date vizibilă curentă și include octeții indiciilor. Modificările efectuate de `set_config` sunt vizibile în cadrul aceleiași sesiuni.
