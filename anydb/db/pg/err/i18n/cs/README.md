# anydb_pg_err

Diagnostika PostgreSQL 19, adresář SQLSTATE a metadata sdílených typů a vestavěných funkcí v `db/pg/*`.

## Struktura modulu

- `pg_err`: `PgDiag` je diagnostický obsah pro připojení PostgreSQL, aliasovaný na sdílený `anydb_base::SqlDiag`.
- `pg_err_gen`: Generované konstanty SQLSTATE, názvy podmínek a šablony zpráv; poskytuje `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` udržuje OIDs a OIDs polí z `pg_type` a slouží jako jediný zdroj čísel typů PostgreSQL v celém pracovním prostoru.
- `pg_type`: `PgTypeMeta` jednotně poskytuje pro každý typ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem`, zároveň nabízí mapování názvů rozšiřujících typů a řešení názvů typů.
- `builtin`: Úplný registr názvů vestavěných funkcí, sdílený vazbačem, deparserem a slovníkem `pg_proc`.

## Funkce

Žádné funkce nejsou ve výchozím nastavení povoleny. `errmsg-lookup` je povolena pouze tehdy, když nástroj nebo test potřebuje zpětně vyhledat šablony zpráv PostgreSQL podle SQLSTATE; produkční obrazy tuto tabulku ve výchozím nastavení neobsahují:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata typů

`OidMap` a `PgTypeMeta` sdílí `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Hodnoty `typlen` v řádcích adresáře `pg_type` a popisech řádků, stejně jako oznámení rozšiřujících typů pro logickou replikaci, jsou všechny odtud čerpány, aby každá vrstva nemusela udržovat vlastní tabulku čísel.

Rozšiřující typy zahrnují `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`. OIDs jak skalárních hodnot, tak jednorozměrných polí spadají do rezervovaného rozsahu následujícího po `OidMap::EXT_BASE`.
