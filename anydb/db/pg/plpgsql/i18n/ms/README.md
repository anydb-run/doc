# anydb_plpgsql

Kompilator, pentafsir dan enjin subtransaksi pengecualian PL/pgSQL untuk PostgreSQL 19.

Ia mengkompil `CREATE FUNCTION`, `CREATE PROCEDURE` dan blok `DO` tanpa nama kepada perwakilan antara (IR) terindeks, yang dijalankan pada reaktor `hio` miliknya; slot pemboleh ubah dinomborkan semasa kompilasi dan dibaca terus mengikut indeks melalui `Vec<OwnedDatum>` semasa masa jalan, tanpa memerlukan carian nama.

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

  // Satu cache untuk setiap teras; apabila padanan ditemui, IR yang telah dikompil digunakan semula secara terus.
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

## Ciri-ciri

- Parameter dan nilai pulangan: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Aliran kawalan: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamik.
- Pengendalian pengecualian: Apabila memasuki blok yang mengandungi `EXCEPTION`, titik simpanan tersirat ditolak; selepas ditangkap, hanya operasi penulisan dan kunci pesimistik baharu yang dilaksanakan dalam blok tersebut digulung balik, manakala pemboleh ubah tempatan dikekalkan dan transaksi kekal boleh digunakan (tidak memasuki keadaan `25P02`), serta `GET STACKED DIAGNOSTICS` diisi.
- Kawalan transaksi: Hanya `CALL procedure()` bukan atomik di peringkat teratas yang membenarkan `COMMIT`/`ROLLBACK`; transaksi eksplisit, fungsi biasa, pencetus dan blok `EXCEPTION` semuanya mengembalikan `2D000`. Kursor `FOR rec IN SELECT` yang merentasi `COMMIT` dimaterialkan pada permulaan gelung.
- Analisis dalam talian `LANGUAGE sql`: `InlineEligibility` memeriksa kebolehubahan, penilaian semula, penjajaran `STRICT`, `SECURITY DEFINER`, `SET` peringkat fungsi serta gelung panggilan rekursif.

## Semantik

- `DECLARE ... CONSTANT` mesti mempunyai nilai permulaan; pemberian nilai kepada pemalar ditolak semasa kompilasi; menulis `NULL` ke pemboleh ubah `NOT NULL` akan mencetuskan `22004`.
- `GET CURRENT DIAGNOSTICS` hanya menerima `ROW_COUNT`; `GET STACKED DIAGNOSTICS` menerima medan pengecualian, dan melontarkan `0Z002` apabila tiada pemproses aktif.
- `AND` / `OR` mengikut logik tiga nilai SQL untuk penilaian pintasan, oleh itu `false AND expr` tidak akan menilai `expr`.
- Apabila memasuki blok, slot pemboleh ubah yang diisytiharkannya ditetapkan semula; dalam blok `DECLARE` di dalam gelung, pemboleh ubah adalah kosong pada permulaan setiap lelaran.
- Label `END` mesti sepadan dengan label blok atau gelung tempat ia berada; blok bersarang mesti diakhiri dengan titik koma.
- Fungsi `RETURNS SETOF record` dengan parameter `OUT` mengembalikan baris melalui `RETURN NEXT;`; fungsi skalar dengan parameter `OUT` mengembalikan baris output apabila pelaksanaan sampai ke penghujungnya.

## Reka bentuk

`PlSqlHost` ialah trait `!Send` tanpa kos tambahan; pihak pemanggil menghantarnya melalui penghantaran statik dalam satu teras. Pentafsir hanya menghantar teks SQL dan parameter kepada hos; panggilan fungsi dan penukaran jenis dalam ungkapan juga diselesaikan melalui hos, justeru lapisan ini tidak bergantung pada direktori atau I/O jenis.

`LoweredRoutine` ialah titik masuk beku selepas output kompilasi diturunkan kepada `anydb_sql_vm`: ia menyimpan nama rutin dan blok masuk bagi mesin maya kongsi, manakala `run` melaksanakannya pada teras pemanggil mengikut semantik ungkapan PostgreSQL. Perwakilan kompilasi boleh terus berkembang, manakala pihak pemanggil hanya bergantung pada tandatangan tunggal ini.

Kedalaman titik simpanan `EXCEPTION` didedahkan melalui `PlSqlHost::savepoint_depth`; apabila kedalaman lebih besar daripada sifar, `TableStore` menangguhkan `kv_flush` optimistik untuk mengelakkan kunci yang telah dipermatangkan tidak dapat dikeluarkan secara tempatan.

Cache fungsi diindeks mengikut OID atau hash teks sumber, dan mengekalkan senarai LRU melalui senarai berantai intrusif; carian, penaikan dan penyingkiran semuanya adalah `O(1)`.
