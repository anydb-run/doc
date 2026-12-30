# xor_filter

Filter Binary Fuse statis, untuk lapisan filtrasi partisi SST pada LSM.

Saat menulis, key di-hash menjadi `u64` untuk membangun tabel; saat membaca hanya menjawab "pasti tidak ada" atau "mungkin ada", tanpa false negative. Fingerprint 8 bit pada 1 juta key sekitar 9 bits/key, tingkat false positive sekitar 0.4%, setiap query 3 akses memori.

Tidak bergantung pada `std`, hanya menggunakan `alloc`. Filter tidak self-describing: deskriptor, jumlah key, dan array fingerprint adalah seluruh konten; magic number, header, byte order, dan checksum menjadi tanggung jawab slot halaman SST eksternal. Sisi pembaca dapat langsung meminjam fingerprint dari blok cache, tanpa perlu mendekode seluruh filter.

## Performa

1 juta key, 100 ribu query, Apple M2 Max, build release. Tabel kecepatan menggunakan throughput, satuan juta operasi per detik, semakin tinggi semakin baik; tabel memori tetap semakin rendah semakin baik. Jalur pre-hash menerima `u64` yang sudah dihitung oleh lapisan atas, jalur ihash key mulai dari hash key mentah.

<!-- BENCH:BEGIN -->

![Perbandingan Performa](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementasi | Build M keys/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (pra-hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (tampilan cache) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementasi | bits/key | False positive | Memori |
| --- | ---: | ---: | ---: |
| xor_filter (pra-hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Perbandingan Akselerasi Vektor Lintas Platform

Uji langsung di Apple M2 Max menggunakan `cargo +nightly bench -p xor_filter --bench simd` (262144 kunci, 100.000 kueri; hasil semua jalur vektor dan skalar sepenuhnya identik):

- `FastLocalBloom` saat cocok: skalar 197.35 M kueri/s, vektor 368.69 M kueri/s, batch 405.07 M kueri/s
- `FastLocalBloom` saat tidak cocok: skalar 72.76 M kueri/s, vektor 379.43 M kueri/s, batch 429.46 M kueri/s
- `Ribbon` 7 bit saat cocok: skalar 22.09 M kueri/s, vektor 93.79 M kueri/s, batch 110.89 M kueri/s
- `Ribbon` 7 bit saat tidak cocok: skalar 22.57 M kueri/s, vektor 93.92 M kueri/s, batch 112.53 M kueri/s
- `Ribbon` 8 bit saat cocok: skalar 26.56 M kueri/s, vektor 175.78 M kueri/s, batch 247.82 M kueri/s
- `Ribbon` 8 bit saat tidak cocok: skalar 26.70 M kueri/s, vektor 175.50 M kueri/s, batch 253.93 M kueri/s
- `Bf8` deteksi batch: saat cocok 1046.87 M kueri/s, saat tidak cocok 982.24 M kueri/s

"Pre-hash" berarti input sudah berupa `u64` dari `ihash::hash64`, filter hanya melakukan satu kali rotasi bit berdasarkan seed, tidak menghitung hash lengkap. Saat membandingkan dengan `xorf` dan `xorfilter-rs`, lihat baris ini, ketiganya hanya menguji filter itu sendiri. "ihash key" mencakup biaya hash untuk setiap key, merepresentasikan waktu end-to-end dari byte key mentah masuk ke filter.

Jalur query untuk setiap key menggunakan 3 bacaan fingerprint, 3 operasi XOR, dan 1 perbandingan secara tetap, tanpa percabangan. Query batch 4-lane menginterleaving 12 bacaan, partisi kecil yang berada di L1 sekitar 10% lebih cepat dibanding query per-item.

Saat build, array fingerprint di-inisialisasi nol, slot yang tidak dialokasikan tetap 0, menghemat satu kali pengisian seluruh array. Build gagal di-retry maksimal 1000 kali, setiap kali hanya mereset array counter, flag okupansi slot, dan array fingerprint, tanpa alokasi ulang.

Saat build partisi, 4K key sekitar 11 bits/key, 32K key sekitar 9.75 bits/key, 64K key sekitar 9.5 bits/key, 1M key sekitar 9.0 bits/key; throughput query dari 4K ke 64K praktis tidak berubah. Penyimpanan contiguous bisa mengambil 64K key; penyimpanan per slot 4 KiB mengambil 32K key, jendela probe 3 KiB maksimal melintasi 2 slot, 64K selalu melintasi 2 slot.

Objek perbandingan adalah [xorf 0.13](https://crates.io/crates/xorf) dan [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 dan `xorfilter-rs` menggunakan nama library yang sama, `fusefilter` 0.1.0 tidak bisa dikompilasi di nightly saat ini, keduanya tidak dimasukkan ke benchmark otomatis.

`./bench.sh` akan menjalankan Criterion, membaca `target/criterion`, menghasilkan SVG, dan mengganti tabel serta gambar di atas. Jika upload gagal, file lokal `i18n/zh/bench.svg` tetap dipertahankan.

## Penggunaan

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Key yang sama saat menulis dan query harus menggunakan fungsi hash yang sama. Antarmuka key secara tetap menggunakan `ihash::hash64`. Jika lapisan atas sudah menghitung hash ini, gunakan antarmuka pre-hash untuk reuse, menghindari hash kedua.

## Antarmuka

### Build

- `Bf8::from_keys(&keys)`: menerima key mentah, secara internal menggunakan `ihash::hash64` untuk hash, sortir, dan deduplikasi.
- `Bf8::try_from_hashes(&hash_li)`: menerima hash dalam urutan apa pun, secara internal di-sortir dan deduplikasi, cocok untuk skenario di mana lapisan atas sudah menghitung hash.
- `Bf8::from_sorted_hashes(&hashes)`: membutuhkan urutan strictly increasing, menghemat sortir dan copy, cocok untuk hash yang sudah terurut di tahap build SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: merekonstruksi filter owned dari deskriptor dan fingerprint yang dimiliki caller. Caller harus memvalidasi crc32 dan panjang eksternal terlebih dahulu.
- `Scratch::with_capacity(key_n)`: memesan buffer sementara yang dapat di-reuse. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` mereuse buffer yang sama, menghindari alokasi ulang array peeling untuk setiap partisi. Buffer tidak di-serialize, array build murni sekitar 26 B/key, termasuk buffer hash sekitar 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (atau `with_key_count_and_bits`): pembangun filter Bloom berbasis blok dengan penyelarasan 64 byte untuk konstruksi satu kali lewat secara streaming; `push_hash` langsung mengatur bit tanpa menyimpan cache array hash penuh, `finish()` mengembalikan `None` saat input kosong, dan `byte_len_for_keys` dapat digunakan untuk memperkirakan jumlah byte alokasi di muka.

### Query

- `contains(hash)`: query terhadap `u64` yang sudah di-hash, tidak akan meng-hash ulang.
- `contains_key(key)`: query terhadap key mentah, secara internal di-hash menggunakan `ihash::hash64`.
- `contains_keys(keys, out)`: query batch terhadap key mentah, setiap key di-hash sekali, interleaving 4-lane.
- `contains_batch(hashes, out)`: query batch terhadap nilai pre-hash, hasil ditulis ke `out`.
- `contains_batch_vec(hashes)`: query batch terhadap nilai pre-hash, mengembalikan `Vec<bool>` yang baru di-allocate.

Antarmuka batch hanya memproses prefix bersama dari `keys` dan `out`, entri yang melampaui tetap mempertahankan nilai aslinya.

### Borrow dan Rekonstruksi

- `as_ref()`: meminjam filter tanpa copy.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: merekonstruksi view dari deskriptor dan slice fingerprint di blok cache, hanya memvalidasi layout dan panjang.
- `Filter::from_parts` menerima `Vec`, `Ref::from_parts` menerima slice; yang pertama memiliki fingerprint, yang kedua meminjam.
- `desc()` mengembalikan `Desc`, `fingerprint_li()` mengembalikan array fingerprint mentah.

`Bf8`, `Bf16`, `Bf32`, `Bf64` adalah alias untuk empat lebar fingerprint. Default menggunakan `Bf8`; untuk tingkat false positive yang lebih rendah gunakan `Bf16`, sekitar 18 bits/key, false positive sekitar 0.0015%.

### Probe Berbasis Slot

Array fingerprint SST dapat disimpan di slot mentah 4 KiB yang tidak kontigu. Saat ini tidak membangun `Ref`, langsung probe menggunakan `Desc`:

- `Desc::probe::<T>(hash)` mengembalikan `Probe { fingerprint, index_li }`, tiga indeks jatuh dalam tiga segmen kontigu, jendela sebesar `3 * seg_len`.
- Lapisan penyimpanan menggunakan `index * size_of::<T>()` untuk mengonversi offset byte, kemudian dibagi `slot_bytes` untuk mendapatkan nomor slot dan offset dalam slot, hanya memuat slot yang menutupi jendela (32K biasanya 1 sampai 2, 64K maksimal 3), memvalidasi crc slot lalu membaca tiga fingerprint dan XOR.
- `Desc::fingerprint_len()` mengembalikan total jumlah fingerprint, digunakan untuk memvalidasi cakupan slot.

Dengan Bf8, partisi 32K key memiliki `seg_len` 1024, jendela 3 KiB, maksimal melintasi 2 slot 4 KiB; partisi 64K key jendela 6 KiB, selalu melintasi 2 slot (Bf16 jendela 12 KiB, melintasi 3 slot).

### Meta Informasi

- `len()`: jumlah hash yang di-insert.
- `is_empty()`: apakah filter kosong.
- `bits_per_key()`: jumlah bit fingerprint per key.
- `bytes()`: jumlah byte array fingerprint, tidak termasuk header dan checksum eksternal.

## Format yang Di-Expose

Filter tidak menulis header, juga tidak menulis magic number. Slot halaman SST eksternal bertanggung jawab atas kind, nomor partisi, panjang, dan crc32, sehingga fingerprint yang sama dapat ditempatkan di halaman SST, cache, atau mmap, tanpa perlu di-dekode ulang.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: jumlah hash yang di-insert
- Array fingerprint: `seg_count_len + 2 * seg_len` elemen, lebar 8, 16, 32, atau 64 bit
- Byte order dan integritas: ditentukan oleh lapisan eksternal, tulis dan baca harus konsisten

Panjang array fingerprint ditentukan secara unik oleh deskriptor. `seg_len` adalah pangkat 2 tidak kurang dari 4, maksimal 1048576; `seg_count_len` adalah kelipatan bulat dari `seg_len`.

Filter kosong `n` bernilai 0, array fingerprint kosong, tetap dapat di-query.

## Kegagalan Build dan Korups

Build Binary Fuse dapat gagal pada input ekstrem, mengembalikan `Error::BuildFailed`, tidak akan panic. Jika build partisi gagal, bagi partisi menjadi dua dan build ulang; jika masih gagal, partisi tersebut tidak dibuatkan filter, jalur baca langsung query halaman data. Tidak fallback ke Bloom.

Kerusakan konten fingerprint tidak dapat dideteksi melalui validasi layout. Sisi pembaca harus memvalidasi crc32 eksternal terlebih dahulu, lalu memanggil `Ref::from_parts`; melompati validasi dapat menyebabkan key yang ada salah diklasifikasikan sebagai tidak ada. Layout tidak konsisten mengembalikan `Error::InvalidLayout` atau `Error::LengthMismatch`.

Implementasi ini bergantung pada [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror), dan [ihash](https://crates.io/crates/ihash), yang semuanya dapat digunakan dalam `no_std`. Saat fitur `std` diaktifkan, `FastLocalBloom`, `FastBloom`, dan `Ribbon` secara otomatis mengaktifkan akselerasi vektor lintas platform melalui `fearless_simd`; jika tidak diaktifkan, implementasi akan beralih ke mode skalar.
