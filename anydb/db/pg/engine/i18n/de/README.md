# anydb_pg_engine

Eingebettete PostgreSQL-19-Engine. Sie integriert Kataloge, Sitzungen, DDL, DML, Routinen, sekundäre Zustände und logische Replikation in ein statisches Modul, das von einem Wire-Protokoll-Server gesteuert wird.

## Gelöste Probleme

Der Ausführungsstapel von PostgreSQL ist weitaus umfangreicher als das Wire-Protokoll selbst. Wenn Engine und Protokollserver in dasselbe Anwendungsschicht-Crate gemischt werden, müssen andere Engines diesen Parser und Ausführungsmechanismus ebenfalls verlinken, was die Anwendungsschicht stetig aufbläht und schwerer auditierbar macht.

Dieses Crate enthält ausschließlich den PostgreSQL-Engine-Anteil:

- Katalogpersistierung, Katalogorganisation und Deskriptor-Cache
- Sitzungsausführung: vollständige `parser -> plan -> exec -> sysview -> gen`-Pipeline
- DDL, DML, Partitionierung, Indizes, Trigger und PL/pgSQL-Routinen
- Sekundäre Zustände (HNSW, GIN, Volltextsuche, Spill)
- Bidirektionale logische Replikation und der Plugin-Erweiterungs-Host

Protokollunabhängige Keyspaces, Katalogänderungs-Abonnements, GC und Konfiguration stammen aus [`anydb_runtime`](https://crates.io/crates/anydb_runtime); der Wire-Protokoll-Server stammt aus `anydb_pg_server`.

## Verwendung

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` bindet echte Organisationsauthentifizierung, eingehende Replikation, `pgoutput`-Ausgang und Wire-Protokoll-Server-Typen ein; die Anwendungsschicht kann es direkt registrieren – ohne Platzhalter-Stubs.

## Features

- Keine Features aktiviert: Engine-Kern
- `mock`: Aktiviert den eingebetteten TiKV/PD-Simulator für Tests und Single-Knoten-Debugging
- `pg_abi`: verknüpft den nativen C-Erweiterungs-Host
- `builtin_all` sowie die einzelnen Extensions-Features (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Aktiviert die eingebauten Erweiterungen

`mock` wird in Release-Builds ausgeschlossen.
