# anydb_pg_err

PostgreSQL 19 -diagnostiikkatiedot, SQLSTATE-hakemisto sekä jaetut tyyppi- ja sisäänrakennettujen funktioiden metatiedot hakemistossa `db/pg/*`.

## Moduulirakenne

- `pg_err`: `PgDiag` on PostgreSQL-yhteyksien diagnostiikkatietopaketti, jolle on määritetty alias jaetulle tyypille `anydb_base::SqlDiag`.
- `pg_err_gen`: Generoidut SQLSTATE-vakiot, ehtojen nimet ja viestipohjat; rajapinnassa ovat `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` ja `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` ylläpitää `pg_type`-tietueiden OID- ja taulukko-OID-arvoja ja toimii PostgreSQL-tyyppinumerojen ainoana lähteenä koko työtilassa.
- `pg_type`: `PgTypeMeta` tarjoaa yhtenäisesti kunkin tyypin `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` ja `typelem` sekä lisäksi laajennostyyppien nimikartat ja tyypinimien ratkaisun.
- `builtin`: Täydellinen sisäänrakennettujen funktioiden nimirekisteri, jota binderi, deparseri ja `pg_proc`-sanakirja käyttävät yhteisesti.

## Ominaisuudet

Mikään ominaisuus ei ole oletusarvoisesti käytössä. Ominaisuus `errmsg-lookup` otetaan käyttöön vain, kun työkalu tai testi tarvitsee PostgreSQL-viestipohjien käänteishakua SQLSTATE-koodin perusteella; tuotantokuvat eivät sisällä tätä taulukkoa oletusarvoisesti:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tyyppimetatiedot

`OidMap` ja `PgTypeMeta` ovat yhteisiä moduuleille `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` ja `db/pg/sysview`. `pg_type`-hakemiston rivien ja rivikuvausten `typlen`-arvot sekä loogisen replikoinnin laajennostyyppien ilmoitukset perustuvat kaikki tähän, jotta mikään kerros ei joutuisi ylläpitämään omaa numeerista taulukkoaan.

Laajennostyyppejä ovat `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` ja `clob`. Sekä skaalareiden että yhdenulotteisten taulukkojen OID-arvot ovat varatussa alueessa, joka seuraa `OidMap::EXT_BASE`-arvoa.
