# Pengiraan Tanpa Duplikat Beraliran

`sampled_ndv` menerima hash 64 bit yang diagihkan secara seragam dan menyimpan sampel mengikut had kapasiti. Sesuai untuk statistik berpecah bagi penglawat, kekunci indeks, atau variasi peristiwa.

## Cara Penggunaan

Dua pecahan mempunyai sebahagian kekunci yang sama. Selepas digabungkan, setiap hash hanya dikira sekali.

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

## Ketepatan dan Penggabungan

Sebelum melampaui kapasiti buat pertama kali, hasilnya sama dengan bilangan hash berbeza. Pertembungan hash akan menggabungkan kekunci berbeza. Selepas melampaui had, kepersyaratan sifar berterusan pada bit rendah ditingkatkan secara beransur-ansur, dan anggaran asas ialah bilangan sampel yang disimpan didarab dengan songsangan kadar penyampelan. Jika kapasiti sangat kecil, sampel mungkin kosong dan hasilnya mungkin sifar. Jangan masukkan nombor berturutan secara langsung.

Pecahan berkongsi kapasiti, kod kekunci, algoritma hash dan benih yang sama. `merge` mengambil syarat penyampelan yang lebih ketat dan membuang duplikat. Penggabungan berulang atas sampel yang sama tidak akan menyebabkan pengiraan berulang.

Gunakan `mask()` dan `sample()` untuk menyimpan keadaan; urutan pengulangan tidak tetap. `Sketch::restore` menolak topeng bit rendah yang tidak bersambung, hash duplikat, hash yang tidak memenuhi syarat penyampelan, dan potret keadaan yang melampaui kapasiti. Pemanggil bertanggungjawab merekodkan algoritma, benih dan kapasiti.
