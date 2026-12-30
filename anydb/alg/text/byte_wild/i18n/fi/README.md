# Baittien jokerimerkkien sovitus

Sovittaa suoraan minkä tahansa baittisekvenssin, myös nollabaitit ja virheelliset UTF-8-sekvenssit, ilman merkkien dekoodausta. Soveltuu avainten suodattamiseen, isäntäsääntöihin sekä SQL:n `LIKE`-vertailuihin. Sovitus kattaa koko syötteen ja ei varaa muistiin lainkaan.

## Baittien jokerimerkit

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` erottaa isot ja pienet kirjaimet. `*` sopii mille tahansa pituudelle ja `?` yhdelle baitille. `[a-z]` ja `[z-a]` tarkoittavat samaa väliä, ja alussa oleva `^` kääntää joukon negatiiviseksi. Vastapinke merkitsee seuraavan baitin escape-merkkina. Sulkeutumaton vasen hakasulku tulkitaan kirjaimelliseksi merkkiksi.

## SQL:n LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % sopii mille tahansa merkkimäärälle, ja _ yhdelle merkille, ei yhdelle baitille.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Kääntää vain englannin kirjainten isot ja pienet muodot samaksi.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' tekee sitä seuraavasta prosenttimerkistä kirjaimellisen merkin.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Kuvio ei saa päättyä escape-merkkiin.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Eroottaa isot ja pienet kirjaimet ja käyttää oletusarvoisesti vastapinkeä escape-merkkina.
- `like_match_ci`: Ei erottele englannin kirjainten isoja ja pieniä muotoja ja käyttää oletusarvoisesti vastapinkeä escape-merkkina.
- `like_match_with`: Mahdollistaa escape-merkin määrittämisen. Kun argumentiksi annetaan `None`, escape-merkit poistetaan käytöstä; `Fold::Ascii` yhdistää englannin kirjainten isot ja pienet muodot.

`_` lasketaan Unicode-koodipisteiden mukaan: yksi kiinalainen merkki tai yksi hymiö vie yhden `_`:n. Escape-merkkien tarkistus tehdään ennen jokerimerkkien, joten `ESCAPE '%'` voi vastata kirjaimellista prosenttimerkkiä. Jos tarvitaan täydellistä Unicode-kirjainmuotojen yhdistämistä, muunna molemmat osapuolet ensin pieniksi kirjaimiksi ja käytä sitten `like_match`-funktiota.

## Valintoja

`LIKE` säilyttää vain viimeisen `%`-merkin takaisinpaluukohdan, ja takaisinpaluu etenee aina vain taaksepäin. Kun kuvio on vakio, suoritusaika kasvaa lineaarisesti tekstin pituuden mukaan eikä ylitä tekstin pituuden ja kuvion pituuden tuloa. Alussa olevat kirjaimelliset osuudet verrataan yhdellä leikkausoperaatiolla, ja `%`-merkin jälkeiset isot ja pienet kirjaimet erottelevat yhtenäiset kirjaimelliset osuudet yhdellä merkinhausta.

Baittien jokerimerkit tallentavat samoin vain viimeisen muuttuvan pituisen jokerimerkin sijainnin, mutta takaisinpaluussa kuvion loppuosaa saatetaan verrata uudelleen. Pitkät kuviot ja toistuva syöte pidentävät suoritusaikaa.

Molemmat ovat tarkoitettu lyhyille kuviolle ja lyhyille teksteille. Jos samaa kuviota on sovitetava toistuvasti erittäin pitkään tekstiin, kannattaa käyttää käänteistä indeksiä tai esikäännitettyjä säännöllisiä ilmaisuja.
