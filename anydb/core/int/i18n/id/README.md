# anydb_int

Inti integer lebar tetap yang digunakan bersama oleh mesin anydb.

Menimpa `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Semua operasi dilengkapi pemeriksaan: overflow, pembagian dengan nol, dan pergeseran tidak sah masing-masing mengembalikan galat yang jelas.

Nama tipe pembungkus dinamai berdasarkan lebar bit; `Int16` berarti bilangan bertanda 16 bit. Tipe `int2`, `int4`, dan `int8` dalam dialek SQL dinamai berdasarkan jumlah byte, berbeda dengan penamaan lebar bit di modul ini, jadi perhatikan perbedaannya saat melakukan pemetaan lintas lapisan.

Tidak memiliki dependensi runtime eksternal, menggunakan `#![no_std]`. Formatasi desimal menggunakan penyangga tumpukan, sedangkan tujuan output ditentukan oleh pemanggil.

## Penggunaan

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Overflow mengembalikan None; try_* mempertahankan penyebab spesifiknya.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Penkodean dan penguraian biner menggunakan format big-endian lebar tetap.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teks desimal dikeluarkan melalui Display, dengan lapisan bawah menggunakan kembali penyangga tumpukan.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Antarmuka

- `ExtInt`: menyediakan operasi pemeriksaan, operasi bit, pergeseran, serta penkodean dan penguraian teks dan biner yang digunakan bersama oleh sepuluh lebar bit.
- `checked_*`: mengembalikan `None` jika terjadi overflow atau pembagian dengan nol, sesuai dengan pustaka standar.
- `try_*`: penjumlahan, pengurangan, perkalian, pembagian, dan sisa pembagian mengembalikan `ExtIntError`, yang membedakan `OutOfRange` dan `DivisionByZero`.
- `parse_text`: menguraikan bilangan desimal dan mendukung tanda plus atau minus opsional; tipe tak bertanda menolak tanda minus, serta spasi ASCII di awal dan akhir akan diabaikan.
- `ExtIntError`: `InvalidInput` (teks tidak sah), `OutOfRange` (di luar batas), `DivisionByZero`, `InvalidShift`, dan `BufferTooSmall` (penyangga tujuan terlalu kecil).
- `encode_be` / `decode_be`: penkodean dan penguraian byte big-endian lebar tetap; panjang yang tidak cocok mengembalikan galat.
- `encode_memcmp` / `decode_memcmp`: penkodean big-endian yang menjaga urutan, dapat digunakan kembali untuk skenario seperti kunci indeks.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konversi lintas lebar; overflow mengembalikan `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipe konkret.
