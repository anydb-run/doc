# blob_pack

Perpustakaan pelican pek tidak boleh diubah untuk penyimpanan objek fail kecil berskala besar dan log kekunci-nilai, dilaksanakan sepenuhnya dalam Rust selamat dan menyokong `no_std`. Gabungan [ptr_mph](https://crates.io/crates/ptr_mph) dan [eliasfano](https://crates.io/crates/eliasfano) membina indeks ekor yang padat, memastikan keutuhan dan sifar positif palsu untuk baca julat tunggal melalui pengesahan CRC32C dwi.

Menyatukan beribu-ribu fail kecil pada sempadan selaras menjadi pelican pek baca sahaja, menghapuskan kos inode berskala besar pada sistem fail asas, dan menyediakan perancang pemilihan pelican untuk pemulihan pengembangan ruang yang sepenuhnya tanpa keadaan.

## Ciri

- Penulisan tamahan selaras: `PackBuilder` menyokong penyelarasan kuasa dua dari 64 bait hingga 64 KiB, membungkus nombor, panjang, dan kepala pengesahan CRC32C bagi setiap rekod
- Indeks ekor padat: Memanfaatkan semula hash sempurna minimum [ptr_mph](https://crates.io/crates/ptr_mph) dan pengkodan pepasu monoton [eliasfano](https://crates.io/crates/eliasfano), dilengkapi pengesahan CRC32C slicing-by-8 dwi pada `PackTrailer` 48 bait
- Sifar positif palsu untuk baca julat tunggal: `PackIndexRef::locate` dan antara muka batch vektor `locate_batch` memberikan julat baca calon dalam masa tetap, `decode_needle_record` mengesahkan nombor, panjang, dan CRC32C secara ketat; kekunci yang tiada tidak akan mengembalikan positif palsu
- Pelican penuh tanpa salinan: `PackView` menyediakan baca mengikut nombor dan pemeterai pengesahan berurutan
- Perancangan pemulihan deterministik: `CompactionPicker` memilih pelican dalam belanjaan IO mengikut kadar survival menaik, bait boleh pulih menurun, dan nombor pelican menaik
- Implementasi tanpa `unsafe`, menyokong `no_std` dengan `alloc`

## Panduan Penggunaan

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pek objek kecil dengan penyelarasan 64 bait.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Tontonan pelican penuh tanpa salinan dalam memori.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulasi baca julat tunggal jarak jauh berdasarkan blok ekor dan indeks.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Pemilihan deterministik pelican pek untuk pemulihan dan pemadatan.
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

## Penerangan Antara Muka

- `PackBuilder`: Menambah objek kecil dan menjana jujukan bait tidak boleh diubah yang mengandungi badan, indeks ekor, dan blok ekor
- `PackTrailer`: Pengkodan dan penguraian blok ekor tetap 48 bait, mengesahkan nombor magic, versi, bit terpelihara, penyelarasan, dan CRC32C
- `PackIndexRef`: Pelican tanpa salinan yang hanya meminjam blok ekor dan indeks ekor, menyediakan `locate` dan `span_at_phys`
- `PackView` dan `PackIter`: paparan sifar-salinan dan pemalar pengesahan berurutan bagi gulungan pakej lengkap
- `decode_needle_record`: mengesahkan nombor, panjang dan CRC32C yang dipulangkan oleh bacaan julat jauh tunggal
- `CompactionPicker`, `CompactionPolicy` dan `PackStat`: perancang pilih gulungan pemuliharaan tanpa keadaan
- `Error`: enum ralat pembinaan, tafsiran dan pengesahan, melaksanakan `Display` dan `core::error::Error`
