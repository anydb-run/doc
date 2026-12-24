# anydb_parser

Frontend SQL de PostgreSQL 19 : lexeur DFA à un seul passage, `AstArena` aplati et analyseur récursif descendant.

Couvre les requêtes, le DML, le DDL, les autorisations, les transactions, les instructions de diagnostic, l'extension multi-organisations et les commandes de réplication logique ; prend en charge les types entiers étendus de `i8` à `u128` ainsi que les paramètres `$n` / `:name`.

Les identifiants et les littéraux sont directement empruntés au code source ; les mots-clés sont classés via une table `phf` compilée. Les nœuds d'instruction, d'expression et de clause résident dans un pool de nœuds contigu, adressés par `StmtId`, `ExprAstId` et `NodeList` ; aucun nœud individuel n'alloue de `Box` ni de `Vec` imbriqués.

## Utilisation

Analyser une requête et vérifier les CTE et les opérations d'ensemble :

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Analyser un CTE récursif
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

Analyser une DML et vérifier la gestion des conflits ainsi que `RETURNING` :

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES multi-lignes, ON CONFLICT et RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Utiliser `parse_expression` pour n'analyser qu'une expression :

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Types étendus et paramètres nommés
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Couverture des déclarations

Requêtes et manipulation de données :

- `SELECT` : `WITH [RECURSIVE]`, opérations d'ensemble, ensembles de groupes, fenêtres, `ORDER BY`/`LIMIT`/`FETCH`, verrouillage de lignes, fonctions `FROM`, `WITH ORDINALITY` et `ROWS FROM`.
- Les opérateurs vectoriels `<->`, `<=>`, `<#>` et `<+>` sont analysés selon la priorité des opérateurs généraux et peuvent apparaître dans les colonnes cibles, `WHERE` et `ORDER BY`.
- `INSERT` : `VALUES` multi-lignes, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Gating syntaxique `DO SELECT` de PG 19 : l'absence de `RETURNING`, l'absence de cible d'arbitrage ou un conflit d'alias dans `RETURNING WITH` renvoient tous `42601` lors de l'analyse ; lorsqu'un seul côté est réécrit, un alias explicite entrant en conflit avec les `old`/`new` par défaut de l'autre côté déclenche également une erreur.
- `UPDATE` : affectation `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE` : `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE` : `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, source de jointure, `RETURNING`.
- `COPY` : `FROM`/`TO`, `STDIN`/`STDOUT`/chemin/`PROGRAM`, source de données par requête, ainsi que toutes les formes d'options.

DDL et privilèges :

- `CREATE/ALTER/DROP ORG`, `USE ORG`, ainsi que les paramètres de session définis via `SET`/`SHOW`/`RESET` (tels que `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Contraintes de colonne, contraintes de table, clés primaires/étrangères, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` avec `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` et colonnes d'identité.
- `INDEX` avec `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, index partiels, ainsi que méthodes d'accès (notamment les classes d'opérateurs `vector_l2_ops`, `vector_cosine_ops` et `vector_ip_ops` pour `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION` : `FOR ALL TABLES`, `FOR TABLE` (liste de colonnes et `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION` : chaîne de connexion, liste de publications, `REFRESH`, `ENABLE`/`DISABLE` et options.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sécurité au niveau des lignes : `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Contrôle et diagnostics :

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` avec les options `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` et `FORMAT`, ainsi que `DO $$ ... $$`.
- Instructions utilitaires : `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Les instructions PostgreSQL non modélisées séparément (par exemple `REINDEX`) sont conservées en tant que `Stmt::Generic` avec leur mot-clé et leur portée après validation de l'appariement des parenthèses ; les instructions invalides commençant par un mot inconnu ou un chiffre sont rejetées en tant qu'erreur.

Le protocole de réplication textuel walsender est analysé via un point d'entrée dédié qui contourne le lexeur SQL et couvre `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` et `START_REPLICATION`.

## Interfaces

### Points d'entrée

- `parse` : analyse plusieurs instructions séparées par `;` et renvoie un `Parsed` (contenant un `AstArena` et une liste de `StmtId` de niveau supérieur).
- `parse_with` : analyse plusieurs instructions selon `ParseOpt` ; permet de réduire la limite de profondeur de récursion.
- `parse_expression` : analyse une seule expression et renvoie un arena ainsi qu'un `ExprAstId`.
- `parse_expression_with` : analyse une seule expression selon `ParseOpt`.
- `parse_replication_cmd` : analyse une commande de réplication walsender et renvoie un `ReplicationCmd`.
- `Lexer` : émet les `Token` un par un.
- `lookup` : Interroge le tableau des mots-clés en temps de compilation.

### Pools de nœuds

- `AstArena` : pool unique de nœuds et pool de liens de sous-nœuds ; fournit les méthodes `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId` : descripteurs d'index `u32` ; `Span` enregistre les plages d'octets.
- `NodeList` : plage contiguë de sous-nœuds ; `list_slice` et `list_iter` n'effectuent aucune allocation mémoire.
- `Stmt` : `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` et `Generic`.

### Expressions

- `Expr` : références de colonnes, littéraux, paramètres, opérateurs unaires/binaires, prédicats de la famille `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversions de type, indexation, sélections de champs, appels de fonctions, `CASE`, tableaux, constructeurs de lignes, sous-requêtes, `EXISTS`, `COLLATE`, `AT TIME ZONE` et `DEFAULT`.
- `TypeName` : noms qualifiés, modificateurs de type, dimensions de tableau et `SqlType` après analyse.

### Diagnostics

- `Error` : catégorie, message, numéro de ligne, numéro de colonne et décalage en octets ; `sqlstate` renvoie `42601`, `54001` ou `22025` ; `to_pg_diag` contient les informations de position.
- Si la profondeur d'imbrication dépasse `ParseOpt::max_depth` (valeur par défaut 192 ; une valeur nulle rétablit la valeur par défaut), renvoie `stack depth limit exceeded`.

## Portes de régression

Les tests d'intégration chargent tous les ensembles de tests de premier niveau depuis `tool/pg_manifest.json` et analysent chaque instruction dans `pg/src/test/regress/sql`.

Seuls les cas négatifs marqués comme erreurs dans `expected`, ainsi que les fragments de fixture qui ne sont jamais envoyés au serveur (tels que les expansions de variables psql (`:name`) et les commandes de tampon de requête `\p`/`\r`), sont ignorés ; toutes les autres instructions de premier niveau doivent être analysées avec succès, sans aucun échec.
