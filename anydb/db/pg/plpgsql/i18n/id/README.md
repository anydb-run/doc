# anydb_plpgsql

Kompiler, interpreter, dan mesin subtransaksi pengecualian PL/pgSQL PostgreSQL 19.

Ia mengompilasi `CREATE FUNCTION`, `CREATE PROCEDURE`, dan blok anonim `DO` menjadi representasi antara (IR) terindeks; IR tersebut dijalankan pada reaktor `hio` yang menjadi pemiliknya. Slot variabel diberi nomor saat kompilasi dan saat runtime dibaca langsung berdasarkan indeks melalui `Vec<OwnedDatum>`, tanpa memerlukan pencarian berdasarkan nama.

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

  // Satu cache per core; saat terjadi kecocokan, IR yang sudah dikompilasi langsung digunakan kembali.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Eksekutor aktual menghubungkan prepare/execute ke transaksi dan direktori TiKV.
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

## Fitur

- Parameter dan nilai kembalian: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Alur kontrol: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinamis.
- Penanganan pengecualian: saat memasuki blok yang berisi `EXCEPTION`, titik simpan implisit didorong; setelah ditangkap, hanya operasi penulisan dan kunci pesimistis baru yang dieksekusi dalam blok tersebut yang digulirkan kembali, sementara variabel lokal tetap dipertahankan dan transaksi tetap tersedia (tidak memasuki status `25P02`), serta `GET STACKED DIAGNOSTICS` diisi.
- Pengendalian transaksi: hanya `CALL procedure()` non-atomik tingkat atas yang mengizinkan `COMMIT`/`ROLLBACK`; transaksi eksplisit, fungsi biasa, pemicu, dan blok `EXCEPTION` semuanya mengembalikan `2D000`. Kursor `FOR rec IN SELECT` yang melintasi `COMMIT` dimaterialisasi saat perulangan dimulai.
- Analisis inline `LANGUAGE sql`: `InlineEligibility` memeriksa kemutabelan, evaluasi ulang, keselarasan `STRICT`, `SECURITY DEFINER`, `SET` tingkat fungsi, serta lingkaran panggilan rekursif.

## Semantik

- `DECLARE ... CONSTANT` harus memiliki nilai awal; penetapan nilai ke konstanta ditolak saat kompilasi; penulisan `NULL` ke variabel `NOT NULL` memicu `22004`.
- `GET CURRENT DIAGNOSTICS` hanya menerima `ROW_COUNT`; `GET STACKED DIAGNOSTICS` menerima bidang pengecualian, dan jika tidak ada pemroses aktif, memicu `0Z002`.
- `AND` / `OR` mengikuti logika tiga nilai SQL untuk evaluasi pintas, sehingga `false AND expr` tidak akan mengevaluasi `expr`.
- Saat memasuki blok, slot variabel yang dideklarasikan dalam blok tersebut diatur ulang; dalam perulangan, blok `DECLARE` memiliki variabel kosong di awal setiap iterasi.
- Label `END` harus cocok dengan label blok atau perulangan tempatnya berada; blok bersarang harus diakhiri dengan titik koma.
- Fungsi `RETURNS SETOF record` dengan parameter `OUT` mengembalikan baris melalui `RETURN NEXT;`; fungsi skalar dengan parameter `OUT` mengembalikan baris keluaran saat eksekusi mencapai akhir.

## Desain

`PlSqlHost` adalah trait `!Send` tanpa biaya overhead; pemanggil meneruskannya melalui dispatch statis dalam satu core. Interpreter hanya meneruskan teks SQL dan parameter ke host; panggilan fungsi dan konversi tipe dalam ekspresi juga diselesaikan melalui host, sehingga lapisan ini tidak bergantung pada direktori atau I/O tipe.

`LoweredRoutine` adalah titik masuk beku setelah hasil kompilasi diturunkan ke `anydb_sql_vm`: ia menyimpan nama rutin dan blok masuk ke mesin virtual bersama, dan `run` dieksekusi pada core pemanggil dengan semantik ekspresi PostgreSQL. Representasi kompilasi dapat terus berkembang, sementara pemanggil hanya bergantung pada satu tanda tangan ini.

Kedalaman titik simpan `EXCEPTION` diekspos melalui `PlSqlHost::savepoint_depth`; ketika kedalaman lebih besar dari nol, `TableStore` menunda `kv_flush` optimistis untuk menghindari kunci yang sudah dipersistensi tidak dapat di-pop secara lokal.

Cache fungsi diindeks berdasarkan OID atau hash teks sumber, dan mempertahankan daftar LRU melalui linked list invasif; pencarian, promosi, dan pengusiran semuanya berwaktu `O(1)`.
