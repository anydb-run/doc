# Histogram Kunci Berurutan

`ord_histogram` memproses kunci yang dapat diurutkan. Satu kali pengurutan menghasilkan frekuensi setiap kunci, posisi aslinya, dan koefisien korelasi antara posisi asli dengan urutan kunci, serta mendukung pembuatan histogram dengan jumlah bin yang berbeda. Cocok untuk byte string, bilangan bulat, dan kunci majemuk.

## Penggunaan

Kunci yang sama selalu berada di bin yang sama. Bahkan jika data populer melintasi posisi pembajakan target, frekuensinya tetap dipertahankan secara utuh.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Metode Estimasi

- `Ranked::new` mengurutkan berdasarkan kunci; kunci dengan nilai sama mengambil peringkat rata-rata. Frekuensi dikompresi dalam buffer yang sama, kovarians diakumulasi per grup. Koefisien korelasi untuk sampel kosong dan konstanta ditetapkan menjadi satu sesuai kesepakatan.
- `histogram` menyesuaikan target berdasarkan jumlah baris tersisa dan jumlah bin; setiap bin setidaknya mempertahankan satu kunci yang berbeda. Setiap bin mencatat kunci di kedua ujung beserta frekuensinya, jumlah baris kumulatif, dan jumlah nilai berbeda di dalam bin.
- `selectivity_eq` mencari posisi bin dengan pencarian biner. Frekuensi di titik ujung bin akurat; celah antabin mengembalikan nol. Kunci lain di dalam bin menggunakan frekuensi rata-rata setelah dua kunci ujung dihilangkan, sehingga bisa melebih-lebihkan frekuensi untuk kunci yang tidak ada.
- `selectivity_range` membedakan interval terbuka dan tertutup melalui `Bound`; dua kali pencarian biner sudah cukup untuk menyelesaikannya. Bin penuh dan titik ujung yang diketahui dihitung berdasarkan jumlah baris aktual. Jika kunci hanya memiliki urutan, jarak di dalam bin tidak dapat disimpulkan; untuk satu batas yang tidak diketahui diambil peringkat tengah di dalam bin, dan jika dua batas berbeda berada di bin yang sama, diperkirakan berdasarkan rentang ekspektasi pada posisi seragam. Untuk distribusi miring atau interval sempit, jumlah bin harus ditambah atau penghitungan akurat dipertahankan.

## Memori dan Kompleksitas

Pengurutan sampel memakan waktu O(n log n); setelah diurutkan, pembagian bin dilakukan secara linear berdasarkan jumlah kunci berbeda. Histogram hanya menyalin kunci batas, sehingga waktu kueri adalah O(log b) dengan b adalah jumlah bin. `into_counts` menyerahkan buffer pengurutan. `retain_frequent` memilih terlebih dahulu baru kemudian mengurutkan, mempertahankan prefiks berdasarkan frekuensi menurun dan kunci dengan frekuensi sama diurutkan meningkat. Keduanya mempertahankan kapasitas asli; jika hasil kecil perlu disimpan jangka panjang, kapasitas dapat dikurangi sesuai kebutuhan.

## Frekuensi yang Telah Diagregasi

Jika sudah tersedia frekuensi bilangan bulat positif yang meningkat ketat berdasarkan kunci, gunakan `Histogram::from_counts` untuk langsung membuat histogram. Waktu prosesnya meningkat secara linear seiring jumlah kunci berbeda dan tidak akan diperluas berdasarkan bobot. Urutan tidak berurutan, kunci duplikat, bobot nol, atau total yang melampaui batas akan mengembalikan `None`.

`compact_counts` menggabungkan bobot kunci berdekatan secara in-place ke kunci terbesar di dalam grup, cocok untuk penyimpanan statistik dengan batasan ruang. Jika kapasitas lebih dari satu, kunci terkecil dan terbesar dipertahankan, total bobot tetap sama. Nilai yang dikembalikan adalah galat kumulatif baris maksimum yang diperkenalkan pada penggabungan kali ini. Jika dilakukan beberapa kali kompresi, batas atas galat perlu diakumulasi. Bobot setelah kompresi tidak dapat digunakan sebagai frekuensi akurat untuk satu kunci tunggal.
