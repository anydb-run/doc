# anydb_pg_err

Informations de diagnostic de PostgreSQL 19, répertoire SQLSTATE, ainsi que métadonnées sur les types partagés et les fonctions intégrées situées sous `db/pg/*`.

## Structure du module

- `pg_err` : `PgDiag` correspond à la charge utile de diagnostic d'une connexion PostgreSQL, aliasée en tant que `anydb_base::SqlDiag` partagée.
- `pg_err_gen` : génère les constantes SQLSTATE, les noms de conditions et les modèles de messages ; fournit `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` et `lookup_errmsg_sqlstate`.
- `oid` : `OidMap` maintient les OID et les OID de tableau provenant de `pg_type`, servant de source unique pour les numéros de types PostgreSQL dans tout l'espace de travail.
- `pg_type` : `PgTypeMeta` fournit uniformément pour chaque type l'`oid`, le `typname`, le `typlen`, le `typalign`, le `typbyval`, le `typarray` et le `typelem`, tout en assurant la correspondance des noms de types étendus et la résolution des noms de types.
- `builtin` : registre complet des noms de fonctions intégrées, partagé par le lieur, le décompilateur et le dictionnaire `pg_proc`.

## Fonctionnalités

Aucune fonctionnalité n'est activée par défaut. `errmsg-lookup` n'est activée que lorsqu'un outil ou un test a besoin de rechercher à l'envers les modèles de messages PostgreSQL à partir d'un SQLSTATE ; les images de production ne comprennent pas cette table par défaut :

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Métadonnées de type

`OidMap` et `PgTypeMeta` sont partagés par `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` et `db/pg/sysview`. Les valeurs `typlen` des lignes et des descriptions de lignes du répertoire `pg_type`, ainsi que les déclarations de types étendus de la réplication logique, proviennent toutes de cette source, afin d'éviter que chaque couche ne maintienne sa propre table de valeurs.

Les types étendus comprennent `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` et `clob`. Les OID des scalaires et des tableaux à une dimension se situent tous dans la plage réservée après `OidMap::EXT_BASE`.
