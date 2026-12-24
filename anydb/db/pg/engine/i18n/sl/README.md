# anydb_pg_engine

Vgrajeni PostgreSQL 19 pogon. Kataloge, seje, DDL, DML, routine, sekundarno stanje in logično replikacijo združuje v en statični modul, ki ga poganja strežnik žičnega protokola.

## Reševane težave

Izvršilni stik PostgreSQLa je veliko obsežnejši od samega žičnega protokola. Če bi pogon in strežnik protokola združili v istem aplikacijskem crate, bi bili tudi drugi pogoni prisiljeni povezati ta parser in izvrševalnik, kar bi povzročilo stalno rast in ovire za pregledovanje aplikacijskega sloja.

Ta crate ohrani le del PostgreSQLovega pogona:

- Trajna shramba katalogov, organizacija katalogov in predpomnjenje deskriptorjev
- Izvrševanje sej: celotna procesna cev `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particioniranje, indeksi, sprožilci in routine PL/pgSQL
- Sekundarno stanje (HNSW, GIN, polno besedilno iskanje, preliv)
- Dvosmerna logična replikacija in gostitelj vtičnih razširitev

Protokolsko neodvisni Keyspace, naročnine na spremembe katalogov, GC in nastavitve izvirajo iz [`anydb_runtime`](https://crates.io/crates/anydb_runtime); strežnik žičnega protokola pa iz `anydb_pg_server`.

## Uporaba

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` povezuje resnično organizacijsko avtentikacijo, vhodno replikacijo, izhodni `pgoutput` in vrste strežnika žičnega protokola; aplikacijski sloj ga lahko neposredno registrira — brez nadomestne vzorčne kode.

## Značilnosti

- Brez vklopljenih funkcij: jedro pogona
- `mock`: vklopi vgrajeni simulator TiKV/PD za testiranje in odpravljanje težav na enojnem vozlišču
- `pg_abi`: poveže gostitelja izvornih razširitev v C
- `builtin_all` in posamezne razširitvene funkcije (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): vklopi vgrajene razširitve

`mock` je izključen iz izdajnih gradenj.
