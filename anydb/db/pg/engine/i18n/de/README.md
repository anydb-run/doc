# anydb_pg_engine

In-Prozess-PostgreSQL-19-Engine. Sie vereint Katalog, Sitzung, DDL, DML, Routinen, sekundären Zustand und logische Replikation in einem statischen Modul, das vom Wire-Protocol-Server gesteuert wird.

## Das Problem, das es löst

Der Ausführungsstapel von PostgreSQL ist deutlich größer als das Wire-Protokoll selbst. Die Zusammenführung der Engine und des Protokollservers in einer einzigen Anwendungsschicht-Crate zwingt andere Engines, diesen Parser und Executor zu verknüpfen, und bläht die Anwendungsschicht so stark auf, dass eine Überprüfung erschwert wird.

Diese Crate behält ausschließlich den PostgreSQL-Engine-Bereich bei:

- Katalogpersistenz, Org-Katalog und Deskriptor-Cache
- Sitzungsausführung: die vollständige Pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, Partitionierung, Indizes, Trigger und PL/pgSQL-Routinen
- Sekundärer Zustand (HNSW, GIN, Volltextsuche, Spill)
- Bidirektionale logische Replikation und der Plugin-Erweiterungs-Host

Protokollagnostisches Keyspace, Abonnement für Katalogänderungen, GC und Konfiguration stammen aus [`anydb_runtime`](https://crates.io/crates/anydb_runtime); der Wire-Protocol-Server stammt aus `anydb_pg_server`.

## Verwendung

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` verbindet echte Org-Authentifizierung, eingehende Replikation, `pgoutput`-Ausgang sowie Wire-Protocol-Servertypen; die Anwendungsschicht registriert es direkt – Platzhalter-Stubs sind nicht erforderlich.

## Features

- Keine Features aktiviert: der Engine-Kern
- `mock`: aktiviert einen In-Prozess-TiKV/PD-Simulator für Tests und Single-Node-Debugging
- `pg_abi`: verknüpft den nativen C-Erweiterungs-Host
- `builtin_all` und einzelne Erweiterung-Features (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivieren integrierte Erweiterungen

`mock` wird aus Release-Builds ausgeschlossen.
