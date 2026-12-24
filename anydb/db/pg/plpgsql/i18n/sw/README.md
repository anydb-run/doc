# anydb_plpgsql

Kikokotozi, kifasiri na injini ya sub-transaksi za hitilafu za PL/pgSQL katika PostgreSQL 19.

Hukokotoza `CREATE FUNCTION`, `CREATE PROCEDURE` na vizuizi vya `DO` visivyo na jina vikiwa uwakilishi wa kati (IR) ulioainishwa, ambao hutekelezwa kwenye kipanga cha `hio` kinachomiliki; nafasi za vigezo hupewa nambari wakati wa ukokotoaji, na wakati wa utekelezaji huzisoma moja kwa moja kwa fahirisi kupitia `Vec<OwnedDatum>`, bila hitaji la kutafuta majina.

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

  // Kila kiini huwa na kashé moja; ikikubaliana, IR iliyokokotolewa hutumiwa tena moja kwa moja.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Kitekelezaji halisi huunganisha prepare/execute na transaksi na katalogi ya TiKV.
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

## Sifa za kazi

- Vigezo na thamani zinazorudishwa: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skeli, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Mtiririko wa usimamizi: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` ya kijamii.
- Udhibiti wa hitilafu: Ukizingatiwa kizuizi chenye `EXCEPTION`, pointi ya uhifadhi ya kimfichiko huingizwa; baada ya kukamua, ni matendo ya uandishi na masita ya hofu mapya yaliyotekelezwa ndani ya kizuizi hicho tu ndiyo yaliyorudishwa nyuma, vigezo vya ndani havifutwi, transaksi inabaki tayari (hailingii katika hali ya `25P02`), na `GET STACKED DIAGNOSTICS` hujazwa.
- Udhibiti wa transaksi: Ni `CALL procedure()` ya kiwango cha juu isiyo ya atomiki pekee inayoruhusu `COMMIT`/`ROLLBACK`; transaksi dhahiri, vitendaji vya kawaida, vichochezi na vizuizi vya `EXCEPTION` vyote havirejea `2D000`. Kanda ya `FOR rec IN SELECT` inayovuka `COMMIT` huundwa katika umbo halisi mwanzoni mwa kila mzunguko.
- Uchanganuzi wa ndani wa `LANGUAGE sql`: `InlineEligibility` huchunguza ubadilikaji, tathmini ya kurudiwa, ulinganishaji wa `STRICT`, `SECURITY DEFINER`, `SET` ya kiwango cha kitendaji na mizunguko ya wito wa kujirudia.

## Semantiki

- `DECLARE ... CONSTANT` lazima iwe na thamani ya awali; kujipatia thamani kwenye konstanti hukataliwa wakati wa ukokotoaji; kuandika `NULL` kwenye kigezo cha `NOT NULL` husababisha `22004`.
- `GET CURRENT DIAGNOSTICS` hukubali `ROW_COUNT` pekee; `GET STACKED DIAGNOSTICS` hukubali viwango vya hitilafu, na ikawa hakuna mchakisi anayefanya kazi hutoa `0Z002`.
- `AND` / `OR` hufuata mantiki ya thamani tatu ya SQL katika tathmini ya mfupisho, hivyo `false AND expr` haiathirithi `expr`.
- Vigezo vilivyotangazwa ndani ya kizuizi huvunjwa na kuanzishwa upya ukizingatiwa; ndani ya mzunguko, vigezo vya kizuizi cha `DECLARE` huwa vya mtupu kila mzunguko unapoanza.
- Lebo ya `END` lazima iilingane na lebo ya kizuizi au mzunguko ambamo iko; vizuizi vilivyoingizwa lazima viishie kwa semikolon.
- Kitendaji cha `RETURNS SETOF record` chenye vigezo vya `OUT` hurudisha safu kwa kutumia `RETURN NEXT;`; kitendaji cha skeli chenye vigezo vya `OUT` hurudisha safu ya tokeo ukitekelezaji unapofika mwisho.

## Muundo

`PlSqlHost` ni trait ya `!Send` isiyo na gharama; upande unaouita huipitisha kupitia ugawaji wa kimantiki ndani ya kiini kimoja. Kifasiri hupitisha maandishi ya SQL na vigezo tu kwa mwenyeji; wito wa vitendaji na mageuzi ya aina katika maonyesho pia hufanywa kupitia mwenyeji, hivyo tabaka hili halitegemei katalogi wala I/O ya aina.

`LoweredRoutine` ni sehemu ya kuingilia iliyogandishwa baada ya kupunguza matokeo ya ukokotoaji kuwa `anydb_sql_vm`: huhifadhi jina la utaratibu na sehemu ya kuingilia ya mashine bandia inayoshirikiwa, na `run` huitekelezwa kwenye kiini kilichoitwa kwa kutumia semantiki ya maonyesho ya PostgreSQL. Uwakilishi wa ukokotoaji unaweza kuendelea kubadilika, huku upande unaouita ukitegemea saini hii moja tu.

Ukubwa wa pointi ya uhifadhi ya `EXCEPTION` hufichuliwa kupitia `PlSqlHost::savepoint_depth`; ukubwa huo unapokuwa zaidi ya sifuri, `TableStore` huchelewesha `kv_flush` ya matumaini ili kuepuka kufanya viambato vilivyotandazwa tayari visiwaweze kufutwa ndani.

Kashé ya vitendaji haindeshwa kwa fahirisi ya OID au hashi ya maandishi ya chanzo, na hutumia orodha ya miguu ya ndani ili kudumisha orodha ya LRU; utafutaji, kuinua na kutoa ni `O(1)` yote.
