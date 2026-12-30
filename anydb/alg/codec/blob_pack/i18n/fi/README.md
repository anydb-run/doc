# blob_pack

Muuttumattomien pakkausvolumeiden kirjasto massiivisen määrän pienten tiedostojen objektivarastointia ja avain–arvo-logeja varten. Puhtaasti turvallinen Rust-toteutus, joka tukee `no_std`-ympäristöä. Yhdistää [ptr_mph](https://crates.io/crates/ptr_mph) ja [eliasfano](https://crates.io/crates/eliasfano) rakentaakseen tiiviin loppuun sijoitetun indeksen; kaksoinen CRC32C-tarkistus takaa yksittäisen väli-lukun eheyden ja nollaväärinpositiivisyyden.

Yhdistää kymmeniä tuhansia pieniä tiedostoja lukupakkausvolumeiksi tasausrajojen mukaisesti, poistaen pohjimmallisen tiedostojärjestelmän valtavat inode-kustannukset ja tarjoaa täysin tilattoman tila-laajenemisen perusteella toimivan uudelleenkäsittelyn volume-suunnittelijan.

## Ominaisuudet

- Tasausrajojen mukainen lisäyskirjoitus: `PackBuilder` tukee 64 tavun ja 64 KiB välisiä potenssi-2-tasauksia ja kapseloi jokaisen tietueen tunnisteen, pituuden ja CRC32C-tarkistuspäällyn.
- Tiiviin loppuun sijoitettu indeksi: käyttää [ptr_mph](https://crates.io/crates/ptr_mph) -in minimi-tehokasta täydellistä hajautusta ja [eliasfano](https://crates.io/crates/eliasfano) -in monotonista siirtymäkoodausta yhdessä 48 tavun `PackTrailer` -in kaksinkertaisen slicing-by-8 CRC32C-tarkistuksen kanssa.
- Yksittäinen väli-luku ilman vääriä positiiveja: `PackIndexRef::locate` ja vektorisoitu eräliittymä `locate_batch` tuovat ehdokas-väli-lukuvälit vakioajassa; `decode_needle_record` tarkistaa tunnisteen, pituuden ja CRC32C:n tiukasti – olematon avain ei tuota väärää positiivia.
- Nollakopiointinen koko volumen näkymä: `PackView` tarjoaa tunnisteen mukaan lukemisen ja jatkuvan tarkistusiteraattorin.
- Deterministinen uudelleenkäsittelyn suunnittelu: `CompactionPicker` valitsee volumeita IO-budjetin puitteissa eloonjäämisasteen nousevassa, palautettavien tavujen laskevassa ja volume-tunnuksen nousevassa järjestyksessä.
- Nollaa `unsafe`-koodia, tukee `no_std` + `alloc`.

## Käyttöesimerkki

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pienten objektien 64 tavun tasauksen mukainen pakkaaminen.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Muistin nollakopiointinen koko volumen näkymän hakeminen.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Etäkoneen yksittäisen väli-lukun simuloiminen loppublokki ja indeksi perusteella.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Määrätietoinen uudelleenkäsittelyyn odotettavien pakkausvolumeiden valinta.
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

## Rajapinnan kuvaus

- `PackBuilder`: lisää pieniä objekteja ja luo muuttumattoman tavun sarjan, joka sisältää sisällön, loppuun sijoitetun indeksen ja loppublokki.
- `PackTrailer`: 48 tavun kiinteän loppublokin koodaus ja purkaminen, tarkistaen magian, version, varausbitien, tasauksen ja CRC32C:n.
- `PackIndexRef`: nollakopiointinen näkymä, joka lainaa vain loppublokin ja loppuun sijoitetun indeksen, tarjoaa `locate` ja `span_at_phys`.
- `PackView` ja `PackIter`: koko pakkausvolumen nollakopiointinen näkymä ja jatkuva tarkistusiteraattori.
- `decode_needle_record`: tarkistaa yksittäisen etäkoneen väli-lukun palauttaman tunnisteen, pituuden ja CRC32C:n.
- `CompactionPicker`, `CompactionPolicy` ja `PackStat`: tilaton uudelleenkäsittelyn volume-suunnittelija.
- `Error`: rakentamisen, jäsennys- ja tarkistusvirheiden luetelmo, toteuttaa `Display` ja `core::error::Error`.
