# anydb_plpgsql

Kompilator, interpretor, dan mesin sub-transaksi pengecualian PL/pgSQL untuk PostgreSQL 19.

Mengompilasi blok `CREATE FUNCTION`, `CREATE PROCEDURE`, dan `DO` anonim menjadi IR berindeks, yang dieksekusi pada reaktor `hio` pemiliknya; slot variabel dinomori pada waktu kompilasi dan dibaca langsung melalui indeks via `Vec<OwnedDatum>` pada waktu runtime, tanpa pencarian nama.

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

  // Satu cache per core; saat hit, IR terkompilasi digunakan ulang secara langsung.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Eksekutor yang sebenarnya mengaitkan prepare/execute ke transaksi TiKV dan katalog.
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

## Kemampuan

- Parameter dan pengembalian: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Alur kontrol: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamis.
- Pengecualian: memasuki blok dengan `EXCEPTION` mendorong savepoint implisit; setelah tangkapan, hanya penulisan dan kunci pesimis baru yang dibuat di blok tersebut yang di-rollback, variabel lokal tetap dipertahankan, transaksi tetap dapat digunakan (tanpa memasuki `25P02`), dan `GET STACKED DIAGNOSTICS` terisi.
- Kendali transaksi: hanya `CALL procedure()` non-atomik di tingkat atas yang mengizinkan `COMMIT`/`ROLLBACK`; transaksi eksplisit, fungsi biasa, trigger, dan blok `EXCEPTION` mengembalikan `2D000`. Kursor `FOR rec IN SELECT` yang melampaui `COMMIT` dimaterialisasi saat loop dimulai.
- Analisis inline `LANGUAGE sql`: `InlineEligibility` memeriksa volatilitas, evaluasi berulang, keselarasan `STRICT`, `SECURITY DEFINER`, `SET` tingkat fungsi, dan siklus panggilan rekursif.

## Semantik

- `DECLARE ... CONSTANT` harus memiliki nilai awal; penugasan ke konstan ditolak saat kompilasi; penulisan `NULL` ke variabel `NOT NULL` memicu `22004`.
- `GET CURRENT DIAGNOSTICS` hanya menerima `ROW_COUNT`; `GET STACKED DIAGNOSTICS` menerima field pengecualian dan memicu `0Z002` ketika tidak ada handler aktif.
- `AND` / `OR` memotong pendek sesuai logika tiga-nilai SQL, sehingga `false AND expr` tidak mengevaluasi `expr`.
- Memasuki suatu blok mereset slot yang di-deklarasikannya; blok `DECLARE` di dalam loop dimulai dengan variabel kosong pada setiap iterasi.
- Label `END` harus cocok dengan label blok atau loop-nya; blok bersarang harus diakhiri dengan titik koma.
- Fungsi `RETURNS SETOF record` dengan parameter `OUT` mengembalikan baris melalui `RETURN NEXT;`; fungsi skalar dengan parameter `OUT` mengembalikan baris keluaran saat eksekusi mencapai akhir.

## Desain

`PlSqlHost` adalah trait `!Send` tanpa overhead; pemanggil meneruskannya melalui dispatch statis dalam satu core. Interpreter hanya menyerahkan teks SQL dan parameter ke host, serta panggilan fungsi dan konversi tipe dalam ekspresi juga melewati host, sehingga lapisan ini tidak bergantung pada katalog atau I/O tipe.

`LoweredRoutine` adalah titik masuk beku setelah keluaran terkompilasi diturunkan ke `anydb_sql_vm`: menyimpan nama rutin dan blok entri mesin virtual bersama, dan `run` dieksekusi pada core pemanggil dengan semantik ekspresi PostgreSQL. Representasi kompilasi dapat terus berkembang, sementara pemanggil hanya bergantung pada satu tanda tangan ini.

Kedalaman savepoint untuk `EXCEPTION` dipaparkan melalui `PlSqlHost::savepoint_depth`; ketika kedalaman lebih dari nol, `TableStore` menunda `kv_flush` optimistik agar kunci yang sudah dipersist tidak menjadi tidak dapat di-pop secara lokal.

Cache fungsi diindeks berdasarkan OID atau hash teks sumber dan mempertahankan daftar LRU melalui linked list intrusif; pencarian, promosi, dan eviksi semuanya `O(1)`.
