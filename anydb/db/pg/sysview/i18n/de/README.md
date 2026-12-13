# anydb_sysview

Das virtuelle Systemverzeichnis von PostgreSQL 19: `pg_catalog` und `information_schema` werden in Echtzeit zusammengesetzt – ohne Festplattenzugriff, ohne Kopien, ohne Synchronisationswarteschleife.

Es löst das Problem der Systemtabellenaufblähung in Multi-Tenant-Szenarien: Eine Million Tabellen erzeugt keine Million physischer Verzeichniseinträge – die vom Client sichtbaren Objekte entsprechen stets dem aktuellen Verzeichnisstand.

## Scannen

`VirtualSysTableScan` gibt Zeilen blockweise als Stream aus. Während der Enumeration bleibt der Speicherverbrauch konstant; die Prädikate `oid = X`, `attrelid = X` oder `(relnamespace, relname)` werden in eine einzelne `SYS_META_OID`-Punktabfrage aufgelöst, ohne den gesamten Namensraum zu durchlaufen.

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

Der `RoleScope` von `SessionAuth` bestimmt den physischen Sichtbarkeitsbereich: Datenbankrollen haben nur Lesezugriff auf die aktuelle Datenbank, Tenant-Administratoren auf den gesamten Tenant, Cluster-Superuser sind tenantübergreifend aktiv. Die Isolation zwischen Tenants stützt sich nicht auf SQL-`WHERE`-Klauseln.

Statische Dictionaries werden zur Kompilierzeit generiert: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` u. a. – zugehörige Abfragen weisen keinen Heap-Speicher zu.

## Verzeichnisabdeckung

- Das Kernverzeichnis umfasst die Spaltenentwicklung von PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (spiegelt den Zeilensicherheits-Schalter der Tabelle wider), `pg_attribute.attgenerated` sowie die impliziten Spalten `tableoid` und `xmin`.
- Die OIDs von Sequenzen, Constraints, Standardwerten, Richtlinien und Triggern werden aus derselben Snapshot-basierten Zuweisungstabelle in fester Reihenfolge erzeugt: FNV-1a-Saatwert plus lineare Sondierung. Bereits gespeicherte OIDs werden zuerst berücksichtigt, sodass mehrere Objekte niemals dieselbe OID erhalten.
- `pg_roles`, `pg_user`, `pg_authid` und `pg_db_role_setting` werden aus dem Tenant-Rollenverzeichnis zusammengesetzt: Verbindungslimits, Gültigkeitsdauer und Berechtigungsflags stammen aus den Rollenmetadaten; die Timeout-Obergrenzen für Datenbanken und Rollen werden jeweils als Einstellungzeilen projiziert. Fehlen Rollenmetadaten im Ursprung, wird auf die eigene Sitzungsrolle zurückgegriffen.
- `pg_database.datconnlimit` spiegelt das Verbindungslimit der Datenbank wider; `0` (vererbt/unbegrenzt) wird auf `-1` abgebildet.
- Die Überwachungsvuen decken pgAdmin-4-Dashboard und Objektbaum ab: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` u. a. `rolbypassrls` spiegelt das tatsächliche `BYPASSRLS`-Attribut der Rolle wider; bei Superusern wird `true` zurückgeliefert.
- Der vollständige `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` u. a.
- `pg_trigger` erzeugt interne Triggerzeilen aus Fremdschlüsseln; `pg_policy`/`pg_policies` projizieren den Richtliniencode, den lockeren oder restriktiven Modus sowie die Rollenliste, wobei `pg_policies.schemaname` aus dem Schema der Tabelle aufgelöst wird. `information_schema.triggers` und `information_schema.sequences` werden in Echtzeit aus den Tabellen- und Sequenzverzeichnissen zusammengesetzt.

## Abrechnungsvuen

`pg_stat_tenant_usage` (9001) bis `pg_billing_current` (9005) sind schreibgeschützte virtuelle Views, die pro Tenant keinen Speicher belegen.

`storage_byte_sec` verwendet `u128` und verzögerte Verrechnung: Inaktive Datenbanken schreiben keine leeren Zeitfenster; beim Lesen wird die aktuelle logische Größe mit den verstrichenen Sekunden multipliziert. `pg_stat_tenant_usage` fasst alle sichtbaren Datenbanken desselben Tenants in einer Zeile zusammen; `storage_gb_month` und `storage_gib_month` in `pg_billing_current` werden ebenfalls auf Basis der verrechneten Byte-Sekunden berechnet.

## Systemfunktionen

`SysFuncEval` wertet `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` sowie Berechtigungs- und Beschreibungsfunktionen aus. Trigger-, Regel- und Partitionsdeskriptoren werden über optionale Methoden von `MetaSource` anhand der OID abgefragt; die Suche nach Indizes und Constraints deckt den für die Sitzung sichtbaren Bereich ab (Tenant-Administratoren und Cluster-Superuser können datenbankübergreifend suchen). Fehlt ein Eintrag, wird ein „nicht gefunden"-Fehler zurückgegeben. `pg_get_viewdef` akzeptiert zusätzlich eine View-OID; `pg_database_size` sucht in der aktuell sichtbaren Datenbank und berücksichtigt auch Index-Bytes. Änderungen durch `set_config` sind innerhalb derselben Sitzung sichtbar.
