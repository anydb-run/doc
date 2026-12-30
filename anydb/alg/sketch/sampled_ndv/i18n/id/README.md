# Penghitungan deduplikasi streaming

`sampled_ndv` menerima hash 64 bit yang terdistribusi seragam dan menyimpan sampel sesuai batas kapasitas. Cocok untuk statistik berbasis fragment atas pengunjung, kunci indeks, atau jenis peristiwa.

## Penggunaan

Dua fragment memiliki sebagian kunci yang sama. Setelah digabungkan, setiap hash hanya dihitung sekali.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Akurasi dan penggabungan

Sebelum kapasitas pertama kali terlampaui, hasilnya sama dengan jumlah hash yang berbeda. Tabrakan hash akan menggabungkan kunci yang berbeda. Setelah kapasitas terlampaui, syarat bit nol berurutan di bit rendah secara bertahap diperketat; kardinalitas diperkirakan dengan mengalikan jumlah sampel yang disimpan dengan kebalikan laju pengambilan sampel. Jika kapasitas sangat kecil, sampel bisa kosong dan hasilnya bisa nol. Jangan langsung memasukkan nomor urut yang meningkat.

Semua fragment berbagi kapasitas, pengkodean kunci, algoritma hash, dan seed yang sama. `merge` mengambil syarat pengambilan sampel yang lebih ketat sebelum deduplikasi. Menggabungkan sampel yang sama berulang kali tidak akan menghitungnya secara berulang.

Gunakan `mask()` dan `sample()` untuk menyimpan status; urutan iterasi tidak tetap. `Sketch::restore` menolak mask bit rendah yang tidak berurutan, hash duplikat, hash yang tidak memenuhi syarat pengambilan sampel, serta snapshot yang melebihi kapasitas. Pemanggil bertanggung jawab mencatat algoritma, seed, dan kapasitas.
