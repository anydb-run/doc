# anydb_pg_err

A PostgreSQL 19 diagnosztikája, az SQLSTATE-katalógus, valamint a `db/pg/*` által megosztott típusok és beépített függvények metaadatai.

## Modulstruktúra

- `pg_err`: A `PgDiag` a PostgreSQL hálózati diagnosztikai terhe, aliasként a megosztott `anydb_base::SqlDiag`-ra mutat.
- `pg_err_gen`: Az előállított SQLSTATE-állandók, feltételnevek és üzenetsablonok; külsőleg az `SQLSTATE_*`, a `lookup_sqlstate`, a `lookup_condition` és a `lookup_errmsg_sqlstate` elemek érhetők el.
- `oid`: Az `OidMap` karbantartja a `pg_type` OID-jeit és tömb-OID-jeit, és az egész munkaterület egyetlen, hiteles PostgreSQL-típusazonosító-forrása.
- `pg_type`: A `PgTypeMeta` egységesen megadja minden típushoz az `oid`-t, a `typname`-t, a `typlen`-t, a `typalign`-t, a `typbyval`-t, a `typarray`-t és a `typelem`-t, emellett a bővítménytípusok névleképezését és a típusnevek felbontását is biztosítja.
- `builtin`: A beépített függvények teljes névlistája, amelyet a kötőprogram, a visszafejtő és a `pg_proc` szótár együttesen kérdez le.

## Jellemzők

Az alapértelmezett jellemzők listája üres. Az `errmsg-lookup` csak akkor kerül engedélyezésre, ha az eszköz vagy a teszt SQLSTATE alapján vissza kell keresnie a PostgreSQL üzenetsablonjait; a termelési képek alapértelmezés szerint nem tartalmazzák ezt a táblázatot:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Típusmetaadatok

Az `OidMap`-et és a `PgTypeMeta`-t a `db/pg/proto`, a `db/pg/repl`, a `db/pg/binder`, a `db/pg/deparse`, a `db/pg/plpgsql` és a `db/pg/sysview` együttesen használja. A `pg_type` katalógussorai, a sormegosztások `typlen` értékei és a logikai replikáció bővítménytípus-közleményei mind innen veszik az adatokat, így az egyes rétegeknek nem kell külön-külön karbantartaniuk egy-egy numerikus táblázatot.

A bővítménytípusok lefedik az `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` és `clob` típusokat; a skaláris és egydimenziós tömbök OID-jei mind az `OidMap::EXT_BASE` utáni fenntartott tartományba kerülnek.
