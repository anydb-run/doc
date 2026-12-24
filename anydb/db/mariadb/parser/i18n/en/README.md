# anydb_mariadb_parser

Parses MariaDB statements into AnyDB's shared SQL intermediate representation. Tests cover syntax such as lexical analysis, queries, data writing, table definitions, and stored procedures.

## Tests

Run `./test.sh -p anydb_mariadb_parser --test parser` in the root directory of the AnyDB repository. To check only full-text search syntax, append `match_against::` at the end of the command.

Test cases are categorized by syntax, with entry points in `tests/parser/main.rs`. To check a single query, parse it with `select` and borrow the query body with `core`. For multi-statement scripts, use `parse` directly.
