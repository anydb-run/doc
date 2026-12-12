# anydb_plpgsql

PostgreSQL 19 se PL/pgSQL-kompilator, -interpreter en -subtransaksie-uitsonderingsenjin.

Dit kompileer `CREATE FUNCTION`, `CREATE PROCEDURE` en anonieme `DO`-blokke na geïndeksiseerde IR, wat op die ooreenstemmende `hio`-heap uitgevoer word; veranderlikegleuwe word tydens kompilering genommer en tydens uitvoering direk deur `Vec<OwnedDatum>`-indeksing gelees, sonder naamsoektogte.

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

  // Een kas per kern; ná 'n tref word die reeds gekompileerde IR direk hergebruik.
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

## Vermoëns

- Parameters en terugwaardes: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalêre waardes, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` en `RETURN QUERY`.
- Kontrolevloei: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` en dinamiese `EXECUTE ... USING`.
- Uitsonderings: Wanneer 'n blok met `EXCEPTION` betree word, word 'n implisiete spareringspunt gestapel; ná opvang word slegs die skrywings en nuwe pesimistiese slotte van daardie blok teruggerol, terwyl plaaslike veranderlikes behoue bly. Die transaksie bly beskikbaar (sonder om `25P02` te betree), en `GET STACKED DIAGNOSTICS` word gevul.
- Transaksiebeheer: Slegs nie-atomiese `CALL procedure()` op die hoogste vlak staan `COMMIT`/`ROLLBACK` toe; binne eksplisiete transaksies, gewone funksies, triggers en `EXCEPTION`-blokke word `2D000` teruggegee. Kurseurs binne `FOR rec IN SELECT` wat `COMMIT` oorskry, word by die betrede van die lus gematerialiseer.
- `LANGUAGE sql`-inline-analise: `InlineEligibility` kontroleer veranderlikheid, herhaalde evaluering, `STRICT`-ooreenstemming, `SECURITY DEFINER`, funksievlak-`SET` en rekursiewe-oproeplinge.

## Semantiek

- `DECLARE ... CONSTANT` moet 'n aanvanklike waarde hê; toewysings aan konstantes word tydens kompilering geweier; wanneer `NULL` na 'n `NOT NULL`-veranderlike geskryf word, word `22004` gegenereer.
- `GET CURRENT DIAGNOSTICS` aanvaar slegs `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aanvaar uitsonderingsvelde en genereer `0Z002` wanneer daar geen aktiewe verwerker is nie.
- `AND` / `OR` gebruik SQL se driedimensionele logika met kortsluiting; gevolglik word `expr` nie geëvalueer wanneer `false AND expr` voorkom nie.
- Wanneer 'n blok betree word, word die gleuwe wat daarin verklaar is, gereset; 'n `DECLARE`-blok binne 'n lus begin by elke iterasie met 'n leë veranderlikeversameling.
- Die `END`-etiket moet met die blok- of lusetiket ooreenstem, en geneste blokke moet met 'n puntkomma afgesluit word.
- 'n `RETURNS SETOF record`-funksie met `OUT`-parameters

## Ontwerp

`PlSqlHost` is 'n nul-oorhoofse `!Send`-eigenskap; die aanroeper verskaf dit binne 'n enkele kern deur statiese dispatch. Die interpreter gee slegs die SQL-tekst en parameters aan die gasheer; funksieaanroepe en tipeomsettings in uitdrukkings loop ook deur die gasheer, en daarom is hier nie afhanklik van katalogus- of tipe-I/O nie.

`LoweredRoutine` is die bevrore ingangspunt waarteen die kompilasienuitvoer na `anydb_sql_vm` gereduseer word: dit bewaar die roetine se naam en die ingangsblok van die gedeelde virtuele masjien, en `run` voer dit op die aanroepkern uit volgens PostgreSQL se uitdrukkingssemantiek. Die kompilasie-voorstel kan voortdurend ontwikkel word, terwyl die aanroeper slegs op hierdie een handtekening staatmaak.

Die bewaarplek-diepte van `EXCEPTION` word deur `PlSqlHost::savepoint_depth` blootgestel; `TableStore` stel die optimistiese `kv_flush` uit wanneer die diepte groter as nul is, om te voorkom dat sleutels wat reeds op skyf geskryf is, nie plaaslik uitgestoot kan word nie.

Die funksiekas word volgens OID of die brontekst se hash geïndekseer en gebruik 'n invasiewe gekoppelde lys om LRU te handhaaf; soektogte, bevordering en uitskakeling is almal `O(1)`.
