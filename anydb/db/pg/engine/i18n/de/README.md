# anydb_pg_engine

In-Prozess-PostgreSQL-19-Engine. Sie setzt Verzeichnisse, Sitzungen, DDL, DML, Routinen, Layer-2-Zustände und logische Replikation zu statischen Modulen zusammen, die von einem Line-Protocol-Server angesteuert werden können.

## Welches Problem löst es?

Der Ausführungsstapel von PostgreSQL ist weit umfangreicher als das Line Protocol selbst. Fasst man Engine und Protokollserver in einem einzigen Paket der Anwendungsschicht zusammen, werden andere Engines gezwungen, diesen Parser und Executor mitzulinken, und auch die Anwendungsschicht bläht sich derart auf, dass sie kaum noch prüfbar ist.

Dieses Crate behält ausschließlich den Teil der PostgreSQL-Engine bei:

- Persistenz der Verzeichnisse, Mandantenverzeichnisse und Deskriptor-Cache
- Sitzungen führen die gesamte Kette `parser -> plan -> exec -> sysview -> gen` aus
- DDL, DML, Partitionierung, Indizes, Trigger und PL/pgSQL-Routinen
- Layer-2-Zustände (HNSW, GIN, Volltextsuche, Spill)
- Bidirektionale logische Replikation und Host für Plugin-Erweiterungen

Protokollunabhängige Keyspaces, das Abonnement von Verzeichnisänderungen, GC und Konfiguration stammen aus [`anydb_runtime`](https://crates.io/crates/anydb_runtime); der Line-Protocol-Server stammt aus `anydb_pg_server`.

## Verwendung

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` bindet echte Mandantenauthentifizierung, eingehende Replikation, `pgoutput`-Ausgabe und den Typ des Line-Protocol-Servers; die Anwendungsschicht registriert es direkt, ohne Platzhalterimplementierungen.

## Features

- Leeres Feature: die Engine selbst
- `mock`: aktiviert einen In-Prozess-TiKV/PD-Simulator für Tests und Debugging auf einem einzelnen Rechner
- `pg_abi`: linkt den Host für native C-Erweiterungen
- `builtin_all` und einzelne Erweiterungs-Features (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivieren integrierte Erweiterungen

`mock` gelangt nicht in Release-Builds.
