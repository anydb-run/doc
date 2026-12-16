# anydb_int

Inti bilangan bulat berlebar tetap yang digunakan bersama oleh mesin anydb.

Mencakup `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, dan `u128`. Semua operasi diperiksa: overflow, pembagian dengan nol, dan pergeseran tidak valid masing-masing mengembalikan kesalahan yang berbeda.

Nama tipe pembungkus mengikuti lebar bit; `Int16` adalah bilangan bulat bertanda 16 bit. Dalam dialek SQL, `int2`, `int4`, dan `int8` dinamai berdasarkan jumlah byte, yang berbeda dari penamaan berdasarkan lebar bit pada modul ini—ingat perbedaan tersebut saat memetakan antarlapisan.

Tanpa dependensi runtime eksternal; dibangun dengan `#![no_std]`. Pemformatan desimal menggunakan buffer tumpukan, dengan tujuan output ditentukan oleh pemanggil.

## Penggunaan

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow mengembalikan None; try_* mempertahankan alasan spesifiknya.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Penyandian/pendekodean biner menggunakan big-endian berlebar tetap.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teks desimal dikeluarkan melalui Display, dengan menggunakan kembali buffer tumpukan di baliknya.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmetika terperiksa, operasi bitwise, pergeseran, serta penyandian/pendekodean teks/biner yang digunakan bersama pada kesepuluh lebar.
- `checked_*`: mengembalikan `None` saat terjadi overflow atau pembagian dengan nol, konsisten dengan pustaka standar.
- `try_*`: penjumlahan, pengurangan, perkalian, pembagian, dan sisa pembagian mengembalikan `ExtIntError`, dengan membedakan `OutOfRange` dari `DivisionByZero`.
- `parse_text`: penguraian desimal dengan tanda opsional; tipe tanpa tanda menolak tanda minus, dan whitespace ASCII di awal dan akhir diabaikan.
- `ExtIntError`: `InvalidInput` (teks tidak berformat), `OutOfRange` (di luar rentang), `DivisionByZero`, `InvalidShift`, dan `BufferTooSmall` (buffer tujuan terlalu kecil).
- `encode_be` / `decode_be`: penyandian/pendekodean byte big-endian berlebar tetap; ketidaksesuaian panjang mengembalikan kesalahan.
- `encode_memcmp` / `decode_memcmp`: penyandian big-endian yang mempertahankan urutan, dapat digunakan kembali untuk kunci indeks dan kasus penggunaan serupa.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konversi antarlebar; nilai di luar rentang mengembalikan `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipe konkret.
