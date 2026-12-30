# vacuum_filter

Penapis Vacuum dinamik, menyokong penulisan, pertemudian dan pemadaman berbeban tinggi, ditujukan untuk senario `no_std` dan vektor mudah alih.

Berasaskan pengalamat Alternate Range dan pemetaan involusi simetri oleh Wang & Zhou (VLDB), menyokong kadar penggunaan slot tinggi sambil mengekalkan locality. Apabila had rantai pengusiran dilampaui, semua penggantian dibuat balik secara songsang dan `Error::Full` dikembalikan, menjamin kunci yang telah ditulis tidak akan hilang.

Menyediakan `Vf8` dan `Vf16` dengan lebar cap jari berbeza, kedua-duanya membina teras padanan tong vektor tanpa `unsafe`; dalam persekitaran `no_std`, enjin dasar platform sasaran digunakan secara automatik.

${ ./bench.md }

## Penggunaan

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Padam satu kunci; kunci lain yang telah ditulis kekal boleh dicapai.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Pertanyaan pukal mengguna semula nilai pra-hash dan menggunakan padanan vektor berselang.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 mengurangkan kadar positif palsu; antara muka kekal simetri dengan Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Antara Muka

`Vf8` dan `Vf16` mendedahkan set kaedah simetri:

- `with_capacity(item_n)`: mengagihkan array tong mengikut sasaran kapasiti, secara automatik menangani sempadan kapasiti kosong dan kapasiti amat kecil.
- `insert_hash(hash)` / `insert_key(key)`: menulis nilai pra-hash atau kunci asal; apabila had pengusiran dilampaui, buat balik sepenuhnya dan kembalikan `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: memadankan slot cap jari tong utama dan tong sandaran secara selari.
- `contains_batch(hash_li, out)`: pertanyaan pukal mengikut prefiks bersama antara potongan input dan output.
- `delete_hash(hash)` / `delete_key(key)`: membuang satu salinan cap jari yang sepadan, dan mengembalikan sama ada pemadaman berjaya.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: membaca keadaan semasa dan kos penyimpanan cap jari.
- `clear()`: mengosongkan semua slot dan mengekalkan memori yang telah diagihkan.

## Jenis Ralat

- `Error::Full`: had pengusiran dicapai dan tidak dapat meneruskan penyisipan; semua penggantian telah dibuat balik.
- `Error::CapacityOverflow`: pengiraan kapasiti melebihi julat memori yang boleh dialamatkan.

## Ciri dan Ketergantungan

Ciri `std` diaktifkan secara lalai untuk membuka pengagihan arahan vektor masa laku; apabila ciri lalai dimatikan, hanya bergantung pada `alloc`.

- [ihash](https://crates.io/crates/ihash): pengiraan hash kunci asal.
- [fearless_simd](https://crates.io/crates/fearless_simd): padanan vektor selamat dan mudah alih.
