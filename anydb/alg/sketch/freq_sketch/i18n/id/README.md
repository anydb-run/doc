# Estimasi Frekuensi Streaming

`freq_sketch` menggunakan ruang tetap untuk memperkirakan jumlah kemunculan kunci byte. Tanpa perlu menyimpan kunci asli, mendukung penulisan jumlah pengulangan sekaligus, dan dapat menggabungkan partisi berbeda di bawah konfigurasi yang sama.

## Penggunaan

Contoh menghitung jumlah kemunculan item yang sama di dua partisi.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Pemilihan Parameter

- `Sketch<W, D>` tersusun dari D baris, masing-masing baris memiliki W penghitung tanpa tanda. Menggunakan ruang penghitung sebesar 4 × W × D byte. Lebar baris harus merupakan pangkat dua yang lebih besar dari satu, dan jumlah baris harus bernilai positif. Total semua indeks baris maksimal menggunakan 64 bit; ukuran diperiksa pada saat kompilasi.
- `add` dan `estimate` hanya menghitung satu kali hash untuk kunci. Setiap baris menggunakan segmen bit yang tidak tumpang tindih untuk memilih slot; kueri mengambil nilai penghitung terkecil dari setiap baris. Tabrakan hash dapat membuat hasil sedikit lebih tinggi. Dengan jumlah baris tetap, memperlebar baris biasanya dapat mengurangi tabrakan.
- `add_hash` dan `estimate_hash` menggunakan kembali hash seragam yang sudah ada. Penomoran berurutan tidak dapat langsung digunakan sebagai hash. Semua fragmentasi, kueri, dan pembaruan harus menggunakan pengodean, algoritma hash, dan seed yang sama.
- `merge` mengakumulasi per slot; bobot kunci yang sama dalam fragmen akan dijumlahkan. Penggabungan berulang menyebabkan penghitungan ganda. Setelah satu slot mencapai `u32::MAX`, pertumbuhannya berhenti sehingga frekuensi yang melebihi nilai tersebut mungkin terhitung lebih rendah. `total` mengakumulasi total bobot secara terpisah dan berhenti setelah mencapai `u64::MAX`.

Pembaruan dan kueri masing-masing mengakses D slot, sedangkan penggabungan menelusuri seluruh tabel penghitungan.

## Penyimpanan dan Pemulihan

`write` menambahkan total bobot, lebar penghitungan, dan jumlah grup ke buffer byte. Setiap delapan slot ditandai dengan satu byte yang menandai posisi non-nol; hanya nilai non-nol yang ditulis. Seluruh tabel menggunakan pengkodean little-endian satu hingga empat byte berdasarkan nilai maksimumnya.

`read` membaca satu snapshot lengkap dan memverifikasi panjang serta bobot setiap baris. Setelah penghitungan jenuh, jumlah per baris dapat lebih rendah dari total bobot. Pemanggil bertanggung jawab mencatat batas snapshot serta menjaga konsistensi jumlah baris, lebar baris, pengkodean kunci, dan algoritma hash. Setelah pemulihan, pembaruan dan penggabungan tetap dapat dilanjutkan.
