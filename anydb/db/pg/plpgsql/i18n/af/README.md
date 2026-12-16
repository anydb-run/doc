# anydb_plpgsql

PostgreSQL 19 se PL/pgSQL-kompilaerder, -interpreter en uitzondering-subtransaksie-egnjin.

Dit kompilieer `CREATE FUNCTION`, `CREATE PROCEDURE` en anonieme `DO`-blokke na geïndekseerde IR, wat op die besittende `hio`-reaktor dra; veranderlike sleuvels word tydens kompilering genommer en tydens uitvoering direk per indeks via `Vec<OwnedDatum>` gelees, sonder naamopsporing.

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

  // Een kas per kern; by 'n treffer word die gekompileerde IR direk hergebruik.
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

- Parameters en returns: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Beheervloei: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamiese `EXECUTE ... USING`.
- Uitzonderings: by die binned van 'n blok met `EXCEPTION` word 'n implisiete veldpunt geskuif; na 'n vang word slegs skrywings en nuwe pessimisistieke sluitels wat in daardie blok gemaak is, teruggerol, plaaslike veranderlikes word behoue, die transaksie bly bruikbaar (sonder om `25P02` te binned), en `GET STACKED DIAGNOSTICS` word bevul.
- Transaksiekontrole: slegs bo-vlak nie-atoomse `CALL procedure()` vergun `COMMIT`/`ROLLBACK`; eksplisiete transaksies, algehele funksies, trige en `EXCEPTION`-blokke gee `2D000` terug. 'n `FOR rec IN SELECT`-wyser wat oor 'n `COMMIT` strek, word gematerialiseer wanneer die lus begin.
- `LANGUAGE sql` inlyn-analise: `InlineEligibility` toets volatilisiteit, herhaalde evaluering, `STRICT`-ooreenkoms, `SECURITY DEFINER`, funksie-vlak `SET` en outomaatse roepingseirkels.

## Semantika

- `DECLARE ... CONSTANT` moet 'n beginwaarde hê; toewysing aan 'n konstant word tydens kompilering verwerp; om `NULL` na 'n `NOT NULL`-veranderlike te skryf, verhef `22004`.
- `GET CURRENT DIAGNOSTICS` aanvaar slegs `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aanvaar uitsonderingvelde en verhef `0Z002` wanneer geen aktiewe hanseerder bestaan nie.
- `AND` / `OR` kortsluit volgens SQL se driede-waarde-logika, sodat `false AND expr` nie `expr` evalueer nie.
- In 'n blok ingaan herstel die slots wat dit geverklaar het; 'n `DECLARE`-blok binne 'n lus begin met leë veranderlikes in elke iterasie.
- 'n `END`-etiket moet met die etiket van sy blok of lus ooreenstem; geneste blokke moet met 'n puntkomma eindig.
- 'n `RETURNS SETOF record`-funksie met `OUT`-parameters gee rensie terug via `RETURN NEXT;`; 'n skaler funksie met `OUT`-parameters gee die uitvoerrensie terug wanneer uitvoering die einde bereik.

## Ontwerp

`PlSqlHost` is 'n nul-oordrag `!Send`-trek; roepers gaan dit oor via statiese stuurtoewysing binne 'n enkele kern. Die tolk hand oor slegs SQL-teks en parameters aan die gasheer, en funksie-ropes en tipe-omskakelings in uitdrukkings gaan ook deur die gasheer, dus hang hierdie laag nie af van katalogi of tipe I/O nie.

`LoweredRoutine` is die vriesse inkom-punt na verlaag van geverde uitset in `anydb_sql_vm`: dit stoor die roetine-naam en die instapblok van die gedeelde virtuele masjie, en `run` word op die roepende kern uitgevoer met PostgreSQL-uitdrukkingssemantika. Die kompileringvoorstelling kan voortgaan om te evolueer, terwyl roepers slegs van hierdie een handtekening afhang.

Die stoorpunt-diepte vir `EXCEPTION` word blootgestel via `PlSqlHost::savepoint_depth`; wanneer die diepte groter as nul is, verskaf `TableStore` optimistiese `kv_flush` om te voorkom dat reeds opgesaamde sleutels onmoontlik word om plaaslik te pop.

Die funksiekas word geïndekseer met OID of bron-teks-hash en handhaaf 'n LRU-lis via 'n inwendige gekoppelde lys; soekings, bevorderings en uitskakelings is almal `O(1)`.
