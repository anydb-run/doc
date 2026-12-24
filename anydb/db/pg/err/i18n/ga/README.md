# anydb_pg_err

Faisnéis deachúcháin PostgreSQL 19, comhadlann SQLSTATE, agus meiteashonraí cineálacha comhroinnte agus feidhmeanna inmcheannta faoi `db/pg/*`.

## Struchtúr an mhodúil

- `pg_err`: Is é `PgDiag` na pálaí deachúcháin ceangal PostgreSQL, lena ailias comhroinnte `anydb_base::SqlDiag`.
- `pg_err_gen`: Tairisigh SQLSTATE ghinnte, ainmneacha coinníollacha agus teimpléid teachtaireachta; soláthraíonn sé `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` agus `lookup_errmsg_sqlstate`.
- `oid`: Coimeádann `OidMap` OID agus OID earráide ón `pg_type`, mar fhoinse amháin uimhrithe cineálacha PostgreSQL ar fud an spáis oibre.
- `pg_type`: Soláthraíonn `PgTypeMeta` go comhtháthach `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` agus `typelem` do gach cineál, in aithriú léimhisiú ainmneacha cineálacha leathnaithe agus réiteach ar ainmneacha cineálacha.
- `builtin`: Cláras iomlán d'ainmneacha feidhmeanna inmcheannta, ar deon don cheanglaí, don dhepharsaí agus do chlé irise `pg_proc`.

## Gníomhaíochtaí

Ní chuirtear aon ghníomhaíocht ar siúl go réamhshocraithe. Ní chuirtear `errmsg-lookup` ar siúl ach amháin nuair a bhíonn uireasaigh ag uirlis nó tástáil réamhcheist a dhéanamh ar theimpléid mheasúraíochta PostgreSQL trí SQLSTATE; ní áirítear an íomhá táirgthe seo go réamhshocraithe:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Sonraíocht chineálacha

Roinnnear `OidMap` agus `PgTypeMeta` idir `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` agus `db/pg/sysview`. Tagann luachanna `typlen` i línte aicme `pg_type` agus i gcuimsíú línte, in aithriú ráitis cineálacha leathnaithe don dháithriú lógach, uile ón áit seo, chun seachaint gach ceann a bheith ag coinneáil táblaí uimhreacha ar leith.

Tá na cineálacha leathnaithe seo: `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` agus `clob`. Tá OIDí na n-éadán agus na n-earráideanna 1-thoise suite laistigh den raon gléasaithe tar éis `OidMap::EXT_BASE`.
