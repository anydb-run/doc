# anydb_int

Teras integer lebar tetap yang dikongsi oleh enjin anydb.

Meliputi `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Semua operasi disertakan dengan pemeriksaan: limpahan, pembahagian dengan sifar, dan anjakan tidak sah masing-masing mengembalikan ralat yang jelas.

Nama jenis pembungkus dinamakan mengikut lebar bit; `Int16` ialah nombor bertanda 16 bit. Dalam dialek SQL, `int2`, `int4`, dan `int8` dinamakan mengikut bilangan bait, berbeza daripada penamaan lebar bit modul ini; pastikan perbezaan ini diambil kira semasa pemetaan antara lapisan.

Tiada kebergantungan masa jalan luaran; menggunakan `#![no_std]`. Pemformatan perpuluhan menggunakan penimbal tindanan, dan sasaran output ditentukan oleh pemanggil.

## Penggunaan

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Limpahan mengembalikan None; try_* mengekalkan sebab khusus.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Pengekodan dan penyahkodan binari menggunakan format big-endian lebar tetap.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teks perpuluhan dikeluarkan melalui Display, dengan lapisan bawah menggunakan semula penimbal tindanan.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Antara Muka

- `ExtInt`: Operasi pemeriksaan, operasi bit, anjakan, serta pengekodan dan penyahkodan teks dan binari yang dikongsi untuk sepuluh lebar.
- `checked_*`: Limpahan atau pembahagian dengan sifar mengembalikan `None`, selaras dengan pustaka standard.
- `try_*`: Penambahan, penolakan, pendaraban, pembahagian, dan baki mengembalikan `ExtIntError`, dengan perbezaan antara `OutOfRange` dan `DivisionByZero`.
- `parse_text`: Penganalisisan perpuluhan yang menyokong tanda positif atau negatif pilihan; jenis tidak bertanda menolak tanda negatif, dan ruang kosong ASCII di hujung dan permulaan akan diabaikan.
- `ExtIntError`: `InvalidInput` (teks tidak sah), `OutOfRange` (luar julat), `DivisionByZero`, `InvalidShift`, dan `BufferTooSmall` (penimbal sasaran tidak mencukupi).
- `encode_be` / `decode_be`: Pengekodan dan penyahkodan bait big-endian lebar tetap; panjang yang tidak sepadan mengembalikan ralat.
- `encode_memcmp` / `decode_memcmp`: Pengekodan big-endian yang mengekalkan urutan, untuk kegunaan semula dalam senario seperti kunci indeks.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Penukaran antara lebar; limpahan mengembalikan `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: Jenis-jenis khusus.
