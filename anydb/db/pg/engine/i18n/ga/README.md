# anydb_pg_engine

Inneall PostgreSQL 19 inmheánach. Comhcheanglaíonn sé catalóg, seisiún, DDL, DML, nósanna imeachta, staid an dara leibhéal, agus athshlánú loighciúil isteach i mmodúl statach a bhíonn á rialú ag an bhfreastalaí prótacail sreinge.

## An Fadhb a Réitíonn Sé

Tá stack feidhmiúcháin PostgreSQL i bhfad níos mó ná an prótacal sreinge féin. Nuair a chuirtear an t-inneall agus an bhfreastalaí prótacail le chéile i gceithreán aonair den chiseal feidhmchláir, bítear ag iarraidh ar inneallacha eile an t-analaitheoir agus an t-eagróir seo a nascadh, agus méadaítear an ciseal feidhmchláir go dtí go mbíonn sé deacair é a iniúchadh.

Coinníonn an ceithreán seo cuid inneall PostgreSQL amháin:

- Coinníocht an chatalóige, catalóg eagraíochta, agus taisceadán tuairiscitheoirí
- Feidhmiú seisiúin: an píblíne iomlán `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, páirtíniú, innéacsanna, spreagairí, agus nósanna imeachta PL/pgSQL
- Staid an dara leibhéal (HNSW, GIN, cuardach téacs iomlán, spill)
- Athshlánú loighciúil dhá-threallach agus óstach sínteogáin phlugán

Tagann Keyspace neamhspleách ar phrótacal, fógróireacht athruithe catalóige, GC, agus cumraíocht ó [`anydb_runtime`](https://crates.io/crates/anydb_runtime); tagann an bhfreastalaí prótacail sreinge ó `anydb_pg_server`.

## Úsáid

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Cuirann `PgModule` fíorfhíorú eagraíochta, athshlánú isteach, `pgoutput` amach, agus cineálacha an bhfreastalaí prótacail sreinge le chéile; cláraíonn an ciseal feidhmchláir é go díreach—ní gá aon stub ionadach.

## Gnéithe

- Gan aon ghné a chumasú: croílár an inneall
- `mock`: cumasaíonn sé insamhlóir TiKV/PD inmheánach le haghaidh tástála agus deighilt aon-nóid
- `pg_abi`: nascann sé an t-óstach sínteogán C dúchasach
- `builtin_all` agus gnéithe sínteogán ar leith (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): cumasaíonn siad sínteogáin ionsuite

Ní áirítear `mock` in fhoilsiúcháin.
