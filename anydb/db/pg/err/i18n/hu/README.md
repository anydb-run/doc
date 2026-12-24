# anydb_pg_err

PostgreSQL 19 diagnosztikai információi, az SQLSTATE-katalógus, valamint a `db/pg/*` alatt található megosztott típusok és beépített függvények metaadatai.

## Modulstruktúra

- `pg_err`: A `PgDiag` a PostgreSQL-kapcsolat diagnosztikai terhe, más néven a megosztott `anydb_base::SqlDiag`.
- `pg_err_gen`: Az előállított SQLSTATE-állandók, feltételnevek és üzenetsablonok; biztosítja az `SQLSTATE_*`, a `lookup_sqlstate`, a `lookup_condition` és a `lookup_errmsg_sqlstate` funkciókat.
- `oid`: Az `OidMap` a `pg_type`-ből származó OID-eket és tömb-OID-eket tartja nyilván, és az egész munkaterület PostgreSQL-típusazonosítóinak egyetlen forrásaként szolgál.
- `pg_type`: A `PgTypeMeta` egységesen biztosítja az egyes típusok `oid`-jét, `typname`-jét, `typlen`-jét, `typalign`-jét, `typbyval`-ját, `typarray`-ját és `typelem`-jét, továbbá a kiterjesztett típusnevek leképezését és a típusnevek feloldását.
- `builtin`: A beépített függvénynevek teljes nyilvántartása, amelyet a kötőprogram, a visszaelemző és a `pg_proc` szótár egyaránt használ.

## Funkciók

Alapértelmezés szerint egyetlen funkció sincs engedélyezve. Az `errmsg-lookup` csak akkor kerül engedélyezésre, ha az eszköznek vagy a tesztnek SQLSTATE alapján vissza kell keresnie a PostgreSQL-üzenetsablonokat; a termelési képek alapértelmezés szerint nem tartalmazzák ezt a táblázatot:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Típusmetadatok

Az `OidMap`-et és a `PgTypeMeta`-t a `db/pg/proto`, a `db/pg/repl`, a `db/pg/binder`, a `db/pg/deparse`, a `db/pg/plpgsql` és a `db/pg/sysview` egyaránt használja. A `pg_type` katalógussorok és a sorleírások `typlen`-értékei, valamint a logikai replikáció kiterjesztett típusdeklarációi innen származnak, így az egyes rétegeknek nem kell külön-külön karbantartaniuk a numerikus táblázatokat.

A kiterjesztett típusok közé tartozik az `i8`, az `u8`, az `u16`, az `u32`, az `u64`, az `i128`, az `u128`, a `vector`, a `year`, a `set64`, a `binary_float`, a `binary_double`, a `raw`, a `blob` és a `clob`. A skaláris és az egydimenziós tömbök OID-jei mind az `OidMap::EXT_BASE` utáni fenntartott tartományba kerülnek.
