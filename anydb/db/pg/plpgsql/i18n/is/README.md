# anydb_plpgsql

PL/pgSQL-safnari, túlki og undirviðskipta-undantekningavél fyrir PostgreSQL 19.

Hann safnar `CREATE FUNCTION`, `CREATE PROCEDURE` og nafnlausum `DO`-blokkum yfir í vísuð IR og keyrir það á viðkomandi `hio`-hlaupahlaupi; breyturúm eru númeruð á safngangi og lesin beint með vísi í `Vec<OwnedDatum>` á keyrslutíma, án nafnaleitingar.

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

  // Einn skilviti á hverjum kjarna; eftir skilvitsfund er safnað IR endurnýtt beint.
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

## Getuleikar

- Færibreytur og skilar: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, stakgildi, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Stýrifleið: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` og dynamískt `EXECUTE ... USING`.
- Undantekningar: Þegar farið er inn í blokk með `EXCEPTION` er óbein varðstöð birt; eftir fangun eru aðeins breytingar sem þessi blokk skrifaði og nýir pólitískir læsingar afturkallaðir, en staðbundnar breytur varðveitast og viðskiptin verða aftur notagengileg (ekki er farið í `25P02`), auk þess sem `GET STACKED DIAGNOSTICS` fyllist.
- Viðskiptastýring: Aðeins óatómíska `CALL procedure()` á efsta stigi leyfir `COMMIT`/`ROLLBACK`; innan opinberra viðskipta, venjulegra fallna, virkja og `EXCEPTION`-blokkar skilar `2D000`. Fyrir `FOR rec IN SELECT`-færslu sem nær yfir `COMMIT` er færslan þegar orðin að staðreynd þegar ferlið fer inn í lykkjuna.
- `LANGUAGE sql`-innfelld greining: `InlineEligibility` athugar breytileika, endurtekið útreikninga, `STRICT`-samræmi, `SECURITY DEFINER`, `SET` á fallastigi og endurkvæmnihringi.

## Merkingarfræði

- `DECLARE ... CONSTANT` verður að hafa upphafsgildi; úthlutun til fastagilda er hafnað á safngangi; við skrift `NULL` í `NOT NULL`-breytu kemur `22004`.
- `GET CURRENT DIAGNOSTICS` tekur aðeins `ROW_COUNT`; `GET STACKED DIAGNOSTICS` tekur undantekningarupplýsingar en skilar `0Z002` þegar enginn virkur meðhöndlari er til staðar.
- `AND` / `OR` styttast samkvæmt þriggja gilda SQL-rökfræði; því er `expr` ekki reiknað í `false AND expr`.
- Þegar farið er inn í blokk eru rúm sem lýst er í henni endurstillt; `DECLARE`-blokkir innan lykkja byrja á hverri ítrun með tómum breytum.
- `END`-merkið verður að samsvara merki blokkar eða lykkju, og innfelldar blokkir verða að enda á punktkommu.
- Fall sem skilar `RETURNS SETOF record` og hefur `OUT`-færibreytur skilar röðum með `RETURN NEXT;`; stakgildisfall með `OUT`-færibreytum skilar úttaksröð þegar það nær enda.

## Hönnun

`PlSqlHost` er kostnaðarlaus `!Send`-eiginleiki; kallandinn sendir inn stöðuga dreifingu innan eins kjarna. Túlkið afhendir vertinum aðeins SQL-texta og færibreytur; fallkall og gerðarbreytingar í úttrykkjum fara einnig í gegnum vertinn, þannig að hér er ekki treyst á skrárkerfi eða gerðar-I/O.

`LoweredRoutine` er fryst inngangspunktur safnaðrar niðurstöðu yfir í `anydb_sql_vm`: hann varðveitir nafn aðgerðarinnar og inngangsblokk sameiginlegrar sýndarvélar, og `run` keyrir hana á kallkjarnanum með úttrykkjumerkingum PostgreSQL. Safngangurinn getur haldið áfram að þróast; kallandinn treystir aðeins á þessa eina undirskrift.

Dýpt varðstöðva `EXCEPTION` er afhent í gegnum `PlSqlHost::savepoint_depth`; `TableStore` seinkar bjartsýni `kv_flush` þegar dýptin er meiri en núll, til að koma í veg fyrir að lyklar sem þegar hafa verið vistaðir á disk geti ekki verið fjarlægðir staðbundið.

Fallaskilvitið er vísað með OID eða hashi frumkóðans og notar innbyggðan tengdlista til að viðhalda LRU; leit, upphækkun og útskotning eru allt `O(1)`.
