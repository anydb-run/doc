# anydb_pg_err

Diagnostika PostgreSQL 19, katalog SQLSTATE a sdílená metadata typů a vestavěných funkcí v `db/pg/*`.

## Struktura modulů

- `pg_err`: `PgDiag` je diagnostická zátěž trasy PostgreSQL a alias sdíleného `anydb_base::SqlDiag`.
- `pg_err_gen`: generované konstanty SQLSTATE, názvy podmínek a šablony zpráv; navenek zpřístupňuje `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` a `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` spravuje OID z `pg_type` a pole OID a je jediným zdrojem čísel typů PostgreSQL v celém pracovním prostředí.
- `pg_type`: `PgTypeMeta` jednotně poskytuje pro každý typ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` a `typelem`, zároveň nabízí mapování názvů rozšířených typů a rozlišování názvů typů.
- `builtin`: úplný seznam názvů vestavěných funkcí, který společně dotazují vazba, deparsovač a slovník `pg_proc`.

## Funkcionality

Výchozí funkcionality jsou prázdné. `errmsg-lookup` se aktivuje pouze tehdy, když nástroj nebo test potřebuje podle SQLSTATE vyhledat šablonu zprávy PostgreSQL; produkční obrazy ji výchoze neobsahují:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata typů

`OidMap` a `PgTypeMeta` sdílejí moduly `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` a `db/pg/sysview`. Řádky katalogu `pg_type`, `typlen` v popisech řádků i oznámení rozšířených typů pro logickou replikaci odebírají data odsud, aby každá vrstva nemusela udržovat vlastní číselnou tabulku.

Rozšířené typy zahrnují `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` a `clob`; OID skalárních hodnot i jednorozměrných polí spadají do rezervované oblasti za `OidMap::EXT_BASE`.
