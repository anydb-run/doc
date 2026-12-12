# anydb_pg_engine

Interna-al-proceza PostgreSQL-19-motoro. Ĝi kunigas katalogojn, sesiojn, DDL, DML, procedurojn, du-nivelan staton kaj logikan kopiadon en statikajn modulojn, kiujn povas funkciigi liniprotokola servilo.

## Kiun problemon ĝi solvas?

La plenuma stako de PostgreSQL estas multe pli granda ol la liniprotokolo mem. Kunigi la motoron kun la protokola servilo en unu aplika tavolapakaĵo devigus aliajn motorojn ligiĝi al ĉi tiu analizilo kaj plenumilo, kaj ankaŭ ŝveligus la aplikan tavolon ĝis grado, kiu malfaciligus ĝian revizion.

Ĉi tiu crate konservas nur la PostgreSQL-motoran parton:

- Daŭrigo de katalogoj, lokantaj katalogoj kaj priskribilbufero
- Sesia plenumado laŭ la tuta ĉeno `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partigoj, indeksoj, stimuloj kaj PL/pgSQL-proceduroj
- Du-nivela stato (HNSW, GIN, plena-teksta serĉo, verŝado)
- Dudeirekta logika kopiado kaj gastiganto de kromprogramaj etendoj

Protokolo-sendependaj Keyspace, abonoj pri katalogaj ŝanĝoj, GC kaj agordoj devenas de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); la liniprotokola servilo devenas de `anydb_pg_server`.

## Uzmaniero

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` ligas realan lokantan autentigon, enirantan kopiadon, elirantan `pgoutput` kaj tipon de liniprotokola servilo; la aplika tavolo povas ĝin rekte registri, sen bezono de pleniga implemento.

## Trajtoj

- Nula trajto: la motoro mem
- `mock`: ebligas internprocezan TiKV/PD-simulilon por testoj kaj unumashina deĵifrado
- `pg_abi`: ligas la gastiganton de nativaj C-etendoj
- `builtin_all` kaj apartaj etendaj trajtoj (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ebligas enkonstruitajn etendojn

`mock` ne eniros la publikigitan konstruon.
