# PostgreSQL 19s PL/pgSQL-kompiler, tolk og unntaksubtransaksjonsmotor.

PostgreSQL 19s PL/pgSQL-kompiler, tolk og unntaksubtransaksjonsmotor.

Den kompilerer `CREATE FUNCTION`, `CREATE PROCEDURE` og anonyme `DO`-blokker til indeksert IR, som kjører på den tilhørende `hio`-reaktoren; variabelplasser nummereres ved kompileringstid og leses direkte ved indeks via `Vec<OwnedDatum>` ved kjørstid, uten navnoppslag.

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

  // Én cache per kjerne; ved treff gjenbrukes den kompilerte IR direkte.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Den ekte utførende kobler prepare/execute til TiKV-transaksjoner og katalogen.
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

- Parametre og returer: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalarer, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrollflyt: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dynamisk `EXECUTE ... USING`.
- Unntak: å inngå en blokk med `EXCEPTION` skyver en implisitt savepoint; etter at et unntak er fanget, ruller bare skrifter og nye pessimistiske låser utført i den blokken tilbake, lokale variabler bevares, transaksjonen forblir bruksbar (uten å inngå `25P02`), og `GET STACKED DIAGNOSTICS` fylles.
- Transaksjonskontroll: bare øverstivå ikke-atomar `CALL procedure()` tillater `COMMIT`/`ROLLBACK`; eksplisitte transaksjoner, vanlige funksjoner, utløsere og `EXCEPTION`-blokker returnerer `2D000`. En `FOR rec IN SELECT`-peker som strekker seg over en `COMMIT` materialiseres når løkken starter.
- `LANGUAGE sql`-inlineanalyse: `InlineEligibility` sjekker volatilitet, gjentatt evaluering, `STRICT`-samsvar, `SECURITY DEFINER`, funksjonsnivå-`SET` og rekursive kallsykler.

## Semantikk

- `DECLARE ... CONSTANT` må ha en startverdi; tildeling til en konstant forkastes ved kompilotid; skriving av `NULL` til en `NOT NULL`-variabel utløser `22004`.
- `GET CURRENT DIAGNOSTICS` aksepterer bare `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aksepterer unntaksfelter og utløser `0Z002` når ingen aktiv håndterer finnes.
- `AND` / `OR` kortslutter ifølge SQL-tre-vellogikk, så `false AND expr` evalueres ikke `expr`.
- Inngang til en blokk nullstiller posterne den erklærte; en `DECLARE`-blokk inne i en løkke starter med tomme variable i hver iterasjon.
- En `END`-merkelapp må samsvarer med merkelappen til blokken eller løkken; inngjerdde blokker må avsluttes med en semikolon.
- En `RETURNS SETOF record`-funksjon med `OUT`-parametere returnerer rader via `RETURN NEXT;`; en skalarfunksjon med `OUT`-parametere returnerer utdataraden når utførelsen når enden.

## Design

`PlSqlHost` er en null-overhead-`!Send`-trekk; kalldere overfører den via statisk displassering innenfor en enkelt kjerne. Tolkere overfører bare SQL-tekst og parametere til verten, og funksjonskall og typekonverteringer i uttrykk går også gjennom verten, slik at dette laget ikke er avhengig av kataloger eller type-I/O.

`LoweredRoutine` er det fryste inngangspunktet etter nedgradering av kompillert utdata til `anydb_sql_vm`: den lagrer rutinenavnet og inngangsblokken i den felles virtuelle maskinen, og `run` utføres på den kalleren kjernen med PostgreSQL-uttrykkssemantikk. Kompilationsrepresentasjonen kan fortsette å utvikle seg, mens kalldere bare er avhengig av denne én signatur.

Savepunktdybden for `EXCEPTION` eksponeres via `PlSqlHost::savepoint_depth`; når dybden er større enn null, utsetter `TableStore` optimistisk `kv_flush` for å unngå at allerede persisterte nøkler blir umulig å fjerne lokalt.

Funksjonsscachen er indeksert med OID eller kilde-teksthosj og vedlikeholder en LRU-liste via en intrusiv lenkeliste; oppslag, oppgraderinger og fjerninger er alle `O(1)`.
