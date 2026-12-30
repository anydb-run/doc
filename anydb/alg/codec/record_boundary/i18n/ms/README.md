# Imbasan Sempadan Rekod Merentasi Blok

Mengesan rekod lengkap daripada mana-mana aliran bait yang dibahagikan. Pengimbas mengekalkan keadaan permulaan medan, petikan dan pengelakan, tanpa menyimpan input atau memperuntukkan memori. Sesuai untuk membaca teks bersempadan secara blok demi blok atau menghantar rekod yang telah dikodkan baris demi baris.

## Penggunaan

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` menerima pemisah, tanda petikan dan aksara pengelakan secara berturutan. Hanya tanda petikan pada permulaan medan yang mengaktifkan petikan. Apabila tanda petikan dan aksara pengelakan adalah sama, dua tanda petikan berturut-turut menandakan tanda petikan literal. Ini dapat dikenal pasti dengan betul walaupun kedua-dua bait tersebut tergolong dalam blok data yang berbeza. `Scanner::text` melangkau satu bait selepas aksara pengelakan.

`feed` hanya menerima bahagian yang belum diimbas. Panjang yang dikembalikan dikira dari permulaan hirisan semasa dan termasuk baris baharu penamat. Apabila sempadan ditemui, keadaan akan ditetapkan semula secara automatik, dan hirisan yang tinggal boleh terus dihantar. `None` yang dikembalikan menandakan blok semasa telah habis digunakan; keadaan dikekalkan untuk menghantar blok seterusnya. Panggil `reset` untuk meninggalkan rekod semasa.

`split` terus menggunakan rekod daripada penimbal yang lengkap, sambil mengekalkan akhir baris dan bahagian terakhir tanpa baris baharu. Ia hanya membahagikan sempadan. Sama ada petikan yang tidak lengkap diterima pada akhir input dan bagaimana ralat medan dilaporkan ditentukan oleh penghurai peringkat atasan.
