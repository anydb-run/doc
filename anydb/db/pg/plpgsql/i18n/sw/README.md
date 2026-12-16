# anydb_plpgsql

Kikompila, mtafsiri, na injini ya muamala mdogo wa istilahi ya PL/pgSQL ya PostgreSQL 19.

Inakompila `CREATE FUNCTION`, `CREATE PROCEDURE`, na bloko zisizojulikana za `DO` kuwa IR yenye indeksi, ambayo inatekelezwa kwenye reactor ya `hio` mwenyewe; nafasi za vigeu zinapangwa namba wakati wa kukompila na kusomwa moja kwa moja kwa indeksi kupitia `Vec<OwnedDatum>` wakati wa utekelezaji, bila utafuta jina.

## Matumizi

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

  // Kiti cha kumbukumbu kimoja kwa kila kiini; kwenye kufikia, IR iliyokompila inarudi kutumuliwa moja kwa moja.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Mtekelezaji wa kweli unahusisha prepare/execute na muamala wa TiKV na kitabu cha kumbukumbu.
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

## Uwezo

- Vipengele na marejesho: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skala, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Mtiririko wa usimamizi: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` ya kijamii.
- Istilahi: kuingia kwenye bloko yenye `EXCEPTION` hupusha savepoint isiyoona; baada ya kukandamizwa, andiko na vitufe vya kumhangaisha vya hivi karibuni vilivyotengenezwa kwenye bloko hiyo pekee yanavyorudishwa, vigeu vya ndani vinahifadhiwa, muamala unabaki unaweza kutumika (bila kuingia `25P02`), na `GET STACKED DIAGNOSTICS` inajaa.
- Udhibiti wa shulekeza: `CALL procedure()` ya kiwango cha juu isiyo ya atomiki pekee ndiyo inayoruhusu `COMMIT`/`ROLLBACK`; mishulekeza ya wazi, vifungu vya kawaida, mchangizi, na viungo vya `EXCEPTION` hurudisha `2D000`. Kiyochi cha `FOR rec IN SELECT` kinachozidi `COMMIT` imapakwa wakati mzunguko unapoanza.
- `LANGUAGE sql` uchambuzi wa ndani: `InlineEligibility` huchunguza utetemaji, kutathmini upya mara kwa mara, usawa wa `STRICT`, `SECURITY DEFINER`, `SET` ya kiwango cha kifungu, na zunguko za kuita marudio.

## Semantiki

- `DECLARE ... CONSTANT` lazima iwe na thamani ya awali; kuweka kwenye konstanti hujijukizwa wakati wa kungusanya; kuandika `NULL` kwenye vigeu vya `NOT NULL` husababisha `22004`.
- `GET CURRENT DIAGNOSTICS` inachukua `ROW_COUNT` tu; `GET STACKED DIAGNOSTICS` inachukua vigeu vya exception na husababisha `0Z002` pale hakuna mtetea hai.
- `AND` / `OR` huzima tathmini mapema kulingana na mantiki ya thamani tatu za SQL, hivyo `false AND expr` hazitathmini `expr`.
- Kuingia kiungo hurejesha visanduku vilivyolainishwa; kiungo cha `DECLARE` ndani ya mzunguko huanza na vigeu tupu kila mara ya uondofanyaji.
- Lebo ya `END` lazima iendane na lebo ya kiungo au mzunguko wake; viungo vilivyo ndani lazima viishe kwa alama ya nusu-saka.
- Kifungu cha `RETURNS SETOF record` chenye vigeu vya `OUT` hurudisha mizunguko kupitia `RETURN NEXT;`; kifungu cha scalar chenye vigeu vya `OUT` hurudisha mzunguko wa chuja pale uendeshaji unapofika mwishoni.

## Muundo

`PlSqlHost` ni sifa ya `!Send` isiyo na gharama; wastali huipeleka kupitia usambazaji wa kimahali ndani ya kiini kimoja. Mtafsiri humpa mwenyezi maandishi ya SQL na vigeu tu, na vitambulisho vya vifungu na mabadiliko ya aina katika vitambishi vinapelekwa pia kwenye mwenyezi, hivyo tabaka hii haihukumu kwenye rejista au I/O ya aina.

`LoweredRoutine` ni sehemu ya kuingilia iliyo imefyonzwa baada ya kutolewa matokeo ya kukusanya kwenye `anydb_sql_vm`: huhifadhi jina la kifungu na kiungo cha kuingilia cha mashine ya kimaandishi ya pamoja, na `run` hufanya kazi kwenye kiini cha wastali kwa mantiki ya vitambishi vya PostgreSQL. Uwakilishi wa mchakato wa kukusanya unaweza kuendelea kubadilika, huku wastali hutegemea kufungu hii moja tu.

Kina cha eneo la kuhifadhi kwa `EXCEPTION` kinapatikana kupitia `PlSqlHost::savepoint_depth`; wakati kina ni zaidi ya sifuri, `TableStore` hucheza `kv_flush` ya kiwimbi ili kuepesha vifungo vilivyo tayari kuhifadhi kushindwa kutolewa mahali.

Hifadhi ya vifungu imepangiwa kwa OID au jengo la maandishi ya chanzo na huendelea orodha ya LRU kupitia msururu ulioshikiliwa; utafutaji, kupandisha, na kutoa yote ni `O(1)`.
