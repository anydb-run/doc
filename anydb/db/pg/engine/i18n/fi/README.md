# anydb_pg_engine

Sisäänrakennettu PostgreSQL 19 -moottori. Se yhdistää hakemistot, istunnot, DDL:n, DML:n, rutinat, toissijaiset tilat ja loogisen replikoinnin yhdeksi staattiseksi moduuliksi, jota ajaa linja-protokollapalvelin.

## Ratkaistava ongelma

PostgreSQL:n suorituspinon koko on huomattavasti suurempi kuin linja-protokolla itsessään. Kun moottori ja protokollapalvelin yhdistetään samaan sovelluskerroksen crateen, myös muiden moottoreiden on linkitettävä tämä analysoija ja suoritin, mikä johtaa sovelluskerroksen jatkuvaan paisumiseen ja vaikeuttaa auditointia.

Tämä crate sisältää ainoastaan PostgreSQL-moottorin osan:

- Hakemistojen pysyvä tallennus sekä hakemistojen ja kuvaajien välimuistin järjestäminen
- Istuntojen suoritus: täydellinen `parser -> plan -> exec -> sysview -> gen` -putkisto
- DDL, DML, osittelu, indeksit, triggerit sekä PL/pgSQL-rutinat
- Toissijaiset tilat (HNSW, GIN, kokotekstihaku, ylivuototallennus)
- Kaksisuuntainen looginen replikointi ja laajennusmoduulien isäntä

Protokollasta riippumattomat Keyspace, hakemistomuutosten tilaukset, GC ja asetukset ovat peräisin cratesta [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linja-protokollapalvelin tulee cratesta `anydb_pg_server`.

## Käyttö

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integroi todellisen organisaation todennuksen, sisään tulevan replikoinnin, `pgoutput`-lähtevän replikoinnin sekä linja-protokollapalvelintyypit; sovelluskerros voi rekisteröidä sen suoraan ilman paikanvaraavaa runkokoodea.

## Ominaisuudet

- Ei ominaisuuksia käytössä: moottorin ydin
- `mock`: Sisäänrakennetun TiKV/PD-emulaattorin käyttöönotto testaukseen ja yhden solmun vianmääritykseen
- `pg_abi`: linkittää natiivin C-laajennusmoduulin isännän
- `builtin_all` sekä erilliset laajennusominaisuudet (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Sisäänrakennettujen laajennusten käyttöönotto

`mock` jätetään pois julkaisukokoelmista.
