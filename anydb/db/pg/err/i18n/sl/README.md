# anydb_pg_err

Diagnostika PostgreSQL 19, imenik SQLSTATE ter skupni metapodatki o tipih in vgrajenih funkcijah v `db/pg/*`.

## Struktura modulov

- `pg_err`: `PgDiag` je diagnostično obremenitev za povezave PostgreSQL, ki je poimenovana kot skupni `anydb_base::SqlDiag`.
- `pg_err_gen`: Generirane konstante SQLSTATE, imena pogojev in predloge sporočil; izpostavlja `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` in `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` vzdržuje OID-je in OID-je nizov iz `pg_type` ter služi kot edini vir števil tipov PostgreSQL v celotnem delovnem prostoru.
- `pg_type`: `PgTypeMeta` enotno zagotavlja `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` in `typelem` za vsak tip, poleg tega pa ponuja preslikave imen razširitvenih tipov in razreševanje imen tipov.
- `builtin`: Popoln registr imen vgrajenih funkcij, ki ga skupno uporabljajo vezalec, deparser in slovar `pg_proc`.

## Značilnosti

Privzeto ni omogočena nobena značilnost. `errmsg-lookup` je omogočena le, če orodje ali test potrebuje povratno iskanje predlog sporočil PostgreSQL po SQLSTATE; produkcijske slike te tabele privzeto ne vsebujejo:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metapodatki o tipih

`OidMap` in `PgTypeMeta` skupno uporabljajo moduli `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` in `db/pg/sysview`. Vrednosti `typlen` v vrsticah imenika `pg_type` in opisih vrstic ter napovedi razširitvenih tipov za logično replikacijo se vse izvajajo od tod, da vsaka plast ne bi morala vzdrževati lastne numerične tabele.

Razširitveni tipi vključujejo `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` in `clob`. OID-ji tako skalarjev kot enodimenzionalnih nizov so v rezerviranem območju, ki sledi `OidMap::EXT_BASE`.
