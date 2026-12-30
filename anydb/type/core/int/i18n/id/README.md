# anydb_int

Inti integer lebar tetap yang dibagikan oleh mesin anydb.

Mencakup `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, dan `u128`. Semua operasi diperiksa: overflow, pembagian dengan nol, dan pergeseran tidak valid masing-masing mengembalikan kesalahan yang berbeda.

Nama tipe pembungkus dinamai berdasarkan lebar bit; `Int16` berarti integer bertanda 16 bit. Dalam dialek SQL, `int2`, `int4`, dan `int8` dinamai berdasarkan jumlah byte, berbeda dengan penamaan lebar bit di modul ini—perhatikan perbedaan ini saat melakukan pemetaan lintas lapisan.

Tidak ada dependensi runtime eksternal; dibangun menggunakan `#![no_std]`. Format desimal menggunakan buffer tumpukan, dan target output ditentukan oleh pemanggil.

## Penggunaan

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Mengembalikan None saat terjadi overflow; try_* mempertahankan penyebab kesalahan spesifik.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Pengodean/pendekodean biner menggunakan format big-endian lebar tetap.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teks desimal dikeluarkan melalui Display, dengan lapisan bawah menggunakan kembali buffer tumpukan.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Operasi aritmetika dengan pemeriksaan, operasi bit, pergeseran, serta pengodean/pendekodean teks/biner yang dibagikan oleh kesepuluh lebar tersebut.
- `checked_*`: Mengembalikan `None` saat terjadi overflow atau pembagian dengan nol, sesuai dengan perilaku pustaka standar.
- `try_*`: Penjumlahan, pengurangan, perkalian, pembagian, dan modulo mengembalikan `ExtIntError`, serta membedakan `OutOfRange` dan `DivisionByZero`.
- `parse_text`: Parsing desimal, mendukung tanda opsional; tipe tak bertanda akan menolak tanda negatif, dan spasi ASCII di awal serta akhir akan diabaikan.
- `ExtIntError`: `InvalidInput` (teks dengan format salah), `OutOfRange` (di luar rentang), `DivisionByZero` (pembagian dengan nol), `InvalidShift` (pergeseran tidak valid), dan `BufferTooSmall` (buffer target terlalu kecil).
- `encode_be` / `decode_be`: Pengodean/pendekodean byte big-endian lebar tetap; mengembalikan kesalahan jika panjangnya tidak cocok.
- `encode_memcmp` / `decode_memcmp`: Pengodean big-endian yang menjaga urutan, dapat digunakan kembali untuk kunci indeks dan skenario serupa.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konversi antar lebar; mengembalikan `OutOfRange` jika di luar rentang.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipe konkret.
