# anydb_pg_err

Diagnostické informace PostgreSQL 19, katalog SQLSTATE a metadata sdílených typů a vestavěných funkcí v `db/pg/*`.

## Struktura modulu

- `pg_err`: `PgDiag` je diagnostická zátěž připojení PostgreSQL, alias pro sdílený `anydb_base::SqlDiag`.
- `pg_err_gen`: Generované konstanty SQLSTATE, názvy podmínek a šablony zpráv; poskytuje `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` udržuje OID a pole OID z `pg_type` jako jediný zdroj čísel typů PostgreSQL v celém pracovním prostoru.
- `pg_type`: `PgTypeMeta` jednotně poskytuje pro každý typ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem`, zároveň nabízí mapování názvů rozšířených typů a rozlišování názvů typů.
- `builtin`: Úplný registr názvů vestavěných funkcí, sdílený vazbařem, deparserem a slovníkem `pg_proc`.

## Funkce

Ve výchozím nastavení není povolena žádná funkce. `errmsg-lookup` se aktivuje pouze tehdy, když nástroj nebo test potřebuje pomocí SQLSTATE vyhledat zpět šablonu zprávy PostgreSQL; produkční obraz tuto tabulku ve výchozím nastavení neobsahuje:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata typů

`OidMap` a `PgTypeMeta` sdílejí `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Hodnoty `typlen` v řádcích katalogu `pg_type` a popisech řádků, stejně jako deklarace rozšířených typů logické replikace, pocházejí právě odtud, aby každá vrstva nemusela samostatně udržovat vlastní tabulku čísel.

Mezi rozšířené typy patří `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`. OID skalárních hodnot i jednorozměrných polí se nacházejí v rezervovaném rozsahu za `OidMap::EXT_BASE`.
