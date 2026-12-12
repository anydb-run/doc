# anydb_plpgsql

Kompîlator, şîfreker û motora bin-emrên îstîsnaî ya PL/pgSQL di PostgreSQL 19 de.

Ew `CREATE FUNCTION`, `CREATE PROCEDURE` û blokeke anonîm a `DO` li IR-ya bi indeksê ve dakeve û li ser reaktora `hio` ya têkildar pêk tîne; şûnên guhêrbaran di dema kompîlasyonê de tên hejmarandin û di dema pêkanînê de rasterast bi indeksa `Vec<OwnedDatum>` tên xwendin, bêyî lêgerîna navan.

## Bikaranîn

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

  // Ji bo her navokê yek pêşbark; piştî lêdana pêşbarkê, IR-ya kompîlekirî rasterast ji nû ve tê bikaranîn.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Pêkanînerê rastîn prepare/execute bi emrên TiKV û katalogê ve girêdide.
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

## Taybetmendî

- Parametre û vegerandin: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`; skaler, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Herikîna kontrolê: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` a dînamîk.
- Îstîsna: Dema têketina blokeke bi `EXCEPTION` re, xaleke veşartî ya parastinê tê danîn; piştî girtinê tenê nivîsandina vê blokeyê û kilîtên nû yên pesîmîstik tên paşvebirin, guhêrbarên herêmî dimînin û emr dikare bidome (nagihîje `25P02`), herwiha `GET STACKED DIAGNOSTICS` tê dagirtin.
- Kontrola emrê: Tenê `CALL procedure()` a ne-atomîk a asta herî bilind destûrê dide `COMMIT`/`ROLLBACK`; di emrên eşkere, fonksiyonên asayî, triggeran û nav blokeke `EXCEPTION` de vegerandina `2D000` tê kirin. Kursera `FOR rec IN SELECT` a ku ji `COMMIT` derbas dibe, dema têketina çerxê ji berê ve hatiye materyalkirin.
- Analîza hundirîn a `LANGUAGE sql`: `InlineEligibility` guhêrbûn, nirxandina dubare, hevahengiya `STRICT`, `SECURITY DEFINER`, `SET` a asta fonksiyonê û çerxa bangkirina rekursîf kontrol dike.

## Wate

- `DECLARE ... CONSTANT` divê nirxek destpêkê hebe; dayîna nirxekê bo sabîtekê di dema kompîlasyonê de tê redkirin; nivîsandina `NULL` bo guhêrbareke `NOT NULL` `22004` raport dike.
- `GET CURRENT DIAGNOSTICS` tenê `ROW_COUNT` qebûl dike; `GET STACKED DIAGNOSTICS` qadên îstîsna qebûl dike û dema ku derfetkereke çalak tune be, `0Z002` rapor dike.
- `AND` / `OR` li gorî mantiqa sê-nirxî ya SQL bi kurtkirina nirxandinê dixebitin; ji ber vê yekê `false AND expr` nirxandina `expr` nake.
- Dema ku dikeve nav blokekê, cihên ku di wê blokeyê de hatine ragihandin tên sifirkirin; bloka `DECLARE` ya di hundirê çerxê de di her dubarekirinê de ji guherokên vala dest pê dike.
- Etîketa `END` divê bi etîketa bloke an çerxê re hevaheng be; blokeyên navxweyî divê bi nokta-virgülê biqedin.
- Fonksiyonên bi parametreya `OUT` û `RETURNS SETOF record` bi `RETURN NEXT;` rêzên vedigerînin; fonksiyonên skaler ên bi parametreya `OUT` dema ku bi destpêvekî gihîştina dawiya ajîkarîyê digihîjin, rêza derxistinê vedigerînin.

## Sêwiran

`PlSqlHost` taybetmendiyeke `!Send` a bêxerc e; aliyê bangker di navoka yekane de bi belavkirina statîkî tê ragihandin. Şîrovekar tenê metna SQL û parametran destûrê hostê dike; bangkirinên fonksiyonê û veguherandinên cureyî yên di nav îfadeyan de jî ji hostê re derbas dibin, ji ber vê yekê li vir ne bi katalogê û ne jî bi I/O-ya cureyan ve girêdayî ye.

`LoweredRoutine` xaleke destpêkê ya sarbûyî ye ku berhema dermankirinê ber bi `anydb_sql_vm` ve dake: ew navê rutînê û bloka destpêkê ya makîneya virtual a hevpar diparêze; `run` li gorî semantîka îfadên PostgreSQL li ser navoka bangker pêk tîne. Nûneriya dermankirinê dikare berdewam bike; aliyê bangker tenê bi vê îmzayê ve girêdayî ye.

Kûrahiya xalên parastinê yên `EXCEPTION` bi `PlSqlHost::savepoint_depth` tê eşkerekirin; `TableStore` dema ku kûrahî ji sifirê mezintir be, `kv_flush`-a optimîstîk dereng dixe da ku kilîtên ku berê li ser dîskê hatine nivîsandin nekarin bi awayekî herêmî werin rakirin.

Depoya fonksiyonan li gorî OID an jî hash-a metna çavkanî tê indekskirin û bi lîsteya girêdayî ya navxweyî LRU diparêze; lêgerîn, bilindkirin û derxistin hemû `O(1)` in.
