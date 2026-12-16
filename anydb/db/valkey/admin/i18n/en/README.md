# AnyDB Management Command Protocol

Command names and usage keys are shared between the [Valkey server](https://atomgit.com/anydb/anydb/tree/main/db/valkey/server) and the [Rust management API](https://atomgit.com/anydb/anydb/tree/main/app/admin/api). This package does not establish connections or handle authentication.

- The system library's `ANYDB.ORG.ENSURE` and `ANYDB.ORG.LOOKUP` accept a source ID and a binding ID. Retries for the same organization return the same decimal ID.
- The system library's `ANYDB.DB.RESERVE` accepts a source ID, binding ID, request ID, engine, and database name. `ANYDB.DB.LOOKUP` accepts only the first three. On success, it returns the organization ID, reservation token, engine, and database name in that order; the first two are transmitted as decimal text. The reservation token is used solely to coordinate the creation process.
- The billing library's `ANYDB.USAGE.DB` accepts a billing period, engine, and database ID. `ANYDB.USAGE.USER` additionally accepts a user ID. The server resolves the organization from the logged-in account and then checks read permissions.
- `usage_key(81, 202612, None)` yields `usage:81:202612`. When given `Some(7)`, the key ends with `:user:7`. The billing period is formatted as a UTC calendar month; invalid months return an empty value.

The system library command `ANYDB.DB.CREATE <来源号> <绑定号> <请求号> pg <库名> <SCRAM校验串>` returns the source ID, binding ID, request ID, organization ID, database ID, user ID, login role ID, engine, database name, organization name, and login name after the default login is published. All IDs are transmitted as decimal text. Only system administrators can execute this command on database 0.

Regular business connections have no native management commands. For access examples and deployment instructions, see the [management API](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).
