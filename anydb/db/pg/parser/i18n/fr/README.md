# anydb_parser

Front-end SQL PostgreSQL 19 : lexical analyseur DFA en un seul passage, arène plate `AstArena` et analyseur par descente récursive.

Couvre les requêtes, les instructions DML, DDL, les privilèges, les transactions, les déclarations de diagnostic, les extensions multi-organisation et les commandes de réplique logique, avec des types entiers étendus de `i8` à `u128` et des paramètres `$n` / `:name`.

Les identifiants et les littéraux sont empruntés directement depuis la source ; les mots-clés sont classifiés via une table `phf` en temps de compilation. Les nœuds de déclarations, d'expressions et de clauses résident dans un pool de nœuds contigu adressé par `StmtId`, `ExprAstId` et `NodeList` ; aucun nœud individuel n'alloue un `Box` ou un `Vec` imbriqué.

## Utilisation

Analyser une requête et inspecter les CTE et les opérations sur les ensembles :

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

Analyser du DML et inspecter le traitement des conflits et `RETURNING` :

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

Utiliser `parse_expression` pour n'analyser que des expressions :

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

- `SELECT` : `WITH [RECURSIVE]`, opérations sur les ensembles, ensembles de regroupement, fenêtres, `ORDER BY`/`LIMIT`/`FETCH`, verrouillage des lignes, fonctions `FROM`, `WITH ORDINALITY` et `ROWS FROM`.
- Les opérateurs vectoriels `<->`, `<=>`, `<#>`, `<+>` sont analysés avec la priorité d'opérateur générique et peuvent apparaître dans les colonnes cibles, `WHERE` et `ORDER BY`.
- `INSERT` : `VALUES` multi-lignes, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- PG 19 : conditionnement de la syntaxe `DO SELECT` : une `RETURNING` manquante, une cible d'arbitrage manquante ou un conflit d'alias dans `RETURNING WITH` renvoient tous le code `42601` au moment de l'analyse ; lorsqu'une seule partie est réécrite, un alias explicite qui entre en collision avec les valeurs par défaut `old`/`new` de l'autre partie déclenche également une erreur.
- `UPDATE` : affectation `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE` : `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE` : `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, source de jointure, `RETURNING`.
- `COPY` : `FROM`/`TO`, `STDIN`/`STDOUT`/chemin/`PROGRAM`, source de requête et toutes les formes d'options.

DDL et privilèges :

- `CREATE/ALTER/DROP ORG`, `USE ORG` et paramètres de session tels que `org` via `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Contraintes de colonnes, contraintes de table, clés primaires/étrangères, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` avec `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` et colonnes d'identité.
- `INDEX` avec `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, index partiels et méthodes d'accès, y compris les classes d'opérateurs `vector_l2_ops`, `vector_cosine_ops` et `vector_ip_ops` pour `hnsw`/`ivfflat`.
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

Les énoncés PostgreSQL non modélisés individuellement (p. ex., `REINDEX`) conservent leurs mots-clés et leur portée en tant que `Stmt::Generic` après validation de correspondance des parenthèses ; les énoncés invalides commençant par un mot inconnu ou un nombre sont rejetés en tant qu'erreurs.

Le protocole de réplication texte walsender est analysé par un point d'entrée dédié qui contourne le lexiqueur SQL, couvrant `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` et `START_REPLICATION`.

## Interfaces

### Points d'entrée

- `parse` : Analyse plusieurs énoncés séparés par `;` et renvoie un `Parsed` (un `AstArena` plus une liste d'`StmtId` de niveau supérieur).
- `parse_with` : Analyse plusieurs énoncés selon `ParseOpt` ; la limite de profondeur de récursion peut être abaissée.
- `parse_expression` : Analyse une expression unique et renvoie l'arène et un `ExprAstId`.
- `parse_expression_with` : Analyse une expression unique selon `ParseOpt`.
- `parse_replication_cmd` : Analyse une commande de réplication walsender et renvoie un `ReplicationCmd`.
- `Lexer` : Émet des `Token` un par un.
- `lookup` : Interroge le tableau des mots-clés en temps de compilation.

### Pools de nœuds

- `AstArena` : Un pool de nœuds unique et un pool de liens de sous-nœuds ; `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId` : des gestionnaires d'indice `u32` ; `Span` enregistre une plage d'octets.
- `NodeList` : Une plage continue de sous-nœuds ; `list_slice` et `list_iter` ne nécessitent aucune allocation.
- `Stmt` : `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` et `Generic`.

### Expressions

- `Expr` : Références de colonnes, littéraux, paramètres, opérations unaires/binaires, prédicats de la famille `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, conversions de type, sous-indices, sélection de champ, appels de fonctions, `CASE`, tableaux, constructeurs de ligne, sous-interrogations, `EXISTS`, `COLLATE`, `AT TIME ZONE` et `DEFAULT`.
- `TypeName` : Noms qualifiés, modificateurs de type, dimensions de tableaux et le `SqlType` analysé.

### Diagnostics

- `Error` : Catégorie, message, ligne, colonne et décalage d'octets ; `sqlstate` renvoie `42601`, `54001` ou `22025` ; `to_pg_diag` inclut la position en ligne.
- Si la profondeur d'imbrication dépasse `ParseOpt::max_depth` (valeur par défaut 192 ; une valeur nulle rétablit la valeur par défaut), `stack depth limit exceeded` est renvoyé.

## Passe de régression

Les tests d'intégration chargent toutes les suites Tier-1 depuis `tool/pg_manifest.json` et analysent chaque instruction dans `pg/src/test/regress/sql` individuellement.

Seuls les exemples négatifs marqués comme erreurs dans `expected`, ainsi que les fragments de fixtures jamais envoyés au serveur—tels que les expansions de variables psql (`:name`) et les commandes de tampon de requête `\p`/`\r`—sont ignorés ; toutes les autres instructions Tier-1 doivent être analysées sans aucun échec.
