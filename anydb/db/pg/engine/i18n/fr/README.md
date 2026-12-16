# anydb_pg_engine

Moteur PostgreSQL 19 intégré au processus. Il assemble le catalogue, la session, les DDL, les DML, les routines, l'état de second niveau et la réplication logique au sein d'un module statique piloté par le serveur de protocole filaire.

## Problème résolu

La pile d'exécution de PostgreSQL est bien plus volumineuse que le protocole filaire lui-même. Intégrer le moteur et le serveur de protocole dans un même crate de couche applicative oblige les autres moteurs à lier cet analyseur et cet exécuteur, ce qui alourdit la couche applicative au point de rendre son audit difficile.

Ce crate ne conserve que la partie moteur de PostgreSQL :

- Pérennisation du catalogue, catalogue d'organisation et cache des descripteurs
- Exécution de session : l'intégralité du pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionnement, index, déclencheurs et routines PL/pgSQL
- État de second niveau (HNSW, GIN, recherche plein texte, spill)
- Réplication logique bidirectionnelle et hôte d'extension de plugin

Le Keyspace indépendant du protocole, l'abonnement aux changements de catalogue, le GC et la configuration proviennent de [`anydb_runtime`](https://crates.io/crates/anydb_runtime) ; le serveur de protocole filaire provient de `anydb_pg_server`.

## Utilisation

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` met en œuvre l'authentification réelle de l'organisation, la réplication entrante, la sortie `pgoutput` et les types de serveur de protocole filaire ; la couche applicative l'enregistre directement, sans qu'aucun stub factice ne soit nécessaire.

## Fonctionnalités

- Aucune fonctionnalité activée : cœur du moteur
- `mock` : active un simulateur TiKV/PD intégré au processus pour les tests et le débogage sur nœud unique
- `pg_abi` : lie l'hôte d'extension C natif
- `builtin_all` et les fonctionnalités d'extension individuelles (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`) : activent les extensions intégrées

`mock` est exclu des builds de production.
