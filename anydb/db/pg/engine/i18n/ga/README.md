# anydb_pg_engine

Inneall PostgreSQL 19 ionsuite. Comhtháthaíonn sé treorlanna, seisiúin, DDL, DML, rúitíní, staid dhílis agus cóipeáil loighciúil ina mhodúl statac a thiomáintear le freastalaí prótacail líne.

## An fhadhb a réitítear

Tá an stack feidhmiúcháin ag PostgreSQL i bhfad níos mó ná an t-prótacal líne féin. Má chaithear an t-inneall agus an t-ealaíneoir prótacail isteach sa chrate céanna ar leibhéal an fheidhmchláir, feicfidh inneall eile gá thar a n-áireamh an t-analaitheoir agus an t-ifeadán seo a nascadh, rud a fhágfaidh leibhéal an fheidhmchláir ag méadu gan stad agus deacair a scrúdú.

Ní choinníonn an crate seo ach cuid inneall PostgreSQL:

- Stóráil sheasta treorlann, eagrú treorlann agus taisceadáin tuairisceoirí
- Feidhmiú seisiúin: an tsraith iomlán `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, páirteanna, innéacsanna, spreagair agus rúitíní PL/pgSQL
- Staid dhílis (HNSW, GIN, cuardach téacs iomlán, sreabhadh thar)
- Athshlánú loighciúil dhá-threallach agus óstach sínteogáin phlugán

Tá Keyspace neamhspleách ar phrótacal, fógraíochtaí athruithe treorlann, GC agus socrúcháin tagtha ó [`anydb_runtime`](https://crates.io/crates/anydb_runtime); tagann an t-ealaíneoir prótacail líne ó `anydb_pg_server`.

## Úsáid

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Chuigeonn `PgModule` fíordheimhniú eagraíochta, cóipeáil iontrála, `pgoutput` amach agus cineálacha an ealaíneora prótacail líne; is féidir le leibhéal an fheidhmchláir iad a chlárú go díreach — gan aon chód stuanna de dhíth.

## Gnéithe

- Gnéithe neamhghníomhachtaithe: croílár an inneall
- `mock`: Gníomhachtaíonn ionsamhlóir TiKV/PD ionsuite, le haghaidh tástála agus deiseanna aon-nóid
- `pg_abi`: nascann sé an t-óstach sínteogán C dúchasach
- `builtin_all` agus na gnéithe sínte ar leith (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Gníomhachtaíonn sínteáin ionsuite

Scriostar `mock` i dtógálacha foilsithe.
