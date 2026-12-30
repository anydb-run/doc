# ec_simd

Sustavni Reed–Solomon kodovi za ispravljanje grešaka usmjereni na pohranu objekata. Pri zapisivanju se čuvaju izvorni podatkovni fragmenti i generiraju kontrolni fragmenti. Ako zahtjev za čitanje naiđe na disk izvan mreže, može se obnoviti samo potrebni raspon bajtova. Pozadinska ispravka može odjednom nadoknaditi sve nedostajuće fragmente.

## Korištenje

Fragmente proslijedite redoslijedom: prvo podatkovni, zatim kontrolni fragmenti. U primjeru podatkovni fragment `b` i kontrolni fragment `q` nisu dostupni.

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

  // Degradirano čitanje obnavlja samo traženi raspon i preskače nedostajuće kontrolne fragmente.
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

  // Pozadinska ispravka nadoknađuje oba fragmenta.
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

## Zapisivanje i čitanje

- `Codec::new(k, p)` određuje broj podatkovnih i kontrolnih fragmenata; oba su pozitivni brojevi, a njihov zbroj ne prelazi 255. Instanca se može ponovno koristiti za više traka.
- `encode` zahtijeva da svi fragmenti budu jednake duljine. Ako posljednja traka nije potpuna, pozivatelj je popunjava i bilježi izvornu duljinu.
- `reconstruct_data` služi za degradirano čitanje. Svi dostupni fragmenti i ciljni međuspremnik moraju pokrivati isti raspon unutar fragmenta. Fragmente koji nisu pročitani ili čija je provjera neuspješna označite kao `false`. Za nedostajuće fragmente koje nije potrebno obnoviti proslijedite prazan isječak, a kontrolni fragmenti ostaju nepromijenjeni.
- `reconstruct` služi za ispravak; za sve nedostajuće fragmente moraju se osigurati međuspremnici jednake duljine u koje se može pisati. Ako ukupan broj nedostajućih fragmenata premašuje `p`, oba sučelja za obnovu vraćaju `TooManyMissing`.

Kodovi za ispravljanje grešaka ne mogu prepoznati oštećene fragmente koji su pogrešno označeni kao dostupni. Pri čitanju najprije provjerite kontrolni zbroj fragmenta; čitanje raspona mora obuhvatiti odgovarajuće kontrolne jedinice.

## Format pohrane

Koristi se GF(2⁸) s primitivnim polinomom `0x11d`. Koordinata podatkovnog stupca `j` je `z = p + j`, a koeficijent kontrolnog retka `i` je `z / (i XOR z)`; dijeljenje se izvodi u konačnom polju, a indeksi redaka i stupaca počinju od nule.

Prvi kontrolni fragment je XOR svih podatkovnih fragmenata. Ovaj format nije kompatibilan sa starijim, nenormaliziranim kontrolnim fragmentima. Metapodaci objekta trebaju bilježiti format kodiranja, raspored fragmenata i veličinu trake. Pri migraciji je potrebno iz potpunih podataka ponovno generirati kontrolne fragmente.

## Trošak izračuna

Konstrukcija, kodiranje i obnova ne zahtijevaju dodjelu na hrpi. Opći put obnove koristi polja na steku fiksne veličine za pohranu koordinata i težina te izravno računa koeficijente obnove prema položajima nedostajućih fragmenata.

Svaki fragment obrađuje `L` bajtova, nedostaje `d` podatkovnih fragmenata, a izlaz su `r` fragmenta.

- Kodiranje traje O(k + p + kpL).
- Obnova traje O(k + p + kd + krL). Ako nedostaje samo jedan podatkovni fragment i dostupan je prvi kontrolni fragment, za njegovu je obnovu dovoljan XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) pruža vektorske operacije. Nižerazinska sučelja `mul_slice`, `mul_add_slice` i `xor_slice` obrađuju samo prefikse unutar duljine preklapanja ulaza i izlaza.
