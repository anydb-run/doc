# anydb_pg_err

Diagnóisíocht PostgreSQL 19, an gclár SQLSTATE, agus sonraíocht chineálacha agus feidhmanna bunúsacha a roinntear faoi `db/pg/*`.

## Struchtúr an mhodúil

- `pg_err`: Is é `PgDiag` an t-ábhar diagnóiseach do naisc PostgreSQL, agus tá sé mar leasainm ar `anydb_base::SqlDiag` comhroinnte.
- `pg_err_gen`: Tairseach SQLSTATE a ghintear, ainmneacha coinníollacha, agus teimpléid theachtaireachta; cuireann sé `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, agus `lookup_errmsg_sqlstate` ar fáil.
- `oid`: Coimeádann `OidMap` na hOIDanna agus hOIDanna na bhfearainn ó `pg_type`, agus é ina bhoinse uile-choitianta d'uimhreacha cineálacha PostgreSQL ar fud an spáis oibre.
- `pg_type`: Soláthraíonn `PgTypeMeta` go haonfhoirmeach `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, agus `typelem` gach cineáil, ina bhfuil mapáil ainmneacha cineálacha síntithe agus réiteach ainmneacha cineálacha le feiceáil freisin.
- `builtin`: Clár iomlán d'ainmneacha feidhmanna bunúsacha, a roinntear idir an ceangaltóir, an díphacáit, agus an gclár `pg_proc`.

## Gnéithe

Níl aon ghné cumasaithe go réamhshocraithe. Ní chumasáitear `errmsg-lookup` ach nuair a bhíonn gá ag uirlis nó tástáil le teimpléid theachtaireachta PostgreSQL a aghaidh-ghabháil trí SQLSTATE; ní bhíonn an tábla seo i n-íomáin táirgtheacha go réamhshocraithe:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Sonraíocht chineálacha

Roinntear `OidMap` agus `PgTypeMeta` idir `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, agus `db/pg/sysview`. Tagann luachanna `typlen` in rónna an chaighníosa `pg_type` agus i gcur síos ar rónna, chomh maith le fógraí cineálacha síntithe don athdhaileadh loighciúil, ón áit seo ar fheiceáil, chun seachaint a dhéanamh le gach sraith a hathábla uimhriúil féin a choinneáil.

Cumhdaíonn cineálacha sínteachta `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, agus `clob`. Tá hOIDanna na scálair agus na bhfearainn aon-toise araon laistigh den raon coinnithe a leanann `OidMap::EXT_BASE`.
