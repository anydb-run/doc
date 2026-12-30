# Pengodean dan penguraian bilangan desimal ke biner

Mengonversi antara format numerik biner PostgreSQL dan koefisien desimal. Hanya membaca dan menulis isi bidang; prefiks panjang ditangani oleh pemanggil. Koefisien bilangan bulat umum langsung dikelompokkan di tumpukan, penguraian meminjam input, string desimal baru dibuat jika melebihi rentang bilangan bulat.

Paket ini menangani `NUMERIC`. Tanggal, waktu, dan interval ditangani oleh [pg_temporal_wire](../../../pg_temporal_wire) di ruang kerja yang sama. Konversi tipe basis data dan pemetaan kesalahan protokol dibiarkan di `db/pg/proto`.

## Penggunaan

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Koefisien dikalikan sepuluh pangkat skala negatif untuk mendapatkan nilai aktual. `write_i128` menerima skala nonnegatif, `write_coefficient` menerima string bilangan bulat desimal dengan tanda plus/minus opsional, dan juga mendukung skala negatif. `Special::write` menulis nilai bukan-numerik atau plus/minus tak hingga. Penulisan ditambahkan ke buffer yang sudah ada; jika parameter tidak valid, isi asli dipertahankan.

`Numeric::decode` memvalidasi seluruh data dan mengembalikan koefisien bilangan bulat beserta skala, teks desimal presisi, atau nilai khusus. Skala tampilan maksimal 16383, bobot berupa bilangan bulat pendek bertanda, dan jumlah kelompok berupa bilangan bulat pendek tak bertanda. Byte berlebih, kelompok tidak sah, dan digit nonnol yang melebihi presisi tampilan akan memicu kesalahan.
