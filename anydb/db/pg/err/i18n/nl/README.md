# anydb_pg_err

Diagnostische informatie over PostgreSQL 19, de SQLSTATE-directory en metadata over gedeelde typen en ingebouwde functies onder `db/pg/*`.

## Modulestructuur

- `pg_err`: `PgDiag` is de diagnostische payload van een PostgreSQL-verbinding, ook wel bekend als de gedeelde `anydb_base::SqlDiag`.
- `pg_err_gen`: genereert SQLSTATE-constanten, conditienamen en berichtensjablonen; biedt `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` en `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` beheert OID's en array-OID's uit `pg_type` en fungeert als de unieke bron voor PostgreSQL-typenummers in de gehele werkruimte.
- `pg_type`: `PgTypeMeta` levert voor elk type uniform de waarden `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` en `typelem`, en biedt tevens mappen voor uitgebreide typenamen en de resolutie van typenamen.
- `builtin`: een volledig register van namen van ingebouwde functies, gedeeld door de binder, de antiparser en de `pg_proc`-woordenboekmodule.

## Functionaliteit

Standaard is geen enkele functionaliteit ingeschakeld. `errmsg-lookup` wordt alleen geactiveerd wanneer een tool of test PostgreSQL-berichtensjablonen via SQLSTATE moet opzoeken; productie-images bevatten deze tabel standaard niet:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typemetadata

`OidMap` en `PgTypeMeta` worden gedeeld door `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` en `db/pg/sysview`. De `typlen`-waarden in de rijen en rijbeschrijvingen van de `pg_type`-directory, evenals de declaraties van uitgebreide typen voor logische replicatie, zijn hier allemaal vandaan afkomstig, zodat elke laag geen eigen numerieke tabel hoeft te onderhouden.

Uitgebreide typen omvatten `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob`. De OID's voor scalairen en eendimensionale arrays bevinden zich allemaal binnen het gereserveerde bereik na `OidMap::EXT_BASE`.
