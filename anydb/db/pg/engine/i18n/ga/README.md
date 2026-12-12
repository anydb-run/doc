# anydb_pg_engine

Innill inmheán-phróisis PostgreSQL 19. Comhcheanglaíonn sé an chlár, seisiúin, DDL, DML, rúitíní, staid an dara leibhéil agus cóipeáil loighciúil ina mhodúl statach ar féidir le freastalaí prótacail líne a stiúradh.

## Cad é an fhadhb a réitíonn sé?

Tá stac feidhmiúcháin PostgreSQL i bhfad níos mó ná an prótacal líne féin. Má chuireann tú an t-innill agus an freastalaí prótacail i bpacáiste aonair ar leibhéal an fheidhmchláir, cuirfear ar innill eile éirí chun an anailiseoir agus an gníomhaí seo a nascadh, agus méadóidh an leibhéal feidhmchláir go dtí nach féidir é a scrúdú go héasca.

Ní choinníonn an crate seo ach cuid innill PostgreSQL:

- Coinníocht catalóige, catalóg sealbhóirí agus taisceán curadh
- Feidhmiú seisiúin ar an gceangal iomlán `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, páirtithe, innéacsanna, brúiteoirí agus rúitíní PL/pgSQL
- Staid an dara leibhéil (HNSW, GIN, cuardach téacs iomlán, scriú amach)
- Cóipeáil loighciúil dhá-threo agus óstach leathnúcháin phlugáin

Tá Keyspace neamhspleách ar phrótacal, fógraíochtaí athrú catalóige, GC agus socrúcháin ó [`anydb_runtime`](https://crates.io/crates/anydb_runtime); tagann an freastalaí prótacail líne ó `anydb_pg_server`.

## Conas é a úsáid

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Ceanglaíonn `PgModule` fíordheimhniú sealbhóirí, cóipeáil ionchuir, aschuir `pgoutput` agus cineálacha an fhreastalaí prótacail líne; cláraíonn an leibhéal feidhmchláir é go díreach, gan gá le cur i bhfeidhm áitbhreithe.

## Gnéithe

- Gné folamh: an t-innill féin
- `mock`: Cumasaíonn sé insamhlóir TiKV/PD inmheánach, chun tástálacha agus deisiú aonair a dhéanamh
- `pg_abi`: Nascann sé óstach leathún C dúchasaigh
- `builtin_all` agus gnéithe leathún aonair (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Cumasaíonn sé leathnúcháin ionsuithe

Ní bheidh `mock` i mbunleagan foilsithe.
