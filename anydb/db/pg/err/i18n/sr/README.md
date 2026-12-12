# anydb_pg_err

Дијагностика PostgreSQL-а 19, каталог SQLSTATE-а, као и заједничке метадате типова и уграђених функција из `db/pg/*`.

## Структура модула

- `pg_err`: `PgDiag` је дијагностички терет PostgreSQL везе, алијас до заједничког `anydb_base::SqlDiag`.
- `pg_err_gen`: Генерисане константе SQLSTATE-а, називи услова и шаблони порука; споља излаже `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` и `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` чува OID-ове из `pg_type` и OID-ове низова, и представља једини извор PostgreSQL-ових бројева типова за цели радни простор.
- `pg_type`: `PgTypeMeta` доследно обезбеђује `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` и `typelem` за сваки тип, уз мапирање назива проширених типова и разрешавање назива типова.
- `builtin`: Комплетна табела назива уграђених функција, за заједничко упитивање биндеру, депарсеру и речнику `pg_proc`.

## Карактеристике

Подразумевана листа карактеристика је празна. `errmsg-lookup` укључује се само када алат или тест треба по SQLSTATE-у да пронађе шаблон PostgreSQL-ове поруке; производна слика је по правилу не садржи:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Метаподаци о типовима

`OidMap` и `PgTypeMeta` деље су међу `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` и `db/pg/sysview`. Редови каталога `pg_type`, `typlen` у описима редова и објаве проширених типова за логичку репликацију све се узимају одавде, како би се избегло да сваки слој одржава сопствену табелу бројева.

Проширени типови обухватају `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` и `clob`; OID-ови скалара и једнодимензионалних низова налазе се у резервисаном опсегу после `OidMap::EXT_BASE`.
