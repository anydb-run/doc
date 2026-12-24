# anydb_pg_err

PostgreSQL 19 -diagnoositiedot, SQLSTATE-hakemisto sekä `db/pg/*`-kansion jaetut tyypit ja sisäänrakennettujen funktioiden metatiedot.

## Moduulirakenne

- `pg_err`: `PgDiag` on PostgreSQL-yhteyteen liittyvä diagnoosikuorma; sen alias on jaettu `anydb_base::SqlDiag`.
- `pg_err_gen`: tuottaa SQLSTATE-vakioita, ehtojen nimiä ja viestipohjia; tarjoaa `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ja `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` ylläpitää `pg_type`-taulukosta peräisin olevia OID-tunnuksia ja taulukko-OID-tunnuksia ja toimii koko työalueen PostgreSQL-tyyppien numeroiden ainoana lähteenä.
- `pg_type`: `PgTypeMeta` tarjoaa yhtenäisesti kunkin tyypin `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ja `typelem` sekä laajennustyyppien nimikartan ja tyyppinimien ratkaisun.
- `builtin`: sisäänrakennettujen funktioiden nimien täydellinen rekisteri, jota sitejä, takaisintulkitsijoita ja `pg_proc`-sanakirjaa varten jaetaan.

## Toiminnot

Oletusarvoisesti mikään toiminto ei ole käytössä. `errmsg-lookup` otetaan käyttöön vain, jos työkalun tai testin kautta on etsittävä PostgreSQL-viestipohjaa SQLSTATE-tunnuksen avulla; tuotantokuvat eivät sisällä tätä taulukkoa oletusarvoisesti:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tyyppimetatiedot

`OidMap` ja `PgTypeMeta` on jaettu moduuleille `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ja `db/pg/sysview`. `pg_type`-hakemistojen rivien ja rivikuvauksien `typlen`-arvot sekä logisen kopioinnin laajennustyyppien määritelmät ovat peräisin täältä, jotta eri kerrokset eivät joutuisi ylläpitämään omia lukuarvotaulukoitaan.

Laajennustyyppien joukkoon kuuluvat `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. Skalaarien ja yksulotteisten taulukoiden OID-tunnukset sijaitsevat kaikki varatulla alueella, joka alkaa `OidMap::EXT_BASE`-tunnusta seuraavasta numerosta.
