# anydb_pg_err

Diagnostiques PostgreSQL 19, répertoire SQLSTATE, ainsi que métadonnées des types et fonctions intégrées partagées dans `db/pg/*`.

## Structure des modules

- `pg_err` : `PgDiag` correspond à la charge utile de diagnostic de la connexion PostgreSQL, avec un alias vers le type partagé `anydb_base::SqlDiag`.
- `pg_err_gen` : génère les constantes SQLSTATE, les noms de conditions et les modèles de messages, et expose `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` et `lookup_errmsg_sqlstate`.
- `oid` : `OidMap` gère les OID de `pg_type` ainsi que les OID de tableaux, et constitue la source unique des numéros de type PostgreSQL pour l'ensemble de l'espace de travail.
- `pg_type` : `PgTypeMeta` fournit uniformément pour chaque type son `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` et `typelem`, tout en assurant la correspondance des noms de types étendus et leur résolution.
- `builtin` : liste complète des noms de fonctions intégrées, consultable conjointement par le lieur, le décompilateur et le dictionnaire `pg_proc`.

## Fonctionnalités

Aucune fonctionnalité n'est activée par défaut. `errmsg-lookup` n'est activée que si l'outil ou les tests doivent rechercher les modèles de messages PostgreSQL à partir d'un SQLSTATE ; les images de production ne l'incluent pas par défaut :

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Métadonnées des types

`OidMap` et `PgTypeMeta` sont partagés par `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` et `db/pg/sysview`. Les lignes du répertoire `pg_type`, le champ `typlen` des descriptions de lignes ainsi que les annonces de types étendus pour la réplication logique en tirent toutes leurs valeurs, évitant ainsi que chaque couche ne maintienne sa propre table numérique.

Les types étendus couvrent `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` et `clob` ; les OID des scalaires et des tableaux unidimensionnels se situent tous dans la plage réservée après `OidMap::EXT_BASE`.
