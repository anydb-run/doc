# vacuum_filter

Comhcheanglaí Vacuim dinimiciúil, ag tacú le scríobh, cuardach agus scriosadh faoi lód trom, dírithe ar chásanna `no_std` agus veicteoraíochta inbhogtha.

Bunaithe ar sheoladh Raon Malartaithe agus ar mhapáil inbhéartaithe shiméadrach Wang & Zhou (VLDB), coinníonn sé áitiúlacht agus tacóidh sé le húsáid ard shliotán ag an am céanna. Nuair a sháraíonn slabhra díbirte an teorainn, aisghairtear gach athsholáthar in ord inbhéartach agus seoltar `Error::Full`, ag cinntiú nach gcailltear aon eochair a scríobhadh cheana.

Tugann sé leathainí ceithne éagsúla le `Vf8` agus `Vf16`; tá croí chomhfhreagairt veicteoraí buicéad neamh-`unsafe` ionsuite sa dá cheann. I dtimpeallacht `no_std`, úsáidtear cúlra bunlíne an ardáin chomhchuí go huathoibríoch.

${ ./bench.md }

## Úsáid

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Scrios eochair amháin; coinnítear na heochracha eile a scríobhadh roimhe seo inrochtain.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Athúsáidtear luachanna réamh-ghaithne le haghaidh cuardach buaice, agus úsáidtear comhfhreagairt veicteoraí trasnaí.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Laghdaíonn Vf16 ráta an bhréag-threorach; coinnítear comhéadan Vf16 siméadrach le Vf8.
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

## Comhéadan

Tugann `Vf8` agus `Vf16` rochtain ar thacar comhfhreagrach de mhodhanna:

- `with_capacity(item_n)`: Rangú arrachtaí buicéad de réir na tosa sprioc; déilíonn sé go huathoibríoch le tosa nialasach agus le teorainneacha tosa fíorbheag.
- `insert_hash(hash)` / `insert_key(key)`: Scríobh luach réamh-ghaithne nó eochair bhunúsach; nuair a sháraíonn díbirte an teorainn, déantar aisghairm iomlán agus seoltar `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: Comhfhreagairt chomhthráthach ar shliotáin cheithne na mbuicéad príomha agus na mbuicéad cúltaca.
- `contains_batch(hash_li, out)`: Cuardach buaice bunaithe ar réamhábhar comhroinnte na dslaibhe ionchuir agus aschuir.
- `delete_hash(hash)` / `delete_key(key)`: Bain cóip amháin a mheaitseálann den cheithne; tabhair ar ais an raibh an scriosadh rathúil.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Faigh an staid reatha agus costas stórála na gceithne.
- `clear()`: Folús na sliotáin go léir agus coinnigh an chuímní a rangaíodh cheana.

## Cineálacha earráide

- `Error::Full`: Sroichteadh uasteorainn an díbirte agus ní féidir tuilleadh iontrálacha a dhéanamh; déanta aisghairm iomlán.
- `Error::CapacityOverflow`: Sháraigh ríomh an tosa teorainn na cuimhne in-seoladh.

## Gnéithe agus spleáchais

Tá an ghné `std` cumasaithe go réamhshocraithe chun seoladh treorach veicteoraí ag am an rith a chumasú; nuair a dhíchumasófar na gnéithe réamhshocraithe, ní bhíonn aon spleáchas ach ar `alloc`.

- [ihash](https://crates.io/crates/ihash): Ríomh gaithne na n-eochair bhunúsaigh.
- [fearless_simd](https://crates.io/crates/fearless_simd): Comhfhreagairt veicteoraí sábháilte agus inbhogtha.
