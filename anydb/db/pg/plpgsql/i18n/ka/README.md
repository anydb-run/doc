# anydb_plpgsql

PostgreSQL 19-ის PL/pgSQL კომპილატორი, ინტერპრეტატორი და გამონაკლისთა ქვეტრანზაქციური ძრავა.

ის `CREATE FUNCTION`-ს, `CREATE PROCEDURE`-სა და ანონიმურ `DO` ბლოკებს ინდექსირებულ IR-ად აკომპილირებს და შესაბამის `hio` რეაქტორზე ასრულებს; ცვლადების სლოტები კომპილაციის ეტაპზე ნომრდება და რუნტაიმში პირდაპირ `Vec<OwnedDatum>`-ის ინდექსით კითხულობა, სახელების ძიების გარეშე.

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

  // თითო ბირთვზე ერთი ქეში; მოხვედრის შემთხვევაში უკვე კომპილირებული IR პირდაპირ ხელახლა გამოიყენება.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// რეალური აღმასრულებელი `prepare/execute`-ს TiKV-ის ტრანზაქციასა და კატალოგთან აკავშირებს.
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

## შესაძლებლობები

- პარამეტრები და დაბრუნება: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, სკალარული, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- კონტროლის ნაკადი: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, დინამიკური `EXECUTE ... USING`.
- გამონაკლისები: `EXCEPTION`-ის მქონე ბლოკში შესვლისას იმპლიციტური შენახვის წერტილი იწვევა; დაჭერის შემდეგ მხოლოდ ამ ბლოკში შესრულებული ჩაწერები და ახალი პესიმისტური ლოკები იბრუნდება, ლოკალური ცვლადები კი ინახება, ტრანზაქცია კვლავ ხელმისაწვდომი ხდება (არ გადადის `25P02`-ში) და `GET STACKED DIAGNOSTICS` შეივსება.
- ტრანზაქციის მართვა: მხოლოდ უმაღლესი დონის არაატომურ `CALL procedure()`-შია დაშვებული `COMMIT`/`ROLLBACK`; ექსპლიციტურ ტრანზაქციებში, ჩვეულებრივ ფუნქციებში, ტრიგერებში და `EXCEPTION` ბლოკებში `2D000` იბრუნება. `COMMIT`-ს შორის `FOR rec IN SELECT` კურსორი ციკლში შესვლის მომენტში უკვე მატერიალიზებულია.
- `LANGUAGE sql`-ის ინლაინ-ანალიზი: `InlineEligibility` ამოწმებს მუთვარებულობას, განმეორებით შეფასებას, `STRICT`-ის შესაბამისობას, `SECURITY DEFINER`-ს, ფუნქციის დონის `SET`-ებსა და რეკურსიული გამოძახებების ციკლებს.

## სემანტიკა

- `DECLARE ... CONSTANT`-ს აუცილებლად უნდა ჰქონდეს საწყისი მნიშვნელობა; მუდმივზე დანიშვნა კომპილაციის ეტაპზე უარდება; `NOT NULL` ცვლადზე `NULL`-ის ჩაწერისას `22004` იბრუნება.
- `GET CURRENT DIAGNOSTICS` მხოლოდ `ROW_COUNT`-ს იღებს; `GET STACKED DIAGNOSTICS` გამონაკლისის ველებს იღებს და აქტიური პროცესორის არარსებობისას `0Z002` იბრუნებს.
- `AND` / `OR` SQL-ის სამმნიშვნელოვანი ლოგიკის შესაბამისად ახორციელებს მოკლე შეფასებას, ამიტომ `false AND expr`-ის შემთხვევაში `expr` არ შეფასდება.
- ბლოკში შესვლისას ამ ბლოკში განცხადებული სლოტები აიწვენება; ციკლში არსებული `DECLARE` ბლოკი თითოეულ იტერაციაში ცარიელი ცვლადებით იწყება.
- `END`-ის ლეიბლი უნდა ემთხვეოდეს ბლოკის ან ციკლის ლეიბლს; ჩაშენებული ბლოკები აუცილებლად უნდა დასრულდეს წერტილ-მძიმით.
- `OUT` პარამეტრის მქონე `RETURNS SETOF record` ფუნქცია `RETURN NEXT;`-ით აბრუნებს სტრიქონებს; `OUT` პარამეტრის მქონე სკალარული ფუნქცია შესრულების დასრულებისას გამომავალ სტრიქონს აბრუნებს.

## დიზაინი

`PlSqlHost` არის ნულოვანი ღირებულების `!Send` ტრეიტი; მომხმარებელი მას ერთ ბირთვში სტატიკური დისპაჩით გადასცემს. ინტერპრეტატორი მასპინძელს მხოლოდ SQL ტექსტსა და პარამეტრებს აძლევს; გამოსახულებებში არსებული ფუნქციის გამოძახებები და ტიპების გარდაქმნებიც მასპინძლის მეშვეობით ხდება, ამიტომ აქ კატალოგსა და ტიპების I/O-ზე დამოკიდებულება არ არის.

`LoweredRoutine` არის კომპილაციის შედეგის `anydb_sql_vm`-მდე დაქვეითებული, გაყინული შესასვლელი: ის ინახავს პროცედურის სახელსა და საერთო ვირტუალური მანქანის შესასვლელ ბლოკს, ხოლო `run` PostgreSQL-ის გამოსახულებათა სემანტიკით ასრულებს მოწვევის ბირთვზე. კომპილაციის წარმოდგენა შემდგომში შეიძლება განვითარდეს, მომხმარებელი კი მხოლოდ ამ ხელმოწერაზეა დამოკიდებული.

`EXCEPTION`-ის შენახვის წერტილის სიღრმე `PlSqlHost::savepoint_depth`-ის მეშვეობით ხელმისაწვდომია; `TableStore` სიღრმის ნულზე მეტისას ოპტიმისტურ `kv_flush`-ს ანაზღაურებს, რათა თავიდან აიცილოს უკვე დისკზე გადაცემული გასაღებების ლოკალურად მოხსნის შეუძლებლობა.

ფუნქციების ქეში OID-ის ან წყაროს ტექსტის ჰეშით ინდექსირდება და LRU-ს ინვაზიური დაკავშირებული სიით მართავს; ძიება, აწევა და გამოცვლა ყველა `O(1)`-ია.
