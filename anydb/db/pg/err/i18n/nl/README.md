# anydb_pg_err

PostgreSQL 19-diagnostiek, de SQLSTATE-directory en de gedeelde typen- en ingebouwde-functiemetadata onder `db/pg/*`.

## Modulestructuur

- `pg_err`: `PgDiag` is de diagnostische payload voor PostgreSQL-verbindingen, gealiast naar de gedeelde `anydb_base::SqlDiag`.
- `pg_err_gen`: gegenereerde SQLSTATE-constanten, conditienamen en berichtsjablonen; biedt `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` en `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` beheert de OIDs en array-OIDs uit `pg_type` en fungeert als de enige bron voor PostgreSQL-typenummers in de gehele werkruimte.
- `pg_type`: `PgTypeMeta` levert uniform de `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` en `typelem` van elk type, en biedt tevens naamvertalingen voor extensietypen en resolutie van typenamen.
- `builtin`: een volledig register van ingebouwde functienamen, gedeeld door de binder, deparser en het `pg_proc`-woordenboek.

## Functies

Standaard zijn er geen functies ingeschakeld. `errmsg-lookup` wordt alleen ingeschakeld wanneer een tool of test PostgreSQL-berichtsjablonen via SQLSTATE moet omgekeerd opzoeken; productie-images bevatten deze tabel standaard niet:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Typemetadata

`OidMap` en `PgTypeMeta` worden gedeeld door `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` en `db/pg/sysview`. De `typlen`-waarden in de rijen en rijbeschrijvingen van de `pg_type`-directory, evenals de aankondigingen van extensietypen voor logische replicatie, worden hier allemaal vandaan gehaald, zodat elke laag niet zijn eigen numerieke tabel hoeft te onderhouden.

Extensietypen omvatten `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob`. De OIDs voor zowel scalairen als eendimensionale arrays vallen binnen het gereserveerde bereik na `OidMap::EXT_BASE`.
