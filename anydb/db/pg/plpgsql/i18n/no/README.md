# anydb_plpgsql

PL/pgSQL-kompilatoren, -tolkeren og subtransaksjonsmotoren for unntak i PostgreSQL 19.

Den kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokker til indeksert IR som kjøres på den tilhørende `hio`-reaktoren. Variabelsporene nummereres under kompilering og leses direkte ved hjelp av indeks på `Vec<OwnedDatum>` under kjøring, uten navnesøk.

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

  // Én hurtigbuffer per kjerne; ved treff gjenbrukes den kompilerte IR-en direkte.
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

## Kapasiteter

- Parametre og returverdier: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarverdier, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` og `RETURN QUERY`.
- Kontrollflyt: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` og dynamisk `EXECUTE ... USING`.
- Unntak: Når en blokk med `EXCEPTION` innledes, legges et implisitt sparpunkt på bunken. Etter fangst rulles bare endringene og de nye pessimistiske låsene i denne blokken tilbake; lokale variabler beholdes, og transaksjonen kan gjenopptas (uten å gå over i `25P02`). `GET STACKED DIAGNOSTICS` fylles ut.
- Transaksjonsstyring: Bare `CALL procedure()` på øverste nivå, som ikke er atomær, tillater `COMMIT`/`ROLLBACK`. `COMMIT`/`ROLLBACK` innenfor eksplisitte transaksjoner, vanlige funksjoner, triggere og `EXCEPTION`-blokker gir `2D000`. En cursor i `FOR rec IN SELECT` som strekker seg over en `COMMIT`, materialiseres når løkken innledes.
- Inline-analyse for `LANGUAGE sql`: `InlineEligibility` kontrollerer volatilitet, duplisert evaluering, `STRICT`-samsvar, `SECURITY DEFINER`, `SET` på funksjonsnivå og rekursive anropsringer.

## Semantikk

- `DECLARE ... CONSTANT` må ha en initialverdi. Tildeling til konstanter avslås under kompilering. Å skrive `NULL` til en `NOT NULL`-variabel gir `22004`.
- `GET CURRENT DIAGNOSTICS` godtar bare `ROW_COUNT`. `GET STACKED DIAGNOSTICS` godtar unntaksfelt, men gir `0Z002` når det ikke finnes noen aktiv behandler.
- `AND` / `OR` kortslutter i henhold til SQLs trekverdig logikk. Derfor evalueres ikke `expr` i `false AND expr`.
- Sporene som er deklarert i en blokk, tilbakestilles når blokken innledes. En `DECLARE`-blokk inne i en løkke starter med tomme variabler ved hver iterasjon.
- `END`-etiketten må samsvare med etiketten for blokken eller løkken. Nestede blokker må avsluttes med et semikolon.
- Funksjoner med `OUT`-parametere og `RETURNS SETOF record` returnerer rader med `RETURN NEXT;`. Skalarfunksjoner med `OUT`-parametere returnerer utdataraden når eksekveringen når slutten.

## Design

`PlSqlHost` er en kostnadsfri `!Send`-trait som anropssiden sender inn med statisk distribusjon innenfor én kjerne. Tolkeren overlater bare SQL-teksten og parameterne til verten; funksjonsanrop og typekonverteringer i uttrykk går også gjennom verten. Derfor er her ingen avhengighet av katalogen eller type-I/O.

`LoweredRoutine` er et nedskalert, frosset inngangspunkt for kompileringens resultat til `anydb_sql_vm`. Den lagrer rutinenavn og inngangsblokken til den delte virtuelle maskinen, og `run` eksekverer den med PostgreSQLs uttrykkssemantikk på anropskjernen. Kompileringens representasjon kan videreutvikles, mens anropssiden bare er avhengig av denne signaturen.

Dybden på sparpunktene for `EXCEPTION` eksponeres via `PlSqlHost::savepoint_depth`. Når dybden er større enn null, utsetter `TableStore` optimistisk `kv_flush` for å unngå at nøkler som allerede er skrevet til disk ikke kan fjernes lokalt.

Funksjonscachen indekseres etter OID eller hash av kildeteksten. Den bruker en invasiv lenket liste for å håndtere LRU, slik at søk, opprykking og kasting alle er `O(1)`.
