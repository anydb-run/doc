# anydb_runtime

Runtime de cluster partagé par cœur et agnostique du protocole. Les frontaux PostgreSQL, MariaDB, Oracle et Valkey partagent ce niveau, afin qu'aucun frontal n'ait de dépendance rétrograde vers un autre paquet de protocole.

## Le problème qu'il résout

Sur un nœud de calcul, chaque cœur doit effectuer le parsing des Keyspaces, ouvrir les répertoires, lire les organisations et les usages, s'abonner aux changements de répertoire et faire avancer les points sûrs de GC. Ces capacités sont indépendantes du protocole de ligne ; les placer à l'intérieur d'un paquet de protocole imposerait une dépendance mutuelle entre les moteurs.

Ce crate ne conserve que les parties agnostiques du protocole :

- Parsing des Keyspaces en cinq vues (`<prefix>_sys` et quatre `<prefix>_<engine>`)
- Répertoire, plan organisationnel et agrégation des usages inter-moteurs
- Abonnement ordonné aux changements de répertoire et projection d'invalidation inter-cœurs
- Enregistrement des points sûrs PD et avancement de la file GC du répertoire

## Mode d'emploi

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Pour un cluster réel, utiliser `CoreClusterRuntime::connect_real`, les autres interfaces restent identiques.

## Fonctionnalités

- Aucune fonctionnalité : uniquement le chemin TiKV/PD réel
- `mock` : active le simulateur TiKV/PD en mémoire, pour les tests et le débogage sur nœud unique
- `sql` : inclut l'environnement d'exécution SQL agnostique du protocole `SqlRuntimeEnv`, réutilisable par les frontaux de dialectes SQL

`mock` n'entre pas dans les builds de publication ; `sql` n'introduit que le contexte d'exécution, le dialecte, la tokenisation, le partitionnement et les clés de tuples, sans introduire aucun parseur de protocole.
