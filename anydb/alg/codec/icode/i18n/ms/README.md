# icode

Perpustakaan pengantisanan binari kolum untuk Rust dan JavaScript.

Hujung Rust tidak memerlukan kebergantungan pada `serde`; pengkodan dan peleraian dilaksanakan melalui terbitan `icode::Encode` dan `icode::Decode`; hujung JavaScript menyediakan pengkodan, peleraian dan penjanaan kod statik melalui [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), serasi dengan format garis hujung Rust.

Hasil menggunakan format kodian hujung kecil yang pasti; mesin bersekedudukan dan susunan bait yang berbeza menghasilkan aliran bait yang konsisten.

Di bawah format bingkai yang sama, selepas medan dengan nilai lalai ditambah pada hujung struktur, struktur baharu dan lama boleh saling membaca antara satu sama lain. Rust menyokong penggunaan `&str` untuk meminjam rentetan daripada input.

Semasa menaik taraf daripada format bingkai lama, baca data sedia ada terlebih dahulu menggunakan penyahkod lama, kemudian kod semula menggunakan pengekod baharu. Kemas kini kedua-dua bahagian Rust dan JavaScript secara serentak. Apabila format baharu dan lama wujud bersama, gunakan penanda versi luaran untuk memilih penyahkod; format tidak boleh ditentukan hanya berdasarkan bait terakhir.

## Penilaian Prestasi

${ ./bench.md }

## Penggunaan

### Rust

Kod lengkap yang boleh dijalankan boleh didapati di [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Jenis yang tidak melaksanakan Default, apabila medan hilang semasa peleraian, diinisialisasi melalui `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Kekalkan susunan dan jenis medan asal tanpa perubahan, hanya tambah medan baharu di hujung struktur.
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

// Tahap kontena `#[icode(default)]` secara lalai menggunakan Default::default() untuk medan yang tidak dinyatakan secara individual.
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
  // 1. Pengkodan dan peleraian asas struktur serta enumerasi, terbitan `icode::Encode` dan `icode::Decode`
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

  // 2. Penggunaan semula Buffer, mengurangkan peruntukan timbunan antara panggil
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Peleraian peminjaman sifar salinan medan `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolusi medan hujung struktur serasi dua hala (termasuk struktur bersarang)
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

Penerangan antara muka dan ciri terbitan:

- `encode` / `decode`: Mata masuk pengantisanan dan peleraian tunggal.
- `Buffer`: Penggunaan semula penimbal kolum dalaman dan keadaan pengkod antara kali, mengelakkan peruntukan memori berulang.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Trait pengkodan dan peleraian yang dihasilkan oleh makro terbitan; apabila ciri `derive` lalai dilacurkan, hanya antara muka teras dan pelaksanaan manual dikompil.
- `#[derive(icode::Encode, icode::Decode)]`: Menyokong struktur bernama, struktur tuple, struktur unit dan enumerasi, serta menyokong dengan parameter kitaran hayat peminjaman.

### JavaScript

Hujung JavaScript menyediakan pengkodan dan peleraian melalui [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); contoh lengkap terdapat di [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Gunakan kombinator secara langsung untuk pengkodan dan peleraian kolum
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

// 2. Evolusi medan hujung struktur serasi dua hala
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumerasi tufah sukar (liang menunjukkan variasi tanpa muatan)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Jana mod pengkodan dan peleraian JS yang diimport mengikut keperluan berdasarkan penerangan nilai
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

Penerangan mod JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Pengkodan dan peleraian dipisahkan kepada kombinator berasingan; muatan struktur, tuple dan enumerasi semuanya dipetakan kepada susunan kedudukan, digandingkan dengan pembungkus untuk optimitasi goyang pokak mengikut keperluan.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Jana mod pengkodan dan peleraian JS statik berdasarkan penerangan jenis nilai, dan dikeluarkan secara kumpulan oleh baris perintah `icode2js`.
- Senarai jenis lengkap, kod ralat dan penerangan penjanaan kod terdapat di [dokumentasi icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolusi Struktur dan Keserasian

Medan dalam struktur dipadankan mengikut kedudukan. Dengan mengekalkan urutan, jenis dan kaedah pengekodan medan yang telah dikodkan, medan dengan nilai lalai boleh ditambah pada hujung untuk membolehkan pembacaan merentas versi. Peraturan ini juga terpakai kepada struktur bersarang dan struktur dalam koleksi.

- Apabila struktur baharu membaca data lama, ia hanya mengisi lajur hujung yang hilang dengan nilai lalai. Jika lajur yang telah diisytiharkan wujud dipotong, ralat akan dikembalikan.
- Struktur lama yang membaca data baharu akan melangkau lajur hujung yang tidak diketahui, dan lajur ini akan dibuang semasa pengekodan semula. Jika medan lanjutan perlu dikekalkan, ia hendaklah ditulis semula oleh program yang memahami struktur lengkap.
- Menukar urutan medan dengan jenis yang sama mungkin mengubah makna secara senyap. Tupel biasa dan muatan enumerasi tidak mempunyai sempadan struktur yang berasingan; apabila perlu diperluas, ia boleh dibalut dengan struktur. Untuk enumerasi berbilang varian, jika varian yang mengandungi struktur ditambah pada hujung dan bilangan varian baharu ialah sifar, versi baharu dan lama boleh dibaca secara dua hala; namun, memperluas enumerasi varian tunggal kepada enumerasi berbilang varian akan mengubah susun atur lajur label dan tidak termasuk dalam kategori ini.
- Kekalkan keunikan kunci dalam koleksi. Jika kunci yang berbeza digabungkan menjadi nilai yang sama selepas pembacaan, `BTreeMap` dan `BTreeSet` akan mengembalikan `Error::DuplicateKey`.

Penerangan atribut konfigurasi:

- `#[icode(default)]` (medan): Menanda medan baharu yang ditambah di hujung struktur; apabila hilang, `Default::default()` dipanggil; medan yang tidak dilangkau selepas atribut ini juga perlu ditanda `default` atau `skip`.
- `#[icode(default)]` (struktur): Mengaktifkan `Default::default()` secara seragam untuk medan dalam struktur semasa yang tidak dikonfigurasikan secara individual dan tidak dilangkau; jenis medan mesti melaksanakan `Default`.
- `#[icode(default = ungkapan)]`: Menentukan ungkapan pemula untuk medan yang hilang, sesuai untuk jenis yang tidak melaksanakan `Default` atau yang memerlukan nilai lalai bukan sifar. `Self` dalam ungkapan merujuk kepada struktur atau enumerasi asal, manakala `return` hanya mengembalikan nilai pemula bagi medan tersebut.
- `#[icode(skip)]`: Mengabaikan pengkodan dan peleraian medan tersebut; semasa peleraian, diisi melalui `Default::default()`, atau digabungkan dengan `#[icode(skip, default = ekspresi)]` untuk menetapkan nilai awal.
- `#[icode(crate = laluan)]`: Menentukan laluan pengembangan makro apabila `icode` dieksport semula melalui crate pembungkusan.

Apabila keseluruhan medan bersarang hilang, objek dibina mengikut peraturan pemula bagi medan luaran. Sebagai contoh, dalam `EndpointV2`, apabila membaca titik akhir lama yang sedia ada dan `port` tiada, nilai `8080` akan diperoleh. Jika keseluruhan titik akhir hilang dan medan luaran menggunakan `#[icode(default)]`, `EndpointV2::default()` yang terhasil akan menetapkan port kepada `0`.

## Format Bingkai

Setiap nilai akar dikodkan sebagai satu bingkai, yang mengandungi data lajur, metadata struktur yang disusun mengikut urutan, dan jumlah panjang metadata yang ditulis dalam urutan bait terbalik. Integer metadata dan bilangan anomali lajur yang dibungkus kedua-duanya menggunakan LEB128 tanpa tanda yang paling ringkas.

Apabila tiada nod struktur, `0` tetap ditulis pada hujung bingkai. Contohnya, `()` dikodkan sebagai `[0]`, manakala `7u8` dikodkan sebagai `[7, 0]`. Walaupun varian enumerasi baharu pertama kali memperkenalkan struktur, selagi bingkai ini tidak menggunakannya, susun atur bingkai bagi varian sedia ada tetap tidak berubah.

Kumpulan lajur struktur hanya menghasilkan nod apabila bilangan elemennya lebih besar daripada sifar; koleksi kosong, `Option::None` dan varian enumerasi dengan bilangan sifar tidak menghasilkan muatan dan tidak ditulis ke dalam nod. Nod terlebih dahulu menulis kepala padat `(bilangan_medan << 2) | (ada_muatan << 1) | ada_descendan`, kemudian hanya jika tanda yang sepadan ialah 1, ia menulis bilangan bait muatan bukan sifar dan bilangan bait metadata descendan bukan sifar. Bilangan medan tidak termasuk `skip`, tetapi termasuk medan bait sifar; panjang descendan tidak termasuk nod semasa.

Andaikan bilangan medan yang ditulis ialah `w`, bilangan medan yang dibaca ialah `r`, dan panjang awalan wajib ialah `p`.

- Apabila `w < p`, penyahkodan ditolak.
- Jika tidak, baca `min(w, r)` lajur pertama. Peraturan ini digunakan secara berasingan pada setiap nod bersarang.
- Apabila `w <= r`, muatan dan metadata keturunan dalam nod ini mesti habis tepat, dan baki `r - w` medan menggunakan nilai lalai.
- Apabila `w > r`, langkau ekor yang tidak diketahui mengikut sempadan nod, dan jangan huraikan kandungan dalaman lajur yang tidak diketahui.

Peraturan ini boleh disahkan mengikut ketinggian pokok. Nod daun menentukan awalan bersama berdasarkan bilangan medan, dan kewujudannya masih boleh ditentukan walaupun lajur mengambil sifar bait. Selepas nod induk membaca pengepala nod anak, ia terlebih dahulu memotong subtree mengikut dua panjang, kemudian menyahkod secara rekursif dalam hirisan tersebut. Oleh itu, tidak kira berapa banyak lajur ekor yang dilengkapi atau dilangkau oleh nod anak, nod induk membaca lajur saudara seterusnya dari penghujung subtree. Setiap nod yang dilawati dibaca sekali sahaja, dan masa untuk melangkau subtree yang tidak diketahui adalah tidak bergantung pada saiz subtree.

Jaminan ini memerlukan bingkai input yang sah dan persetujuan bersama tentang awalan bersama. Bingkai tidak membawa nama dan jenis medan, jadi ia tidak dapat mengenal pasti secara automatik pertukaran susunan medan yang sama lebar, dan juga tidak dapat mengesahkan semantik dalaman lajur ekor yang tidak diketahui.

## Pengesahan lajur

- Setiap delta dalam lajur terpaket bit mesti memenuhi `base + delta <= 255`, dan bit tinggi yang tidak digunakan dalam bait terakhir mesti sifar. Penyahkod boleh terlebih dahulu menggunakan lebar bit untuk membuktikan keseluruhan lajur tidak akan melimpah, jika tidak, semak item demi item.
- `PFOR` menggunakan tetingkap bulat. Biarkan `d = (value - base) mod 256`. Apabila `d < 15`, nibble mesti ditulis terus sebagai `d`. Nilai selebihnya ditulis dengan penanda `15`, dan bait asal disimpan dalam jadual escape mengikut susunan penanda. Penanda dan entri jadual mesti sepadan satu dengan satu.
- Lajur panjang menggunakan `255` untuk menandakan panjang yang disimpan dalam lajur tambahan. Semak dahulu bahawa setiap nilai tambahan sekurang-kurangnya `255`, kemudian semak had panjang keseluruhan.
- Kamus rentetan terlebih dahulu mengesahkan pengekodan UTF-8 setiap entri, kemudian menyemak pendua. Entri calon dengan cincangan yang sama dibandingkan bait demi bait. Nombor baharu bermula dari `0` dan meningkat mengikut urutan kemunculan pertama; nombor yang telah dilihat boleh berulang. Semasa menyahkod, baris demi baris semak nombor terlebih dahulu, kemudian jumlahkan bilangan bait baris itu dan semak had, akhirnya pastikan semua entri telah digunakan.
- Pengekod boleh memilih kaedah pemampatan berdasarkan persampelan. Penyahkod hanya menentukan kesahihan berdasarkan data lengkap atau had yang boleh dibuktikan.

## Had atas penyahkodan

`decode` dan `Buffer::decode` secara lalai mengehadkan panjang pengembangan mengikut lajur, dengan nilai lalai `DEFAULT_LIMIT` (`2^24`). Untuk koleksi, ia dikira berdasarkan jumlah keseluruhan elemen dalam semua baris bagi lajur yang sama; untuk tatasusunan panjang tetap, ia dikira berdasarkan jumlah elemen selepas pengembangan; untuk rentetan, ia dikira berdasarkan jumlah bait UTF-8 selepas pengembangan. Kadar pemampatan tidak menjejaskan had ini.

`decode_with_limit(raw, max_len)` dan `Buffer::decode_with_limit(raw, max_len)` hanya melaraskan had untuk panggilan kali ini. Platform 64-bit boleh menetapkan nilai antara `0..=2^30-1`, manakala platform 32-bit mempunyai had maksimum `2^27-1`; nilai di luar julat ini akan mengembalikan `Error::Len`. Semasa pengekodan, had atas penyahkodan lalai tidak digunakan. Apabila memproses data dalam kuantiti yang besar, had yang mencukupi perlu ditetapkan pada bahagian pembacaan atau data perlu dikodkan secara berperingkat. Had ini hanya menyekat lajur yang benar-benar dinyahkod dalam bingkai. Nilai lalai untuk medan yang hilang dibina oleh kod tempatan, dan pihak yang memanggil perlu mengawal kosnya serta penggunaan memori keseluruhan hasil secara berasingan.

## Reka Bentuk Teras

- Hujung kecil pasti: Semua integer dan titik terapung dikod mengikut susunan hujung kecil dan susunan lebar bit yang tetap; hasil aliran bait tidak bergantung pada susunan bait dan lebar penunjuk platform.
- Penyimpanan kolum dan pemisahan satah bait: Medan bersebut sama disimpan secara terkumpul bersebelahan; integer (selepas penolakan asas bingkai) dan titik terapung dipisahkan mengikut satah bait berkesan, meningkatkan keterhubungan tempatan untuk `zlib` dan `zstd`.
- Pengkodan kolum adaptif: Satah bait memilih pemalar, pembungkusan lebar bit, penampalan pangkalan `PFOR` atau saluran mentah berdasarkan taburan nilai; kolum rentetan menukar antara pemalar, kamus berperingkat dan saluran potongan mentah berdasarkan kardinaliti.
- Pengasingan primitif vektor: Pelaksanaan vektor berkaitan skedudukan disatukan dalam trait teras bersepadu dalaman; skedudukan hujung kecil disalurkan ke laluan SIMD, baki skedudukan dan panjang ekor kembali ke pelaksanaan skalar.
- Pengesahan kelengkapan penyahkodan: mengesahkan hujung bingkai, LEB128 yang distandardkan, pemetaan dwisisi bagi tanda nod bukan sifar, sempadan lajur, bit padding yang tidak digunakan pada hujung lajur termampat, nilai pembezaan enumerasi, dan kesahan UTF-8 mengikut peraturan deterministik.

## Butiran Penilaian Prestasi

${ ./bench/detail.md }
