# anydb_pg_engine

Moteur PostgreSQL 19 intégré au processus. Il assemble le catalogue, les sessions, le DDL, le DML, les routines, l'état de bas niveau et la réplication logique en modules statiques pilotables par un serveur de protocole linéaire.

## Problèmes résolus

La pile d'exécution de PostgreSQL est bien plus volumineuse que le protocole linéaire lui-même. Mélanger le moteur et le serveur de protocole dans un même paquet de couche applicative obligerait les autres moteurs à se lier à cet analyseur et à cet exécuteur, tout en gonflant la couche applicative au point de la rendre difficile à auditer.

Ce crate ne conserve que la partie moteur de PostgreSQL :

- Pérennisation du catalogue, catalogues de locataires et cache des descripteurs
- Exécution complète des sessions selon le pipeline `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partitionnement, index, déclencheurs et routines PL/pgSQL
- État de bas niveau (HNSW, GIN, recherche plein texte, déversement)
- Réplication logique bidirectionnelle et hôte d'extensions de plugins

Le Keyspace indépendant du protocole, l'abonnement aux modifications du catalogue, le GC et la configuration proviennent de [`anydb_runtime`](https://crates.io/crates/anydb_runtime) ; le serveur de protocole linéaire provient de `anydb_pg_server`.

## Mode d'emploi

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` lie l'authentification réelle du locataire, la réplication entrante, la sortie `pgoutput` et le type de serveur de protocole linéaire ; la couche applicative l'enregistre directement, sans implémentation fantôme requise.

## Fonctionnalités

- Fonctionnalité vide : le moteur lui-même
- `mock` : active l'émulateur TiKV/PD intégré au processus, destiné aux tests et au débogage en environnement autonome
- `pg_abi` : lie l'hôte natif des extensions C
- `builtin_all` et les fonctionnalités d'extension individuelles (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`) : active les extensions intégrées

`mock` n'est pas inclus dans les builds de production.
