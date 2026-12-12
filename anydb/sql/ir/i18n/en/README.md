# anydb_sql_ir

A shared SQL intermediate representation for PostgreSQL, MariaDB, and Oracle. Each protocol parser converges its dialect's syntax into a single statement tree; downstream binding, optimization, and execution deal with only this one set of nodes.

Apart from `anydb_base::SqlType`, this crate has no dependency on any database protocol layer, nor on `pg/*` or `db/*`.

## Problem Solved

DDL, `MERGE`, `SHOW`, and type spellings differ significantly across the three dialects, yet the semantics required by the planner are highly overlapping. By keeping the differences in the parser, the planner no longer needs a replicated set of nodes and branches per dialect; adding a new dialect requires only a new frontend.

## Interface

- `SqlParserSpi`: a statically dispatched parsing contract; `parse_sql` returns `Vec<IrStmt>`; `parse_sql::<P>` selects the dialect frontend at compile time without vtables.
- `IrStmt`: the statement entry point, containing `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Ddl`, `Show`, and `Transaction`.
- `SelectStmt`: the query body, covering CTEs, joins, filters, grouping, ordering, paging, and set operations.
- `IrExpr`: the expression tree, covering literals, column references, parameters, function calls, type casts, `CASE`, subqueries, and row/column constructors.
- `Ident` and `ObjectName`: preserve quoting state and multi-level namespaces.
- `DdlStmt`: table creation, alteration, indexes, views, sequences, and truncation.
- `TypeName`: retains the dialect's raw spelling and type modifiers beyond `SqlType`, such as the length in `varchar(32)`.
- `ShowStmt`: distinguishes single-variable lookups from various object listings.
- `SetStmt`, `SetValue`, `SetScope`, and `VarAssignment`: preserve `SET`'s write scope, expression values, and the `DEFAULT`/`RESET` distinction, ready for direct consumption by session variable storage.
- `UseStmt`, `CommentStmt`/`CommentTarget`, and `SynonymStmt`: switch the current database, target objects for comments, and typed nodes for `CREATE`/`DROP SYNONYM`.
- `OracleMarker`, `HierarchyQuery`, `ConnectByClause`, `OuterJoinMark`, and `PriorOperand`: strongly typed carriers for Oracle-specific clauses; the binder no longer recognizes `$oracle_*` function names.
- `ParseGuard` and `TokenCursor`: shared recursive-depth and expression-node budgets across frontends; zero values fall back to the default limits.

## Design Highlights

Statement nodes use owned strings and vectors; after parsing, they do not borrow the source text, making cross-phase caching straightforward.

Large `IrStmt` variants are uniformly boxed to prevent the enum's size from ballooning to that of the largest query body.

Error types are consolidated in `Error`; parsers report only position and reason, carrying no protocol-specific error codes—those are mapped at the boundary by the dialect layer.
