# anydb_plpgsql

PL/pgSQL-kompilatoren, -tolkaren og unntaksundertransaksjonsmotoren for PostgreSQL 19.

Han kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokker til ei indeksert mellomrepresentasjon (IR) som køyrast i den tilhøyrande `hio`-reaktoren; variabelsporene blir nummererte under kompilering, og under køyring blir dei lese direkte etter indeks gjennom `Vec<OwnedDatum>`, utan namnesøk.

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

  // Éin cache per kjerne; ved treff blir den ferdigkompilerte IR-en gjenbrukt direkte.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den faktiske utøvaren koblar prepare/execute til transaksjonar og katalogen i TiKV.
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

## Funksjonar

- Parameterar og returverdiar: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollflyt: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Unntakshandsaming: Når ein går inn i ein blokk med `EXCEPTION`, blir det lagt inn eit implisitt sparpunkt; etter fangst blir berre skrivoperasjonane og dei nye pessimistiske låsa som vart utførte i blokken rulla tilbake, lokale variablar blir bevarte, transaksjonen held seg tilgjengeleg (gå ikkje over i `25P02`-tilstand), og `GET STACKED DIAGNOSTICS` blir fylt ut.
- Transaksjonskontroll: Berre toppnivå-`CALL procedure()` som ikkje er atomisk, tillèt `COMMIT`/`ROLLBACK`; eksplisitte transaksjonar, vanlege funksjonar, triggerar og `EXCEPTION`-blokker returnerer alle `2D000`. Cursorar med `FOR rec IN SELECT` som strekkjer seg over ein `COMMIT`, blir materialiserte ved starten av kvar iterasjon.
- Inline-analyse for `LANGUAGE sql`: `InlineEligibility` kontrollerer mutabilitet, gjenrekningsverd, `STRICT`-samsvar, `SECURITY DEFINER`, `SET` på funksjonsnivå og rekursive kallsløkker.

## Semantikk

- `DECLARE ... CONSTANT` må ha ein initialverdi; tildeling til ein konstant blir avvist under kompilering; å skrive `NULL` til ein `NOT NULL`-variabel utløyser `22004`.
- `GET CURRENT DIAGNOSTICS` tek berre `ROW_COUNT`; `GET STACKED DIAGNOSTICS` tek unntaksfelt og kastar `0Z002` dersom det ikkje finst nokon aktiv handsamar.
- `AND` / `OR` nyttar SQL-treverdi-logikk med kortslutning, så `false AND expr` evaluerer ikkje `expr`.
- Variabelsporene som er deklarerte i ein blokk, blir tilbakestilte når ein går inn i blokken; variablane i ein `DECLARE`-blokk inne i ein løkke er tomme ved starten av kvar iterasjon.
- `END`-merket må svare til merket for blokken eller løkka det høyrer til; innfelte blokker må avsluttast med semikolon.
- Funksjonar med `OUT`-parameterar og `RETURNS SETOF record` returnerer rekker med `RETURN NEXT;`; skalarfunksjonar med `OUT`-parameterar returnerer utdaterekka når utøvinga når slutten.

## Utforming

`PlSqlHost` er ein nullkostnads-`!Send`-trait; kallaren sender han gjennom statisk dispatch innanfor éin kjerne. Tolkaren sender berre SQL-teksten og parameterane til verten; funksjonskall og typekonverteringar i uttrykk blir òg utførte gjennom verten, slik at dette laget er ikkje avhengig av katalogen eller type-I/O.

`LoweredRoutine` er eit frosset inngangspunkt etter at kompileringa er redusert til `anydb_sql_vm`: han lagrar rutinenamn og inngangsblokken til den delte virtuellemaskina, og `run` blir køyrd på den kallande kjernen med PostgreSQL-semantikk for uttrykk. Kompileringa kan vidareutviklast, medan kallaren berre er avhengig av denne eine signaturen.

Djupna på sparpunkta for `EXCEPTION` blir eksponert gjennom `PlSqlHost::savepoint_depth`; når djupna er større enn null, utset `TableStore` den optimistiske `kv_flush` for å hindre at nøklar som alt er permanentlagra, ikkje kan fjernast lokalt.

Funksjonscachen er indeksert etter OID eller hash av kjeldeteksten, og LRU-lista blir halden ved like med ei invasiv lenkja liste; søk, opprykking og fortrenging tek alle `O(1)`.
