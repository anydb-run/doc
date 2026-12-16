# anydb_plpgsql

Penyusun, pentafsir, dan enjin sub-transaksi pengecualian PL/pgSQL untuk PostgreSQL 19.

Ia menyusun blok `CREATE FUNCTION`, `CREATE PROCEDURE`, dan blok `DO` tanpa nama kepada IR berindeks, yang dilaksanakan pada reaktor `hio` pemilik; slota pemboleh ubah dinomborkan pada masa susunan dan dibaca terus mengikut indeks melalui `Vec<OwnedDatum>` pada masa larian, tanpa carian nama.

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

  // Satu cache bagi setiap teras; pada saat padanan, IR yang telah disusun digunakan semula secara langsung.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Pelandar sebenar menyambung prepare/execute kepada transaksi TiKV dan katalog.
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

## Kecupayaan

- Parameter dan pemulangan: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Aliran kawalan: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamik.
- Pengecualian: memasuki blok dengan `EXCEPTION` menolak titik simpanan tersirat; selepas tangkapan, hanya penulisan dan kunci pesimis baharu yang dibuat dalam blok tersebut yang ditarik balik, pemboleh ubah tempatan dikekalkan, transaksi masih boleh digunakan (tanpa memasuki `25P02`), dan `GET STACKED DIAGNOSTICS` diisi.
- Kawalan transaksi: hanya `CALL procedure()` berperingkat teratas bukan atomik yang membenarkan `COMMIT`/`ROLLBACK`; transaksi eksplisit, fungsi biasa, pencetus, dan blok `EXCEPTION` mengembalikan `2D000`. Kurser `FOR rec IN SELECT` yang merentangi `COMMIT` dimateriakan apabila gelung bermula.
- Analisis sebaris `LANGUAGE sql`: `InlineEligibility` menyemak keterlabilan, penilaian berulang, selarasan `STRICT`, `SECURITY DEFINER`, `SET` peringkat fungsi, dan kitaran panggilan rekursif.

## Semantik

- `DECLARE ... CONSTANT` mesti mempunyai nilai awal; penugasan kepada pemalar ditolak pada masa kompilasi; menulis `NULL` kepada pemboleh ubah `NOT NULL` menaikkan `22004`.
- `GET CURRENT DIAGNOSTICS` hanya menerima `ROW_COUNT`; `GET STACKED DIAGNOSTICS` menerima medan pengecualian dan menaikkan `0Z002` apabila tiada pengendali aktif.
- `AND` / `OR` menggunakan pemintasan mengikut logik tiga-nilai SQL, jadi `false AND expr` tidak menilai `expr`.
- Memasuki blok menetapkan semula slot yang diisytiharkannya; blok `DECLARE` di dalam gelung bermula dengan pemboleh ubah kosong pada setiap iterasi.
- Label `END` mesti sepadan dengan label blok atau gelungnya; blok bersarang mesti berakhir dengan titik koma.
- Fungsi `RETURNS SETOF record` dengan parameter `OUT` mengembalikan baris melalui `RETURN NEXT;`; fungsi skalar dengan parameter `OUT` mengembalikan baris output apabila pengendalian mencapai akhir.

## Reka bentuk

`PlSqlHost` ialah ciri `!Send` tanpa kos tambahan; pemanggil luluskannya melalui pengagihan statik dalam teras tunggal. Penafsir hanya menyerahkan teks SQL dan parameter kepada hos, dan panggilan fungsi serta penukaran jenis dalam ungkapan juga melalui hos, jadi lapisan ini tidak bergantung kepada katalog atau I/O jenis.

`LoweredRoutine` ialah titik masuk beku selepas penurunan output terkompil ke `anydb_sql_vm`: ia menyimpan nama rutin dan blok masuk mesin maya perkongsian, dan `run` dilaksanakan pada teras pemanggil dengan semantik ungkapan PostgreSQL. Perwakilan kompilasi boleh terus berevolusi, manakala pemanggil bergantung hanya kepada satu tanda tangan ini.

Kedalaman titik simpanan untuk `EXCEPTION` didedahkan melalui `PlSqlHost::savepoint_depth`; apabila kedalaman lebih besar daripada sifar, `TableStore` menangguhkan `kv_flush` optimistik untuk mengelakkan kunci yang telah dipersatukan menjadi mustahil untuk dikeluarkan secara tempatan.

Cache fungsi diindeks mengikut OID atau hash teks sumber dan mengekalkan senarai LRU melalui senarai terpaut intrusif; carian, promosi, dan pelepasan semuanya `O(1)`.
