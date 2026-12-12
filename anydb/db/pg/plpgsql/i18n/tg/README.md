# anydb_plpgsql

Компилятор, интерпретатор ва механизми зеромӯзаҳои хатои PL/pgSQL дар PostgreSQL 19.

Он `CREATE FUNCTION`, `CREATE PROCEDURE` ва блокҳои анонимии `DO`-ро ба IR-и индекскундашуда табдил медиҳад ва дар реактори `hio`-и мансуб иҷро мекунад; ҷойҳои тағйирёбанда дар давраи компилятсия рақамгузорӣ шуда, ҳангоми иҷро мустақиман бо индекси `Vec<OwnedDatum>` хонда мешаванд ва ҷустуҷӯи ном анҷом дода намешавад.

## Истифода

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

  // Барои ҳар як ядро як кэш; пас аз бахӯрдан IR-и аллакай компилятсияшуда мустақиман дубора истифода мешавад.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Иҷрокунандаи воқеӣ `prepare/execute`-ро ба транзаксия ва каталоги TiKV пайваст мекунад.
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

## Имкониятҳо

- Параметрҳо ва қиматҳои баргардондашуда: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, қиматҳои скалярӣ, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Роҳи идоракунӣ: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING`-и динамикӣ.
- Хатоҳо: ҳангоми ворид шудан ба блоки дорои `EXCEPTION` нуқтаи нигоҳдории ноаён ба тӯда гузошта мешавад; пас аз гирифтани хато танҳо навиштаҳо ва қулфҳои навтари пешгиронаи ҳамин блок бармегардонда мешаванд, тағйирёбандаҳои маҳаллӣ нигоҳ дошта мешаванд ва транзаксия барқароршаванда мемонад (ба `25P02` намегузарад), инчунин `GET STACKED DIAGNOSTICS` пур карда мешавад.
- Идоракунии транзаксия: танҳо `CALL procedure()`-и ғайриатомӣ дар сатҳи болоӣ иҷозаи `COMMIT`/`ROLLBACK`-ро медиҳад; транзаксияҳои ошкор, функсияҳои одӣ, триггерҳо ва баргаштан дар дохили блоки `EXCEPTION` `2D000`-ро бармегардонанд. Курсори `FOR rec IN SELECT`, ки аз `COMMIT` мегузарад, ҳангоми ворид шудан ба ҳалқа аллакай материализатсия шудааст.
- Таҳлили дохилии `LANGUAGE sql`: `InlineEligibility` тағйирпазирӣ, арзёбии такрорӣ, мувофиқати `STRICT`, `SECURITY DEFINER`, `SET`-и сатҳи функсия ва ҳалқаи баргардондаҳои рекурсивиро санҷида мекунад.

## Семантика

- `DECLARE ... CONSTANT` бояд арзиши ибтидоӣ дошта бошад; таъини арзиш ба константа дар давраи компилатсия рад карда мешавад; навиштани `NULL` ба тағйирёбандаи `NOT NULL` хатои `22004`-ро нишон медиҳад.
- `GET CURRENT DIAGNOSTICS` танҳо `ROW_COUNT`-ро қабул мекунад; `GET STACKED DIAGNOSTICS` майдонҳои истисноро қабул мекунад ва ҳангоми набудани протсессори фаъол хатои `0Z002`-ро нишон медиҳад.
- `AND` / `OR` мувофиқи мантиқи сеарзишии SQL кӯтоҳкунанда амал мекунанд, бинобар ин `false AND expr` арзиши `expr`-ро ҳисоб намекунад.
- Ҳангоми ворид шудан ба блок слотҳои дар он блок эълоншуда сифр карда мешаванд; блоки `DECLARE` дар дохили ҳалқа дар ҳар такрор аз тағйирёбандаҳои холӣ оғоз мекунад.
- Тегги `END` бояд бо тегги блок ё ҳалқа мувофиқ бошад; блокҳои ҷойгиршуда бояд бо нуқта-вергул анҷом ёбанд.
- Функсияи `RETURNS SETOF record` бо параметрҳои `OUT` бо `RETURN NEXT;` сатрҳоро бармегардонад; функсияи скалярии дорои параметрҳои `OUT` ҳангоми расидан ба охири иҷро сатри баромадаро бармегардонад.

## Тарҳрезӣ

`PlSqlHost` як trait-и `!Send`-и бе хароҷот аст; тарафи талабкунанда онро дар дохили як ядро тавассути тақсимоти статикӣ интиқол медиҳад. Тафсиркунанда ба мизбон танҳо матни SQL ва параметрҳоро медиҳад;

`LoweredRoutine` нуқтаи яхбастаи дохилшавӣ аст, ки маҳсулоти компилатсияро ба `anydb_sql_vm` коҳиш медиҳад: он номи рутин ва блоки дохилии виртуалмашинаи муштаракро нигоҳ медорад, `run` бо семантикаи ифодаҳои PostgreSQL дар ядрои даъват иҷро мешавад. Намоиши компилатсия метавонад минбаъда инкишоф ёбад ва тарафи даъваткунанда танҳо ба ҳамин имзо такя мекунад.

чуқурии нуқтаҳои захиракунии `EXCEPTION` тавассути `PlSqlHost::savepoint_depth` ошкор карда мешавад; `TableStore` ҳангоми чуқурии беш аз сифр `kv_flush`-и оптимистиро ба таъхир мегузорад, барои пешгирии ҳолате, ки дар он калидҳои ба диски навишташуда маҳаллан хориҷ карда намешаванд.

Кэши функсияҳо бо OID ё хэши матни манбаъ индексбандӣ шуда, барои нигоҳ доштани LRU аз занҷири дахлнок истифода мебарад; ҷустуҷӯ, боло бурдан ва хориҷ кардан ҳама `O(1)` мебошанд.
