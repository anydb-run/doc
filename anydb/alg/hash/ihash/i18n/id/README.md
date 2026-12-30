# ihash

Pustaka hash non-kriptografi lintas platform berbasis fungsi ronde AES, mendukung output yang dapat diperluas dan stream cipher yang dapat dialamatkan.

Dalam pengujian nyata pada 6 host `x86_64` dan `aarch64`, throughput slice panjang penuh menempati peringkat pertama dari 16 algoritma yang diuji, `HashMap` menempati peringkat pertama di antara algoritma yang lulus uji kualitas, dan 32 / 64 / 128 / 256 bit semuanya lulus tanpa satu pun kegagalan dari 20 set pengujian kualitas statistik [smhasher3](https://crates.io/crates/smhasher3) (untuk penggunaan non-kriptografi, tidak memberikan jaminan anti-tabrakan kriptografis).

Hash non-kriptografi umum sering menghadapi dua jenis trade-off rekayasa:

- Implementasi yang hanya mengejar kecepatan tabel hash tidak menjamin hasil yang konsisten lintas arsitektur.
- Implementasi yang hanya mengandalkan set instruksi perangkat keras tidak dapat dikompilasi di lingkungan WebAssembly atau tanpa ekstensi AES.

`ihash` menyediakan digest konsisten awalan 32 / 64 / 128 / 256 bit, aliran kunci streaming dengan panjang arbitrer, serta status tabel hash 8 byte.

Keluaran setara bit demi bit antara `x86_64`, `x86`, `aarch64`, cadangan T-table skalar bawaan ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) dan vektor perangkat lunak CPU murni ([fearless_simd](https://docs.rs/fearless_simd)), mendukung `#![no_std]` serta ekspor ABI C.

${ ./bench/overview.md }

## Penggunaan

Kode contoh lengkap tersedia di [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), perintah eksekusi:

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

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"cipher aliran non-kriptografis yang cepat";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("aliran  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Hasher stateful dan HashMap / HashSet bergaya standar.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "peta/himpunan = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Fallback SIMD CPU murni opsional (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Konfigurasi kompilasi

Disarankan mengaktifkan fitur AES perangkat keras dan SIMD dasar di `.cargo/config.toml` pada direktori root proyek atau workspace:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Mengapa perlu diaktifkan?

- Rust secara default hanya dikompilasi terhadap baseline instruksi umum terendah; tanpa mengaktifkan `+aes`, AES perangkat keras harus didispatch melalui tabel pointer fungsi saat runtime, sehingga compiler tidak dapat meng-inline-nya ke dalam loop probing `HashMap` dan titik pemanggilan kunci pendek `<= 128 B`.
- Setelah diaktifkan, `0..=128 B` dapat di-inline langsung lintas crate sebagai instruksi AES native; dengan `std` diaktifkan, `x86_64` untuk `> 128 B` tetap otomatis meningkatkan ke `AVX + AES`, `AVX2 + VAES`, atau `AVX-512F + VAES` berdasarkan deteksi runtime.
- Tingkat adopsi perangkat keras: Intel Westmere (2010), AMD Bulldozer (2011) dan `x86_64` setelahnya, serta prosesor `aarch64` server, desktop, dan mobile mainstream semuanya dilengkapi AES perangkat keras native.
- Lingkungan tanpa AES perangkat keras: hilangkan `rustflags` untuk otomatis menggunakan fallback T-table skalar bawaan; `RISC-V` dan `WebAssembly` tidak memerlukan konfigurasi tambahan; jika memerlukan akselerasi vektor perangkat lunak CPU murni, aktifkan fitur `cpu` dan panggil `ihash::cpu`.

## Antarmuka

### Antarmuka default tanpa seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, mengimplementasikan `std::io::Read` saat `std` diaktifkan
- `IHasher`: `new()`, `finish_u128()`, mengimplementasikan `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (di bawah `std` berupa seed acak independen per-thread, di bawah `no_std` fallback ke seed `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (tersedia saat `std` diaktifkan berdasarkan `hashbrown`, mendukung `new()` dan `with_capacity(cap)`)

### Modul Seed Eksplisit

Saat meneruskan seed `u64` tetap, panggil fungsi terkait di bawah `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (diturunkan dari `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (dua fungsi terakhir memerlukan `std`)

### Fallback Perangkat Lunak Murni dan Antarmuka C

- `ihash::cpu` (memerlukan fitur `cpu`): mencerminkan seluruh fungsi modul root, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (memerlukan `std`, berbagi `HashMapExt` / `HashSetExt` modul root) dan submodul `cpu::seed`, serta menyediakan entri `*_with_level`, `with_level`, dan `from_root_with_level` yang menentukan `fearless_simd::Level` untuk fungsi bebas, `Stream`, `IHasher`, `IBuildHasher`, dan konstruktor koleksi dengan seed.
- `ihash::c` (memerlukan fitur `c`): mengekspor simbol ABI C yang selaras dengan berkas header [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream`, serta entri `*_seed` terkait). Pustaka statis dapat dibangun dengan `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Sakelar Fitur

- `std` (aktif secara default): mengaktifkan `HashMap` / `HashSet`, dispatch set instruksi runtime, `std::io::Read`, dan seed tabel hash acak per-thread. Setelah dinonaktifkan, berada di lingkungan `#![no_std]`.
- `cpu`: mengaktifkan implementasi fallback AES + SIMD perangkat lunak murni `ihash::cpu`.
- `c`: mengekspor simbol C ABI stabil `ihash::c`.

## Output yang Diperluas dan Stream yang Dapat Dialamati

### Konsistensi prefiks dan pengalamatan acak

Hash tradisional hanya mengembalikan integer dengan panjang tetap; ketika membutuhkan lebih banyak byte pseudo-acak, sering kali perlu menambahkan salt dan menghitung ulang. `ihash` memperluas output menjadi aliran byte dengan panjang arbitrer:

- Prefiks identik bit-per-bit: `hash32`, `hash64`, `hash128`, `hash256` masing-masing identik bit-per-bit dengan 4, 8, 16, 32 byte pertama output `hash_xof` dan `Stream`; digest berbagai lebar dari input yang sama dapat dipotong sekaligus tanpa menghitung ulang.
- Pengalamatan waktu konstan: `Stream::seek(pos)` langsung menghitung keystream atau dekripsi XOR in-place pada offset byte arbitrer berdasarkan nomor blok, tanpa perlu menghasilkan byte sebelumnya secara berurutan.

### Kasus penggunaan

- Derivasi beberapa set parameter dari satu digest: sekali menghitung `hash256` atau membaca `hash_xof`, potong menjadi beberapa indeks Bloom filter, tabel bobot, atau vektor inisialisasi.
- Obfuskasi streaming terpecah dan pembacaan konkuren: beberapa thread memegang node root 256-bit yang sama, melakukan `seek` ke offset masing-masing, dan menjalankan `xor_keystream` secara paralel.
- Pengujian beban deterministik dan pembuatan korpus: melalui `Stream` hasilkan payload pseudo-acak berskala GB yang dapat direproduksi secara streaming, tanpa perlu pra-alokasi memori satu blok penuh.

`Stream` ditujukan untuk skenario obfuskasi aliran non-kriptografi berkecepatan tinggi; jika memerlukan kerahasiaan kriptografi dan jaminan ketahanan serangan, gunakan suite kriptografi standar.

## Perbandingan pilihan

Dalam pemilihan, selain throughput, perlu juga mengevaluasi lebar bit output, konsistensi lintas platform, dan ukuran struktur.

### Lebar Bit Output dan Ekstensi Streaming

| Algoritme | Lebar bit output    | Output diperluas | Pemosisian acak aliran output |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Mendukung        | Mendukung                     |
| gxhash    | 32 / 64 / 128       | Tidak mendukung  | Tidak mendukung               |
| lanehash  | 64 / 128            | Tidak mendukung  | Tidak mendukung               |
| xxh3      | 64 / 128            | Tidak mendukung  | Tidak mendukung               |
| foldhash  | 64                  | Tidak mendukung  | Tidak mendukung               |
| ahash     | 64                  | Tidak mendukung  | Tidak mendukung               |
| fxhash    | 32 / 64             | Tidak mendukung  | Tidak mendukung               |

32 / 64 bit cocok untuk tabel hash memori dan modulo sharding; untuk pengalamatan konten persisten, deduplikasi potongan konten, atau cache objek berskala miliaran, disarankan memilih 128 / 256 bit.

`ihash` memangkas ronde paruh atas melalui const generic waktu kompilasi, sehingga pemanggilan digest pendek tanpa overhead ronde tambahan.

### Konsistensi Lintas Platform dan Lingkungan Runtime

| Algoritme | Konsistensi lintas platform                               | Fallback tanpa AES perangkat keras | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Perangkat keras / implementasi perangkat lunak / skalar   | Mendukung                          | Mendukung    |
| gxhash    | Konsisten antarperangkat keras pada versi mayor yang sama | Kompilasi gagal                    | Mendukung    |
| lanehash  | Konsisten lintas platform                                 | Mendukung                          | Mendukung    |
| xxh3      | Konsisten lintas platform                                 | Mendukung                          | Mendukung    |
| foldhash  | Tidak dijamin                                             | Mendukung                          | Mendukung    |
| ahash     | Tidak dijamin                                             | Mendukung                          | Mendukung    |
| fxhash    | Tidak dijamin                                             | Mendukung                          | Mendukung    |

`foldhash`, `ahash`, dan `fxhash` ditujukan untuk tabel hash memori satu proses, tidak menjamin digest sama antararsitektur; verifikasi indeks persisten dan sharding cache lintas ujung memerlukan konsistensi bit-per-bit lintas platform.

### Ukuran Status dan Overhead Tabel Hash

Berikut adalah ukuran struct dari hasher streaming dan status seed tabel tiap pustaka pada target 64-bit (satuan: byte; status streaming `ahash` pada fallback perangkat lunak adalah 32 byte, dan 48 byte saat AES perangkat keras `x86_64` diaktifkan; saat `xxh3` menggunakan seed/kunci kustom, konstruktor dan status streaming masing-masing naik menjadi 216 dan 576 byte):

| Algoritme | Status streaming | Status seed tabel |
| -------- | -------: | ---------: |
| ihash     |                8 |                 8 |
| gxhash    |               16 |                16 |
| lanehash  |               48 |                24 |
| xxh3      |              384 |                 0 |
| foldhash  |               48 |                 8 |
| ahash     |               32 |                32 |
| fxhash    |                8 |                 0 |
| std       |               72 |                16 |

`IBuildHasher` dan `IHasher` keduanya hanya menempati 8 byte, sehingga penggunaan memori metadata lebih rendah saat memelihara banyak tabel kecil, dan hot path dapat langsung disimpan dalam satu register general-purpose 64-bit.

${ ./bench/quality.md }

## Prinsip desain

`ihash` memadukan difusi fungsi ronde AES satu instruksi dari [gxhash](https://docs.rs/gxhash), stripe paralel multi-jalur dari [lanehash](https://crates.io/crates/lanehash), dan pelipatan status satu register dari [foldhash](https://docs.rs/foldhash), memastikan setiap 16 byte input mengalami setidaknya satu transformasi status AES.

Pada waktu kompilasi, seed master tetap melalui `SplitMix64` menghasilkan semua konstanta ronde dan 16 kunci awal lalu dikemas dalam tabel konstanta read-only selaras 64 byte `TBL`; untuk fast path tanpa seed, `TBL` telah diperluas sebelumnya `sv0 = F(fin_li[6])` dan kunci pra-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, menghilangkan ekspansi seed pada setiap pemanggilan.

Berikutnya `F(x) = MixColumns(ShiftRows(SubBytes(x)))` menyatakan ronde AES lengkap tanpa kunci, `FL(x) = ShiftRows(SubBytes(x))` menyatakan ronde AES terakhir tanpa MixColumns, `+` menyatakan penjumlahan vektor wrapping dua jalur 64-bit `u64x2::wrapping_add`, kunci panjang broadcast empat kolom dinotasikan `lk = [len32; 4]` (saat `> 2048 B`, 32 bit tinggi dilipat menjadi `(len as u32) ^ ((len >> 32) as u32)`).

### Penyerepan bertingkat

| Rentang panjang | Jumlah jalur paralel | Struktur penyerapan dan pencampuran                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`      |                    1 | `16 B` dimuat sebagai satu blok utuh, `8..=15 B` menggunakan dua 8B pada awal dan akhir, `4..=7 B` menggunakan dua 4B pada awal dan akhir, `1..=3 B` mengambil sampel `[0, len >> 1, len - 1]`, `0 B` menggunakan vektor nol; jika seed tersedia, pertama-tama dilakukan ekspansi `sv = F([seed, seed] ^ c)`, dihitung `u = F(F(b ^ sv) ^ lk)`, lalu output dihasilkan melalui feed-forward `lo = F(u) + u`                                                              |
| `17..=32 B`     |                    2 | Dua jalur secara paralel menyerap 16B pada awal dan akhir untuk menghasilkan `a = F(b0 ^ k0)` dan `c = F(b1 ^ k1)`; jalur ke-0 terlebih dahulu mencampurkan `lk`, melalui satu putaran `F`, lalu digabungkan dengan jalur ke-1: `u = F(F(a ^ lk) ^ c)`; output feed-forward `lo = F(u) + u`                                                                                                                                                                              |
| `33..=64 B`     |                    4 | Empat jalur secara paralel menyerap masing-masing 32B dari awal dan akhir (`[ptr, ptr+16, end-32, end-16]`) untuk menghasilkan `l_i = F(b_i ^ key_i)`, lalu memasuki finalisasi asimetris 4 jalur                                                                                                                                                                                                                                                                        |
| `65..=128 B`    |                    4 | Pada putaran pertama, empat jalur menyerap 64B pertama `head[0..4]`; pada putaran kedua, jalur ke-`i` menyerap satu putaran `F` dengan input slot simetris `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`); tanpa putaran AES tambahan, pembatalan diferensial pada kunci sparse dan byte yang tumpang tindih dieliminasi                                                                                                                                                |
| `129..=512 B`   |                    4 | `129..=192 B` menggunakan jalur cepat 3 strip; sisanya diserap dalam strip 64B, bergantian antara urutan normal dan pertukaran slot setengah lebar `i ^ 2`; segmen akhir memproses `end - 128` dan `end - 64` sebelum digabungkan                                                                                                                                                                                                                                        |
| `513..=2048 B`  |                    8 | Dengan langkah 128B, setengah grup 64B diserap secara bergantian; segmen akhir melakukan pertukaran slot 32B `i ^ 2` di `end - 128`, lalu digabungkan menjadi 4 jalur berdasarkan `p_i = F(A_i) ^ A_{i+4}` (`A_i` adalah status setiap jalur setelah penyerapan)                                                                                                                                                                                                         |
| `> 2048 B`      |                   16 | Penyerapan dilakukan per strip 256B secara bergantian antara lintas grup (setengah grup `lo`/`hi` dipertukarkan) dan urutan normal, dengan pembacaan selalu mengikuti urutan alamat menaik; pada `x86` / `x86_64`, untuk `> 32 KiB`, prefetch cache L1 dilakukan 768..1152 B lebih awal; setelah segmen akhir `end - 256` diserap dengan pertukaran grup, pelipatan dua tahap (`m_i = F(A_i) ^ A_{i+8}`, lalu `p_i = F(m_i) ^ m_{i+4}`) dilakukan hingga menjadi 4 jalur |

### Finalisasi asimetris dan derivasi bit tinggi

Status 4 jalur `[l0, l1, l2, l3]` masuk ke finalizer asimetris untuk menghilangkan eliminasi linear kolom isomorfik dan distinguisher pemotongan:

1. Jalur 0 menjalankan ronde terakhir tanpa MixColumns dan XOR dengan jalur 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` satu instruksi `aese` menghilangkan `aesmc`, `x86` satu instruksi `aesenclast`).
2. Jalur 1 setelah satu ronde `F` melakukan penjumlahan vektor 64-bit dengan jalur 3 lalu interleave byte paruh tinggi-rendah: `q1 = zip_u8(F(l1) + l3)`, memecah keselarasan kolom dan saling meniadakan XOR.
3. Menggabungkan dua cabang dan melalui feed-forward aritmetika Davies-Meyer mengeluarkan 128 bit rendah: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Paruh atas 256-bit `hi` diaktifkan sesuai kebutuhan oleh const generic waktu kompilasi `const HI: bool` (`hash32` / `hash64` / `hash128` dipangkas tanpa overhead saat kompilasi), diturunkan dari `lo`, status campuran `mix` (finalisasi 4 jalur mengambil `q1`, `0..=16 B` mengambil `sv`, `17..=32 B` mengambil output jalur ke-1 `c`), kunci panjang `lk`, dan konstanta finalisasi melalui 3 ronde AES berantai: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Output yang diperluas dan stream cipher

`hash_xof` dan `Stream` menggunakan 32 byte output `hash256` sebagai node root `root`:

- Offset `0..32` langsung menyalin atau XOR slice terkait dari `root`, sehingga menjamin konsistensi prefiks bit-per-bit dengan `hash32` / `hash64` / `hash128` / `hash256`.
- Mulai dari byte ke-32, menjalankan 3 putaran AES-CTR ringkas dalam blok 16 byte: nomor blok `blk = (pos - 32) / 16` membangun penghitung `(blk, blk.wrapping_mul(M_CTR))`, tiga set kunci putaran diturunkan dari `root` dan konstanta stream: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, setelah 2 putaran `F` dan 1 putaran `FL`, diakhiri dengan XOR final `rk0` sebagai output.
- Jalur hardware menghitung secara paralel dengan 8 jalur 128-bit (`aarch64` NEON / `x86_64` AES-NI), 4 jalur 128-bit (32-bit `x86`), atau 4 jalur vektor lebar (`VAES256` 8 blok per iterasi, `VAES512` 16 blok per iterasi), mendukung lompatan offset sembarang secara langsung.

### Adaptasi perangkat keras dan fallback perangkat lunak

- Fusi AES dua semantik: pada waktu kompilasi `AesMode` membedakan `PreXor` (`aarch64` fusi makro native `aese + aesmc` dan T-table skalar) dan `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) urutan fusi XOR, hot loop tidak memasukkan instruksi XOR tambahan.
- Inline statis dan dispatch runtime: di bawah `std` didispatch sesuai kebutuhan ke `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON`, atau T-table skalar; saat `x86` / `x86_64` mengaktifkan `+aes,+sse2` pada waktu kompilasi, `0..=128 B` langsung di-inline, `> 128 B` tetap otomatis meningkatkan ke backend lebih lebar berdasarkan deteksi runtime.
- Vektor perangkat lunak murni ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` menggunakan T-table skalar 4×1 KiB diselaraskan 64 byte ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` menggunakan pemecahan blok pita 4/8 jalur; `> 2048 B` memajukan 16 jalur status secara rotasi di tempat dengan 32 grup dua pita per 4 kelompok 64B untuk menghilangkan overflow register; `>= 64 B` output streaming menggunakan 4 blok paralel 3 putaran SIMD CTR. Berdasarkan [fearless_simd](https://docs.rs/fearless_simd), distribusi kompilasi kondisional tanpa syarat platform: backend tabel byte lebar (NEON `TBL4`, AVX-512, WASM) menggunakan S-box tabel penuh; AVX2 / SSE4.2 menggunakan tabel bertingkat medan komposit `GF((2^4)^2)`; tanpa instruksi pencampuran byte perangkat keras, secara otomatis beralih ke T-table skalar, hasil tetap setara bit demi bit.

### Status tabel hash dan isolasi seed

`IHasher` memampatkan status streaming menjadi satu `u64` 8 byte: penulisan integer panjang tetap dan slice `0..=64 B` melalui fast path perkalian terlipat 64×64->128 bit, penulisan slice `> 64 B` fallback ke jalur AES 64-bit utama (output 128-bit `finish_u128` melakukan satu kali lagi perkalian terlipat pada status untuk menghasilkan 64 bit tinggi).

Saat `std` diaktifkan, `IBuildHasher::default()` mengambil slot seed yang diinisialisasi dari `RandomState` lokal thread, melakukan langkah rasio emas tanpa kunci, lalu melipatnya untuk menghasilkan seed independen per tabel, mempertahankan ukuran status 8 byte sekaligus menahan banjir hash lintas kunci/lintas tabel (uji perbandingan lihat [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
