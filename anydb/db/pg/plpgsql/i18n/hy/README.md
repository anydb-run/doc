# anydb_plpgsql

PostgreSQL 19-ի PL/pgSQL կոմպիլյատորը, մեկնաբանիչը և բացառությունների ենթատրանզակցիայի շարժիչը։

Այն `CREATE FUNCTION`, `CREATE PROCEDURE` և անանուն `DO` բլոկները կոմպիլյացնում է ինդեքսավորված IR-ի, իսկ կատարում դրանք համապատասխան `hio` ռեակտորի վրա․ փոփոխականների խաղացքները համարակալվում են կոմպիլյացիայի ժամանակ, իսկ կատարման ժամանակ կարդվում են անմիջապես `Vec<OwnedDatum>`-ի ինդեքսներով՝ առանց անունների որոնման։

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

  // Յուրաքանչյուր միջուկի համար՝ մեկ քեշ․ համընկնելիս անմիջապես վերօգտագործվում է արդեն կոմպիլյացված IR-ը։
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Իրական կատարիչը prepare/execute գործողությունները կապում է TiKV-ի տրանզակցիաների և կատալոգի հետ։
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

- Պարամետրեր և վերադարձեր՝ `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, սկալյարներ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`։
- Կառավարման հոսք՝ `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, դինամիկ `EXECUTE ... USING`։
- Բացառություններ․ `EXCEPTION` պարունակող բլոկ մտնելիս ինքնաբերաբար պահպանվում է պահպանման կետ․ բացառությունը բռնելուց հետո ռոլբաք արվում է միայն այդ բլոկում կատարված գրումների և նոր պեսսիմիստիկ կողպեքների համար, տեղային փոփոխականները պահպանվում են, տրանզակցիան կարող է շարունակվել (չի անցնում `25P02` վիճակի), և լրացվում է `GET STACKED DIAGNOSTICS`-ը։
- Տրանզակցիաների կառավարում․ միայն բարձրագույն մակարդակի ոչ ատոմային `CALL procedure()`-ն թույլատրում է `COMMIT`/`ROLLBACK`․ ակնհայտ տրանզակցիաներում, սովորական ֆունկցիաներում, թրիգերներում և `EXCEPTION` բլոկների ներսում վերադարձվում է `2D000`։ `COMMIT`-երի միջև գոյություն ունեցող `FOR rec IN SELECT` կուրսորը ցիկլ մտնելիս արդեն մատերիալացված է լինում։
- `LANGUAGE sql` ներգծային վերլուծություն․ `InlineEligibility`-ը ստուգում է փոփոխականությունը, կրկնակի հաշվարկումը, `STRICT` համապատասխանությունը, `SECURITY DEFINER`-ը, ֆունկցիայի մակարդակի `SET`-երը և ռեկուրսիվ կանչերի ցիկլերը։

## Իմաստաբանություն

- `DECLARE ... CONSTANT`-ը պետք է ունենա սկզբնական արժեք․ հաստատուններին արժեք վերագրելը մերժվում է կոմպիլյացիայի ժամանակ․ `NOT NULL` փոփոխականին `NULL` գրելիս հաղորդվում է `22004` սխալը։
- `GET CURRENT DIAGNOSTICS`-ը ընդունում է միայն `ROW_COUNT`․ `GET STACKED DIAGNOSTICS`-ը ընդունում է բացառության դաշտեր, իսկ գործող պրոցեսորի բացակայության դեպքում հաղորդում է `0Z002` սխալը։
- `AND` / `OR`-ը կրճատվում են SQL-ի եռարժեք տրամաբանության համաձայն, ուստի `false AND expr`-ի դեպքում `expr`-ը չի հաշվարկվում։
- Բլոկ մտնելիս վերագրվում են այդ բլոկում հայտարարված խաղացքները, իսկ ցիկլի ներսում գտնվող `DECLARE` բլոկը յուրաքանչյուր կրկնապատկման ժամանակ սկսվում է դատարկ փոփոխականների հավաքածուից։
- `END` պիտակը պետք է համընկնի բլոկի կամ ցիկլի պիտակի հետ, իսկ ներդրված բլոկները պետք է ավարտվեն կետաբաձիով։
- `OUT` պարամետրերով `RETURNS SETOF record` ֆունկցիաները տողերը վերադարձնում են `RETURN NEXT;`-ի միջոցով․ `OUT` պարամետրերով սկալյար ֆունկցիաները կատարման ավարտին վերադարձնում են ելքի տողը։

## Դիզայն

`PlSqlHost`-ը զրոյական ծախսերով `!Send` trait է․ կանչող կողմը այն փոխանցում է ստատիկ դիսպեչերմամբ՝ մեկ միջուկի ներսում։ Մեկնաբանիչը հյուրընկալողին փոխանցում է միայն SQL տեքստն ու պարամետրերը, իսկ արտահայտություններում ֆունկցիաների կանչերն ու տիպային փոխակերպումները նույնպես կատարվում են հյուրընկալողի միջոցով, ուստի այստեղ կախվածություն կատալոգից և տիպերի I/O-ից չկա։

`LoweredRoutine`-ը կոմպիլյացիայի արդյունքից `anydb_sql_vm`-ի սառեցված մուտքի նվազեցումն է․ այն պահպանում է ռուտինի անունը և համատեղ վիրտուալ մեքենայի մուտքային բլոկը, իսկ `run`-ը կատարում է այն կանչող միջուկում՝ PostgreSQL-ի արտահայտությունների իմաստաբանությամբ։ Կոմպիլյացիոն ներկայացումը կարող է շարունակ զարգանալ, իսկ կանչող կողմը կախված է միայն այս մեկ ստորագրությունից։

`EXCEPTION`-ի պահպանման կետերի խորությունը բացահայտվում է `PlSqlHost::savepoint_depth`-ի միջոցով․ երբ խորությունը զրոյից մեծ է, `TableStore`-ը հետաձգում է օպտիմիստիկ `kv_flush`-ը՝ խուսափելու այն իրավիճակից, երբ արդեն սկավառակին գրված բանալիները չեն կարող տեղային կերպով հեռացվել։

Ֆունկցիաների քեշը ինդեքսավորված է OID-ով կամ սկզբնական տեքստի հեշով, LRU-ն պահպանվում է ներխուժող ցանցով, որոնումը, բարձրացումը և դուրսմղումը բոլորն ունեն `O(1)` բարդություն։
