# blob_pack

Nekeičiamų supakuotų tūrių biblioteka, skirta masiškam mažų failų objektų saugymui ir raktų–reikšmių žurnalams, visiškai saugiai įgyvendinta Rust kalba ir palaikanti `no_std`. Derindama [ptr_mph](https://crates.io/crates/ptr_mph) ir [eliasfano](https://crates.io/crates/eliasfano), sukuria kompaktišką galinį indeksą, o dviguba CRC32C užtikrina vieno diapazono skaitymo vientisumą ir nulinį klaidingai teigiamų rezultatų skaičių.

Tūkstančius mažų failų sujungia pagal išlyginimo ribas į tik skaitymui skirtus supakuotus tūrius, pašalindama pagrindinės failų sistemos milžinišką inode sąnaudas ir teikdama visiškai be būsenos veikiantį vietos padidėjimo bei atkūrimo tūrių parinkimo planuoklę.

## Savybės

- Išlygintas priedų rašymas: `PackBuilder` palaiko nuo 64 baitų iki 64 KiB 2 laipsnio išlyginimą ir kiekvieną įrašą supakuoja su numeriu, ilgiu bei CRC32C patikros antrašte
- Kompaktiškas galinis indeksas: pakartotinai naudoja [ptr_mph](https://crates.io/crates/ptr_mph) minimalųjį tobuląjį maišą ir [eliasfano](https://crates.io/crates/eliasfano) monotonišką poslinkio kodavimą, o kartu su 48 baitų `PackTrailer` taiko dvigubą slicing-by-8 CRC32C patikrą
- Nulinis klaidingai teigiamų rezultatų skaičius vieno diapazono skaitymo metu: `PackIndexRef::locate` ir vektorizuotas partinis sąsajos metodas `locate_batch` konstantiniu laiku pateikia kandidatus skaitymo diapazonams, o `decode_needle_record` griežtai patikrina numerį, ilgį ir CRC32C; neegzistuojant raktui klaidingo teigiamo rezultato negrąžinama
- Nulinio kopijavimo viso tūrio vaizdas: `PackView` suteikia skaitymą pagal numerį bei nuoseklų patikros iteratorių
- Deterministinis atkūrimo planavimas: `CompactionPicker` pagal išgyvenamumo rodiklį didėjančia, atkuriamų baitų kiekį mažėjančia ir tūrio numerį didėjančia tvarka parenka tūrius neviršydamas I/O biudžeto
- Įgyvendinimas be nė vieno `unsafe`, palaikantis `no_std` kartu su `alloc`

## Naudojimo pavyzdys

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Supakuokite mažus objektus pagal 64 baitų išlyginimą.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Užklauskite viso tūrio vaizdo atmintyje be kopijavimo.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simuliuokite nuotolinį vieno diapazono skaitymą remdamiesi galiniu bloku ir indeksu.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministiškai pasirinkite supakuotus tūrius atkūrimui ir kompaktinimui.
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

## Sąsajų aprašymas

- `PackBuilder`: prideda mažus objektus ir generuoja nekeičiamą baitų seką, apimančią turinį, galinį indeksą bei galinį bloką
- `PackTrailer`: fiksuoto 48 baitų galinio bloko kodavimas ir dekodavimas, tikrinantys magiškąjį skaičių, versiją, rezervuotus bitus, išlyginimą ir CRC32C
- `PackIndexRef`: nulinio kopijavimo vaizdas, paimantis tik galinį bloką ir galinį indeksą, pateikia `locate` ir `span_at_phys`
- `PackView` ir `PackIter`: pilno supakuotojo tūrio nulinio kopijavimo vaizdas ir nuoseklus tikrinimo iteratorius
- `decode_needle_record`: patikrina numerį, ilgį ir CRC32C, grąžinamus vieno nuotolinio intervalo skaitymo
- `CompactionPicker`, `CompactionPolicy` ir `PackStat`: be būsenos tūrių išvalymo parinkimo planuotojas
- `Error`: klaidų enumeracijos konstravimas, skaidymas ir tikrinimas, įgyvendina `Display` ir `core::error::Error`
