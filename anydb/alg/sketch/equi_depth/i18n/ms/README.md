# Histogram Kedalaman Sama

`equi_depth` memampatkan sampel nilai kepada tong yang tersusun untuk menganggar ketumpatan titik tunggal, nisbah selang, dan statistik penggabungan serpihan. Setiap tong merekodkan had atas dan bilangan, manakala histogram menyimpan nilai minimum secara berasingan.

## Penggabungan Serpihan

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

## Antara Muka yang Dipilih

- `build` menerima sampel yang tidak tersusun, membuang nilai bukan terhingga, kemudian menyusunnya di tempat. `from_sorted` menggunakan sampel terhingga yang sudah tersusun secara menaik. Had atas yang sama akan digabungkan, maka bilangan tong sebenar mungkin kurang daripada had maksimum.
- `merge` menggunakan dua penunjuk untuk bergerak maju mengikut had atas. Di dalam tong, bilangan terkumpul dianggar berdasarkan taburan seragam, kemudian perbezaan antara tong bersebelahan dikira. Masa penggabungan meningkat secara linear dengan bilangan tong input, dan hanya ruang untuk hasil yang diperuntukkan. Jumlah keseluruhan tidak berubah; pengagihan semula tong akan mengurangkan ketepatan, dan urutan penggabungan mungkin menjejaskan taburan.
- `selectivity_eq` menggunakan carian dwipart untuk menentukan tong bagi sesuatu nilai. Tong titik tunggal hanya dipadankan dengan titik tersebut; jika nilai melebihi julat, ketumpatan tong pinggir digunakan. `selectivity_range` menganggar nisbah liputan selang tertutup, dengan hujung yang hilang menandakan tiada had.
- Gunakan `lower()` dan `bucket_li()` untuk membaca nilai minimum dan tong. Histogram kosong dicipta dengan `Histogram::default()`. Apabila memulihkan histogram bukan kosong, `restore` mengesahkan bahawa had atas meningkat secara beransur-ansur, bilangan adalah positif, dan jumlah keseluruhan tidak melimpah.
