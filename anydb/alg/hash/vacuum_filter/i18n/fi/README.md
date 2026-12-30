# vacuum_filter

Dynaaminen Vacuum Filter, joka tukee korkeataakkoisia kirjoituksia, kyselyitä ja poistoja; suunniteltu `no_std`- ja portabiileihin vektorointisovelluksiin.

Perustuu Wang & Zhoura (VLDB) Alternate Range -osoittamiseen ja symmetriseen involuutiokartaukseen, jotka mahdollistavat korkean soluhyödyntämisen lokaliteetin säilyttämisestä tinkimättä. Kun evikointiketju ylittää rajan, kaikki korvaukset kumotaan käänteisessä järjestyksessä ja palautetaan `Error::Full`, mikä takaa, ettei kirjoitettuja avaimia menetetä.

Tarjoaa `Vf8`- ja `Vf16`-sormenjälkien eri leveydet; molemmissa on sisäinen, täysin `unsafe`-vapaa vektorikoriin liittyvä osumaydin. `no_std`-ympäristössä valitaan automaattisesti kohdennetun alustan perustason backend.

${ ./bench.md }

## Käyttö

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Poistetaan yksi avain; muut kirjoitetut avaimet pysyvät saavutettavina.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Eräkyselyt hyödyntävät ennalta laskettuja hašiarvoja ja käyttävät vuoroteltua vektorikosumista.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 pienentää virhepositiivisten osuutta, ja sen rajapinta on Vf8:aan nähden symmetrinen.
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

## Rajapinta

`Vf8` ja `Vf16` tarjoavat symmetrisen metodikokoonpanon:

- `with_capacity(item_n)`: varaa kauhauskorimassoitteen kohtuutetun kapasiteetin mukaisesti; tyhjän kapasiteetin ja erittäin pienet rajat hoidetaan automaattisesti.
- `insert_hash(hash)` / `insert_key(key)`: kirjoittaa ennalta hašatetun arvon tai alkuperäisen avaimen; evikoinnin ylivuodossa korvaukset kumotaan kokonaan ja palautetaan `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: tarkistaa sormenjälkisolut pää- ja varakauhauskorissa rinnakkain.
- `contains_batch(hash_li, out)`: suorittaa eräkyselyn syötteen ja tuloksen leikkauksien yhteisen etuliitteen mukaan.
- `delete_hash(hash)` / `delete_key(key)`: poistaa yhden osuman sormenjälkikopion; palauttaa, onko poisto onnistui.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: lukee nykyisen tilan ja sormenjälkien tallennuskustannuksen.
- `clear()`: tyhjentää kaikki solut ja säilyttää varatun muistin.

## Virhetyypit

- `Error::Full`: evikoinnin raja saavutettu, lisäämistä ei voida jatkaa; kaikki korvaukset kumottu.
- `Error::CapacityOverflow`: kapasiteetin lasku ylittää osoitettavan muistin rajat.

## Ominaisuudet ja riippuvuudet

Oletuksena `std`-ominaisuus on käytössä runtime-vektorikomentojen erottelua varten; oletusominaisuuksien poistamisella ainoa riippuvuus on `alloc`.

- [ihash](https://crates.io/crates/ihash): alkuperäisen avaimen hašaus.
- [fearless_simd](https://crates.io/crates/fearless_simd): turvallinen, portabiili vektorikosuminen.
