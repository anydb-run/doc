# anydb_plpgsql

PostgreSQL 19-ის PL/pgSQL-ის კომპილატორი, ინტერპრეტატორი და გამონაკლისების ქვეტრანზაქციური ძრავა.

იგი `CREATE FUNCTION`-ს, `CREATE PROCEDURE`-სა და ანონიმურ `DO` ბლოკებს ინდექსირებულ შუალედურ წარმოდგენად (IR) აკომპილირებს; ეს IR მის მიკუთვნებულ `hio` რეაქტორზე სრულდება; ცვლადების უჯრედები კომპილაციის დროს ნომერდება, შესრულების დროს კი პირდაპირ ინდექსით კითხულება `Vec<OwnedDatum>`-ში, სახელების ძიების გარეშე.

## გამოყენება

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

  // თითოეულ ბირთვზე ერთი ქეში; დარტყმისას პირდაპირ იხმარება უკვე კომპილირებული IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// რეალური აღმასრულებელი prepare/execute-ს TiKV-ის ტრანზაქციებზე და კატალოგზე ამაკავშირებს.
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

## ფუნქციური შესაძლებლობები

- პარამეტრები და დაბრუნების მნიშვნელობები: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, სკალარები, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- კონტროლის ნაკადი: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, დინამიკური `EXECUTE ... USING`.
- გამონაკლისების დამუშავება: `EXCEPTION`-ის მქონე ბლოკში შესვლისას იწერება ფარული შენახვის წერტილი; დაჭერის შემდეგ უკუიქცევა მხოლოდ ამ ბლოკში შესრულებული ჩაწერები და ახალი პესიმისტური ლოკები, ლოკალური ცვლადები ინარჩუნდება, ტრანზაქცია კი მისაღებად რჩება (მდგომარეობაში `25P02` არ გადადის) და ივსება `GET STACKED DIAGNOSTICS`.
- ტრანზაქციების მართვა: მხოლოდ უმაღლესი დონის არაატომური `CALL procedure()` ავთორიზებს `COMMIT`/`ROLLBACK`; ექსპლიციტური ტრანზაქციები, ჩვეულებრივი ფუნქციები, ტრიგერები და `EXCEPTION` ბლოკები ყველა `2D000`-ს აბრუნებენ. `COMMIT`-ს მცვეთ `FOR rec IN SELECT` კურსორი ციკლის დასაწყისში მატერიალდება.
- `LANGUAGE sql`-ის ინლაინ-ანალიზი: `InlineEligibility` შეამოწმებს ვოლატილობას, განმეორებით გამოთვლას, `STRICT`-თან შესაბამისობას, `SECURITY DEFINER`-ს, ფუნქციის დონის `SET`-ებსა და რეკურსიული გამოძახებების რგოლებს.

## სემანტიკა

- `DECLARE ... CONSTANT`-ს აუცილებლად უნდა ჰქონდეს საწყისი მნიშვნელობა; მუდმივებზე დაკისრება კომპილაციის დროს უარდება; `NOT NULL` ცვლადზე `NULL`-ის ჩაწერა `22004`-ს იწვევს.
- `GET CURRENT DIAGNOSTICS` მხოლოდ `ROW_COUNT`-ს იღებს; `GET STACKED DIAGNOSTICS` იღებს გამონაკლისის ველებს და, როცა აქტიური დამუშავებული არ არსებობს, `0Z002`-ს აგდებს.
- `AND` / `OR` SQL-ის სამნიშვნელოვან ლოგიკაში მოკლეგზიან შეფასებას ასრულებს, ამიტომ `false AND expr` `expr`-ს არ აფასებს.
- ბლოკში შესვლისას მისი განცხადებული ცვლადების უჯრედები ნულდება; ციკლში მყოფი `DECLARE` ბლოკში ცვლადები თითოეული იტერაციის დასაწყისში ცარიელია.
- `END`-ის ლეიბლი უნდა ემთხვეოდეს მისი ბლოკის ან ციკლის ლეიბლს; ჩაშენებული ბლოკები სემიკოლონით უნდა დასრულდეს.
- `OUT` პარამეტრის მქონე `RETURNS SETOF record` ფუნქცია `RETURN NEXT;`-ით სტრიქონებს აბრუნებს; `OUT` პარამეტრის მქონე სკალარული ფუნქცია შესრულების დასასრულს გამომავალ სტრიქონს აბრუნებს.

## დიზაინი

`PlSqlHost` ნულოვანი ღირებულების `!Send` ტრეიტია; მომხმარებელი მას ერთი ბირთვის ფარგულში სტატიკური დისპაჩით გადასცემს. ინტერპრეტატორი ჰოსტს მხოლოდ SQL-ის ტექსტსა და პარამეტრებს უგზავნის; გამოსახულებებში არსებული ფუნქციების გამოძახებები და ტიპების გარდაქმნებიც ჰოსტის მეშვეობით სრულდება, ამიტომ ეს ფენა არ არის დამოკიდებული კატალოგზე ან ტიპების I/O-ზე.

`LoweredRoutine` კომპილაციის შედეგის `anydb_sql_vm`-ზე დაქვეითების შემდეგ მიღებული გაყინული შესასვლელი წერტილია: ის ინახავს პროცედურის სახელსა და საერთო ვირტუალური მანქანის შესასვლელ ბლოკს; `run` მომხმარებლის ბირთვზე PostgreSQL-ის გამოსახულებათა სემანტიკით სრულდება. კომპილაციური წარმოდგენა შემდგარშიც შეიძლება განვითარდეს, ხოლო მომხმარებელი მხოლოდ ამ ერთ ხელმოწერაზეა დამოკიდებული.

`EXCEPTION`-ის შენახვის წერტილის სიღრმე `PlSqlHost::savepoint_depth`-ით ხელმისაწვდომია; როცა სიღრმე ნულზე მეტია, `TableStore` აგვიანებს ოპტიმისტურ `kv_flush`-ს, რათა უკვე დასტურებული გასაღებები ლოკალურად ამოღებულად არ დარჩეს.

ფუნქციების ქეში ინდექსირებულია OID-ით ან წყაროს ტექსტის ჰეშით და ინვაზიური დაკავშირებული სიით ინარჩუნებს LRU სიას; ძიება, აწევა და გამოყოფა ყველა `O(1)`-ია.
