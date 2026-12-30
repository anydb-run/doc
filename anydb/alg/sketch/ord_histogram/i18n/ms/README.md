# Histogram kunci terurut

`ord_histogram` memproses kunci yang boleh diurut. Dengan sekali pengurutan, ia memperoleh kekerapan setiap kunci, kedudukan asal, dan pekali korelasi antara kedudukan kunci dengan urutan, serta menyokong pembinaan histogram mengikut bilangan tong yang berbeza. Sesuai untuk rentetan bait, integer, dan kunci komposit.

## Penggunaan

Kunci yang sama sentiasa diletakkan dalam tong yang sama. Walaupun titik panas merentasi kedudukan sasaran pembahagian tong, kekerapannya tetap dikekalkan sepenuhnya.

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

## Kaedah anggaran

- `Ranked::new` mengurut mengikut kunci, dan bagi kunci yang terikat, ia mengambil purata pangkat. Kekerapan dimampatkan dalam penimbal yang sama, dan kovarians dikumpul mengikut kumpulan. Bagi sampel kosong dan pemalar, pekali korelasi ditetapkan kepada satu mengikut kelaziman.
- `histogram` melaraskan sasaran berdasarkan baki baris dan bilangan tong, dengan setiap tong dikekalkan sekurang-kurangnya satu kunci yang berbeza. Setiap tong merekodkan kunci dan kekerapan pada kedua-dua hujung, bilangan baris terkumpul, serta bilangan nilai berbeza dalam tong.
- `selectivity_eq` menentukan kedudukan tong secara dwipartit. Kekerapan pada hujung tong adalah tepat, manakala jurang antara tong mengembalikan sifar. Bagi kunci lain dalam tong, ia menggunakan purata kekerapan selepas membuang kedua-dua hujung, yang mungkin melebih-lebihkan anggaran bagi kunci yang tidak wujud.
- `selectivity_range` membezakan antara selang tertutup dan terbuka melalui `Bound`, dan penyelesaiannya memerlukan dua kali dwipartit. Tong penuh dan hujung yang diketahui dikira berdasarkan bilangan baris sebenar. Apabila kunci hanya mempunyai urutan, jarak dalam tong tidak dapat disimpulkan; bagi satu sempadan yang tidak diketahui, ia mengambil pangkat tengah dalaman, manakala bagi dua sempadan berbeza yang berada dalam tong yang sama, ia menganggar rentang jangkaan berdasarkan kedudukan seragam. Bagi selang yang condong atau sempit, bilangan tong perlu ditambah, atau pengiraan tepat perlu dikekalkan.

## Memori dan kerumitan

Pengurutan sampel mengambil masa O(n log n), dan selepas itu, pembahagian tong dilakukan secara linear mengikut bilangan kunci yang berbeza. Histogram hanya menyalin kunci sempadan, dan pertanyaan mengambil masa O(log b), dengan b ialah bilangan tong. `into_counts` menyerahkan penimbal pengurutan. `retain_frequent` memilih dahulu kemudian mengurut, mengekalkan awalan mengikut urutan kekerapan menurun dan urutan menaik bagi kunci dengan kekerapan yang sama. Kedua-duanya mengekalkan kapasiti asal; jika hasil kecil dikekalkan untuk jangka masa panjang, kapasiti boleh dikurangkan mengikut keperluan.

## Kekerapan yang telah diagregat

Apabila kekerapan integer positif bagi kunci sedia ada meningkat secara tegas, gunakan `Histogram::from_counts` untuk membina histogram secara langsung. Masa yang diambil meningkat secara linear mengikut bilangan kunci yang berbeza, dan tidak akan dikembangkan mengikut pemberat. Susunan tidak teratur, kunci berulang, pemberat sifar, atau jumlah yang melimpah akan mengembalikan `None`.

`compact_counts` menggabungkan pemberat kunci bersebelahan secara setempat ke dalam kunci terbesar dalam kumpulan, sesuai untuk penyimpanan statistik yang mengehadkan julat. Apabila kapasiti melebihi satu, ia mengekalkan kunci terkecil dan terbesar, dengan jumlah pemberat tidak berubah. Nilai pulangan ialah ralat baris terkumpul maksimum yang diperkenalkan oleh penggabungan kali ini. Pengkompaan berulang perlu mengumpul batas atas ralat. Pemberat selepas pengkompaan tidak boleh digunakan sebagai kekerapan tepat bagi satu kunci.
