# anydb_plpgsql

PostgreSQL 19-ի PL/pgSQL կոմպիլյատորը, մեկնաբանիչը և բացառությունների ենթատրանզակցիայի շարժիչը։

Այն `CREATE FUNCTION`, `CREATE PROCEDURE` և անանուն `DO` բլոկները կոմպիլյացնում է ինդեքսավորված միջանկյալ ներկայացման (IR), որը գործարկվում է համապատասխան `hio` ռեակտորում։ Փոփոխականների խաղահրապարակները կոմպիլյացիայի ժամանակ համարակալվում են, իսկ գործարկման ժամանակ դրանք ուղղակի կարդվում են ինդեքսով՝ `Vec<OwnedDatum>`-ի միջոցով, առանց անվանումների որոնման։

## Կիրառում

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

  // Յուրաքանչյուր միջուկի համար՝ մեկ կաշառք․ համընկնման դեպքում անմիջապես վերօգտագործվում է արդեն կոմպիլյացված IR-ը։
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Իրական կատարողը prepare/execute գործողությունները կապում է TiKV-ի տրանզակցիաների և կատալոգի հետ։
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

## Գործառույթային հնարավորություններ

- Պարամետրեր և վերադարձի արժեքներ՝ `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, սկալյարներ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`։
- Վերահսկողության հոսք. `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, դինամիկ `EXECUTE ... USING`։
- Բացառությունների մշակում․ `EXCEPTION` պարունակող բլոկ մտնելիս հրապարակվում է ինքնաբերական պահպանման կետ։ Բացառությունը բռնելուց հետո ռոլբաք արվում է միայն այդ բլոկում կատարված գրումների և նոր պեսսիմիստական կողպեքների համար․ տեղային փոփոխականները պահպանվում են, իսկ տրանզակցիան մնում է հասանելի (չի անցնում `25P02` վիճակի) և լրացվում է `GET STACKED DIAGNOSTICS`-ով։
- Տրանզակցիաների կառավարում․ միայն բարձրագույն մակարդակի ոչ ատոմային `CALL procedure()`-ն է թույլատրում `COMMIT`/`ROLLBACK`։ Ակտիվ տրանզակցիաները, սովորական ֆունկցիաները, խթանիչները և `EXCEPTION` բլոկները վերադարձնում են `2D000`։ `COMMIT`-ից անցնող `FOR rec IN SELECT` կուրսորը ցիկլի սկզբում մատերիալացվում է։
- `LANGUAGE sql` ներգծային վերլուծություն․ `InlineEligibility`-ը ստուգում է փոփոխականությունը, կրկնակի հաշվարկը, `STRICT` համապատասխանությունը, `SECURITY DEFINER`-ը, ֆունկցիայի մակարդակի `SET`-ը և ռեկուրսիվ կանչերի ցիկլերը։

## Սեմանտիկա

- `DECLARE ... CONSTANT`-ը պետք է ունենա սկզբնական արժեք․ հաստատուններին արժեք վերագրելը կոմպիլյացիայի ժամանակ մերժվում է, իսկ `NOT NULL` փոփոխականին `NULL` գրելը հարուցում է `22004`։
- `GET CURRENT DIAGNOSTICS`-ն ընդունում է միայն `ROW_COUNT`․ `GET STACKED DIAGNOSTICS`-ն ընդունում է բացառության դաշտեր և, եթե ակտիվ պրոցեսոր չկա, հարուցում է `0Z002`։
- `AND` / `OR`-ը հետևում են SQL-ի եռարժեք տրամաբանությանը և կիրառում կարճացված հաշվարկ, ուստի `false AND expr`-ը չի հաշվարկում `expr`-ը։
- Բլոկ մտնելիս վերագրվում են դրա հայտարարած փոփոխականների խաղահրապարակները․ ցիկլի ներսում գտնվող `DECLARE` բլոկի փոփոխականները յուրաքանչյուր իտերացիայի սկզբին դատարկ են։
- `END` պիտակը պետք է համընկնի իր բլոկի կամ ցիկլի պիտակի հետ․ ներդրված բլոկները պետք է ավարտվեն կետադրությամբ։
- `OUT` պարամետրերով `RETURNS SETOF record` ֆունկցիան շարքերը վերադարձնում է `RETURN NEXT;`-ի միջոցով, իսկ `OUT` պարամետրերով սկալյար ֆունկցիան գործառնման ավարտին վերադարձնում է ելքային շարքը։

## Դիզայն

`PlSqlHost`-ը զրոյական ծախսերով `!Send` trait է․ կանչող կողմը այն փոխանցում է մեկ միջուկի ներսում՝ ստատիկ դիսպաչման միջոցով։ Մեկնաբանիչը հյուրընկալին փոխանցում է միայն SQL տեքստն ու պարամետրերը, իսկ արտահայտություններում ֆունկցիաների կանչերն ու տիպային փոխակերպումները նույնպես կատարվում են հյուրընկալի միջոցով, ուստի այս շերտը կախված չէ կատալոգից կամ տիպային մուտք/ելքից։

`LoweredRoutine`-ը կոմպիլյացիայի արդյունքը `anydb_sql_vm`-ի մակարդակի հասցնելուց հետո ստացվող սառեցված մուտքային կետն է․ այն պահում է ռուտինայի անվանումը և համատեղ վիրտուալ մեքենայի մուտքային բլոկը, իսկ `run`-ը կանչող միջուկում կատարվում է PostgreSQL-ի արտահայտությունների սեմանտիկայով։ Կոմպիլյացված ներկայացումը կարող է շարունակել զարգանալ, մինչդեռ կանչող կողմը կախված է միայն այս մեկ ստորագրությունից։

`EXCEPTION`-ի պահպանման կետերի խորությունը բացահայտվում է `PlSqlHost::savepoint_depth`-ի միջոցով․ երբ խորությունը մեծ է զրոյից, `TableStore`-ը հետաձգում է լիբերալ `kv_flush`-ը՝ խուսափելու այն իրավիճակից, երբ արդեն մշտապես պահված բանալիները չեն կարող տեղային կերպով հեռացվել։

Ֆունկցիաների կաշառքը ինդեքսավորված է ըստ OID-ի կամ սկզբնաղբյուրի տեքստի հեշի, և LRU ցանկը պահպանվում է ներխուժող կապակցված ցանկով․ որոնումը, բարձրացումը և դուրսմղումը բոլորն ունեն `O(1)` բարդություն։
