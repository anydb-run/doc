# icode

Pustaka serialisasi biner berbasis kolom untuk Rust dan JavaScript.

Sisi Rust tidak memerlukan dependensi `serde`, melainkan mengimplementasikan penyandian dan penguraian melalui turunan `icode::Encode` dan `icode::Decode`; sisi JavaScript menyediakan penyandian, penguraian, serta pembuatan kode statis melalui [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), yang format alurnya dapat saling beroperasi dengan sisi Rust.

Hasilnya menggunakan format penyandian little-endian deterministik, sehingga mesin dengan arsitektur dan urutan byte yang berbeda tetap menghasilkan aliran byte yang identik.

Di bawah format frame yang sama, setelah menambahkan field dengan nilai default di ekor struktur, struktur lama dan baru dapat saling membaca. Rust mendukung peminjaman string dari input menggunakan `&str`.

Saat berupgrade dari format frame lama, baca terlebih dahulu data yang ada dengan decoder lama, lalu encode ulang dengan encoder baru. Perbarui sisi Rust dan JavaScript secara simultan. Ketika format lama dan baru co-exist, gunakan identifier versi eksternal untuk memilih decoder; jangan mengandalkan byte terakhir saja untuk menentukan format.

## Evaluasi Kinerja

${ ./bench.md }

## Penggunaan

### Rust

Kode lengkap yang dapat dijalankan dapat dilihat di [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Tipe yang belum mengimplementasikan Default dapat diinisialisasi dengan `#[icode(default = ...)]` saat terjadi kekurangan data saat penguraian.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Pertahankan urutan dan tipe kolom yang ada, lalu tambahkan kolom baru hanya di akhir struktur.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// `#[icode(default)]` tingkat kontainer membuat kolom yang tidak ditentukan secara individual menggunakan Default::default() sebagai default.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Penyandian dan penguraian dasar untuk struktur dan enum, dengan menurunkan `icode::Encode` dan `icode::Decode`
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Gunakan kembali Buffer untuk mengurangi alokasi heap antar-panggilan
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Uraikan kolom `&'a str` dengan meminjam tanpa penyalinan
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolusi kolom di akhir struktur dengan kompatibilitas dua arah (termasuk struktur bersarang)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Penjelasan antarmuka dan fitur turunan:

- `encode` / `decode`: Titik masuk untuk satu kali serialisasi dan deserialisasi.
- `Buffer`: Menggunakan kembali buffer kolom internal dan status penyandi antar-panggilan untuk menghindari alokasi memori berulang.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Mendukung trait penyandian dan penguraian yang dihasilkan oleh makro turunan; saat fitur `derive` default dinonaktifkan, hanya antarmuka inti dan implementasi manual yang dikompilasi.
- `#[derive(icode::Encode, icode::Decode)]`: Mendukung struktur bernama, struktur tuple, struktur unit, dan enum, serta mendukung parameter lifetime untuk peminjaman.

### JavaScript

Sisi JavaScript menyediakan penyandian dan penguraian melalui [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); contoh lengkap tersedia di [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Gunakan kombinator secara langsung untuk penyandian dan penguraian berbasis kolom
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. Evolusi kolom di akhir struktur dengan kompatibilitas dua arah
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum array renggang (lubang menandakan varian tanpa muatan)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Hasilkan modul penyandian dan penguraian JS yang diimpor sesuai kebutuhan berdasarkan deskripsi numerik
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

Penjelasan modul JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Penyandian dan penguraian dipisahkan menjadi kombinator mandiri; muatan struktur, tuple, dan enum semuanya dipetakan ke array berdasarkan posisi, lalu dioptimalkan secara selektif dengan packer.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Menghasilkan modul penyandian dan penguraian JS statis berdasarkan deskripsi tipe numerik, lalu mengeluarkannya secara massal melalui perintah baris `icode2js`.
- Daftar tipe lengkap, kode kesalahan, dan penjelasan pembuatan kode tersedia di [dokumentasi icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolusi dan Kompatibilitas Struktur

Struktur mencocokkan field berdasarkan posisi. Pertahankan urutan, tipe, dan cara encoding field yang sudah terkodekan, lalu tambahkan field dengan nilai default di ekor untuk membaca lintas versi. Aturan ini berlaku juga untuk struktur bersarang dan struktur dalam koleksi.

- Saat struktur baru membaca data lama, hanya kolom ekor yang hilang yang diisi dengan nilai default. Kolom yang sudah dideklarasikan ada tetapi terpotong akan mengembalikan error.
- Struktur lama yang membaca data baru akan melewati kolom ekor yang tidak dikenal dan membuang kolom-kolom tersebut saat mengodekan ulang. Jika perlu mempertahankan field ekstensi, program yang memahami struktur lengkap yang harus menulisnya kembali.
- Pertukaran urutan field bertipe sama dapat mengubah makna secara diam-diam. Tuple biasa dan payload enum tidak memiliki batas struktur yang independen; gunakan pembungkus struktur jika perlu ekstensi. Enum multi-variant yang menambahkan variant berisi struktur di ekor dengan jumlah variant baru nol dapat dibaca dua arah oleh versi lama dan baru; ekspansi enum single-variant menjadi multi-variant akan mengubah layout kolom label, dan tidak termasuk dalam ketentuan ini.
- Jaga keunikan kunci koleksi. Jika kunci yang berbeda digabung menjadi nilai yang sama setelah dibaca, `BTreeMap` dan `BTreeSet` akan mengembalikan `Error::DuplicateKey`.

Penjelasan atribut konfigurasi:

- `#[icode(default)]` (kolom): Menandai kolom baru yang ditambahkan di akhir struktur; jika data hilang, `Default::default()` dipanggil. Kolom non-skip setelah atribut ini juga harus ditandai dengan `default` atau `skip`.
- `#[icode(default)]` (struktur): Mengaktifkan `Default::default()` secara seragam untuk semua kolom dalam struktur yang tidak dikonfigurasi secara individual dan bukan merupakan skip; tipe kolom harus mengimplementasikan `Default`.
- `#[icode(default = ekspresi)]`: Menentukan ekspresi inisialisasi untuk field yang hilang, berlaku untuk tipe yang tidak mengimplementasikan `Default` atau yang memerlukan nilai default selain nol. `Self` dalam ekspresi menunjuk ke struktur atau enum asli, dan `return` hanya mengembalikan nilai awal field tersebut.
- `#[icode(skip)]`: Mengabaikan penyandian dan penguraian kolom tersebut; saat penguraian, kolom diisi dengan `Default::default()`, atau dapat ditentukan nilai awalnya dengan `#[icode(skip, default = ekspresi)]`.
- `#[icode(crate = jalur)]`: Menentukan jalur ekspansi makro saat `icode` diekspor ulang melalui crate pembungkus.

Saat seluruh field bersarang hilang, objek dikonstruksi mengikuti aturan inisialisasi field luar. Ambil contoh `EndpointV2` dalam ilustrasi, saat membaca endpoint lama yang ada dan `port` hilang, hasilnya `8080`. Jika seluruh endpoint hilang dan layer luar menggunakan `#[icode(default)]`, `EndpointV2::default()` yang di-derive akan mengatur port ke `0`.

## Format Frame

Setiap nilai akar dikodekan sebagai satu frame, yang berisi data kolom, metadata struktur dalam pre-order traversal, dan total panjang metadata yang ditulis secara byte-reverse. Integer metadata dan penghitung anomali kolom packed keduanya menggunakan LEB128 unsigned terpendek.

Saat tidak ada node struktur, frame masih menulis satu `0` di ekor. Misalnya `()` dikodekan sebagai `[0]`, dan `7u8` sebagai `[7, 0]`. Bahkan jika variant enum baru yang diperkenalkan pertama kali memperkenalkan struktur, selama frame ini tidak memakainya, layout frame variant yang ada tetap tidak berubah.

Grup kolom struktur hanya memancarkan node saat penghitung elemen lebih dari nol; koleksi kosong, `Option::None`, dan variant enum dengan penghitung nol tidak menghasilkan payload maupun menulis node. Node terlebih dahulu menulis header ringkas `(jumlah_field << 2) | (punya_payload << 1) | punya_pewaris`, kemudian hanya menulis jumlah byte payload tidak-nol dan jumlah byte metadata pewaris tidak-nol saat flag terkait bernilai 1. Jumlah field mengecualikan `skip` tetapi mencakup field nol-byte; panjang pewaris tidak mencakup node saat ini.

Misalkan jumlah field yang ditulis adalah `w`, jumlah field yang dibaca adalah `r`, dan panjang prefix wajib adalah `p`.

- Jika `w < p`, pen-decodean ditolak.
- Sebaliknya, baca `min(w, r)` kolom pertama. Setiap node bersarang menerapkan aturan ini secara independen.
- Saat `w <= r`, payload dan metadata pewaris dalam node ini harus habis tepat; `r - w` field sisanya menggunakan nilai default.
- Saat `w > r`, lewati bagian ekor yang tidak dikenal berdasarkan batas node, tanpa mem-parsing konten internal kolom yang tidak dikenal.

Aturan ini dapat diverifikasi berdasarkan tinggi pohon. Node daun menentukan prefix bersama berdasarkan jumlah field; bahkan jika kolom menempati nol byte, keberadaannya tetap dapat ditentukan. Setelah node parent membaca header node anak, ia terlebih dahulu memotong subtree berdasarkan dua panjang, lalu melakukan decode rekursif dalam slice tersebut. Dengan demikian, berapa pun jumlah kolom ekor yang dilengkapi atau dilewati oleh node anak, node parent membaca kolom saudara berikutnya dari akhir subtree. Setiap node yang dikunjungi hanya dibaca sekali; waktu untuk melompati subtree yang tidak dikenal independen dari ukuran subtree.

Jaminan ini mensyaratkan bahwa frame input valid dan kedua pihak menyepakati prefix bersama. Frame tidak membawa nama dan tipe field, sehingga tidak dapat secara otomatis mengenali pertukaran urutan field sama-lebar, dan tidak dapat memvalidasi semantik internal kolom ekor yang tidak dikenal.

## Validasi Kolom

- Setiap delta pada kolom bit-packed harus memenuhi `base + delta <= 255`; bit tinggi yang tidak terpakai di byte terakhir harus nol. Dekoder dapat terlebih dahulu membuktikan dengan lebar bit bahwa kolom tidak akan overflow, jika tidak, periksa per item.
- `PFOR` menggunakan window sirkular. Misalkan `d = (value - base) mod 256`. Ketika `d < 15`, nibble harus menulis `d` secara langsung. Nilai lainnya menulis marker `15`, dan byte asli disimpan ke tabel escape sesuai urutan marker. Marker dan entri tabel harus berkorespondensi satu-ke-satu.
- Kolom panjang menandai dengan `255` bahwa panjangnya disimpan di kolom bantu. Periksa terlebih dahulu bahwa setiap nilai bantu minimal `255`, kemudian periksa batas atas total panjang.
- Kamus string terlebih dahulu memvalidasi pengkodean UTF-8 setiap entri, kemudian melakukan pengecekan duplikat. Kandidat entri dengan hash yang sama dibandingkan per byte. Nomor baru dimulai dari `0` dan meningkat sesuai urutan kemunculan pertama; nomor yang sudah ada dapat berulang. Saat decode, per baris: periksa nomor terlebih dahulu, lalu kumpulkan jumlah byte baris tersebut dan periksa batas, terakhir konfirmasi semua entri telah digunakan.
- Encoder dapat memilih metode kompresi berdasarkan sampling. Dekoder hanya menentukan validitas berdasarkan data lengkap atau batas yang dapat dibuktikan.

## Batas Atas Decode

`decode` dan `Buffer::decode` secara default membatasi panjang ekspansi per kolom, dengan nilai default `DEFAULT_LIMIT` (`2^24`). Koleksi dihitung dari total elemen semua baris di kolom yang sama, array fixed-length dihitung dari jumlah elemen setelah diekspansi, string dihitung dari total byte UTF-8 setelah diekspansi. Rasio kompresi tidak memengaruhi batas.

`decode_with_limit(raw, max_len)` dan `Buffer::decode_with_limit(raw, max_len)` hanya menyesuaikan pemanggilan ini. Platform 64-bit dapat menentukan `0..=2^30-1`, platform 32-bit maksimum `2^27-1`; di luar rentang mengembalikan `Error::Len`. Saat mengodekan, batas decode default tidak diterapkan. Saat menangani data dalam volume besar, perlu mengatur batas yang memadai di sisi pembaca atau mengkodekan secara bertahap. Batas hanya membatasi kolom yang benar-benar di-decode dalam frame. Nilai default untuk field yang hilang dikonstruksi oleh kode lokal; pemanggil harus mengontrol secara terpisah overhead dan total penggunaan memori hasilnya.

## Desain Inti

- Little-endian deterministik: Semua bilangan bulat dan floating-point disandikan dengan urutan little-endian serta lebar bit yang tetap, sehingga aliran byte yang dihasilkan tidak bergantung pada urutan byte maupun lebar pointer platform.
- Penyimpanan berbasis kolom dan pemisahan bidang byte: Kolom dengan nama yang sama disimpan secara berurutan; bilangan bulat (setelah dikurangi nilai acuan frame) dan bilangan floating-point dipisahkan berdasarkan bidang byte efektif untuk meningkatkan korelasi lokal dengan `zlib` dan `zstd`.
- Penyandian kolom adaptif: Bidang byte memilih metode penyandian berdasarkan distribusi nilai, seperti konstanta, pengemasan lebar bit, tambalan anomali `PFOR`, atau saluran mentah; kolom string beralih antara konstanta, kamus bertingkat, dan saluran irisan mentah berdasarkan basisnya.
- Isolasi primitif vektor: Implementasi vektor yang bergantung pada arsitektur dipusatkan dalam trait inti internal yang seragam; arsitektur little-endian dialihkan ke jalur SIMD, sedangkan arsitektur lain serta sisa panjang mundur beralih ke implementasi skalar.
- Validasi kelengkapan decode: validasi frame tail, LEB128 canonical, bijeksi flag tidak-nol node, batas kolom, bit padding nol di ekor kolom terkompresi, nilai diskriminator enum, dan validitas UTF-8 berdasarkan aturan deterministik.

## Rincian Evaluasi Kinerja

${ ./bench/detail.md }
