# anydb_pg_engine

Enkorpigita PostgreSQL-19-motoro. Ĝi kunigas katalogojn, sesiojn, DDL, DML, procedurojn, sekundarajn statojn kaj logikan kopiadon en unu statikan modulon, funkciigatan de kablprotokola servilo.

## Solvitaj problemoj

La plenuma stako de PostgreSQL estas multe pli vasta ol la kablprotokolo mem. Kunigi la motoron kaj la protokolan servilon en la saman aplika-tavolan crate-n devigus ankaŭ aliajn motorojn ligiĝi al ĉi tiu analizilo kaj plenumilo, kaŭzante senĉesan ŝveliĝon de la aplika tavolo kaj malfaciligante ĝian kontroladon.

Ĉi tiu crate konservas nur la PostgreSQL-motoran parton:

- Daŭriga konservado de katalogoj, organizado de katalogoj kaj buferado de deskriptoroj
- Sesia plenumo: kompleta `parser -> plan -> exec -> sysview -> gen`-konvejo
- DDL, DML, partigoj, indeksoj, ekigiloj kaj PL/pgSQL-proceduroj
- Sekundaraj statoj (HNSW, GIN, plena-teksta serĉado, elverŝado)
- Dudirekta logika repreno kaj la gastiganto de kromprogram-etendoj

Protokole sendependaj Keyspace, abonoj al katalogaj ŝanĝoj, GC kaj agordoj devenas de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); la kablprotokola servilo devenas de `anydb_pg_server`.

## Uzo

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integras veran organizan autentigon, enirantan kopiadon, `pgoutput`-eliron kaj kablprotokolan servilan tipon; la aplika tavolo povas rekte ĝin registri — sen bezono de stub-kodo.

## Trajtoj

- Neniu funkcio aktivigita: la motoro kerno
- `mock`: aktivigas enkorpigitan TiKV/PD-simulilon por testado kaj ununoda deĉifrado
- `pg_abi`: ligas la nativan C-gastiganton de etendoj
- `builtin_all` kaj la apartaj etendaj funkcioj (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivigas enkonstruitajn etendaĵojn

`mock` estas ekskludita el publikigaj konstruoj.
