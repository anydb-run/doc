# anydb_pg_err

A PostgreSQL 19 diagnosztikai adatok, az SQLSTATE-könyvtár, valamint a megosztott típus- és beépített függvény-metadatok a `db/pg/*` alatt.

## Modulstruktúra

- `pg_err`: A `PgDiag` a PostgreSQL-kapcsolatok diagnosztikai adattartalma, amely a megosztott `anydb_base::SqlDiag` típusra van aliasolva.
- `pg_err_gen`: Generált SQLSTATE-állandók, feltételnevek és hibaüzenet-sablonok; elérhetővé teszi az `SQLSTATE_*` értékeket, valamint a `lookup_sqlstate`, `lookup_condition` és `lookup_errmsg_sqlstate` függvényeket.
- `oid`: Az `OidMap` kezeli a `pg_type` OID-jeit és tömb-OID-jeit, így az egész munkaterület egyetlen forrásaként szolgál a PostgreSQL-típusok számozásához.
- `pg_type`: A `PgTypeMeta` egységesen biztosítja az egyes típusok `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` és `typelem` értékeit, továbbá kiterjesztéstípusok névleképezését és típusnév-feloldását is kínál.
- `builtin`: A beépített függvénynevek teljes nyilvántartása, amelyet a kötőprogram, a visszaalakító és a `pg_proc` szótár egyaránt használ.

## Jellemzők

Alapértelmezés szerint egyetlen jellemző sincs engedélyezve. Az `errmsg-lookup` csak akkor engedélyezhető, ha egy eszköz vagy teszt SQLSTATE alapján vissza akarja keresni a PostgreSQL hibaüzenet-sablonjait; a gyártási képek alapértelmezésben nem tartalmazzák ezt a táblázatot:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Típusmetadatok

Az `OidMap` és a `PgTypeMeta` közös forrás a `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` és `db/pg/sysview` számára. A `pg_type` könyvtár sorainak és sorleírásainak `typlen` értékei, valamint a logikai replikációhoz használt kiterjesztéstípus-bejelentések mind innen származnak, így az egyes rétegeknek nem kell külön számtáblázatot fenntartaniuk.

A kiterjesztéstípusok közé tartozik az `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` és `clob`. Mind a skaláris típusok, mind az egydimenziós tömbök OID-jei az `OidMap::EXT_BASE` után következő, fenntartott tartományba esnek.
