# anydb_pg_err

Diagnose, SQLSTATE-Verzeichnis sowie gemeinsam genutzte Metadaten zu Typen und integrierten Funktionen unter `db/pg/*` in PostgreSQL 19.

## Modulstruktur

- `pg_err`: `PgDiag` ist die Diagnose-Nutzlast der PostgreSQL-Leitung und wird als Alias auf das gemeinsam genutzte `anydb_base::SqlDiag` abgebildet.
- `pg_err_gen`: Generiert SQLSTATE-Konstanten, Bedingungsnamen und Nachrichtenvorlagen; stellt `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` und `lookup_errmsg_sqlstate` nach außen bereit.
- `oid`: `OidMap` verwaltet die OIDs von `pg_type` sowie Array-OIDs und ist die einzige Quelle für PostgreSQL-Typnummern im gesamten Arbeitsbereich.
- `pg_type`: `PgTypeMeta` liefert für jeden Typ einheitlich `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` und `typelem`; zudem werden die Abbildung von Erweiterungstypnamen und die Auflösung von Typnamen bereitgestellt.
- `builtin`: Die vollständige Tabelle der integrierten Funktionsnamen, die gemeinsam vom Binder, Deparser und dem `pg_proc`-Wörterbuch abgefragt wird.

## Features

Die Standard-Features sind leer. `errmsg-lookup` wird nur aktiviert, wenn ein Tool oder Test die PostgreSQL-Nachrichtenvorlage anhand des SQLSTATE zurückverfolgen muss; Produktions-Images enthalten diese Tabelle standardmäßig nicht:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typmetadaten

`OidMap` und `PgTypeMeta` werden von `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` und `db/pg/sysview` gemeinsam genutzt. Die Verzeichniszeilen von `pg_type`, das `typlen` in den Zeilenbeschreibungen sowie die Ankündigungen von Erweiterungstypen für die logische Replikation beziehen ihre Werte alle hieraus, sodass keine Ebene eine eigene numerische Tabelle pflegen muss.

Erweiterungstypen umfassen `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` und `clob`; die OIDs von Skalaren und eindimensionalen Arrays liegen alle im reservierten Bereich hinter `OidMap::EXT_BASE`.
