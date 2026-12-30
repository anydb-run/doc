# anydb_int

Teras integer lebar tetap yang dikongsi oleh enjin anydb.

Merangkumi `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` dan `u128`. Semua operasi disemak: limpahan, pembahagian dengan sifar, dan anjakan tidak sah masing-masing mengembalikan ralat yang berbeza.

Nama jenis pembalut dinamakan mengikut lebar bit; `Int16` menandakan integer bertanda 16 bit. Dalam dialek SQL, `int2`, `int4` dan `int8` dinamakan mengikut bilangan bait, berbeza daripada cara penamaan lebar bit dalam modul ini—perbezaan ini perlu diberi perhatian semasa pemetaan merentasi lapisan.

Tiada kebergantungan masa jalan luaran; dibina menggunakan `#![no_std]`. Pemformatan perpuluhan menggunakan penimbal tindanan, dan sasaran keluaran ditentukan oleh pemanggil.

## Penggunaan

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Mengembalikan None apabila berlaku limpahan; try_* mengekalkan punca ralat yang spesifik.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Pengekodan/nyahkod binari menggunakan format big-endian lebar tetap.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teks perpuluhan dikeluarkan melalui Display, dengan penimbal tindanan diguna semula di peringkat bawah.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Operasi aritmetik dengan semakan, operasi bit, operasi anjakan, serta pengekodan/nyahkod teks/binari yang dikongsi oleh kesemua sepuluh lebar.
- `checked_*`: Mengembalikan `None` apabila berlaku limpahan atau pembahagian dengan sifar, selaras dengan kelakuan pustaka standard.
- `try_*`: Penambahan, penolakan, pendaraban, pembahagian dan modulo mengembalikan `ExtIntError`, serta membezakan antara `OutOfRange` dan `DivisionByZero`.
- `parse_text`: Penganalisisan perpuluhan yang menyokong tanda pilihan; jenis tidak bertanda akan menolak tanda negatif, manakala ruang kosong ASCII di hadapan dan belakang akan diabaikan.
- `ExtIntError`: `InvalidInput` (teks dengan format salah), `OutOfRange` (di luar julat), `DivisionByZero` (pembahagian dengan sifar), `InvalidShift` (anjakan tidak sah) dan `BufferTooSmall` (penimbal sasaran terlalu kecil).
- `encode_be` / `decode_be`: Pengekodan/nyahkod bait big-endian lebar tetap; mengembalikan ralat jika panjang tidak sepadan.
- `encode_memcmp` / `decode_memcmp`: Pengekodan big-endian yang mengekalkan urutan, boleh diguna semula untuk kunci indeks dan senario serupa.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Penukaran merentasi lebar; mengembalikan `OutOfRange` apabila di luar julat.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: jenis konkrit.
