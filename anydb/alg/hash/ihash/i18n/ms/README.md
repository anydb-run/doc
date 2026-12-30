# ihash

Pustaka cincang bukan kriptografi merentas platform berasaskan fungsi pusingan AES, menyokong output boleh dikembangkan dan sifer aliran boleh dialamat.

Dalam ujian amali pada 6 hos `x86_64` dan `aarch64`, kelulusan potongan sepanjang penuh menduduki tempat teratas dalam 16 algoritma yang diuji, `HashMap` menduduki tempat teratas dalam kalangan algoritma yang lulus pemeriksaan kualiti, dan 32 / 64 / 128 / 256 bit lulus sepenuhnya tanpa sebarang kegagalan dalam 20 set ujian kualiti statistik [smhasher3](https://crates.io/crates/smhasher3) (kegunaan bukan kriptografi, tiada jaminan ketahanan pertembungan kriptografi).

Hash bukan penyulit umum sering menghadapi dua jenis pengorbanan kejuruteraan:

- Pelaksanaan yang hanya mengejar kelajuan jadual hash tidak menjamin kecocokan hasil lintas seni bina.
- Pelaksanaan yang hanya disasarkan ke set arahan perkakasan tidak dapat dikompil dalam persekitaran WebAssembly atau tanpa sambatan AES.

`ihash` menyediakan digest awalan yang konsisten bersaiz 32 / 64 / 128 / 256 bit, aliran kunci striming dengan panjang arbitrer, serta keadaan jadual hash bersaiz 8 bait.

Keluaran adalah sama bit demi bit antara `x86_64`, `x86`, `aarch64`, sandaran T-table skalar terbina dalam（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）dan vektor perisian CPU tulen（[fearless_simd](https://docs.rs/fearless_simd)）; menyokong `#![no_std]` serta eksport ABI C.

${ ./bench/overview.md }

## Penggunaan

Kod contoh lengkap boleh didapati di [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs)，arahan pelaksanaan：

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // API lalai tanpa benih (deterministik & bit-tepat merentas x86_64, aarch64, dan CPU tulen).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // API benih eksplisit terletak di bawah `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Sifer aliran boleh dicari (kunci tanpa benih lalai atau aliran kunci berbenih).
  let mut buf_li = *b"sifer strim pantas bukan kriptografi";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("strim  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Hasher stateful dan HashMap / HashSet gaya piawai.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "peta/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Sandaran SIMD CPU tulen pilihan (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Konfigurasi Kompilasi

Disyorkan untuk memindaikan ciri AES perkakasan dan SIMD asasi dalam `.cargo/config.toml` di direktori akar projek atau ruang kerja:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Mengapa perlu diaktifkan?

- Rust secara lalai hanya dikompilasi mengikut garis dasar arahan awam terendah; apabila `+aes` tidak diaktifkan, AES perkakasan perlu dihantar melalui jadual penunjuk fungsi masa jalan, pengkompil tidak dapat menyatukannya secara inline ke dalam gelung kuar `HashMap` dan titik panggilan kunci pendek `<= 128 B`.
- Selepas diaktifkan, `0..=128 B` boleh di-inline secara langsung merentas crate sebagai arahan AES asli; apabila `std` diaktifkan, `x86_64` untuk `> 128 B` masih dinaik taraf secara automatik melalui pengesanan masa jalan kepada `AVX + AES`, `AVX2 + VAES` atau `AVX-512F + VAES`.
- Tahap penyebaran perkakasan: Intel Westmere (2010), AMD Bulldozer (2011) dan semua `x86_64` selepasnya, serta pemproses `aarch64` pelayan utama dan desktop/mudah alih semuanya dilengkapi AES perkakasan asli.
- Persekitaran tanpa AES perkakasan: abaikan `rustflags` untuk secara automatik menggunakan sandaran T-table skalar terbina dalam; `RISC-V` dan `WebAssembly` tidak memerlukan konfigurasi tambahan; jika pecutan vektor perisian CPU tulen diperlukan, anda boleh mengaktifkan ciri `cpu` dan memanggil `ihash::cpu`.

## Antara muka

### Antara muka lalai tanpa benih

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; apabila `std` diaktifkan, melaksanakan `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, melaksanakan `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (di bawah `std` ialah benih rawak bebas setiap thread, di bawah `no_std` kembali kepada benih `0`)
- `HashMap<K, V>`、`HashSet<T>`、`Entry`、`OccupiedEntry`、`VacantEntry`、`HashMapExt`、`HashSetExt`（disediakan berdasarkan `hashbrown` apabila `std` diaktifkan，menyokong `new()` dan `with_capacity(cap)`）

### Modul benih eksplisit

Apabila menghantar benih `u64` tetap, panggil fungsi sepadan di bawah `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (diterbitkan daripada `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (dua yang terakhir memerlukan `std`)

### Sandaran perisian tulen dan antara muka C

- `ihash::cpu` (memerlukan ciri `cpu`): mencerminkan semua fungsi modul akar, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (memerlukan `std`, berkongsi `HashMapExt` / `HashSetExt` modul akar) dan submodul `cpu::seed`, serta menyediakan pintu masuk `*_with_level`, `with_level` dan `from_root_with_level` yang menentukan `fearless_simd::Level` untuk fungsi bebas, `Stream`, `IHasher`, `IBuildHasher` dan pembinaan koleksi berbenih.
- `ihash::c`（memerlukan ciri `c`）：meksport simbol ABI C yang selaras dengan fail pengepala [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h)（`ihash_hash32`、`ihash_hash64`、`ihash_hash128`、`ihash_hash128_out`、`ihash_hash256`、`ihash_hash_xof`、`ihash_xor_stream` serta titik masuk `*_seed` sepadan），pustaka statik boleh dibina dengan `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Suis ciri

- `std` (dihidupkan secara lalai): mengaktifkan `HashMap` / `HashSet`, penghantaran set arahan masa jalan, `std::io::Read` dan benih jadual cincang rawak setiap thread. Selepas dimatikan, berada dalam persekitaran `#![no_std]`.
- `cpu`: aktifkan implementasi simpanan perisian tulen AES + SIMD `ihash::cpu`.
- `c`: ekspor simbol ABI C stabil `ihash::c`.

## Output boleh lanjut dan aliran boleh alamat

### Konsistensi awalan dan kedudukan rawak

Cincangan tradisional hanya mengembalikan integer panjang tetap; apabila memerlukan lebih banyak bait pseudorawak, selalunya perlu menambah garam dan mengira semula. `ihash` mengembangkan output kepada aliran bait sebarang panjang:

- Awalan sama bit demi bit: `hash32`, `hash64`, `hash128`, `hash256` masing-masing sama bit demi bit dengan 4, 8, 16, 32 bait pertama output `hash_xof` dan `Stream`; digest berbilang lebar bit bagi input yang sama boleh dipotong sekali tanpa pengiraan semula.
- Kedudukan masa malar: `Stream::seek(pos)` mengira terus aliran kunci atau penyahsulitan XOR di tempat bagi mana-mana offset bait mengikut nombor blok, tanpa perlu menjana bait sebelumnya secara berurutan.

### Senario penggunaan

- Terbitkan berbilang set parameter daripada satu digest: kira `hash256` sekali atau baca `hash_xof`, potong kepada berbilang set indeks penapis Bloom, jadual pemberat atau vektor permulaan.
- Pengaburan aliran berpecah dan bacaan serentak: berbilang thread memegang nod akar 256 bit yang sama `seek` ke offset masing-masing dan melaksanakan `xor_keystream` secara selari.
- Ujian tekanan deterministik dan penjanaan korpus: jana muatan pseudorawak boleh ulang bersaiz GB secara aliran melalui `Stream`, tanpa praperuntukan memori blok penuh.

`Stream` untuk senario pengaburan aliran bukan kriptografi berkelajuan tinggi; apabila memerlukan kerahsiaan kriptografi dan jaminan rintangan serangan, gunakan suite kriptografi standard.

## Perbandingan pemilihan

Selain throughput, pemilihan juga perlu menilai lebar bit output, konsistensi merentas platform dan saiz struktur.

### Lebar bit output dan pengembangan penstriman

| Algoritma | Lebar bit output    | Output lanjutan | Pencarian rawak strim output |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Disokong        | Disokong                     |
| gxhash    | 32 / 64 / 128       | Tidak disokong  | Tidak disokong               |
| lanehash  | 64 / 128            | Tidak disokong  | Tidak disokong               |
| xxh3      | 64 / 128            | Tidak disokong  | Tidak disokong               |
| foldhash  | 64                  | Tidak disokong  | Tidak disokong               |
| ahash     | 64                  | Tidak disokong  | Tidak disokong               |
| fxhash    | 32 / 64             | Tidak disokong  | Tidak disokong               |

32 / 64 bit sesuai untuk jadual cincang memori dan modulo berpecah; pengecaman kandungan berterusan, deduplikasi blok kandungan atau cache objek peringkat bilion disyorkan menggunakan 128 / 256 bit.

`ihash` memangkas pusingan separuh kawasan tinggi melalui generik pemalar masa kompilasi, panggilan digest pendek tanpa overhed pusingan tambahan.

### Konsistensi merentas platform dan persekitaran masa jalan

| Algoritma | Konsisten merentas platform                       | Sandaran tanpa AES perkakasan | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Perkakasan / pelaksanaan perisian / skalar        | Disokong                      | Disokong     |
| gxhash    | Konsisten antara perkakasan versi utama yang sama | Gagal dikompil                | Disokong     |
| lanehash  | Konsisten merentas platform                       | Disokong                      | Disokong     |
| xxh3      | Konsisten merentas platform                       | Disokong                      | Disokong     |
| foldhash  | Tidak dijamin                                     | Disokong                      | Disokong     |
| ahash     | Tidak dijamin                                     | Disokong                      | Disokong     |
| fxhash    | Tidak dijamin                                     | Disokong                      | Disokong     |

`foldhash`, `ahash` dan `fxhash` ditujukan untuk jadual cincang memori satu proses, tidak menjamin digest sama merentas seni bina; pengesahan indeks berterusan dan pecahan cache merentas hujung memerlukan konsistensi bit demi bit merentas platform.

### Saiz keadaan dan overhed jadual hash

Berikut ialah saiz struktur pengurai aliran dan keadaan benih jadual setiap pustaka pada sasaran 64 bit (unit: bait; `ahash` di bawah sandaran perisian keadaan aliran ialah 32 bait, apabila AES perkakasan `x86_64` diaktifkan ialah 48 bait; `xxh3` dengan benih/kunci tersuai pembina dan keadaan aliran masing-masing meningkat kepada 216 dan 576 bait):

| Algoritma | Keadaan penstriman | Keadaan benih jadual |
| -------- | -------: | ---------: |
| ihash     |                  8 |                    8 |
| gxhash    |                 16 |                   16 |
| lanehash  |                 48 |                   24 |
| xxh3      |                384 |                    0 |
| foldhash  |                 48 |                    8 |
| ahash     |                 32 |                   32 |
| fxhash    |                  8 |                    0 |
| std       |                 72 |                   16 |

`IBuildHasher` dan `IHasher` masing-masing hanya menduduki 8 bait, penggunaan memori metadata lebih rendah semasa menyelenggara banyak jadual kecil, dan laluan panas boleh kekal terus dalam satu daftar tujuan umum 64 bit.

${ ./bench/quality.md }

## Prinsip Reka Bentuk

`ihash` menggabungkan penyebaran fungsi pusingan AES satu arahan [gxhash](https://docs.rs/gxhash), jalur selari berbilang laluan [lanehash](https://crates.io/crates/lanehash) dan lipatan keadaan daftar tunggal [foldhash](https://docs.rs/foldhash), memastikan setiap 16 bait input mengalami sekurang-kurangnya satu pusingan transformasi keadaan AES.

Pada masa kompilasi, benih induk tetap melalui `SplitMix64` menjana semua pemalar pusingan dan 16 kunci awal lalu disusun ke dalam jadual pemalar baca sahaja `TBL` sejajar 64 bait; untuk laluan pantas tanpa benih, `TBL` telah mengembangkan awal `sv0 = F(fin_li[6])` dan kunci pra-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, menjimatkan pengembangan benih setiap panggilan.

Di bawah, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` mewakili pusingan AES penuh tanpa kunci, `FL(x) = ShiftRows(SubBytes(x))` mewakili pusingan akhir AES tanpa campuran lajur, `+` mewakili penambahan vektor berpusing dua lorong 64 bit `u64x2::wrapping_add`, kunci panjang siaran empat lajur ditandakan `lk = [len32; 4]` (apabila `> 2048 B`, lipat 32 bit tinggi menjadi `(len as u32) ^ ((len >> 32) as u32)`).

### Penyerapan berperingkat

| Peringkat panjang | Bilangan laluan selari | Struktur penyerapan dan pencampuran                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`        |                      1 | `16 B` muat blok penuh, `8..=15 B` dua 8B di awal dan akhir, `4..=7 B` dua 4B di awal dan akhir, `1..=3 B` pensampelan `[0, len >> 1, len - 1]`, `0 B` ambil vektor sifar; jika ada benih, kembangkan dahulu `sv = F([seed, seed] ^ c)`, kira `u = F(F(b ^ sv) ^ lk)`, kemudian output suap depan `lo = F(u) + u`                                                                                                                           |
| `17..=32 B`       |                      2 | Dua laluan menyerap secara selari 16B di awal dan akhir untuk memperoleh `a = F(b0 ^ k0)` dan `c = F(b1 ^ k1)`; laluan 0 mula-mula mencampurkan `lk` melalui satu pusingan `F` kemudian bergabung dengan laluan 1: `u = F(F(a ^ lk) ^ c)`, output suap depan `lo = F(u) + u`                                                                                                                                                                |
| `33..=64 B`       |                      4 | Empat laluan menyerap secara selari 32B masing-masing di awal dan akhir (`[ptr, ptr+16, end-32, end-16]`) untuk memperoleh `l_i = F(b_i ^ key_i)`, masuk ke finalizer asimetri 4 laluan                                                                                                                                                                                                                                                     |
| `65..=128 B`      |                      4 | Pusingan pertama, empat laluan menyerap 64B pertama `head[0..4]`; pusingan kedua, laluan ke-`i` menyerap satu pusingan `F` dengan slot simetri `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) sebagai input; sifar pusingan AES tambahan menghapuskan pembatalan pembezaan kunci jarang dan bait bertindih                                                                                                                                 |
| `129..=512 B`     |                      4 | `129..=192 B` melalui laluan pantas 3 jalur; selebihnya menyerap secara berselang-seli dalam jalur 64B dengan tertib menaik dan penukaran slot separuh lebar `i ^ 2`, segmen ekor memproses `end - 128` dan `end - 64` kemudian digabungkan                                                                                                                                                                                                 |
| `513..=2048 B`    |                      8 | Dengan langkah 128B, serap separuh kumpulan 64B secara berselang-seli; segmen ekor melakukan penukaran slot 32B `i ^ 2` pada `end - 128`, kemudian digabungkan kepada 4 laluan mengikut `p_i = F(A_i) ^ A_{i+4}` (`A_i` ialah keadaan setiap laluan selepas penyerapan)                                                                                                                                                                     |
| `> 2048 B`        |                     16 | Mengikut jalur 256B, serap secara berselang-seli merentas kumpulan (`lo`/`hi` bertukar separuh kumpulan) dan tertib menaik, serta sentiasa membaca mengikut urutan alamat menaik; `x86` / `x86_64` pada `> 32 KiB` praambil 768..1152 B lebih awal ke cache L1; segmen ekor `end - 256` menyerap dengan pertukaran kumpulan, kemudian lipatan dua peringkat (`m_i = F(A_i) ^ A_{i+8}`, seterusnya `p_i = F(m_i) ^ m_{i+4}`) kepada 4 laluan |

### Penamatan asimetri dan terbitan bit tinggi

Keadaan 4 laluan `[l0, l1, l2, l3]` memasuki penamat asimetri untuk menghapuskan penyingkiran linear lajur isomorfik dan pembeza pemotongan:

1. Laluan 0 melaksanakan pusingan akhir tanpa campuran lajur dan XOR dengan laluan 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` satu `aese` menjimatkan `aesmc`, `x86` satu `aesenclast`).
2. Laluan 1 melalui satu pusingan `F` kemudian melakukan penambahan vektor 64 bit dengan laluan 3 dan menganyam bait separuh kawasan tinggi/rendah: `q1 = zip_u8(F(l1) + l3)`, memecahkan penjajaran lajur dan pembatalan XOR.
3. Gabungkan dua cabang dan melalui suapan ke hadapan Davies-Meyer aritmetik output 128 bit rendah: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Separuh kawasan tinggi 256 bit `hi` diaktifkan mengikut keperluan oleh generik pemalar masa kompilasi `const HI: bool` (`hash32` / `hash64` / `hash128` dipangkas tanpa overhed masa kompilasi), diterbitkan daripada `lo`, keadaan bercampur `mix` (4 laluan penamatan mengambil `q1`, `0..=16 B` mengambil `sv`, `17..=32 B` mengambil output laluan ke-1 `c`), kunci panjang `lk` dan pemalar penamatan melalui 3 pusingan AES bersiri: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Output boleh dikembangkan dan sifer aliran

`hash_xof` dan `Stream` menggunakan 32 bait output `hash256` sebagai nod akar `root`:

- Offset `0..32` menyalin terus atau XOR hirisan sepadan `root`, sekali gus menjamin konsistensi awalan bit demi bit dengan `hash32` / `hash64` / `hash128` / `hash256`.
- Mulai byte ke-32, jalankan 3 pusingan AES-CTR ringkas dalam blok 16 byte: nombor blok `blk = (pos - 32) / 16` membina pengira `(blk, blk.wrapping_mul(M_CTR))`, terbit 3 set kunci pusingan daripada `root` dan pemalar aliran iaitu `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, selepas 2 pusingan `F` dan 1 pusingan `FL`, tamat dengan XOR `rk0` sebagai output.
- Laluan perkakasan mengira secara selari mengikut 8 laluan 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 laluan 128 bit (`x86` 32 bit) atau 4 laluan vektor lebar (`VAES256` 8 blok setiap kali, `VAES512` 16 blok setiap kali), dan menyokong lompatan sesaran sewenang-wenangnya secara langsung.

### Penyesuaian perkakasan dan sandaran perisian

- Gabungan AES dwisemantik: pada masa kompilasi melalui `AesMode` membezakan `PreXor` (gabungan makro asli `aese + aesmc` `aarch64` dan T-table skalar) dengan `PostXor` (`aesenc` / `aesenclast` asli `x86` / `x86_64`) susunan gabungan XOR, gelung panas tidak memperkenalkan arahan XOR tambahan.
- Inline statik dan penghantaran masa jalan: di bawah `std` dihantar mengikut keperluan kepada `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` atau T-table skalar; apabila `x86` / `x86_64` mengaktifkan `+aes,+sse2` pada masa kompilasi, `0..=128 B` di-inline terus, `> 128 B` masih dinaik taraf secara automatik kepada backend lebih lebar mengikut pengesanan masa jalan.
- Vektor perisian tulen（[ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)）：`<= 128 B` menggunakan T-table skalar 4×1 KiB yang dipadankan 64 bait（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）；`129..=2048 B` menggunakan pembahagian jalur 4 / 8 laluan；`> 2048 B` pusingkan 16 laluan keadaan secara setempat dengan setiap kumpulan 32 set dwi-jalur yang memproses 4 hirisan keadaan 64B untuk menghapuskan limpahan daftar；`>= 64 B` keluaran penstriman menggunakan 4 blok selari 3 pusingan SIMD CTR；pengagihan kompilasi bersyarat sifar platform berdasarkan [fearless_simd](https://docs.rs/fearless_simd)，backend carian jadual bait lebar（NEON `TBL4`、AVX-512、WASM）menggunakan S-box jadual penuh，AVX2 / SSE4.2 menggunakan carian jadual menara medan komposit `GF((2^4)^2)`，apabila tiada penyusunan semula bait perkakasan，berganti secara automatik kepada T-table skalar，hasil sama bit demi bit.

### Keadaan jadual cincang dan pengasingan benih

`IHasher` memampatkan keadaan aliran kepada satu `u64` 8 bait: penulisan integer panjang tetap dan hirisan `0..=64 B` melalui laluan pantas pendaraban lipatan 64×64->128 bit, penulisan hirisan `> 64 B` kembali kepada laluan AES 64 bit utama (output 128 bit `finish_u128` melakukan satu lagi pendaraban lipatan pada keadaan untuk menjana 64 bit tinggi).

Apabila `std` diaktifkan，`IBuildHasher::default()` melaksanakan langkah nisbah emas tanpa kunci dari slot benih yang dimulakan oleh `RandomState` setempat bebenang，kemudian melipat dan menerbitkan benih bebas bagi setiap jadual，mengekalkan saiz keadaan 8 bait sambil menahan banjir hash merentasi kunci/jadual（rujuk [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) untuk ujian perbandingan）.

${ ./bench/detail.md }
