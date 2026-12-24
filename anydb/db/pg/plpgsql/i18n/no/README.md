# PostgreSQL 19s PL/pgSQL-kompiler, tolk og unntaksubtransaksjonsmotor.

PL/pgSQL-kompilatoren, -tolkeren og unntaks-subtransaksjonsmotoren i PostgreSQL 19.

Den kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokker til en indeksert mellomrepresentasjon (IR) som kjøres i den tilhørende `hio`-reaktoren; variabelsporene nummereres ved kompilering, og leses ved kjøring direkte via indeks med `Vec<OwnedDatum>`, uten behov for navnesøk.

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

  // Én hurtigbuffer per kjerne; ved treff gjenbrukes den ferdigkompilerte IR-en direkte.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den faktiske eksekutoren kobler prepare/execute til TiKV-transaksjoner og katalogen.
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

## Funksjonalitet

- Parametere og returverdier: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarverdier, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollflyt: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Unntakshåndtering: Når en blokk med `EXCEPTION` innledes, legges et implisitt sparpunkt til; etter fangst rulles bare de skriveoperasjonene og de nye pessimistiske låsene som ble utført i blokken, tilbake; lokale variabler beholdes, transaksjonen forblir tilgjengelig (går ikke inn i `25P02`-tilstanden), og `GET STACKED DIAGNOSTICS` fylles ut.
- Transaksjonskontroll: Bare ikke-atommisk `CALL procedure()` på toppnivå tillater `COMMIT`/`ROLLBACK`; eksplisitte transaksjoner, vanlige funksjoner, triggere og `EXCEPTION`-blokker returnerer alle `2D000`. En cursor med `FOR rec IN SELECT` som spenner over en `COMMIT` materialiseres ved starten av hver iterasjon.
- Inline-analyse for `LANGUAGE sql`: `InlineEligibility` kontrollerer mutabilitet, duplisert evaluering, `STRICT`-samsvar, `SECURITY DEFINER`, `SET` på funksjonsnivå og rekursive anropsringer.

## Semantikk

- `DECLARE ... CONSTANT` må ha en initialverdi; tildeling til konstanter avslås ved kompilering; å skrive `NULL` til en `NOT NULL`-variabel utløser `22004`.
- `GET CURRENT DIAGNOSTICS` godtar bare `ROW_COUNT`; `GET STACKED DIAGNOSTICS` godtar unntaksfelt og kaster `0Z002` dersom det ikke finnes noen aktiv håndterer.
- `AND` / `OR` følger SQLs trekverdenslogikk ved kortslutningsevaluering, og derfor evalueres ikke `expr` i `false AND expr`.
- Variabelsporene som er deklarert i en blokk tilbakestilles når blokken innledes; variabler i en `DECLARE`-blokk inne i en løkke er tomme ved starten av hver iterasjon.
- `END`-merket må samsvare med merket til blokken eller løkken det tilhører; innleirede blokker må avsluttes med et semikolon.
- Funksjoner med `RETURNS SETOF record` og `OUT`-parametere returnerer rader med `RETURN NEXT;`; skalarfunksjoner med `OUT`-parametere returnerer utdataraden når eksekveringen når slutten.

## Design

`PlSqlHost` er en nullkostnads-`!Send`-trait; anropssiden sender den via statisk dispatch innenfor én enkelt kjerne. Tolkeren sender bare SQL-teksten og parameterne til verten; funksjonsanrop og typekonverteringer i uttrykk utføres også via verten, slik at dette laget ikke er avhengig av katalogen eller type-I/O.

`LoweredRoutine` er et frosset inngangspunkt etter at kompileringens utdata er redusert til `anydb_sql_vm`: den lagrer rutinenavnet og inngangsblokken til den delte virtuelle maskinen; `run` eksekverer med PostgreSQLs uttrykkssemantikk på anropskjernen. Kompileringens representasjon kan videreutvikles, mens anropssiden bare er avhengig av denne ene signaturen.

Dybden på sparpunktene for `EXCEPTION` eksponeres via `PlSqlHost::savepoint_depth`; når dybden er større enn null, utsetter `TableStore` optimistisk `kv_flush` for å unngå at nøkler som allerede er lagret permanent, ikke lenger kan fjernes lokalt.

Funksjonscachen indekseres etter OID eller hash av kildeteksten, og en LRU-liste opprettholdes med en invasiv lenket liste; søk, opprykk og utskifting utføres alle i `O(1)`.
