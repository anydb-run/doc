# anydb_pg_err

PostgreSQL 19 -diagnostiikka, SQLSTATE-hakemisto sekä `db/pg/*` -kansion jaetut tyyppien ja sisäänrakennettujen funktioiden metatiedot.

## Moduulirakenne

- `pg_err`: `PgDiag` on PostgreSQL-yhteyksen diagnostiikkakuorma, ja se on aliaksia jaetulle tyypille `anydb_base::SqlDiag`.
- `pg_err_gen`: Generoidut SQLSTATE-vakiot, ehtojen nimet ja viestipohjat; moduuli altistaa julkisesti `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ja `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` ylläpitää `pg_type`:n OID-arvoja ja taulukoiden OID-arvoja, ja se on koko työtilan ainoa PostgreSQL-tyyppitunnisteiden lähde.
- `pg_type`: `PgTypeMeta` tarjoaa yhtenäisesti kunkin tyypin `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ja `typelem` sekä laajennustyyppien nimitäytemerkinnät ja tyyppinimien tulostuksen.
- `builtin`: Sisäänrakennettujen funktioiden kokonaisluettelo, jota bindausmoduuli, käänteistulkitsija ja `pg_proc`-sanakirja käyttävät yhdessä.

## Ominaisuudet

Oletusominaisuudet ovat tyhjiä. `errmsg-lookup` otetaan käyttöön vain, jos työkalu tai testi tarvitsee PostgreSQL-viestipohjien hakemista SQLSTATE-koodin perusteella; tuotantokuvassa tätä taulukoa ei sisällytetä oletusarvolla:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tyyppimetatiedot

`OidMap` ja `PgTypeMeta` ovat jaettuja moduuleille `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ja `db/pg/sysview`. `pg_type`-hakemiston rivit, rivikuvauksen `typlen` sekä loogisen replikoinnin laajennustyyppien ilmoitukset noutavat arvonsa täältä, jotta eri kerrokset eivät ylläpitäisi omia numeroituksiaan.

Laajennustyypit kattavat `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. Skalaarien ja yhdenulotteisten taulukoiden OID-arvot sijoittuvat kaikkia `OidMap::EXT_BASE`-arvon jälkeiselle varatuille väliin.
