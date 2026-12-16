# anydb_pg_err

Diagnostics PostgreSQL 19, le répertoire SQLSTATE, ainsi que les métadonnées partagées des types et des fonctions intégrées sous `db/pg/*`.

## Structure du module

- `pg_err` : `PgDiag` est la charge utile de diagnostic pour les connexions PostgreSQL, aliasée vers le type partagé `anydb_base::SqlDiag`.
- `pg_err_gen` : Constantes SQLSTATE générées, noms de conditions et modèles de messages ; expose `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` et `lookup_errmsg_sqlstate`.
- `oid` : `OidMap` maintient les OID et les OID de tableaux issus de `pg_type`, servant de source unique des numéros de types PostgreSQL dans l'ensemble de l'espace de travail.
- `pg_type` : `PgTypeMeta` fournit de manière uniforme pour chaque type son `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` et `typelem`, tout en offrant les mappages de noms de types d'extension et la résolution des noms de types.
- `builtin` : Registre complet des noms de fonctions intégrées, partagé par le lieur, le déparseur et le dictionnaire `pg_proc`.

## Fonctionnalités

Aucune fonctionnalité n'est activée par défaut. `errmsg-lookup` n'est activée que lorsqu'un outil ou un test doit effectuer une recherche inverse des modèles de messages PostgreSQL à partir d'un SQLSTATE ; les images de production ne transportent pas cette table par défaut :

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Métadonnées de type

`OidMap` et `PgTypeMeta` sont partagés par `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` et `db/pg/sysview`. Les valeurs `typlen` des lignes du répertoire `pg_type` et des descriptions de lignes, ainsi que les annonces de types d'extension pour la réplication logique, sont toutes issues de cette source afin d'éviter que chaque couche ne maintienne sa propre table numérique.

Les types d'extension couvrent `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` et `clob`. Les OID des types scalaires comme des tableaux à une dimension se situent dans la plage réservée suivant `OidMap::EXT_BASE`.
