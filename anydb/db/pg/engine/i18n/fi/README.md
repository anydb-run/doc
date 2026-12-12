# anydb_pg_engine

Prosessin sisäinen PostgreSQL 19 -moottori. Se kootaa hakemistot, istunnot, DDL:n, DML:n, rutiniinit, toisen tason tilan ja loogisen replikoinnin staattisiksi moduuleiksi, joita linjaprotokollapalvelin voi ajaa.

## Mitä ongelmaa se ratkaisee?

PostgreSQL:n suorituspinon koko on huomattavasti suurempi kuin linjaprotokolla itsessään. Kun moottori ja protokollapalvelin yhdistetään samaan sovelluskerran pakettiin, muut moottorit joutuvat linkittämään tämän analysointi- ja suoritusketjun, ja sovelluskerta paisuu vaikeasti tarkasteltavaksi.

Tämä crate sisältää ainoastaan PostgreSQL-moottorin osan:

- Hakemistojen pysyvä tallennus, vuokraajahakemistot ja kuvailemien välimuisti
- Istunnon suoritus koko ketjussa `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, osittelu, indeksit, laukaisimet ja PL/pgSQL-rutiniinit
- Toisen tason tila (HNSW, GIN, täystekstihaku, ylityöskentely)
- Kaksisuuntainen looginen replikointi sekä laajennusmoduulien isäntä

Protokollasta riippumattomat Keyspace, hakemistomuutosten tilaukset, GC ja asetukset peräisin moduulista [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linjaprotokollapalvelin moduulista `anydb_pg_server`.

## Käyttö

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` sitoo todellisen vuokraajatodennuksen, tuloreplikoinnin, `pgoutput`-lähtöreplikoinnin ja linjaprotokollapalvelintyypin. Sovelluskerta rekisteröi sen suoraan ilman paikanvaraista toteutusta.

## Ominaisuudet

- Ei ominaisuuksia: moottorin ydin
- `mock`: ottaa käyttöön prosessin sisäisen TiKV/PD-emulaattorin testaukseen ja yksikkökoneen vianmääritykseen
- `pg_abi`: linkkaa alkuperäisen C-laajennuksen isännän
- `builtin_all` ja yksittäiset laajennusominaisuudet (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ottaa käyttöön sisäänrakennetut laajennukset

`mock` ei sisälly julkaisukokoonpanoon.
