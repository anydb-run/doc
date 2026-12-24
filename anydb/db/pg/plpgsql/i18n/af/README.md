# anydb_plpgsql

PostgreSQL 19 se PL/pgSQL-kompilator, -interpreter en uitsondering-subtransaksie-enjin.

Dit kompileer `CREATE FUNCTION`, `CREATE PROCEDURE` en anonieme `DO`-blokke na 'n geïndeksseerde tussenvoorstelling (IR), wat op die ooreenstemmende `hio`-reaktor uitgevoer word; veranderlike-slotte word tydens kompilering genommer en tydens uitvoering direk volgens indeks met `Vec<OwnedDatum>` gelees, sonder naamsoektogte.

## Gebruik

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

  // Een kas per kern; by 'n tref word die reeds gekompileerde IR direk hergebruik.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Die werklike uitvoerder koppel prepare/execute aan TiKV-transaksies en die katalogus.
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

## Kenmerke

- Parameters en terugwaardes: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalêr, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Beheervloei: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamiese `EXECUTE ... USING`.
- Uitsonderingshantering: Wanneer 'n blok met `EXCEPTION` betree word, word 'n implisite spyskaartpunt geskuif; nadat gevanga is, word slegs die skryfoperasies en nuwe pesimistiese slotte wat binne daardie blok uitgevoer is, teruggedraai, plaaslike veranderlikes bly behoue, die transaksie bly beskikbaar (gaan nie in die `25P02`-toestand oor nie), en `GET STACKED DIAGNOSTICS` word gevul.
- Transaksiebeheer: Slegs nie-atomiese `CALL procedure()` op die boontse vlak staan `COMMIT`/`ROLLBACK` toe; eksplisiete transaksies, gewone funksies, aanhekkers en `EXCEPTION`-blokke gee almal `2D000` terug. 'n `FOR rec IN SELECT`-cursor wat oor 'n `COMMIT` strek, word aan die begin van die lus gematerialiseer.
- `LANGUAGE sql`-inline-analise: `InlineEligibility` kontroleer veranderlikheid, herhaalde evaluering, `STRICT`-ooreenstemming, `SECURITY DEFINER`, funksievlak-`SET` en rekursiewe-oproepingslusse.

## Semantika

- `DECLARE ... CONSTANT` moet 'n aanvanklike waarde hê; toewysing aan 'n konstante word tydens kompilering geweier; die skryf van `NULL` na 'n `NOT NULL`-veranderlike veroorsaak `22004`.
- `GET CURRENT DIAGNOSTICS` aanvaar slegs `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aanvaar uitsonderingsvelde en lewer `0Z002` wanneer geen aktiewe verwerker bestaan nie.
- `AND` / `OR` volg SQL se driewaarde-logika vir kortsluitingsevaluering, dus word `expr` in `false AND expr` nie geëvalueer nie.
- Wanneer 'n blok betree word, word sy verklaarde veranderlike-slotte gereset; in 'n `DECLARE`-blok binne 'n lus is die veranderlikes aan die begin van elke iterasie leeg.
- Die `END`-etiket moet met die etiket van die blok of lus waarin dit voorkom ooreenstem; geneste blokke moet met 'n puntkomma afgesluit word.
- 'n `RETURNS SETOF record`-funksie met `OUT`-parameters gee rye met `RETURN NEXT;` terug; 'n skalêre funksie met `OUT`-parameters gee die uitvoerree terug wanneer die uitvoering die einde bereik.

## Ontwerp

`PlSqlHost` is 'n kostevrye `!Send`-trait; die oproeper dra dit binne 'n enkele kern deur statiese toewysing oor. Die interpreter dra slegs SQL-tekst en parameters na die gasheer oor; funksieaanroepe en tipeomsettings in uitdrukkings word ook deur die gasheer afgehandel, sodat hierdie laag nie op die katalogus of tipe-I/O staatmaak nie.

`LoweredRoutine` is 'n bevrore instappunt nadat die kompilasie-uitvoer na `anydb_sql_vm` verlaag is: dit stoor die roetine se naam

`EXCEPTION` se stoorpunt-diepte word deur `PlSqlHost::savepoint_depth` blootgestel; wanneer die diepte groter as nul is, stel `TableStore` die optimistiese `kv_flush` uit om te verhoed dat reeds gepersisteerde sleutels nie plaaslik uitgestoot kan word nie.

Funksiekas word geïndeks volgens OID of bronteks-hash, en 'n LRU-llys word via 'n indringende gekoppelde lys onderhou; soek, bevordering en uitskakeling is almal `O(1)`.
