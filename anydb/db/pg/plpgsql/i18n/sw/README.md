# anydb_plpgsql

Mkadirishaji, mfafanuzi, na injini ya sub-transaksi za hitilafu ya PL/pgSQL katika PostgreSQL 19.

Hukadirisha `CREATE FUNCTION`, `CREATE PROCEDURE`, na sehemu zisizo na jina za `DO` kuwa IR yenye fahirisi, kisha kuitendesha kwenye reaktari ya `hio` inayohusika; nafasi za vigezo hupewa nambari wakati wa ukadirishaji, na wakati wa utekelezaji huzipata moja kwa moja kwa fahirisi ya `Vec<OwnedDatum>`, bila kutafuta majina.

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

  // Kila kiini lina kachio chake; baada ya kukutwa, IR iliyokadirishwa tayari hutumiwa tena moja kwa moja.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Kitekelezaji halisi hufunga prepare/execute kwenye transaksi na katalogi ya TiKV.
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

- Vigezo na maudhui yaliyorudishwa: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, vigezo vya msingi, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Mtiririko wa udhibiti: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, na `EXECUTE ... USING` ya kidinamiki.
- Hitilafu: Sehemu yenye `EXCEPTION` inapovuliwa, pointi ya uhifadhi ya kimficho huingizwa; baada ya kuzuiwa, ni maandishi ya sehemu hiyo na mifungo mipya ya hofu tu ndiyo yaliyopinduliwa, huku vigezo vya ndani vikihifadhiwa na transaksi ikirudi kuwa inayotumika (bila kuingia katika `25P02`), na `GET STACKED DIAGNOSTICS` hujazwa.
- Udhibiti wa transaksi: Ni `CALL procedure()` ya kiwango cha juu isiyo ya atomiki pekee inayoruhusiwa kutekeleza `COMMIT`/`ROLLBACK`; ndani ya transaksi dhahiri, vitendaji vya kawaida, vitendaji vya kichochezi na sehemu za `EXCEPTION`, kurudishwa kunatoa `2D000`. Kwenye `FOR rec IN SELECT` inayovuka `COMMIT`, kura hujengwa kama data kabla ya kuingia katika mzunguko.
- Uchanganuzi wa ndani wa `LANGUAGE sql`: `InlineEligibility` huchunguza ubadilika, ukadiriaji tena, ulinganishaji wa `STRICT`, `SECURITY DEFINER`, `SET` ya kiwango cha kitendaji na mizunguko ya wito wa kujirudia.

## Maana

- `DECLARE ... CONSTANT` lazima iwe na thamani ya awali; kutoa thamani kwa konstanti hukataliwa wakati wa ukadirishaji; kuandika `NULL` katika kigezo cha `NOT NULL` kunatoa `22004`.
- `GET CURRENT DIAGNOSTICS` hukubali `ROW_COUNT` pekee; `GET STACKED DIAGNOSTICS` hukubali viwanja vya hitilafu, na inapokuwa hak
- `AND` / `OR` hufuata mantiki ya thamani tatu ya SQL kwa kukata tawi mapema; hivyo `false AND expr` haikadirii `expr`.
- Unaposhirikiana ndani ya bloku, nafasi zilizotangazwa ndani ya bloku hiyo hurejeshwa; bloku ya `DECLARE` iliyo ndani ya mzunguko huanza na vigezo vilivyo tupu kila mzunguko.
- Lebo ya `END` lazima iwe sawa na lebo ya bloku au mzunguko; bloku zilizofungwa ndani lazima zimalizwe kwa semikolon.
- Funsheni ya `RETURNS SETOF record` yenye vigezo vya `OUT` hurejesha safu kwa kutumia `RETURN NEXT;`; funsheni ya skali yenye vigezo vya `OUT` hurejesha safu ya tokeo inapofika mwishoni mwa utekelezaji.

## Ubunifu

`PlSqlHost` ni trait ya `!Send` iliyo bila gharama; upande unaoita huipitisha kwa usambazaji thabiti ndani ya kiini kimoja. Mchambizi huupa mwenyeji maandishi ya SQL na vigezo pekee; hata miito ya funsheni na mageuzi ya aina katika vielmo hupitia mwenyeji, hivyo hapa haitegemei katalogi wala I/O ya aina.

`LoweredRoutine` ni mlango uliosindikwa wa matokeo ya utengenezaji kupunguzwa hadi `anydb_sql_vm`: huhifadhi jina la rutini na bloku ya kuingilia ya mashine bandia inayoshirikiwa, na `run` huitekeleza kwenye kiini cha kuita kwa kutumia semantiki ya vielmo vya PostgreSQL. Muundo wa utengenezaji unaweza kuendelea kubadilika; upande unaoita unategemea saini hii pekee.

Unda wa sehemu za uhifadhi za `EXCEPTION` hufichuliwa kupitia `PlSqlHost::savepoint_depth`; `TableStore` huaahiri `kv_flush` ya matumaini wakati unda ni zaidi ya sifuri, ili kuepuka fungu zilizotikwa kwenye diski kutoweza kufutwa ndani.

Kikumbusho cha funsheni hupangiliwa kwa OID au chaguo-msingi cha maandishi ya chanzo; hutumia orodha yenye viungo vya kuingilia kudumisha LRU, na utafutaji, kuinua, na kuondoa vyote ni `O(1)`.
