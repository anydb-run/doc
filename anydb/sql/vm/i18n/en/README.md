# anydb_sql_vm

A procedural control-flow and exception-handling virtual machine shared by PL/pgSQL, MariaDB PSM, and Oracle PL/SQL.

Variable frames, cursors, labeled loops, `EXIT`, `CONTINUE`, `RETURN`, and exception catching are all handled by this crate; actual SQL execution, transaction management, and storage access are left to the host. This crate therefore has no dependency on `db/*` or `pg/*`.

## Problems Solved

The three procedural languages differ in syntax, yet their control-flow and exception semantics are largely the same. Once the common portion is extracted into a virtual machine, each language frontend only needs to compile source code into the same set of statements, eliminating the need to individually implement scoping, loop labels, and exception matching.

## Interfaces

- `RoutineHostSpi`: the static host contract responsible for precompilation and execution planning, SQL execution, opening and closing cursors, evaluating host operations, savepoint and transaction control, notification delivery, and cooperative checkpoints. `eval_host_op` accepts a strongly typed `HostOp` with evaluated arguments and returns a single scalar; `exec_host_op` is used by statements with `OUT` parameters or batch collection results to return multiple values.
- `HostOp`: a strongly typed enum for host operations covering SQL expressions, routine calls, `LIKE`, concatenation, message formatting, record field read/write, collection read/write and counting, batch collection, and trigger events. Operation types are no longer encoded into SQL text.
- `HostExpr`: composed of a `HostOp` and argument expressions; the virtual machine first evaluates arguments on an iterative evaluation stack before invoking the host, so deep nesting does not consume native stack.
- `RoutineCursorSpi`: provides column names, forward-only row fetch, and a read-row count; implemented by the host.
- `VarScope` and `VarValue`: lexical scoping resolves variables from inner to outer scope, supporting frame nesting, constants, `NOT NULL`, name shadowing, and three value kinds (scalar, record, and array); records are addressed by declared field names, array indices start at 1; `RoutinePlace` represents a target composed of a variable, field, and index.
- `DeclareStmt`: the declared name, `VarKind` (scalar, record, array), initial value, and constant and `NOT NULL` flags.
- `RoutineVm`: the interpreter that executes the statement tree and tracks whether the last read was a hit, the affected row count, and open cursors.
- `RoutineBlock`: a statement body plus a list of exception handlers.
- `RoutineStmt`: declarations, assignments, conditionals, three loop types, loop control, return and multi-column `RETURN NEXT`, exception raising and diagnostic reading, SQL execution, strongly typed host operations, cursor operations, and transaction control.
- `RoutineOutput`: routine output including no return value, scalar, record, row collection, and the `TriggerNew` and `TriggerOld` returned by triggers. Trigger return values no longer borrow special text.
- `ExceptionWhen`: exact SQLSTATE match, two-digit error class match, `AnyOf` multi-condition match, or catch-all for remaining conditions.
- `Diagnostic`: SQLSTATE, message, and eight structured fields, uniformly boxed to keep error size constant.
- `RoutineExpr`: constants, variables, host expressions, arithmetic, comparisons, and three-valued logic needed to drive control flow.
- `TriggerEventKind`: trigger event predicates, divided into `Inserting`, `Updating`, and `Deleting`; `UPDATING(column)` carries the column name via an argument of `HostOp::TriggerEvent`.

## Diagnostics

`GET STACKED DIAGNOSTICS` outside an active handler returns `0Z002`; `SELECT ... INTO` matching multiple rows returns `P0003`; `RAISE ... USING` evaluates message, detail, hint, and object fields at runtime and overrides static conditions.

## Runtime Model

Exception handlers execute while the variable frame of their enclosing block is still active, so they can read block-local variables.

Loops consume `EXIT` and `CONTINUE` by label: an unlabeled control affects only the innermost loop, while a labeled one propagates outward level by level until a loop with the same label is found. Control flow not consumed by any loop reports an undefined-label or out-of-loop control error.

Cursor fetch strictly matches the number of target variables; a length mismatch is an immediate error with no truncation or NULL padding.
