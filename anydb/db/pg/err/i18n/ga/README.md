# anydb_pg_err

Diagnóisíochtaí PostgreSQL 19, catagóir SQLSTATE, agus miotaseonraí ar na cineálacha agus ar na feidhmeanna bunúsacha atá in áirithe ag `db/pg/*`.

## Struchtúr na modúl

- `pg_err`: Is é `PgDiag` an t-ualach diagnóiseach do líne PostgreSQL, aliché don `anydb_base::SqlDiag` atá in áirithe.
- `pg_err_gen`: Tairisigh SQLSTATE ghinthe, ainmneacha coinníollacha agus teimpléid teachtaireachta, ag nochtadh `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` agus `lookup_errmsg_sqlstate` don taobh amuigh.
- `oid`: Cothabhálann `OidMap` OIDanna `pg_type` agus OIDanna na bhfearainn, agus is é an t-aon fhoinse d'uimhreacha cineáil PostgreSQL é ar fud an spáis oibre.
- `pg_type`: Soláthraíonn `PgTypeMeta` go haonfhoirmeach `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` agus `typelem` do gach cineál, agus soláthraíonn sé freisin mapáil ainmneacha cineálacha leathnaithe agus réiteach ainmneacha cineálacha.
- `builtin`: Liosta iomlán ainmneacha feidhmeanna bunúsacha, ar féidir leis an gceanglódóir, an díréiteoir agus dicteanár `pg_proc` iad a chuardach le chéile.

## Gnéithe

Níl aon ghné réamhshocraithe. Ní ghníomhachtaítear `errmsg-lookup` ach nuair a bhíonn gá ag uirlis nó ag tástáil le teimpléid teachtaireachtaí PostgreSQL a lorgaíú de réir SQLSTATE; ní bhíonn an tábla seo san íomhá táirgeachta go réamhshocraithe:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Miotaseonraí na gcineálacha

Comhroinntear `OidMap` agus `PgTypeMeta` ag `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` agus `db/pg/sysview`. Is as seo a thagann línte catagóire `pg_type`, `typlen` na n-earraíonna líne, agus fógraí cineálacha leathnaithe don chóipeáil loighciúil, rud a sheachnaíonn go gcaithfeadh gach sraith a thábla uimhreacha féin a chothabháil.

Cumhdaíonn cineálacha leathnaithe `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` agus `clob`; tá OIDanna na scálair agus na bhfearainn aon-thoise go léir sa raon coinnithe tar éis `OidMap::EXT_BASE`.
