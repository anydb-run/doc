# anydb_pg_engine

Enprocesa PostgreSQL-19-motoro. Ĝi kunigas katalogon, sesion, DDL, DML, rutinojn, duanivelan staton kaj logikan reprenadon en statikan modulon regatan de la drata-protokola servilo.

## La Problemo, Kiun Ĝi Solvas

La plenuma stako de PostgreSQL estas multe pli granda ol la drata protokolo mem. Miksi la motoron kaj la protokolan servilon en unu sola aplikaĵ-krateo devigas aliajn motorojn ligi ĉi tiun analizilon kaj plenumilon, kaj ŝveligas la aplikaĵ-tavolon ĝis ĝi fariĝas malfacile kontrolinda.

Ĉi tiu krateo konservas nur la PostgreSQL-motoran parton:

- Kataloga konservado, organiza katalogo kaj priskribila bufero
- Sesia plenumo: la tuta `parser -> plan -> exec -> sysview -> gen`-pado
- DDL, DML, partigo, indeksoj, aktivigiloj kaj PL/pgSQL-rutinoj
- Duanivelaj statoj (HNSW, GIN, plena-teksta serĉado, elverŝo)
- Dudirekta logika repreno kaj la gastiganto de kromprogram-etendoj

Protokole neopina Keyspace, abono pri katalogaj ŝanĝoj, GC kaj agordo devenas de [`anydb_runtime`](https://crates.io/crates/anydb_runtime); la drata-protokola servilo devenas de `anydb_pg_server`.

## Uzo

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` konektas realan organizan autentigon, eniran reprenadon, `pgoutput`-eliran reprenadon kaj drata-protokolajn servilajn tipojn; la aplikaĵ-tavolo rekte ĝin registras — neniu ŝanĝaĵa ŝablono estas bezonata.

## Trajtoj

- Neniu trajto aktivigita: la kerno de la motoro
- `mock`: aktivigas enprocesan TiKV/PD-simulilon por testado kaj ununoda debugado
- `pg_abi`: ligas la nativan C-gastiganton de etendoj
- `builtin_all` kaj individuaj etendaj trajtoj (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): aktivigas enkonstruitajn etendojn

`mock` estas ekskludita el liberigaj konstruoj.
