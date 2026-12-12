# anydb_plpgsql

Kompilator, pentafsir dan enjin subtransaksi pengecualian PL/pgSQL dalam PostgreSQL 19.

Ia mengkompil `CREATE FUNCTION`, `CREATE PROCEDURE` dan blok `DO` tanpa nama kepada IR berindeks, lalu melaksanakannya pada longgokan `hio` miliknya; slot pemboleh ubah dinomborkan semasa kompilasi dan dibaca terus melalui indeks `Vec<OwnedDatum>` semasa masa jalan, tanpa carian nama.

## Penggunaan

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

  // Satu cache bagi setiap teras; selepas padanan, IR yang telah dikompil digunakan semula secara terus.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Pelaksana sebenar menyambungkan prepare/execute kepada transaksi dan direktori TiKV.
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

## Keupayaan

- Parameter dan pulangan: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Aliran kawalan: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, serta `EXECUTE ... USING` dinamik.
- Pengecualian: Apabila memasuki blok dengan `EXCEPTION`, titik simpanan tersirat ditolak ke dalam tindanan; selepas ditangkap, hanya penulisan dan kunci pesimistik baharu dalam blok ini digulung balik, manakala pemboleh ubah tempatan dikekalkan dan transaksi boleh diteruskan (tanpa memasuki `25P02`), serta `GET STACKED DIAGNOSTICS` diisi.
- Kawalan transaksi: Hanya `CALL procedure()` bukan atomik di peringkat teratas yang dibenarkan melakukan `COMMIT`/`ROLLBACK`; transaksi eksplisit, fungsi biasa, pencetus dan dalam blok `EXCEPTION` mengembalikan `2D000`. Kursor `FOR rec IN SELECT` yang merentasi `COMMIT` telah dimaterialisasikan semasa memasuki gelung.
- Analisis dalam talian `LANGUAGE sql`: `InlineEligibility` memeriksa kebolehubahan,

## Semantik

- `DECLARE ... CONSTANT` mesti disertakan dengan nilai awal; pemberian nilai kepada pemalar ditolak semasa masa kompilasi; menulis `NULL` ke pemboleh ubah `NOT NULL` akan melaporkan `22004`.
- `GET CURRENT DIAGNOSTICS` hanya menerima `ROW_COUNT`; `GET STACKED DIAGNOSTICS` menerima medan pengecualian, dan melaporkan `0Z002` apabila tiada pemproses aktif.
- `AND` / `OR` menggunakan logik tiga nilai SQL dengan pintasan, oleh itu `false AND expr` tidak akan menilai `expr`.
- Apabila memasuki blok, slot yang diisytiharkan dalam blok tersebut akan ditetapkan semula; blok `DECLARE` dalam gelung bermula dengan pemboleh ubah kosong pada setiap lelaran.
- Label `END` mesti sepadan dengan label blok atau gelung, dan blok bersarang mesti diakhiri dengan titik koma.
- Fungsi `RETURNS SETOF record` dengan parameter `OUT` mengembalikan baris menggunakan `RETURN NEXT;`; fungsi skalar dengan parameter `OUT` mengembalikan baris output apabila pelaksanaan sampai ke penghujung.

## Reka bentuk

`PlSqlHost` ialah trait `!Send` tanpa kos tambahan, di mana pemanggil menghantarkannya secara statik dalam teras tunggal. Pentafsir hanya menyerahkan teks SQL dan parameter kepada hos; panggilan fungsi dan penukaran jenis dalam ungkapan juga melalui hos, justeru ia tidak bergantung pada direktori atau I/O jenis.

`LoweredRoutine` ialah entri beku yang menurunkan hasil kompilasi ke `anydb_sql_vm`: ia menyimpan nama rutin dan blok entri mesin maya kongsi, manakala `run` melaksanakannya pada teras panggilan mengikut semantik ungkapan PostgreSQL. Perwakilan kompilasi boleh terus dikembangkan, dan pemanggil hanya bergantung pada tandatangan ini.

Kedalaman titik simpanan `EXCEPTION` didedahkan melalui `PlSqlHost::savepoint_depth`; apabila kedalaman melebihi sifar, `TableStore` menangguhkan `kv_flush` optimistik untuk mengelakkan kunci yang telah ditulis ke cakera tidak dapat dikeluarkan secara setempat.

Cache fungsi diindeks mengikut OID atau hash teks sumber, dan menggunakan senarai berantai invasif untuk mengekalkan LRU; carian, penaikan dan penyingkiran semuanya adalah `O(1)`.
