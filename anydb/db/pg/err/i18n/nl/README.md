# anydb_pg_err

Diagnose, de SQLSTATE-directory en de metadata van gedeelde typen en ingebouwde functies in `db/pg/*` voor PostgreSQL 19.

## Modulestructuur

- `pg_err`: `PgDiag` is de diagnostische payload van de PostgreSQL-lijn, met een alias naar de gedeelde `anydb_base::SqlDiag`.
- `pg_err_gen`: gegenereerde SQLSTATE-constanten, conditienamen en berichtensjablonen; exposeert extern `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` en `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` beheert de OID's en array-OID's van `pg_type` en is de enige bron voor PostgreSQL-typenummers in de gehele werkruimte.
- `pg_type`: `PgTypeMeta` geeft voor elk type uniform de `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` en `typelem` weer, en biedt tevens mappen voor uitgebreide typenamen en naamresolutie voor typen.
- `builtin`: een volledige naamlijst van ingebouwde functies, die gezamenlijk wordt geraadpleegd door de binder, de deserializer en de `pg_proc`-dictionary.

## Kenmerken

Standaard zijn er geen kenmerken ingeschakeld. `errmsg-lookup` wordt alleen geactiveerd wanneer een tool of test PostgreSQL-berichtensjablonen moet opzoeken op basis van SQLSTATE; productie-images bevatten deze tabel standaard niet:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata van typen

`OidMap` en `PgTypeMeta` worden gedeeld door `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` en `db/pg/sysview`. De `typlen` in de rijen van de `pg_type`-directory, de rijbeschrijvingen en de aankondigingen van uitgebreide typen voor logische replicatie worden hier allemaal vandaan gehaald, zodat elke laag niet zijn eigen numerieke tabel hoeft te onderhouden.

Uitgebreide typen omvatten `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob`. De OID's van scalairen en eendimensionale arrays bevinden zich allemaal in het gereserveerde bereik na `OidMap::EXT_BASE`.
