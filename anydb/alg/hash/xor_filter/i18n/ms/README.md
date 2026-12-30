# xor_filter

Penapis Binary Fuse statik, digunakan untuk lapisan penapisan partition SST dalam LSM.

Semasa penulisan, kunci di-hash kepada `u64` untuk membina jadual; bacaan hanya menjawab “pasti tidak wujud” atau “mungkin wujud”, tanpa negatif palsu. Cap jari 8-bit pada 1 juta kunci ialah kira-kira 9 bits/key, kadar positif palsu kira-kira 0.4%, dengan 3 akses memori setiap pertanyaan.

Tidak bergantung pada `std`, hanya menggunakan `alloc`. Penapis tidak menerangkan dirinya sendiri: deskriptor, bilangan kunci dan tatasusunan cap jari ialah keseluruhan kandungan; nombor magik, pengepala, tertib bait dan checksum menjadi tanggungjawab slot halaman SST luar. Bahagian baca boleh meminjam cap jari dalam blok cache secara terus, tanpa perlu menyahkod keseluruhan penapis.

## Prestasi

1 juta kunci, 100 ribu pertanyaan, Apple M2 Max, binaan release. Jadual kelajuan menggunakan throughput, unit ialah juta operasi sesaat, lebih tinggi lebih baik; jadual memori masih lebih rendah lebih baik. Laluan pra-hash menerima `u64` yang telah dikira oleh lapisan atas, laluan ihash key bermula dengan hashing daripada kunci asal.

<!-- BENCH:BEGIN -->

![Perbandingan prestasi](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Pelaksanaan | Bina M keys/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (pra-cincang) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (paparan cache) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Pelaksanaan | bits/key | Kadar positif palsu | Memori |
| --- | ---: | ---: | ---: |
| xor_filter (pra-cincang) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Perbandingan Pecutan Vektor Antara Platform

Ujian sebenar dijalankan pada Apple M2 Max menggunakan `cargo +nightly bench -p xor_filter --bench simd` (262144 kunci, 100,000 pertanyaan; hasil semua laluan vektor dan skalar adalah sama sepenuhnya):

- `FastLocalBloom` padanan: skalar 197.35 M query/s, vektor 368.69 M query/s, batch 405.07 M query/s
- `FastLocalBloom` tiada padanan: skalar 72.76 M query/s, vektor 379.43 M query/s, batch 429.46 M query/s
- `Ribbon` 7 bit padanan: skalar 22.09 M query/s, vektor 93.79 M query/s, batch 110.89 M query/s
- `Ribbon` 7 bit tiada padanan: skalar 22.57 M query/s, vektor 93.92 M query/s, batch 112.53 M query/s
- `Ribbon` 8 bit padanan: skalar 26.56 M query/s, vektor 175.78 M query/s, batch 247.82 M query/s
- `Ribbon` 8 bit tiada padanan: skalar 26.70 M query/s, vektor 175.50 M query/s, batch 253.93 M query/s
- `Bf8` penerokaan batch: padanan 1046.87 M query/s, tiada padanan 982.24 M query/s

“Pra-hash” bermaksud input sudah pun `u64` daripada `ihash::hash64`; penapis hanya melakukan satu putaran bit mengikut seed dan tidak mengira hash penuh lagi. Bandingkan dengan `xorf` dan `xorfilter-rs` pada baris ini; ketiga-tiganya hanya menguji penapis itu sendiri. “ihash key” merangkumi kos hash bagi setiap kunci, mewakili masa hujung-ke-hujung daripada bait kunci asal memasuki penapis.

Laluan pertanyaan bagi setiap kunci mempunyai 3 bacaan cap jari, 3 XOR dan satu perbandingan yang tetap, tanpa cabang. Pertanyaan kelompok 4 hala menyelang-nyelikan 12 bacaan; apabila partition kecil berada dalam L1, ia kira-kira 10% lebih pantas daripada pertanyaan satu demi satu.

Semasa pembinaan, tatasusunan cap jari dimulakan dengan sifar; slot yang belum diperuntukkan kekal 0, sekali gus mengelakkan satu pengisian penuh tatasusunan. Pembinaan yang gagal dicuba semula sehingga 1000 kali; setiap kali hanya tatasusunan kiraan, penanda penghunian slot dan tatasusunan cap jari ditetapkan semula, tanpa peruntukan semula.

Semasa pembinaan partition, 4K kunci menggunakan kira-kira 11 bits/key, 32K kunci kira-kira 9.75 bits/key, 64K kunci kira-kira 9.5 bits/key dan 1M kunci kira-kira 9.0 bits/key; throughput pertanyaan bagi 4K hingga 64K pada asasnya tidak berubah. Penyimpanan berturutan boleh mengambil 64K kunci; apabila disimpan mengikut slot 4 KiB, ambil 32K kunci, tetingkap prob 3 KiB merentasi paling banyak 2 slot, manakala 64K sentiasa merentasi 2 slot.

Perbandingan dibuat dengan [xorf 0.13](https://crates.io/crates/xorf) dan [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 dan `xorfilter-rs` menggunakan nama pustaka yang sama; `fusefilter` 0.1.0 tidak dapat dikompil dengan nightly semasa, jadi kedua-duanya tidak dimasukkan dalam penanda aras automatik.

`./bench.sh` akan menjalankan Criterion, membaca `target/criterion`, menjana SVG dan menggantikan jadual serta imej di atas. Jika muat naik gagal, fail tempatan `i18n/zh/bench.svg` akan dikekalkan.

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

Kunci yang sama mesti menggunakan fungsi hash yang sama semasa penulisan dan pertanyaan. Antara muka kunci sentiasa menggunakan `ihash::hash64`. Jika lapisan atas telah mengira hash ini, gunakan antara muka pra-hash untuk menggunakannya semula dan elakkan hash kali kedua.

## Antara muka

### Pembinaan

- `Bf8::from_keys(&keys)`：menerima kunci asal, secara dalaman menggunakan `ihash::hash64` untuk hash, isih dan buang duplikat.
- `Bf8::try_from_hashes(&hash_li)`：menerima hash dalam sebarang susunan, menyusun dan membuang duplikat secara dalaman, sesuai untuk senario apabila lapisan atas telah mengira hash.
- `Bf8::from_sorted_hashes(&hashes)`：memerlukan susunan menaik yang ketat, menjimatkan isihan dan penyalinan, sesuai untuk hash yang sudah tersusun semasa peringkat pembinaan SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`：membina semula penapis owned daripada deskriptor dan cap jari yang dimiliki oleh pemanggil. Pemanggil mesti terlebih dahulu mengesahkan crc32 luar dan panjang.
- `Scratch::with_capacity(key_n)` menyediakan ruang sementara yang boleh diguna semula. `from_keys_with`, `try_from_hashes_with` dan `from_sorted_hashes_with` menggunakan semula ruang sementara yang sama untuk mengelakkan peruntukan semula tatasusunan peeling bagi setiap partition. Ruang sementara tidak disirikan; tatasusunan pembinaan tulen kira-kira 26 B/key, manakala dengan penimbal hash kira-kira 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (atau `with_key_count_and_bits`): pembina penapis Bloom berblok selaras 64 bait yang direka untuk pembinaan satu laluan secara penstriman; panggil `push_hash` untuk menetapkan bit secara terus tanpa menyimpan tatasusunan hash lengkap, manakala `finish()` mengembalikan `None` apabila input kosong. Anda boleh menggunakan `byte_len_for_keys` untuk menganggar bilangan bait yang perlu diperuntukkan terlebih dahulu.

### Pertanyaan

- `contains(hash)`：menyemak `u64` yang telah di-hash, tidak akan menghash semula.
- `contains_key(key)`：menyemak kunci asal, dalaman menggunakan `ihash::hash64` untuk hash.
- `contains_keys(keys, out)`：menyemak kelompok kunci asal, setiap kunci hanya di-hash sekali, selang-seli 4 hala.
- `contains_batch(hashes, out)`：menyemak kelompok nilai pra-hash, keputusan ditulis ke `out`.
- `contains_batch_vec(hashes)`：menyemak kelompok nilai pra-hash, mengembalikan `Vec<bool>` yang baru diperuntukkan.

Antara muka kelompok hanya memproses awalan sepunya `keys` dan `out`; entri yang melebihi kekal dengan nilai asal.

### Peminjaman dan Pembinaan Semula

- `as_ref()`：meminjam penapis tanpa salinan.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`：membina semula paparan daripada deskriptor dan hirisan cap jari dalam blok cache, hanya mengesahkan susun atur dan panjang.
- `Filter::from_parts` menerima `Vec`, manakala `Ref::from_parts` menerima hirisan; yang pertama memiliki cap jari, yang kedua meminjamnya.
- `desc()` mengembalikan `Desc`; `fingerprint_li()` mengembalikan tatasusunan cap jari asal.

`Bf8`, `Bf16`, `Bf32` dan `Bf64` ialah alias bagi empat lebar cap jari. Lalai menggunakan `Bf8`; apabila memerlukan kadar positif palsu yang lebih rendah, gunakan `Bf16`, kira-kira 18 bits/key, dengan kadar positif palsu kira-kira 0.0015%.

### Prob Berasaskan Slot

Tatasusunan cap jari SST boleh disimpan dalam slot mentah 4 KiB yang tidak berturutan. Dalam keadaan ini, jangan bina `Ref`; gunakan `Desc` terus untuk prob:

- `Desc::probe::<T>(hash)` mengembalikan `Probe { fingerprint, index_li }`; tiga indeks terletak dalam tiga segmen berturutan, dengan tetingkap `3 * seg_len`.
- Lapisan storan menggunakan `index * size_of::<T>()` untuk menukar kepada offset bait, kemudian membahagi dengan `slot_bytes` untuk mendapatkan nombor slot dan offset dalam slot; hanya slot yang meliputi tetingkap dimuatkan (32K biasanya 1 hingga 2 slot, 64K paling banyak 3 slot), selepas mengesahkan crc slot, tiga cap jari dibaca dan di-XOR.
- `Desc::fingerprint_len()` mengembalikan jumlah cap jari, digunakan untuk mengesahkan julat liputan slot.

Dikira dengan Bf8, partition 32K kunci mempunyai `seg_len` 1024, tetingkap 3 KiB, merentasi paling banyak 2 slot 4 KiB; partition 64K kunci mempunyai tetingkap 6 KiB, sentiasa merentasi 2 slot（tetingkap Bf16 12 KiB, merentasi 3 slot）.

### Metainformasi

- `len()`：bilangan hash yang dimasukkan.
- `is_empty()`：sama ada penapis kosong.
- `bits_per_key()`：bilangan bit cap jari yang digunakan bagi setiap kunci.
- `bytes()`：bilangan bait tatasusunan cap jari, tidak termasuk pengepala luar dan checksum.

## Format Terdedah

Penapis tidak menulis pengepala dan juga tidak menulis nombor magik. Slot halaman SST luar bertanggungjawab untuk kind, nombor partition, panjang dan crc32; oleh itu cap jari yang sama boleh dimasukkan ke dalam halaman SST, cache atau mmap tanpa perlu dinyahkod semula.

- `Desc`：`seed`, `seg_len`, `seg_count_len`
- `n`：bilangan hash yang dimasukkan
- Tatasusunan cap jari：`seg_count_len + 2 * seg_len` elemen, dengan lebar 8, 16, 32 atau 64 bit
- Tertib bait dan integriti：ditentukan oleh lapisan luar; penulisan dan pembacaan mesti konsisten

Panjang tatasusunan cap jari ditentukan secara unik oleh deskriptor. `seg_len` ialah kuasa 2 yang tidak kurang daripada 4, maksimum 1048576; `seg_count_len` ialah gandaan integer bagi `seg_len`.

Penapis kosong mempunyai `n` 0, tatasusunan cap jari kosong, dan masih boleh ditanyakan.

## Kegagalan Pembinaan dan Kerosakan

Pembinaan Binary Fuse mungkin gagal di bawah input ekstrem dan mengembalikan `Error::BuildFailed`, tanpa panic. Jika pembinaan partition gagal, bahagikan partition kepada dua bahagian yang sama dan bina semula; jika masih gagal, penapis tidak dibina bagi partition itu dan laluan baca terus menyemak halaman data. Tidak kembali kepada Bloom.

Kerosakan kandungan cap jari tidak dapat dikesan melalui pengesahan susun atur. Bahagian baca mesti terlebih dahulu mengesahkan crc32 luar, kemudian memanggil `Ref::from_parts`; melangkau pengesahan mungkin menyalahtafsirkan kunci yang wujud sebagai tidak wujud. Susun atur yang tidak konsisten mengembalikan `Error::InvalidLayout` atau `Error::LengthMismatch`.

Pelaksanaan ini bergantung pada [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) dan [ihash](https://crates.io/crates/ihash), yang kesemuanya boleh digunakan dalam `no_std`. Apabila ciri `std` diaktifkan, `FastLocalBloom`, `FastBloom` dan `Ribbon` akan mengaktifkan pecutan vektor antara platform secara automatik melalui `fearless_simd`; jika tidak, ia akan beralih kepada pelaksanaan skalar.
