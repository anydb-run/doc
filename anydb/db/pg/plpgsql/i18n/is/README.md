# anydb_plpgsql

PL/pgSQL-sagnstækill, túlka og undirviðskiptamótor fyrir undantekningar í PostgreSQL 19.

Hann safnar `CREATE FUNCTION`, `CREATE PROCEDURE` og nafnlausum `DO`-blokkum yfir í vísuð milligildi (IR), sem keyrir á viðeigandi `hio`-viðbragðsvélinni; breytur fá númer á safngertíma og eru lesnar beint með vísingum á keyrslutíma í gegnum `Vec<OwnedDatum>`, án þess að þurfa nafnaleit.

## Notkun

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

  // Einn skyndiminni fyrir hvern kjarna; við skot er hið safnaða IR endurnýtað beint.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Raunverulegi keyrslutækillinn tengir prepare/execute við TiKV-viðskipti og skrárkerfið.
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

## Eiginleikar

- Mismunur og afturköllunargildi: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, stakgildi, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Stýrifleið: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` og dynamískt `EXECUTE ... USING`.
- Undantekningarstýring: Þegar farið er inn í blokk með `EXCEPTION` er óbeint varðpunktur settur; eftir að undantekning hefur verið tekin eru aðeins þær skriftir og nýjar harðbrjótar læsingar sem framkvæmdar voru innan blokkarinnar afturkallaðar, staðbundnar breytur varðveitast og viðskiptin haldast tiltæk (fara ekki í ástandið `25P02`), auk þess sem `GET STACKED DIAGNOSTICS` fyllist.
- Viðskiptastýring: Aðeins óatómíska `CALL procedure()` á efsta stigi leyfir `COMMIT`/`ROLLBACK`; greinileg viðskipti, venjuleg föll, vaktir og `EXCEPTION`-blokkir skila öll `2D000`. Fyrir `FOR rec IN SELECT`-færslur sem teygja sig yfir `COMMIT` er færslan gerð áþreifanleg í upphafi hvers umferðar.
- Bein greining innan `LANGUAGE sql`: `InlineEligibility` athugar breytileika, endurtekið útreikning, `STRICT`-samræmi, `SECURITY DEFINER`, `SET` á fallastigi og endurkvæmda kallhringi.

## Merkingarfræði

- `DECLARE ... CONSTANT` verður að hafa upphafsgildi; úthlutun á fastagildi er hafnað á safngertíma; að skrifa `NULL` í `NOT NULL`-breytu veldur `22004`.
- `GET CURRENT DIAGNOSTICS` tekur aðeins við `ROW_COUNT`; `GET STACKED DIAGNOSTICS` tekur við undantekningaupplýsingum og veldur `0Z002` ef enginn virkur meðhöndlari er til staðar.
- `AND` / `OR` fylgja þriggja gilda SQL-rökfræði við skammskeytingarútreikningi; því er `expr` ekki reiknað þegar `false AND expr` kemur fyrir.
- Breytur sem lýst er í blokk eru endurstillaðar þegar farið er inn í hana; í `DECLARE`-blokkum innan lykkju eru breytur tómar í upphafi hvers umferðar.
- `END`-merkið verður að samsvara merki blokkarinnar eða lykkjunnar sem það tilheyrir; innfelldar blokkir verða að enda á punktkomu.
- Fall sem skilar `RETURNS SETOF record` og hefur `OUT`-mismun skilar röðum með `RETURN NEXT;`; stakgildisfall með `OUT`-mismun skilar úttaksröð þegar framkvæmdin nær enda.

## Hönnun

`PlSqlHost` er núllkostnaðar `!Send`-eiginleiki; kallandinn sendir hann með stöðugri úthlutun innan eins kjarna. Túlkaðurinn sendir gestinum aðeins SQL-texta og mismun; fallaköll og gerðarbreytingar í úttrykkjum fara einnig í gegnum gestinn, þannig að þetta lag treystir ekki á skrárkerfi eða gerðar-I/O.

`LoweredRoutine` er frystur inngangspunktur eftir að safnað úttak hefur verið lækkað niður í `anydb_sql_vm`: það geymir nafn aðgerðarinnar og inngangsblokk sameiginlegrar sýndarvélar; `run` keyrir á kallandi kjarna með PostgreSQL-úttrykkjamenningu. Safnað framsetning getur haldið áfram að þróast en kallandinn treystir aðeins á þennan eina undirskrift.

Dýpt varðpunkta `EXCEPTION` er afhjúpuð í gegnum `PlSqlHost::savepoint_depth`; þegar dýptin er meiri en núll seinkar `TableStore` bjartsýnni `kv_flush` til að koma í veg fyrir að varanlegir lyklar verði ekki hægt að fjarlægja staðbundið.

Fallaskyndiminnið er vísað með OID eða hash kóðar frumtextans og heldur LRU-lista með innbyggðum tengdum listum; leit, lyfting og útrýming eru öll `O(1)`.
