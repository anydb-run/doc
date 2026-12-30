# ec_simd

Kerfisbundnir Reed–Solomon-afritunarkóðar fyrir hlutbundna geymslu. Við skrift varðveitast upprunalegu gagnaskiptingarnar og búið er til athugunarskiptingar. Ef lesingarfyrirspurn mætir ótengdum disk má endurheimta aðeins nauðsynleg bætisvið. Bakgrunnsviðgerð getur bætt við öllum vantar skiptingum í einu.

## Notkun

Sendið skiptingarnar í þeirri röð að gagnaskiptingarnar komi fyrst og athugunarskiptingarnar síðan. Í dæminu eru gagnaskiptingin `b` og athugunarskiptingin `q` óaðgengilegar.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Lækkunarmótlesing endurheimtar aðeins beiðna sviðið og sleppir vantar athugunarskiptingum.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Bakgrunnsviðgerð bætir við báðum skiptingum.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Skrift og lestur

- `Codec::new(k, p)` ákvarðar fjölda gagnaskiptinga og athugunarskiptinga. Báðir fjöldarnir skulu vera jákvæðir og samtala þeirra má ekki fara yfir 255
- `encode` krefst þess að allir hlutar séu jafnlangir. Þegar minna en ein strípa er eftir fyllir kallandinn út og skráir upprunalega lengd.
- `reconstruct_data` er notað fyrir niðurbrotinn lestur. Allir tiltækir hlutar og markbiðminnið verða að ná yfir sama svið innan hlutarins. Merkja skal hluta sem ekki var lesinn eða stóðst ekki gátun sem `false`. Fyrir vantar hluta sem ekki þarf að endurheimta skal senda tóma sneið; gátunarhluturinn helst óbreyttur.
- `reconstruct` er notað til að gera við; fyrir alla vantar hluta verður að gefa skrifanleg biðminni af sömu lengd. Ef heildarfjöldi vantar hluta er meiri en `p` skila bæði endurheimtarviðmótin `TooManyMissing`.

Eyðslukóðun getur ekki greint bilaðan hlut sem er rangt merktur sem tiltækur. Við lestur skal fyrst sannreyna gátun hlutarins; sviðslestur verður að ná yfir samsvarandi gátunareiningu.

## Geymslusnið

Notaðu GF(2⁸); frummargliðan er `0x11d`. Hnit gagnadálks `j` er `z = p + j`, stuðull gátunarraðar `i` er `z / (i XOR z)`; deiling fer fram í endanlegum reiti og raðir og dálkar eru taldir frá núlli.

Fyrsti gátunarhluturinn er XOR af öllum gagnahlutum. Þetta snið er ósamrýmanlegt gömlum ónormaliseruðum gátunarhlutum. Lýsigögn hlutarins ættu að skrá kóðunarsnið, uppröðun hluta og stærð strípu. Við yfirfærslu þarf að endurnýja gátunarhluta út frá heildargögnum.

## Útreikningskostnaður

Bygging, kóðun og endurheimt nota enga hrúguúthlutun. Almenna endurheimtuleiðin notar fastastærðar fylki á stafla til að geyma hnit og vigta og reiknar endurheimtustuðla beint út frá stöðum þeirra hluta sem vantar.

Hver hlutur vinnur úr `L` bætum, `d` gagnahlutar vantar og `r` hlutum er skilað.

- Kóðunartími O(k + p + kpL).
- Endurheimtutími O(k + p + kd + krL). Þegar aðeins einn gagnahlutur vantar og fyrsti gátunarhluturinn er tiltækur þarf aðeins XOR til að endurheimta hann.
- [fearless_simd](https://crates.io/crates/fearless_simd) býður upp á viguraðgerðir. Undirliggjandi viðmót `mul_slice`, `mul_add_slice` og `xor_slice` vinna aðeins á forskeyti innan lengdar skörunar milli inntaks og úttaks.
