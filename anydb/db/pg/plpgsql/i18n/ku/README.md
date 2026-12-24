# anydb_plpgsql

Kompîlatora PL/pgSQL, şîroveya û motorê bin-emrên îstîsna yên PostgreSQL 19.

Ew `CREATE FUNCTION`, `CREATE PROCEDURE` û bloka anonîm a `DO` komîl dike û vediguhezîne nûnertiya navîn a indekskirî (IR); ev IR li ser reaktora `hio` ya têkildar dixebite; cihên guhêrbaran di dema komîlasyonê de tên hejmarandin û di dema pêkanînê de rasterast bi indeksê ji `Vec<OwnedDatum>` tên xwendin, bêyî lêgerîna navan.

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

  // Ji bo her navokê yek pêşbark; di dema têkiliyê de IR-a berê komîlkirî rasterast tê ji nû ve bikaranîn.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Pêkanînerê rastîn prepare/execute bi emr û kataloga TiKV re girêdide.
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

- Parametre û nirxên vegerandinê: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaler, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Herikîna kontrolê: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` a dînamîk.
- Derbaskirina îstîsna: dema têketina blokeke xwedî `EXCEPTION`, xaleke veşartî ya parastinê tê şandin; piştî girtinê, tenê operasyonên nivîsandinê û kilîtên pesîmîst ên nû yên ku di hundirê wê blokê de hatine pêkanîn tên vegerandin; guhêrbarên herêmî tên parastin, emr hîn jî berdest dimîne (naeve rewşa `25P02`) û `GET STACKED DIAGNOSTICS` tê dagirtin.
- Kontrola emrê: tenê `CALL procedure()` ya ne-atomîk a asta herî bilind destûrê dide `COMMIT`/`ROLLBACK`; emrên eşkere, fonksiyonên asayî, tetikîner û blokeke `EXCEPTION` hemû `2D000` vedigerînin. Kursera `FOR rec IN SELECT` a ku ji `COMMIT` derbas dibe, di destpêka her dubarekirinê de tê materyalîzekirin.
- Analîza hundirxistî ya `LANGUAGE sql`: `InlineEligibility` guherbarî, nirxandina dubare, hevahengiya `STRICT`, `SECURITY DEFINER`, `SET` ya asta fonksiyonê û çerxên gaziyên rekursîf kontrol dike.

## Wate

- `DECLARE ... CONSTANT` divê nirxek destpêkê hebe; dayîna nirxekê li ser bijmêran di dema komîlasyonê de tê redkirin; nivîsandina `NULL` bo guhêrbareke `NOT NULL` `22004` çêdike.
- `GET CURRENT DIAGNOSTICS` tenê `ROW_COUNT` qebûl dike; `GET STACKED DIAGNOSTICS` qadên îstîsna qebûl dike û dema pêkanînek çalak tune be `0Z002` derdixe.
- `AND` / `OR` li gorî mantiqa sê-nirxî ya SQL nirxandina kurtkirî pêk tînin; ji ber vê yekê `false AND expr` nirxê `expr` nahesabîne.
- Dema têketina blokê, cihên guhêrbarên ku di wê de hatine ragihandin tên sifirkirin; di blokeke `DECLARE` ya di hundirê çerxê de, guhêrbar di destpêka her dubarekirinê de vala ne.
- Etîketa `END` divê bi etîketa blok an çerxa xwe re hevaheng be; blokeke navbûyî divê bi xal-lêvekirinê biqede.
- Fonksiyoneke `RETURNS SETOF record` ya xwedî parametreyên `OUT` bi `RETURN NEXT;` rêzê vedigerîne; fonksiyoneke skaler a xwedî parametreyên `OUT` dema pêkanîn bigihîje dawiyê rêza derketinê vedigerîne.

## Sêwiran

`PlSqlHost` taybetmendiyeke `!Send` a bêxerc e; aliyê gazîkar wê di hundirê yek navokê de bi belavkirina statîk derbas dike. Şîroveya tenê nivîsa SQL û parametreyan dide hostê; gaziyên fonksiyonê û veguherandinên cureyê yên di têgehan de jî bi rêya hostê tên pêkanîn, ji ber vê yekê ev qat ne bi katalogê û ne jî bi I/O-ya cureyan ve girêdayî ye.

`LoweredRoutine` xaleke destpêkê ya qeşayî ye ku piştî daxistina derana komîlasyonê bo `anydb_sql_vm` tê çêkirin: ew navê rutînê û bloka destpêkê ya makîneya virtual a hevpar dihewîne; `run` li ser navoka gazîkar bi semantîka têgehên PostgreSQL tê pêkanîn. Nûnertiya komîlasyonê dikare berdewam pêş bikeve, lê aliyê gazîkar tenê bi vê îmze yekane ve girêdayî dimîne.

Kûrahiya xalên parastinê yên `EXCEPTION` bi `PlSqlHost::savepoint_depth` tê eşkerekirin; dema kûrahî ji sifirê mezintir be, `TableStore` `kv_flush` a optimîstîk dereng dixe, da ku kilîtên ku berê hatine parastin neyên rakirina herêmî.

Pêşbarka fonksiyonan bi OID an bi heşeya çavkaniyê tê indekskirin û bi lîsteya girêdayî ya navxistî lîsteya LRU tê parastin; lêgerîn, bilindkirin û derxistin hemû `O(1)` in.
