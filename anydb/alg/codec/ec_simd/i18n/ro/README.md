# ec_simd

Cod Reed–Solomon de tip sistemic pentru stocarea orientată pe obiecte. La scriere se păstrează fragmentele de date originale și se generează fragmentele de paritate. La o cerere de citire în care un disc este offline, se pot recupera doar intervalele de octeți necesare. Reparația în fundal poate completa toate fragmentele lipsă dintr-o singură operație.

## Utilizare

Fragmentele se transmit cu fragmentele de date înaintea fragmentelor de paritate. În exemplu, fragmentul de date `b` și fragmentul de paritate `q` nu sunt disponibile.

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

  // Citirea în modul degradat recuperează doar intervalul solicitat și sare peste fragmentele de paritate lipsă.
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

  // Reparația în fundal completează două fragmente.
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

## Scriere și citire

- `Codec::new(k, p)` specifică numărul de fragmente de date și cel de fragmente de paritate; ambele sunt numere pozitive, iar suma lor nu depășește 255. O instanță poate fi reutilizată între benzi.
- `encode` impune ca toate fragmentele să aibă aceeași lungime. Dacă la final rămâne mai puțin decât o bandă completă, apelantul completează și înregistrează lungimea originală.
- `reconstruct_data` este destinat citirii în modul degradat. Toate fragmentele disponibile și bufferul țintă trebuie să acopere același interval din interiorul fragmentelor. Fragmentele necitite sau care nu au trecut verificarea se marchează ca `false`. Pentru fragmentele lipsă a căror recuperare nu este necesară, se transmite un slice gol; fragmentele de paritate rămân neschimbate.
- `reconstruct` este destinat reparării; pentru fiecare fragment lipsă trebuie furnizat un buffer de scris de aceeași lungime. Dacă numărul total de fragmente lipsă depășește `p`, ambele interfețe de recuperare returnează `TooManyMissing`.

Codul de ștergere și corectare nu poate identifica fragmentele defecte marcate din greșeală ca fiind disponibile. La citire se verifică mai întâi suma de control a fragmentelor; citirea pe intervale trebuie să acopere unitățile de paritate corespunzătoare.

## Format de stocare

Se utilizează GF(2⁸), cu polinomul primitiv `0x11d`. Coordonata coloanei de date `j` este `z = p + j`, iar coeficientul rândului de paritate `i` este `z / (i XOR z)`; împărțirea se efectuează în corpul finit, iar rândurile și coloanele încep de la zero.

Primul fragment de paritate este XOR-ul tuturor fragmentelor de date. Acest format nu este compatibil cu fragmentele de paritate vechi, nenormalizate. Metadatele obiectului trebuie să înregistreze formatul de codificare, aranjamentul fragmentelor și dimensiunea benzii. În timpul migrării, fragmentele de paritate trebuie regenerate pe baza datelor complete.

## Overhead de calcul

Nici construcția, nici codificarea, nici recuperarea nu implică alocări pe heap. Calea generală de recuperare utilizează un tablou de stivă de dimensiune fixă pentru a stoca coordonatele și ponderile, calculând direct coeficienții de recuperare în funcție de poziția fragmentelor lipsă.

Fiecare fragment procesează `L` octeți; lipsesc `d` fragmente de date și se produc `r` fragmente.

- Timpul de codificare este O(k + p + kpL).
- Timpul de recuperare este O(k + p + kd + krL). Atunci când lipsește un singur fragment de date și primul fragment de paritate este disponibil, recuperarea acestuia necesită doar o operație XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) oferă operații vectoriale. Interfețele de nivel inferior `mul_slice`, `mul_add_slice` și `xor_slice` procesează doar prefixul corespunzător lungimii de suprapunere dintre intrare și ieșire.
