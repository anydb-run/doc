# anydb_parser

PostgreSQL 19 frontend SQL : analyseur lexical DFA à balayage unique, `AstArena` aplati et analyseur récursif descendant.

Couvre les requêtes, DML, DDL, autorisations, transactions, instructions de diagnostic, extensions multi-locataires et commandes de réplication logique, et fournit les types d'entiers étendus `i8`..`u128` ainsi que les paramètres `$n` et `:name`.

Les identifiants et les littéraux sont directement empruntés depuis le code source ; les mots-clés sont classés via une table `phf` en phase de compilation. Les nœuds d'instructions, d'expressions et de clauses sont stockés dans un pool de nœuds contigu, adressé par `StmtId`, `ExprAstId` et `NodeList` ; aucun nœud ne génère de `Box` ni de `Vec` imbriquée.

## Utilisation

Analyser une requête et vérifier les CTE et les opérations sur ensembles :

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

Analyser une DML et vérifier la gestion des conflits et `RETURNING` :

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

Utiliser `parse_expression` pour analyser uniquement des expressions :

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

## Couverture des instructions

Requêtes et manipulation de données :

- `SELECT` : `WITH [RECURSIVE]`, opérations sur ensembles, ensembles de groupes, fenêtres, `ORDER BY`/`LIMIT`/`FETCH`, verrouillage de lignes, fonctions dans `FROM`, `WITH ORDINALITY` et `ROWS FROM`.
- Les opérateurs vectoriels `<->`, `<=>`, `<#>` et `<+>` sont analysés selon la priorité des opérateurs généraux ; ils peuvent être utilisés dans la liste des cibles, `WHERE` et `ORDER BY`.
- `INSERT` : `VALUES` multi-lignes, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Contrôle syntaxique `DO SELECT` de PG 19 : l'absence de `RETURNING`, l'absence de cible d'arbitrage ou un conflit d'alias dans `RETURNING WITH` renvoient tous `42601` en phase d'analyse ; lorsqu'on réécrit un seul côté, un alias explicite portant le même nom que les alias par défaut `old`/`new` de l'autre côté génère également une erreur.
- `UPDATE` : affectations `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE` : `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE` : `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, source jointe, `RETURNING`.
- `COPY` : `FROM`/`TO`, `STDIN`/`STDOUT`/chemin/`PROGRAM`, source par requête et toutes les formes d'options.

DDL et autorisations :

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, ainsi que les paramètres de session `tenant` et autres via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Contraintes de colonne, contraintes de table, clés primaires et étrangères, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` avec `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` et colonnes identifiantes.
- `INDEX` avec `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, index partiels et méthodes d'accès, incluant les classes d'opérateurs `vector_l2_ops`, `vector_cosine_ops` et `vector_ip_ops` pour `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION` : `FOR ALL TABLES`, `FOR TABLE` (liste de colonnes et `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION` : chaîne de connexion, liste de publications, `REFRESH`, `ENABLE`/`DISABLE` et options.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Sécurité au niveau des lignes : `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Contrôle et diagnostic :

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Options d'`EXPLAIN` : `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` et `FORMAT`, ainsi que `DO $$ ... $$`.
- Instructions utilitaires structurées : `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Les instructions PostgreSQL qui ne sont pas modélisées individuellement (comme `REINDEX`) conservent leur mot-clé et leur portée sous forme de `Stmt::Generic` après la vérification de l'appariement des parenthèses ; les instructions illégales commençant par un mot inconnu ou un chiffre déclenchent directement une erreur.

Le protocole de réplication en texte de walsender est analysé par un point d'entrée dédié, sans passer par le lexicographe SQL, couvrant `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` et `START_REPLICATION`.

## Interfaces

### Points d'entrée

- `parse` : analyse plusieurs instructions séparées par `;` et renvoie un `Parsed` (une `AstArena` et une liste de `StmtId` de niveau supérieur).
- `parse_with` : analyse plusieurs instructions selon `ParseOpt` ; la limite de profondeur récursive peut être réduite.
- `parse_expression` : analyse une expression et renvoie l'arène ainsi qu'un `ExprAstId`.
- `parse_expression_with` : analyse une expression selon `ParseOpt`.
- `parse_replication_cmd` : analyse une commande de réplication walsender et renvoie un `ReplicationCmd`.
- `Lexer` : produit les `Token` un par un.
- `lookup` : interroge la table des mots-clés en phase de compilation.

### Bacs à nœuds

- `AstArena` : un seul bac à nœuds et un bac à liens de sous-nœuds ; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId` : descripteurs d'index de type `u32` ; `Span` enregistre l'intervalle d'octets.
- `NodeList` : intervalle continu de sous-nœuds ; `list_slice` et `list_iter` ne nécessitent aucune allocation.
- `Stmt` : `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` et `Generic`.

### Expressions

- `Expr` : références de colonnes, littéraux, paramètres, opérations unaire/binaire, prédicats de la série `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversions de type, indexation, sélection de champ, appels de fonction, `CASE`, tableaux, constructions de lignes, sous-requêtes, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName` : noms qualifiés, modificateurs de type, dimensions de tableau et `SqlType` analysé.

### Diagnostics

- `Error` : catégorie, message, ligne, colonne et décalage d'octets ; `sqlstate` renvoie `42601`, `54001` ou `22025`, et `to_pg_diag` inclut la position en ligne.
- Si la profondeur d'imbrication dépasse `ParseOpt::max_depth` (192 par défaut ; une valeur nulle rétablit la valeur par défaut), le message `stack depth limit exceeded` est renvoyé.

## Contrôle de régression

Les tests d'intégration lisent l'ensemble des suites Tier-1 présentes dans `tool/pg_manifest.json` et analysent une par une les instructions de `pg/src/test/regress/sql`.

Seuls les cas négatifs marqués `expected` comme erreurs, ainsi que les fragments de test non envoyés au serveur (développement des variables psql `:name`, tampons de requête `\p`/`\r`) sont ignorés ; toutes les autres instructions Tier-1 s'analysent sans le moindre échec.
