# anydb_plpgsql

PL/pgSQL-kompilatoren, -tolkaren og unntaksundertransaksjonsmotoren i PostgreSQL 19.

Den kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokker til indeksert IR som køyrast på den tilhøyrande `hio`-reaktoren; variabelspore numrerast ved kompilering, og ved køyring lesst direkte ved indeks på `Vec<OwnedDatum>`, utan namnesøk.

## Bruk

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // Éin cache per kjerne; ved treff blir den ferdigkompilerte IR-en brukt att.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den faktiske utføraren koplar prepare/execute til TiKV-transaksjonar og katalogen.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## Evner

- Parametrar og returdatar: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollflyt: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Unntak: Ved å gå inn i ein blokk med `EXCEPTION` blir det trygt ein implicit sparingspunkt; etter fangst blir berre skrivingane i denne blokken og nye pessimistiske låsar rulla tilbake, lokale variablar verda, transaksjonen blir gjenoppretta (ikkje over i `25P02`), og `GET STACKED DIAGNOSTICS` blir utfylt.
- Transaksjonskontroll: Berre ikkje-atomar `CALL procedure()` på toppnivå tillèt `COMMIT`/`ROLLBACK`; eksplisitte transaksjonar, vanlege funksjonar, triggerar og innanfor `EXCEPTION`-blokker gir `2D000`. Cursorar i `FOR rec IN SELECT` som strekkjer seg over ein `COMMIT`, blir materialiserte når løkka startar.
- Inline-analyse for `LANGUAGE sql`: `InlineEligibility` kontrollerer volatilitet, gjenbruk av uttrykk, `STRICT`-samsvar, `SECURITY DEFINER`, `SET` på funksjonsnivå og rekursive kallslykar.

## Semantikk

- `DECLARE ... CONSTANT` må ha ein startverdi; tildeling til konstantar blir avvist ved kompilering; å skrive `NULL` til ein `NOT NULL`-variabel gir `22004`.
- `GET CURRENT DIAGNOSTICS` tek berre `ROW_COUNT`; `GET STACKED DIAGNOSTICS` tek unntaksfelt og gir `0Z002` dersom det ikkje finst nokon aktiv handsamar.
- `AND` / `OR` kortsluttar etter SQL-logikken med tre verdiar, så `false AND expr` evaluerer ikkje `expr`.
- Ved å gå inn i ein blokk blir spora som er deklarerte i blokken nullstilte; ein `DECLARE`-blokk i ei løkke startar med tomme variablar ved kvar iterasjon.
- Etiketten på `END` må samsvare med etiketten på blokken eller løkka, og nøsta blokker må avsluttast med semikolon.
- Funksjonar med `OUT`-parametrar og `RETURNS SETOF record` returnerer rekker med `RETURN NEXT;`; skalarfunksjonar med `OUT`-parametrar returnerer utdatarakken når utføringa når slutten.

## Utforming

`PlSqlHost` er ein kostnadsfri `!Send`-trait som kallaren sender inn med statisk distribusjon innanfor éin kjerne. Tolkaren overlèt berre SQL-teksten og parametrane til verten; funksjonskall og typekonverteringar i uttrykk går òg via verten, så her er det ingen avhengigheit av katalog eller type-I/O.

`LoweredRoutine` er det fryste inngangspunktet der kompileringsproduktet blir redusert ned til `anydb_sql_vm`: Han lagrar rutinenamnet og inngangsblokka til den delte virtuellemaskina, og `run` blir køyrd på kallkjernen med PostgreSQL-uttrykksemantikk. Komprimeringsrepresentasjonen kan halde fram med å utvikle seg, medan kallaren berre er avhengig av denne signaturen.

Djupna på sparingspunkta for `EXCEPTION` blir eksponert via `PlSqlHost::savepoint_depth`; `TableStore` utset den optimistiske `kv_flush`-operasjonen når djupna er større enn null, for å unngå at nøklar som alt er skrive til disk ikkje kan fjernast lokalt.

Funksjonscachen er indeksert etter OID eller hash av kjeldeteksten, og LRU haldst ved like med ein invasiv lenkja liste; søk, opprykking og utskifting går alle i `O(1)`.
