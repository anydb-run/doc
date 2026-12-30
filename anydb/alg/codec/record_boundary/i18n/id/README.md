# Pemindaian batas rekaman lintas blok

Menemukan rekaman lengkap dari aliran byte yang dipotong sembarang. Pemindai mempertahankan status awal bidang, kutipan, dan pengescapean tanpa menyimpan masukan atau mengalokasikan memori. Cocok untuk membaca teks terpisah per blok atau mengirimkan rekaman yang telah disandikan per baris.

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

`Scanner::csv` menerima pemisah, tanda kutip, dan karakter pengescape secara berurutan. Hanya tanda kutip di awal bidang yang mengaktifkan mode kutipan. Jika tanda kutip dan karakter pengescape sama, dua tanda kutip berurutan menandakan tanda kutip literal. Hal ini tetap dapat dikenali dengan benar meskipun kedua byte tersebut berada di blok data yang berbeda. `Scanner::text` melewati satu byte setelah karakter pengescape.

`feed` hanya menerima bagian yang belum dipindai. Panjang yang dihitung dimulai dari awal irisan saat ini dan mencakup baris baru penutup. Saat batas tercapai, status diatur ulang secara otomatis, dan sisa irisan dapat diteruskan kembali. Mengembalikan `None` menandakan blok saat ini telah habis; status tetap dipertahankan untuk meneruskan blok berikutnya. Panggil `reset` jika rekaman saat ini dibatalkan.

`split` langsung meminjam rekaman dari buffer lengkap, dengan mempertahankan akhir baris dan bagian terakhir yang tidak diakhiri baris baru. Metode ini hanya membagi batas. Apakah kutipan yang tidak lengkap diterima saat masukan berakhir dan bagaimana kesalahan bidang dilaporkan ditentukan oleh parser tingkat atas.
