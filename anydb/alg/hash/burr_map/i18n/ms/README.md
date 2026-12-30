# burr_map

Implementasi Bumped Ribbon Retrieval (BuRR) untuk pemetaan kunci-nilai statik hanya-baca, menyokong penyimpanan nilai sebarang lebar bit (1 hingga 64 bit), kos ruang yang menghampiri batas bawah teori maklumat, paparan salinan-sifar tanpa keperluan penjajaran, serta pertanyaan hasil darab titik vektor GF(2) berjalur berasaskan `fearless_simd`.

${ ./bench.md }

## Ciri-ciri

- Implementasi `no_std` + `alloc` tulen, tanpa kod `unsafe`
- Menggunakan sistem linear berjalur berbilang lapisan dengan ambang limpahan tong (bump threshold); item hujung dimasukkan ke dalam zon undur jitu yang teratur, memastikan pembinaan set kunci unik berjaya
- Nilai ditulis dipotong automatik mengikut topeng lebar bit; pertanyaan untuk kunci yang tidak direkodkan akan mengembalikan sebarang nilai dengan lebar bit yang sama
- Format penjujukan ketat dengan nombor versi; semasa penyahjujukan, semakan penuh dilakukan terhadap nombor ajaib, versi, lebar bit, susun atur, bit pengisian, dan kependayaan hujung, serta menyokong peminjaman salinan-sifar bagi hirisan bait dengan sebarang penjajaran
- Menyediakan hasil darab titik SIMD tanpa cabang dan pertanyaan kelompok berselang-seli empat hala untuk lebar bit penjajaran bait yang lazim (8, 16, 32, 64 bit); dalam persekitaran `no_std`, beralih kepada tahap vektor penanda aras masa kompilasi

## Demonstrasi penggunaan

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bina pemetaan statik hanya-baca dengan lebar nilai 8 bit
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Selepas penjujukan, pinjam paparan salinan-sifar terus untuk pertanyaan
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

## Penerangan antara muka

### BurrMap

- `from_pairs`: Membina pemetaan daripada pasangan `(hash, val)` yang telah dipra-hasilkan; menolak hash berulang dan lebar bit yang melebihi had
- `from_key_vals`: Membina pemetaan dengan menghash kunci bait menggunakan `ihash::hash64`
- `get_hash` / `get_key`: Pertanyaan kunci tunggal
- `get_batch`: Pertanyaan hash kelompok; menulis awalan sepunya bagi hirisan input dan output
- `len` / `is_empty` / `bits`: Mengembalikan bilangan kunci, sama ada kosong, dan lebar bit nilai
- `bytes` / `overhead_ratio`: Mengembalikan jumlah bait penjujukan penuh dan nisbah ruang tambahan berbanding batas bawah ideal
- `to_bytes` / `from_bytes`: Pengekodan dan penyahjujukan format binari yang disemak dengan ketat
- `as_ref`: Meminjam sebagai paparan salinan-sifar `BurrMapRef`

### BurrMapRef

- `from_bytes`: Mengesahkan dan meminjam hirisan bait tanpa peruntukan heap, tanpa keperluan penjajaran
- `get_hash` / `get_key` / `get_batch`: Antara muka pertanyaan yang selaras dengan `BurrMap`
- `len` / `is_empty` / `bits`: Mengembalikan bilangan kunci, sama ada kosong, dan lebar bit nilai

### Error

- `DuplicateKey`: Hash kunci pendua wujud dalam input
- `InvalidBits`: Lebar bit nilai tidak berada dalam julat `1..=64`
- `InvalidFormat`: Nombor ajaib, versi, tanda simpanan, bit pengisian, atau bait hujung tidak sah
- `Truncated`: Penimbal input berakhir lebih awal
- `InvalidLayout`: Kekangan pada pengepala, parameter lapisan, atau zon undur telah dilanggar

## Kebergantungan berkaitan

- [ihash](https://crates.io/crates/ihash): Hash bukan kriptografi 64 bit yang deterministik dan berkelajuan tinggi
- [fearless_simd](https://crates.io/crates/fearless_simd): Abstraksi SIMD rentas platform tanpa `unsafe`
