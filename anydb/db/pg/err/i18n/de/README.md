# anydb_pg_err

PostgreSQL-19-Diagnosen, das SQLSTATE-Verzeichnis sowie die Metadaten für gemeinsam genutzte Typen und eingebaute Funktionen unter `db/pg/*`.

## Modulstruktur

- `pg_err`: `PgDiag` ist die Diagnose-Nutzlast für PostgreSQL-Verbindungen und wird als Alias für das gemeinsam genutzte `anydb_base::SqlDiag` verwendet.
- `pg_err_gen`: Generierte SQLSTATE-Konstanten, Bedingungsbezeichnungen und Nachrichten-Vorlagen; stellt `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` und `lookup_errmsg_sqlstate` bereit.
- `oid`: `OidMap` verwaltet die OIDs und Array-OIDs aus `pg_type` und dient als einzige Quelle für PostgreSQL-Typnummern im gesamten Arbeitsbereich.
- `pg_type`: `PgTypeMeta` stellt einheitlich für jeden Typ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` und `typelem` bereit und bietet zusätzlich Zuordnungen von Erweiterungstypnamen sowie eine Auflösung von Typnamen.
- `builtin`: Ein vollständiges Verzeichnis eingebauter Funktionsnamen, das vom Binder, Deparser und dem `pg_proc`-Wörterbuch gemeinsam genutzt wird.

## Funktionen

Standardmäßig sind keine Funktionen aktiviert. `errmsg-lookup` wird nur dann aktiviert, wenn ein Tool oder Test PostgreSQL-Nachrichten-Vorlagen anhand von SQLSTATE rückwärts nachschlagen muss; Produktionsabbilder enthalten diese Tabelle standardmäßig nicht:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typmetadaten

`OidMap` und `PgTypeMeta` werden von `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` und `db/pg/sysview` gemeinsam genutzt. Die `typlen`-Werte in den Zeilen des `pg_type`-Verzeichnisses und in Zeilenbeschreibungen sowie die Ankündigungen von Erweiterungstypen für die logische Replikation werden alle von hier bezogen, damit jede Schicht keine eigene numerische Tabelle pflegen muss.

Erweiterungstypen umfassen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` und `clob`. Die OIDs sowohl für Skalare als auch für eindimensionale Arrays liegen im reservierten Bereich nach `OidMap::EXT_BASE`.
