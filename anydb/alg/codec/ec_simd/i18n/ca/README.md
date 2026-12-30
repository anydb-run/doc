# ec_simd

Codi d'erradell Reed–Solomon de tipus sistèmic per a l'emmagatzematge orientat a objectes. En escriure, es conserven els fragments de dades originals i es generen fragments de verificació. Quan una sol·licitud de lectura troba un disc fora de línia, es pot restaurar només el rang de bytes necessari. La reparació en segon pla pot completar tots els fragments que falten d'una sola vegada.

## Ús

Es passen els fragments en l'ordre de fragments de dades primer i fragments de verificació després. A l'exemple, el fragment de dades `b` i el fragment de verificació `q` no estan disponibles.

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

  // La lectura degradada només restaura el rang sol·licitat i omet els fragments de verificació que falten.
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

  // La reparació en segon pla completa dos fragments.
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

## Escriptura i lectura

- `Codec::new(k, p)` especifica el nombre de fragments de dades i de verificació; tots dos han de ser positius i la seva suma no ha de superar 255. La instància es pot reutilitzar entre franges.
- `encode` requereix que tots els fragments tinguin la mateixa longitud. Quan la cua no arriba a omplir una franja, el crident hi afegeix farcit i registra la longitud original.
- `reconstruct_data` s'utilitza per a la lectura degradada. Tots els fragments disponibles i el búfer de destinació han de cobrir el mateix rang dins dels fragments. Marqueu com a `false` els fragments que no s'han llegit o que no superen la verificació. Per als fragments que falten i no cal restaurar, passeu un trosseig buit; els fragments de verificació es mantenen inalterats.
- `reconstruct` s'utilitza per a la reparació; cal proporcionar un búfer escriptible de longitud igual per a cada fragment que falta. Si el nombre total de fragments que falten supera `p`, totes dues interfícies de recuperació retornen `TooManyMissing`.

Els codis d'erradell no poden detectar els fragments defectuosos que s'han marcat erròniament com a disponibles. En llegir, primer es comprova la suma de control dels fragments; les lectures per rangs han de cobrir les unitats de verificació corresponents.

## Format d'emmagatzematge

S'utilitza GF(2⁸), amb el polinomi primitiu `0x11d`. La coordenada de la columna de dades `j` és `z = p + j`, i el coeficient de la fila de verificació `i` és `z / (i XOR z)`; la divisió es fa en el cos finit, i les files i columnes comencen a zero.

El primer fragment de verificació és el XOR de tots els fragments de dades. Aquest format no és compatible amb els fragments de verificació antics no normalitzats. Les metadades de l'objecte han de registrar el format de codificació, la disposició dels fragments i la mida de la franja. En migrar, cal regenerar els fragments de verificació amb les dades completes.

## Cost de computació

La construcció, la codificació i la recuperació no generen cap assignació de heap. El camí de recuperació general utilitza matrius de pila de mida fixa per emmagatzemar coordenades i pesos, i calcula directament els coeficients de recuperació segons la posició dels fragments que manquen.

Cada fragment processa `L` bytes, es perden `d` fragments de dades i es generen `r` fragments.

- El temps de codificació és O(k + p + kpL).
- El temps de recuperació és O(k + p + kd + krL). Si només falta un fragment de dades i el primer fragment de verificació està disponible, recuperar-lo només requereix una XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) proporciona operacions vectorials. Les interfícies de nivell inferior `mul_slice`, `mul_add_slice` i `xor_slice` només processen el prefix dins de la longitud de solapament entre l'entrada i la sortida.
