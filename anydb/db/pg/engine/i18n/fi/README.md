# anydb_pg_engine

Prosessin sisäinen PostgreSQL 19 -moottori. Se kokoaa luettelon, istunnon, DDL:n, DML:n, toiminnot, toisen tason tilan ja loogisen replikoinnin staattiseksi moduuliksi, jota ohjaa kaapeli-protokollapalvelin.

## Ratkaistava ongelma

PostgreSQLn suorituspinon koko on huomattavasti suurempi kuin kaapeli-protokolla itse. Moottorin ja protokollapalvelimen yhdistäminen yhteen sovelluskerroksen krateen pakottaa muut moottorit linkittämään tämän jäsentäjän ja suorittajan sekä paisuttaa sovelluskerroksen niin, että sitä on vaikea auditoida.

Tämä krate säilyttää vain PostgreSQL-moottorin osan:

- Luettelon pysyvyys, organisaation luettelo ja kuvaajien välimuisti
- Istunnon suoritus: täydellinen `jäsentäjä -> suunnitelma -> suoritus -> järjestelmänäkymä -> generointi` -putki
- DDL, DML, osittaminen, indekset, laukaisijat ja PL/pgSQL-toiminnot
- Toisen tason tila (HNSW, GIN, täystekstihaku, levitys)
- Kaksisuuntainen looginen replikointi ja laajennusmoduulien isäntä

Protokollasta riippumaton Keyspace, luettelon muutosseuranta, roskienkeruu ja asetukset tulevat moduulista [`anydb_runtime`](https://crates.io/crates/anydb_runtime); kaapeli-protokollapalvelin tulee moduulista `anydb_pg_server`.

## Käyttö

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` yhdistää todellisen organisaation todennuksen, sisääntulevan replikoinnin, `pgoutput`-lähtökanavan ja kaapeli-protokollapalvelintyypit; sovelluskerros rekisteröi sen suoraan – sijoitustikkuja ei tarvita.

## Ominaisuudet

- Ei ominaisuuksia käytössä: moottorin ydin
- `mock`: ottaa käyttöön prosessin sisäisen TiKV/PD-simulaattorin testaukseen ja yhden solmun vianmääritykseen
- `pg_abi`: linkittää natiivin C-laajennusmoduulin isännän
- `builtin_all` ja yksittäiset laajennusominaisuudet (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ottavat käyttöön sisäänrakennetut laajennukset

`mock` jätetään pois julkaisurakenteista.
