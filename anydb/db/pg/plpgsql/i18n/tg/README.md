# anydb_plpgsql

Компилятор, интерпретатор ва механизм зеромӯзаҳои хатои PL/pgSQL дар PostgreSQL 19.

Он `CREATE FUNCTION`, `CREATE PROCEDURE` ва блокҳои анонимии `DO`-ро ба намоишги миёнаи индекскуншуда (IR) компилятсия мекунад, ки дар реактори `hio`-и мансуб иҷро мешавад; ҷойҳои тағйирёбанда ҳангоми компилятсия рақамгузорӣ шуда, дар вақти иҷро тавассути `Vec<OwnedDatum>` мустақиман аз рӯйи индекс хонда мешаванд ва ба ҷустуҷӯи ном ниёз надоранд.

## Тарзи истифода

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

  // Барои ҳар меҳвар як кэш; ҳангоми тасодуф мустақиман IR-и компилятсияшуда аз нав истифода мешавад.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Иҷрокунандаи воқеӣ `prepare/execute`-ро ба транзаксияҳо ва каталоги TiKV пайваст мекунад.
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

## Хусусиятҳо

- Параметрҳо ва қиматҳои баргардондашуда: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, скалярҳо, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Идоракунии ҷараён: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, динамикии `EXECUTE ... USING`.
- Идоракунии хатоҳо: ҳангоми ворид шудан ба блоки дорои `EXCEPTION` нуқтаи нигоҳдории ноаён илова мешавад; пас аз гирифтани хато танҳо амалҳои навишт ва қулфҳои пессимистикии нав, ки дар дохили ҳамин блок иҷро шудаанд, бармегардонда мешаванд. Тағйирёбандаҳои маҳаллӣ нигоҳ дошта мешаванд, транзаксия дастрас мемонад (ба ҳолати `25P02` намегузарад) ва `GET STACKED DIAGNOSTICS` пур карда мешавад.
- Идоракунии транзаксияҳо: танҳо `CALL procedure()`-и сатҳи болоии ғайриатомӣ `COMMIT`/`ROLLBACK`-ро иҷозат медиҳад; транзаксияҳои ошкор, функсияҳои одӣ, триггерҳо ва блокҳои `EXCEPTION` ҳама `2D000`-ро бармегардонанд. Курсори `FOR rec IN SELECT`, ки аз `COMMIT` мегузарад, дар оғои ҳар такрор мавҷудият меёбад.
- Таҳлили дохилии `LANGUAGE sql`: `InlineEligibility` тағйирпазирӣ, арзёбии такрорӣ, мутобиқати `STRICT`, `SECURITY DEFINER`, `SET`-и сатҳи функсия ва ҳалқаи такрори функсияро санҷида мебинад.

## Маъношиносӣ

- `DECLARE ... CONSTANT` ҳатман бояд қимати ибтидоӣ дошта бошад; тағйир додани қимати константа ҳангоми компилятсия рад карда мешавад; навиштани `NULL` ба тағйирёбандаи `NOT NULL` хатои `22004`-ро ба вуҷуд меорад.
- `GET CURRENT DIAGNOSTICS` танҳо `ROW_COUNT`-ро қабул мекунад; `GET STACKED DIAGNOSTICS` майдонҳои хаторо қабул мекунад ва ҳангоми набудани коркардгари фаъол хатои `0Z002`-ро меандозад.
- `AND` / `OR` мутобиқи мантиқи сеқиматии SQL арзёбии кӯтоҳро иҷро мекунанд, аз ин рӯ `false AND expr` арзиши `expr`-ро ҳисоб намекунад.
- Ҳангоми ворид шудан ба блок ҷойҳои тағйирёбандаҳои эълоншудаи он сифр карда мешаванд; тағйирёбандаҳои блоки `DECLARE` дар дохили ҳалқа дар оғои ҳар такрор холӣ мебошанд.
- Тегги `END` бояд бо теги блоки ҳомили худ ё ҳалқа мувофиқат кунад; блокҳои ҷойгиршуда бояд бо нуқта-вергул анҷом ёбанд.
- Функсияи `RETURNS SETOF record` бо параметрҳои `OUT` тавассути `RETURN NEXT;` сатрҳоро бармегардонад; функсияи скалярии дорои параметрҳои `OUT` пас аз расидани иҷро ба охир сатри баромадро бармегардонад.

## Лойиа

`PlSqlHost` як trait-и бе хароҷоти `!Send` мебошад; тарафи талабкунанда онро дар дохили як меҳвар тавассути тақсимоти статикӣ интиқол медиҳад. Интерпретатор ба мизбон танҳо матни SQL ва параметрҳоро мефиристад; вохӯриҳои функсияҳо ва табдилоти навъҳо дар ифодаҳо низ тавассути мизбон анҷом дода мешаванд, бинобар ин ин қабат ба каталог ё вуруду баромади навъҳо вобаста нест.

`LoweredRoutine` нуқтаи воридшавии яхкардашудаест, ки пас аз коҳиш додани натиҷаи компилятсия то `anydb_sql_vm` ба вуҷуд меояд: он номи рутин ва блоки воридшавии виртуалӣ-и муштаракро нигоҳ медорад ва `run` дар меҳвари талабкунанда бо семантикаи ифодаҳои PostgreSQL иҷро мешавад. Намояндагии компилятсия метавонад минбаъда такмил дода шавад, дар ҳоле ки тарафи талабкунанда танҳо ба ҳамин имзои ягона такя мекунад.

Қуллаи нуқтаҳои нигоҳдории `EXCEPTION` тавассути `PlSqlHost::savepoint_depth` ошкор карда мешавад; ҳангоми аз сифр зиёд будани қулла, `TableStore` `kv_flush`-и оптимистикиро ба таъхир мегузорад, то калидҳои аллакай ба таври доимӣ сабтшуда дар сатҳи маҳаллӣ хориҷ карда натавонанд.

Кэши функсияҳо бо OID ё хэши матни манбаъ индекскунӣ шуда, тавассути занҷири пайвастшавии дахлдор рӯйхати LRU-ро нигоҳ медоранд; ҷустуҷӯ, боло бурдан ва хориҷ кардан ҳама дар вақти `O(1)` анҷом меёбанд.
