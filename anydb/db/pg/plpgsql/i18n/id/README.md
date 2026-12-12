# anydb_plpgsql

Kompiler, interpreter, dan mesin subtransaksi pengecualian PL/pgSQL di PostgreSQL 19.

Komponen ini mengompilasi `CREATE FUNCTION`, `CREATE PROCEDURE`, dan blok anonim `DO` menjadi IR terindeks yang dieksekusi pada reaktor `hio` miliknya; slot variabel diberi nomor saat kompilasi, dan saat runtime dibaca langsung lewat indeks `Vec<OwnedDatum>` tanpa pencarian nama.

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

  // Satu cache per inti; setelah hit, IR yang sudah dikompilasi langsung dipakai ulang.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Eksekutor sesungguhnya menghubungkan prepare/execute ke transaksi dan direktori TiKV.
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
- Alur kontrol: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, serta `EXECUTE ... USING` dinamis.
- Pengecualian: saat memasuki blok dengan `EXCEPTION`, titik simpan implisit ditumpukan; setelah ditangkap, hanya penulisan dan kunci pesimis baru di blok tersebut yang di-rollback, variabel lokal tetap dipertahankan, transaksi dapat dilanjutkan (tidak masuk ke `25P02`), dan `GET STACKED DIAGNOSTICS` diisi.
- Kontrol transaksi: hanya `CALL procedure()` non-atomik di tingkat teratas yang mengizinkan `COMMIT`/`ROLLBACK`; transaksi eksplisit, fungsi biasa, pemicu, dan dalam blok `EXCEPTION` mengembalikan `2D000`. Kursor `FOR rec IN SELECT` yang melintasi `COMMIT` sudah dimaterialisasi saat perulangan dimulai.
- Analisis inline `LANGUAGE sql`: `InlineEligibility` memeriksa kemutabilan, evaluasi berulang, keselarasan `STRICT`, `SECURITY DEFINER`, `SET` tingkat fungsi, dan siklus panggilan rekursif.

## Semantik

- `DECLARE ... CONSTANT` wajib memiliki nilai awal; penugasan ke konstanta ditolak saat kompilasi; penulisan `NULL` ke variabel `NOT NULL` menghasilkan `22004`.
- `GET CURRENT DIAGNOSTICS` hanya menerima `ROW_COUNT`; `GET STACKED DIAGNOSTICS` menerima bidang pengecualian, dan menghasilkan `0Z002` jika tidak ada penangan aktif.
- `AND` / `OR` melakukan evaluasi pintas sesuai logika tiga nilai SQL, sehingga `false AND expr` tidak mengevaluasi `expr`.
- Saat memasuki blok, slot yang dideklarasikan di blok tersebut diatur ulang; blok `DECLARE` di dalam perulangan memulai setiap iterasi dengan variabel kosong.
- Label `END` harus sesuai dengan label blok atau perulangan, dan blok bersarang harus diakhiri titik koma.
- Fungsi `RETURNS SETOF record` dengan parameter `OUT` mengembalikan baris lewat `RETURN NEXT;`; fungsi skalar dengan parameter `OUT` mengembalikan baris keluaran saat eksekusi mencapai akhir.

## Desain

`PlSqlHost` adalah trait `!Send` tanpa biaya overhead, yang diteruskan oleh pemanggil lewat distribusi statis dalam satu inti. Interpreter hanya menyerahkan teks SQL dan parameter ke host; panggilan fungsi dan konversi tipe dalam ekspresi juga melewati host, sehingga tidak bergantung pada direktori maupun I/O tipe.

`LoweredRoutine` adalah entri beku hasil penurunan produk kompilasi ke `anydb_sql_vm`: ia menyimpan nama rutin dan blok entri mesin virtual bersama, lalu `run` mengeksekusinya di inti pemanggil sesuai semantik ekspresi PostgreSQL. Representasi kompilasi dapat terus dikembangkan, sementara pemanggil hanya bergantung pada satu tanda tangan ini.

Kedalaman titik simpan `EXCEPTION` diekspos lewat `PlSqlHost::savepoint_depth`; saat kedalaman lebih besar dari nol, `TableStore` menunda `kv_flush` optimistis agar kunci yang sudah ditulis ke disk tidak perlu di-pop secara lokal.

Cache fungsi diindeks berdasarkan OID atau hash teks sumber, menggunakan linked list invasif untuk mengelola LRU; pencarian, promosi, dan penggantian semuanya berkompleksitas `O(1)`.
