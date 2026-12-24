# anydb_pg_err

Diagnoseinformationen zu PostgreSQL 19, SQLSTATE-Verzeichnis sowie Metadaten zu gemeinsamen Typen und integrierten Funktionen unter `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` ist die Diagnose-Nutzlast für PostgreSQL-Verbindungen und ein Alias für den gemeinsamen `anydb_base::SqlDiag`.
- `pg_err_gen`: Generierte SQLSTATE-Konstanten, Bedingungsbezeichnungen und Nachrichtenvorlagen; stellt `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` und `lookup_errmsg_sqlstate` bereit.
- `oid`: `OidMap` verwaltet OIDs und Array-OIDs aus `pg_type` als einzige Quelle für PostgreSQL-Typnummern im gesamten Arbeitsbereich.
- `pg_type`: `PgTypeMeta` stellt einheitlich für jeden Typ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` und `typelem` bereit, zusätzlich eine Zuordnung erweiterter Typnamen sowie die Auflösung von Typnamen.
- `builtin`: Vollständiges Register der Funktionsnamen integrierter Funktionen, gemeinsam genutzt von Binder, Deparser und `pg_proc`-Wörterbuch.

## Funktionen

Standardmäßig ist keine Funktion aktiviert. `errmsg-lookup` wird nur aktiviert, wenn ein Tool oder Test PostgreSQL-Nachrichtenvorlagen über SQLSTATE rückwärts nachschlagen muss; Produktions-Images enthalten diese Tabelle standardmäßig nicht:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typmetadaten

`OidMap` und `PgTypeMeta` werden von `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` und `db/pg/sysview` gemeinsam genutzt. Die `typlen`-Werte in den Zeilen und Zeilenbeschreibungen des `pg_type`-Verzeichnisses sowie die Deklarationen erweiterter Typen bei der logischen Replikation stammen alle von hier, damit keine Ebene eine eigene numerische Tabelle pflegt.

Zu den erweiterten Typen gehören `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` und `clob`. Die OIDs von Skalaren und eindimensionalen Arrays liegen alle im reservierten Bereich nach `OidMap::EXT_BASE`.
