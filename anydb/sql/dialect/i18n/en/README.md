# anydb_sql_dialect

A zero-cost, compile-time SQL dialect strategy trait foundation for PostgreSQL, MariaDB, and Oracle, designed to share `sql/plan` and `sql/exec` without introducing virtual tables or duplicated code.

## Core Dialect Strategies

- Identifier case sensitivity and quoting rules: `PgDialect` (unquoted identifiers fold to lowercase), `MariaDbDialect` (preserves case / case-sensitivity policy), `OracleDialect` (unquoted identifiers fold to uppercase).
- Null value and concatenation semantics: distinguishes Oracle's `'' == NULL` behavior, `CONCAT('a', NULL)`, and default null ordering (`NULLS FIRST` / `NULLS LAST`).
- Namespace and DDL transaction behavior: distinguishes three-level (`Db.Schema.Table`), two-level (`Db.Table`), and user-as-schema (`User.Table`) models, as well as DDL transaction rollback vs. implicit commit policies.
- TiKV pushdown safety guard and error code mapping: validates operator pushdown semantic consistency per dialect and maps internal `anydb_base::Error` to native error codes for each protocol.

## Session Variables

`SessionVarStore<D>` resolves variables across four layers—transaction-local, session, organization/database, and server—with variable names uniformly converted to lowercase.

`SET LOCAL` writes only to the transaction layer and is discarded on commit or rollback; a regular `SET` within a transaction is undone on rollback and supports reverting to the state at a savepoint. `SET LOCAL ... TO DEFAULT` uses a tombstone to mask the local and session layers, preventing pre-transaction session values from leaking into the transaction.

`VarValue` retains types such as boolean, integer, floating-point, text, ordered text lists, MariaDB `sql_mode` bitsets, and portable transaction settings; `sql_mode()`, `div_by_zero_mode()`, and `txn_setting()` return typed results directly without re-parsing text. `TxnSetting` carries only the isolation level, read-only flag, and lock-wait timeout; the full storage configuration remains held by the storage layer.
