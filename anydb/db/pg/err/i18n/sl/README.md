# anydb_pg_err

Diagnostične informacije PostgreSQL 19, katalog SQLSTATE ter skupni tipi in metapodatki o vgrajenih funkcijah v `db/pg/*`.

## Struktura modulov

- `pg_err`：`PgDiag` je diagnostična obremenitev povezave PostgreSQL, ki je znana tudi pod skupnim imenom `anydb_base::SqlDiag`.
- `pg_err_gen`：generirane konstante SQLSTATE, imena pogojev in predloge sporočil; zagotavlja `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` in `lookup_errmsg_sqlstate`.
- `oid`：`OidMap` vzdržuje OID-je in nizovne OID-je iz `pg_type` ter služi kot edini vir številk tipov PostgreSQL v celotnem delovnem območju.
- `pg_type`：`PgTypeMeta` enotno zagotavlja `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` in `typelem` za vsak tip, hkrati pa omogoča preslikavo imen razširjenih tipov in razčlenjevanje imen tipov.
- `builtin`：popoln registr imen vgrajenih funkcij, ki ga skupno uporabljajo vezalec, preoblikovalec in slovar `pg_proc`.

## Funkcionalnosti

Privzeto ni omogočena nobena funkcionalnost. `errmsg-lookup` je omogočen le, če orodje ali test potrebuje obratno iskanje predlog sporočil PostgreSQL prek SQLSTATE; produkcijske slike privzeto ne vsebujejo te tabele:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metapodatki o tipih

`OidMap` in `PgTypeMeta` skupno uporabljajo `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` in `db/pg/sysview`. Vrednosti `typlen` v katalogovih vrsticah `pg_type` in v opisih vrstic, prav tako razglasitve razširjenih tipov pri logičnem kopiranju, izvirajo od tod, da se izogne vzdrževanju ločenih tabel vrednosti v posameznih plasteh.

Razširjeni tipi vključujejo `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` in `clob`. OID-ji skalarjev in enorazsežnih nizov so v rezerviranem območju za `OidMap::EXT_BASE`.
