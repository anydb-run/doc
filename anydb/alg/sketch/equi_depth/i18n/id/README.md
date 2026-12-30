# Histogram kedalaman sama

`equi_depth` memadatkan sampel numerik menjadi bin terurut untuk mengestimasi kepadatan titik tunggal, proporsi interval, dan statistik penggabungan shard. Setiap bin mencatat batas atas dan jumlah, sedangkan histogram menyimpan nilai minimum secara terpisah.

## Menggabungkan shard

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Memilih antarmuka

- `build` menerima sampel yang belum diurutkan, lalu mengurutkan sampel di tempat setelah menghilangkan nilai non-hingga. `from_sorted` memanfaatkan sampel hingga yang sudah terurut naik. Batas atas yang sama akan digabungkan, sehingga jumlah bin aktual bisa lebih sedikit dari batas maksimum.
- `merge` menggunakan dua kursor yang bergerak maju secara berurutan berdasarkan batas atas. Di dalam bin, jumlah kumulatif diestimasi berdasarkan distribusi seragam, lalu selisih antarbin dihitung. Waktu penggabungan meningkat secara linear seiring jumlah bin masukan, dan hanya ruang hasil yang dialokasikan. Jumlah total tetap tidak berubah; pembagian ulang bin akan mengurangi presisi, dan urutan penggabungan dapat memengaruhi distribusi.
- `selectivity_eq` menggunakan pencarian biner untuk menentukan bin tempat suatu nilai berada. Bin titik tunggal hanya cocok dengan nilai tersebut; jika nilainya di luar rentang, kepadatan bin tepi akan digunakan. `selectivity_range` mengestimasi proporsi cakupan interval tertutup; sisi yang hilang menunjukkan batas tak terbatas.
- Gunakan `lower()` dan `bucket_li()` untuk membaca nilai minimum dan bin. Histogram kosong dibuat dengan `Histogram::default()`. Saat memulihkan histogram non-kosong, `restore` memverifikasi bahwa batas atas meningkat secara berurutan, jumlah bernilai positif, dan totalnya tidak melampaui batas.
