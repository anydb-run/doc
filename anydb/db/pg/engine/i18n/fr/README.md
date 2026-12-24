# anydb_pg_engine

Moteur PostgreSQL 19 embarqué. Il unifie catalogues, sessions, DDL, DML, routines, état secondaire et réplication logique en un module statique piloté par un serveur de protocole ligne.

## Problèmes résolus

La pile d'exécution de PostgreSQL est bien plus volumineuse que le protocole ligne lui-même. Mélanger moteur et serveur de protocole dans un même crate de couche applicative obligerait les autres moteurs à se lier à ce même analyseur et exécuteur, ce qui entraîne un gonflement continu et une auditabilité réduite de la couche applicative.

Ce crate ne conserve que la partie moteur PostgreSQL :

- Pérennisation des catalogues, organisation des catalogues et mise en cache des descripteurs
- Exécution des sessions : pipeline complet `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionnement, index, déclencheurs et routines PL/pgSQL
- État secondaire (HNSW, GIN, recherche en texte intégral, déversement)
- Réplication logique bidirectionnelle et hôte d'extension de plugin

Les Keyspace indépendants du protocole, les abonnements aux modifications de catalogues, le GC et la configuration proviennent de [`anydb_runtime`](https://crates.io/crates/anydb_runtime) ; le serveur de protocole ligne provient de `anydb_pg_server`.

## Utilisation

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` se connecte à l'authentification organisationnelle réelle, à la réplication entrante, à la sortie `pgoutput` et aux types de serveur de protocole ligne ; la couche applicative peut les enregistrer directement, sans code factice.

## Fonctionnalités

- Aucune fonctionnalité activée : noyau du moteur
- `mock` : active l'émulateur TiKV/PD embarqué, destiné aux tests et au débogage sur nœud unique
- `pg_abi` : lie l'hôte d'extension C natif
- `builtin_all` et les fonctionnalités d'extension individuelles (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`) : active les extensions intégrées

`mock` est exclu des builds de publication.
