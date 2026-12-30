# Anggaran Kekerapan Penstriman

`freq_sketch` menganggar bilangan kemunculan kunci bait menggunakan ruang tetap. Ia tidak perlu menyimpan kunci asal, menyokong penulisan bilangan ulangan sekali, serta boleh menggabungkan serpihan berbeza di bawah konfigurasi yang sama.

## Penggunaan

Contoh mengira bilangan kemunculan produk yang sama dalam dua serpihan.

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

- `Sketch<W, D>` terdiri daripada D baris, dengan setiap baris mengandungi W kaunter tanpa tanda, menggunakan ruang kaunter sebanyak 4 × W × D bait. Lebar baris mestilah kuasa dua yang lebih besar daripada satu, manakala bilangan baris mestilah positif. Jumlah indeks semua baris tidak boleh melebihi 64 bit, dan saiz disemak semasa kompilasi.
- `add` dan `estimate` hanya mengira hash bagi kunci sekali sahaja. Setiap baris menggunakan segmen bit yang tidak bertindih untuk memilih slot, manakala pertanyaan mengambil nilai kaunter terkecil daripada semua baris. Pelanggaran hash boleh menyebabkan hasil lebih tinggi. Dengan bilangan baris tetap, meningkatkan lebar baris biasanya dapat mengurangkan pelanggaran.
- `add_hash` dan `estimate_hash` menggunakan semula hash seragam yang sedia ada. Nombor berurutan tidak boleh digunakan secara langsung sebagai hash. Semua serpihan, pertanyaan, dan kemas kini mesti menggunakan pengekodan, algoritma hash, dan benih yang sama.
- `merge` menjumlahkan mengikut slot, dan pemberat bagi kunci yang sama dalam serpihan akan ditambah. Penggabungan berulang akan menyebabkan pengiraan berganda. Apabila satu slot mencapai `u32::MAX`, ia berhenti meningkat, dan kekerapan yang melebihi nilai ini mungkin lebih rendah daripada nilai sebenar. `total` mengumpul jumlah pemberat secara berasingan dan berhenti meningkat apabila mencapai `u64::MAX`.

Kemas kini dan pertanyaan masing-masing mengakses D slot, manakala penggabungan menelusuri keseluruhan jadual kaunter.

## Penyimpanan dan Pemulihan

`write` menambah jumlah pemberat, lebar kaunter, dan kaunter kumpulan ke dalam penimbal bait. Setiap lapan slot ditandakan dengan satu bait untuk menunjukkan kedudukan bukan sifar; hanya nilai bukan sifar yang ditulis, dan keseluruhan jadual dikodkan dalam format little-endian dengan satu hingga empat bait mengikut nilai maksimum.

`read` membaca satu gambar lengkap dan mengesahkan panjang serta pemberat setiap baris. Selepas kaunter jenuh, hasil tambah baris mungkin lebih rendah daripada jumlah pemberat. Pihak pemanggil bertanggungjawab merekodkan sempadan gambar serta mengekalkan konsistensi bilangan baris, lebar baris, pengekodan kunci, dan algoritma hash. Selepas pemulihan, kemas kini dan penggabungan masih boleh diteruskan.
