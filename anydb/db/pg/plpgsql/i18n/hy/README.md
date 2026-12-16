# anydb_plpgsql

PostgreSQL 19-ի PL/pgSQL համակարգիչ, մեկնաբանիչ և բացառությունների ենթագործարքային ինժեները։

Զուգադիպումներում `CREATE FUNCTION`, `CREATE PROCEDURE` և անանուն `DO` բլոկները ինդեքսավորված IR-ի, որը կատարվում է տիրոն `hio` ռեակտորի վրա, իսկ փոփոխականների բջիջները զուգադիպումների ընթացքում համարագրվում են և իրական ժամանակում ուղղակի ինդեքսով ընթերցվում են `Vec<OwnedDatum>` միջոցով, առանց անվան փնտրտեսի։

## Օգտագործում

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

  // Ամեն մի միջուկի համար մեկ քեշ, հիտի դեպքում զուգադիպումված IR-ը ուղղակի վերաօգտագործվում է։
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ճշգրիտ կատարողը prepare/execute-ը միացնում է TiKV-ի թրանզակցիաներին և կատալոգին։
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

## Հնարավորություններ

- Պարամետրեր և վերադարձնումներ. `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, սկալյարներ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`։
- Վերահսկողության հոսք. `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, դինամիկ `EXECUTE ... USING`։
- Բացառություններ. Բլոկի մեջ `EXCEPTION`-ով մուտք անելը ավելացնում է անմիջական savepoint, ընդունումից հետո միայն այդ բլոկում կատարված գրումները և նոր պեսիմիստական արգելափակումները են վերադարձվում, թղթակայքային փոփոխականները պահպանվում են, թրանզակցիան մնում է օգտատեղանք (առանց մուտք անել `25P02` ավտոկոդում), և `GET STACKED DIAGNOSTICS`-ը լցվում է։
- Գործարկումների վերահսկողություն՝ միայն վերին մակարդակի ատոմական չլինող `CALL procedure()` թույլատրում է `COMMIT`/`ROLLBACK`. Ակտիվ գործարկումներում, սովորական ֆունկցիաներում, տրիգերներում և `EXCEPTION` բլոկներում վերադարձվում է `2D000`։ `FOR rec IN SELECT` քուրսոր, որը շրջանցում է `COMMIT`-ը, մատերիալացվում է ցիկլի սկզբում։
- `LANGUAGE sql` ինլայն վերլուծություն՝ `InlineEligibility`-ը ստուգում է անհաստատությունը, կրկնվող հաշվարկը, `STRICT` համապատասխանությունը, `SECURITY DEFINER`-ը, ֆունկցիայի մակարդակի `SET`-ը և ռեկուրսիվ կանչի ցիկլերը։

## Սեմանտիկա

- `DECLARE ... CONSTANT`-ը պետք է ունենա սկզբնական արժեք. ստանդարտին նշանակումը հերքվում է կոմպիլացիայի ժամանակ. `NOT NULL` փոփոխականին `NULL` գրելիս առաջանում է `22004`։
- `GET CURRENT DIAGNOSTICS`-ը ընդունում է միայն `ROW_COUNT`։ `GET STACKED DIAGNOSTICS`-ը ընդունում է արտառոցի դաշտեր և առաջացնում է `0Z002`, երբ ակտիվ հենդլեր չկա։
- `AND` / `OR` կարճվում են SQL-ի եռարժեք իրավամատեմատիկայով, ուստի `false AND expr`-ը չի հաշվարկում `expr`-ը։
- Բլոկ մտնելիս վերականգնվում են դրա կողմից հայտարարած բջիջները. ցիկլի ներսում `DECLARE` բլոկը յուրաքանչյուր կրկնությամբ սկսում է իրիկոն փոփոխականներով։
- `END` անվանումը պետք է համընկնի իր բլոկի կամ ցիկլի անվանման հետ. ներդրված բլոկները պետք է ավարտվեն կետ-ստորգծով։
- `RETURNS SETOF record` ֆունկցիան, ունեցած `OUT` պարամետրերով, տողերը վերադարձնում է `RETURN NEXT;` միջոցով. սկալյար ֆունկցիան, ունեցած `OUT` պարամետրերով, արդյունքի տողը վերադարձնում է, երբ կատարումը հասնում է վերջին։

## Դիզայն

`PlSqlHost`-ը զրոյական ավելցուկային ծախսի `!Send` տրայթ է. հաճախողները այն անցնում են ստատիկ դիսպաչով մեկ միտորի ներսում։ Ինտերպրետատորը միայն SQL տեքստն ու պարամետրերն է անցնում հոսթին. ֆունկցիաների կանչերն ու տիպերի փոխակերպումները արտահայտություններում նույնպես անցնում են հոսթի միջոցով, ուստի այս մակարդակը կախված չէ կատալոգներից կամ տիպերի I/O-ից։

`LoweredRoutine`-ը սառեցված մուտքային կետ է կոմպիլացված արդյունքի `anydb_sql_vm`-ում իջեցումից հետո. այն պահպանում է ֆունկցիայի անվանումն ու ընդհանուր վիրտուալ մեքենայի մուտքային բլոկը, իսկ `run`-ը կատարվում է հաճախող միտորի վրա PostgreSQL-ի արտահայտությունների սեմանտիկայով։ Կոմպիլացիայի ներկայացումը կարող է շարունակել զարգանալ, իսկ հաճախողները կախված են միայն այս մեկ սիգնատուրայից։

`EXCEPTION`-ի համար savepoint-ի խորությունը բաց է `PlSqlHost::savepoint_depth`-ի միջոցով. երբ խորությունը մեծ է զրոյից, `TableStore`-ը հետաձգում է օպտիմիստիկ `kv_flush`-ը՝ խուսափելու արդեն պահված բանալիները տեղական pop-ի համար անհնարին դարձնելուց։

Ֆունկցիաների կաշ-ը ինդեքսավորվում է OID-ով կամ աղբյուրային տեքստի hash-ով և պահպանում է LRU ցանկը մուտքագծված կապված ցանկի միջոցով. փնտրումները, առաջնահերթության բարձրացումները և դուրսբերումները բոլորը `O(1)` են։
