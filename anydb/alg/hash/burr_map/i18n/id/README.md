# burr_map

Implementasi Bumped Ribbon Retrieval (BuRR) untuk pemetaan kunci-nilai statis hanya-baca, mendukung penyimpanan nilai dengan lebar bit berapa pun (1 hingga 64 bit), penggunaan ruang yang mendekati batas bawah teori informasi, tampilan salinan-nol tanpa persyaratan penyelarasan, serta kueri produk titik vektor bergelombang GF(2) berbasis `fearless_simd`.

${ ./bench.md }

## Fitur

- Implementasi murni `no_std` + `alloc`, tanpa kode `unsafe`
- Menggunakan sistem linear bergelombang berlapis dan ambang batas luapan penampung (bump threshold); elemen ekor dimasukkan ke zona fallback terurut dan presisi, sehingga memastikan keberhasilan pembangunan kumpulan kunci unik
- Nilai yang ditulis otomatis dipotong sesuai mask lebar bit; saat mengueri kunci yang tidak terdaftar, dikembalikan nilai sembarang dengan lebar bit yang sama
- Format serialisasi dengan penomoran versi ketat; saat mendekode, dilakukan verifikasi lengkap terhadap magic number, versi, lebar bit, tata letak, bit pengisi, dan redundansi akhir, serta mendukung peminjaman salinan-nol dari irisan byte dengan penyelarasan berapa pun
- Menyediakan produk titik SIMD tanpa percabangan dan kueri batch berselang empat jalur untuk lebar bit yang umum diselaraskan (8, 16, 32, 64 bit), serta beralih ke tingkat vektor acuan waktu kompilasi dalam lingkungan `no_std`

## Contoh Penggunaan

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Membangun pemetaan statis hanya-baca dengan lebar nilai 8 bit
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Setelah diserialisasi, langsung meminjam tampilan sebagai salinan-nol untuk kueri
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Deskripsi Antarmuka

### BurrMap

- `from_pairs`: Membangun pemetaan dari pasangan `(hash, val)` yang telah dipra-hashing; menolak hash duplikat dan lebar bit di luar batas
- `from_key_vals`: Membangun pemetaan setelah melakukan hashing pada kunci byte menggunakan `ihash::hash64`
- `get_hash` / `get_key`: Kueri satu kunci
- `get_batch`: Kueri hash batch, menulis awalan umum ke irisan input dan output
- `len` / `is_empty` / `bits`: Mengembalikan jumlah kunci, status kosong, dan lebar bit nilai
- `bytes` / `overhead_ratio`: Mengembalikan jumlah byte serialisasi lengkap dan rasio ruang tambahan relatif terhadap batas bawah ideal
- `to_bytes` / `from_bytes`: Mengode dan mendekode format biner dengan verifikasi ketat
- `as_ref`: Meminjam sebagai tampilan salinan-nol `BurrMapRef`

### BurrMapRef

- `from_bytes`: Memverifikasi tanpa alokasi heap dan meminjam irisan byte, tanpa persyaratan penyelarasan
- `get_hash` / `get_key` / `get_batch`: Antarmuka kueri yang konsisten dengan `BurrMap`
- `len` / `is_empty` / `bits`: Mengembalikan jumlah kunci, status kosong, dan lebar bit nilai

### Error

- `DuplicateKey`: Hash kunci duplikat terdeteksi di input
- `InvalidBits`: Lebar bit nilai berada di luar rentang `1..=64`
- `InvalidFormat`: Magic number, versi, flag cadangan, bit pengisi, atau byte akhir tidak sah
- `Truncated`: Buffer input berakhir sebelum selesai
- `InvalidLayout`: Aturan pada header, parameter lapisan, atau zona fallback dilanggar

## Dependensi Terkait

- [ihash](https://crates.io/crates/ihash): Hash nonkriptografis 64 bit berkecepatan tinggi yang deterministik
- [fearless_simd](https://crates.io/crates/fearless_simd): Abstraksi SIMD lintas platform tanpa `unsafe`
