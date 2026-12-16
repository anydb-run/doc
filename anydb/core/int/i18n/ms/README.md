# anydb_int

Inti integer lebar tetap yang dikongsi oleh enjin anydb.

Merangkumi `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, dan `u128`. Semua operasi disemak: limpahan, pembahagian dengan sifar, dan anjakan tidak sah masing-masing mengembalikan ralat yang berbeza.

Nama jenis pembungkus mengikut lebar bit; `Int16` ialah integer bertanda 16 bit. Dalam dialek SQL, `int2`, `int4`, dan `int8` dinamakan mengikut bilangan bait, yang berbeza daripada penamaan lebar bit modul ini—ambil kira perbezaan ini apabila memetakan antara lapisan.

Tiada kebergantungan masa jalan luaran; dibina dengan `#![no_std]`. Pemformatan perpuluhan menggunakan penimbal tindanan, dengan destinasi output dipilih oleh pemanggil.

## Penggunaan

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Limpahan mengembalikan None; try_* mengekalkan sebab khusus.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Pengekodan/nyahkod binari menggunakan big-endian lebar tetap.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Teks perpuluhan dikeluarkan melalui Display, dengan menggunakan semula penimbal tindanan di bawahnya.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmetik semak, operasi bit, anjakan, serta pengekodan/nyahkod teks/binari yang dikongsi merentasi kesemua sepuluh lebar.
- `checked_*`: mengembalikan `None` apabila berlaku limpahan atau pembahagian dengan sifar, selaras dengan pustaka standard.
- `try_*`: penambahan, penolakan, pendaraban, pembahagian, dan baki mengembalikan `ExtIntError`, dengan membezakan `OutOfRange` daripada `DivisionByZero`.
- `parse_text`: penghuraian perpuluhan dengan tanda pilihan; jenis tak bertanda menolak tanda tolak, dan ruang putih ASCII di hadapan/akhir diabaikan.
- `ExtIntError`: `InvalidInput` (teks tidak terbentuk), `OutOfRange` (di luar julat), `DivisionByZero`, `InvalidShift`, dan `BufferTooSmall` (penimbal destinasi terlalu kecil).
- `encode_be` / `decode_be`: pengekodan/nyahkod bait big-endian lebar tetap; ketidakpadanan panjang mengembalikan ralat.
- `encode_memcmp` / `decode_memcmp`: pengekodan big-endian yang mengekalkan urutan, boleh digunakan semula untuk kunci indeks dan kes penggunaan serupa.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: penukaran rentas lebar; nilai di luar julat mengembalikan `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: jenis konkrit.
