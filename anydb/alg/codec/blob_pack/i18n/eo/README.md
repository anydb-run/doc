# blob_pack

Neŝanĝebla pakita volumo-librero por masiva malgrandaj-dosiera objekta stokado kaj ŝlosilvalora ĵurnalo, realigita en pura sekura Rust kun subteno de `no_std`. Kunfandas [ptr_mph](https://crates.io/crates/ptr_mph) kaj [eliasfano](https://crates.io/crates/eliasfano) por konstrui kompaktan vosto-indeks, per duobla CRC32C garantante tutintegrecon kaj nul falspozitivajn por unuopa intervalla lego.

Mingardoj da malgrandaj dosieroj estas kunigitaj laŭ alineaj limoj en nur-legitaj pakitaj volumoj, forigante masivan inode-koston de la suba dosiersistemo, kaj oferante puran senstatan volumsplanilon por rekupero de spaca amplifiko.

## Trajtoj

- Alinaj-aaldona skribo: `PackBuilder` subtenas alineojn laŭ potencoj de du inter 64 bajtoj kaj 64 KiB, ĉiuero enpaĉante sekvnumerojn, longojn kaj CRC32C-kontrolsumajn kapojn
- Kompakta vosto-indekso: rekuras [ptr_mph](https://crates.io/crates/ptr_mph) minimuman perfektan haŝon kaj [eliasfano](https://crates.io/crates/eliasfano) monotonan ofsetan kodadon, kun 48-baja `PackTrailer` duobla po-8-bajta tranĉita CRC32C-kaŭskontrolo
- Unuopa intervalla lego kun nul falspozitivaj: `PackIndexRef::locate` kaj vektora amasinterfaco `locate_batch` donas kandidajn intervallimojn en konstanta tempo; `decode_needle_record` strikte kaŭskontrolas numeron, longon kaj CRC32C — neekzistaj ŝlosiloj ne donas falspozitivajn
- Nulkopia tuta-voluma vidyo: `PackView` ofertas legon laŭ numeroj kaj sekvencan kaŭskontrolan iterilanton
- Determinista rekupera planado: `CompactionPicker` elektas volumojn laŭ restvivoprocento kreskanta, rekuperaj bajtoj malgrandiganta, kaj volumonumero kreskanta ene de IO-budĝeto
- Nula `unsafe` realigo, subtenante `no_std` kun `alloc`

## Demonstrado de uzado

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakigi malgrandajn objektojn laŭ 64-baja alineo.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Nulkopia tuta-voluma vidyo-respondo en memoro.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simuli foran unuopa intervalla lego uzante finblokon kaj indekson.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministe elekti pakitan volumon por rekupera kompaktigo.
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

## Interfaca priskribo

- `PackBuilder`: Aldonas malgrandajn objektojn kaj generas neŝanĝeblan bajtsekvon enhavigan korpon, vosto-indeks kaj finblokon
- `PackTrailer`: 48-baja fiksa finbloka enkodigo/denkodigo, kaŭskontroles magian numeron, version, rezervitajn bitojn, alineon kaj CRC32C
- `PackIndexRef`: Nulkopia vidyo kiu nur pruntas finblokon kaj vosto-indeks, oferante `locate` kaj `span_at_phys`
- `PackView` kaj `PackIter`: Nulkopia vidyo de plena pakita volumo kaj sekvencan kaŭskontrolan iterilanton
- `decode_needle_record`: Kaŭskontrolas numeron, longon kaj CRC32C de unuopa fora intervalla lego-respondo
- `CompactionPicker`, `CompactionPolicy` kaj `PackStat`: Senstata rekupera volumelekta planilo
- `Error`: Enumero de konstru-, analizo- kaj kaŭskontrol-eraroj, implementanta `Display` kaj `core::error::Error`
