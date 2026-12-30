# blob_pack

Perpustakaan volume packing immutable untuk penyimpanan objek file kecil massal dan log key-value, diimplementasikan dengan Rust aman murni dan mendukung `no_std`. Mengombinasikan [ptr_mph](https://crates.io/crates/ptr_mph) dan [eliasfano](https://crates.io/crates/eliasfano) untuk membangun indeks tail ringkas, menjamin integritas dan nol false positive pada pembacaan rentang tunggal melalui CRC32C ganda.

Menggabungkan ribuan file kecil pada batas alignment menjadi volume packing read-only, menghilangkan overhead inode massal pada sistem file bawah, dan menyediakan planner pemilihan volume ruang amplifikasi recovery yang sepenuhnya stateless.

## Fitur

- Penulisan tambahan teralignasi: `PackBuilder` mendukung alignment pangkat dari 64 byte hingga 64 KiB, mengemas nomor, panjang, dan header verifikasi CRC32C secara berurutan
- Indeks tail ringkas: memanfaatkan minimum perfect hash dari [ptr_mph](https://crates.io/crates/ptr_mph) dan enkoding offset monotonic dari [eliasfano](https://crates.io/crates/eliasfano), dipadukan dengan verifikasi CRC32C slicing-by-8 ganda pada `PackTrailer` 48 byte
- Nol false positive pada pembacaan rentang tunggal: `PackIndexRef::locate` dan antarmuka batch tervektorisasi `locate_batch` memberikan interval baca rentang kandidat dalam waktu konstan, `decode_needle_record` memverifikasi nomor, panjang, dan CRC32C secara ketat; kunci yang tidak ada tidak akan mengembalikan false positive
- View volume penuh tanpa salin: `PackView` menyediakan pembacaan berdasarkan nomor dan iterator verifikasi berurutan
- Perencanaan recovery deterministik: `CompactionPicker` memilih volume berdasarkan urutan survival rate ascending, byte recoverable descending, dan nomor volume ascending dalam anggaran IO
- Implementasi nol `unsafe`, mendukung `no_std` dengan `alloc`

## Demo Penggunaan

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Packing objek kecil dengan alignment 64 byte.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Kueri view volume penuh tanpa salin di memori.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulasi pembacaan rentang tunggal jarak jauh berdasarkan trailer dan indeks.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Pemilihan deterministik volume packing untuk recovery kompresi.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Deskripsi Antarmuka

- `PackBuilder`: menambahkan objek kecil dan menghasilkan urutan byte immutable yang berisi isi, indeks tail, dan trailer
- `PackTrailer`: enkoding dan dekoding trailer tetap 48 byte, memverifikasi magic number, versi, bit reserved, alignment, dan CRC32C
- `PackIndexRef`: view tanpa salin yang hanya meminjam trailer dan indeks tail, menyediakan `locate` dan `span_at_phys`
- `PackView` dan `PackIter`: view tanpa salin dan iterator verifikasi berurutan untuk volume packing lengkap
- `decode_needle_record`: memverifikasi nomor, panjang, dan CRC32C yang dikembalikan oleh satu pembacaan rentang jarak jauh
- `CompactionPicker`, `CompactionPolicy`, dan `PackStat`: planner pemilihan volume recovery stateless
- `Error`: enumerasi error untuk build, parsing, dan verifikasi, mengimplementasikan `Display` dan `core::error::Error`
