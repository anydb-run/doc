# ec_simd

Systematisk Reed–Solomon-slettekodning til objektlager. Ved skrivning bevares de oprindelige dataskår, og der genereres paritetsskår. Læseanmodninger, der støder på en offline disk, kan gendanne kun det nødvendige byteområde. Baggrundsreparation kan udfylde alle manglende skår på én gang.

## Brug

Indsend skår i rækkefølgen dataskår først og paritetsskår til sidst. I eksemplet er dataskåret `b` og paritetsskåret `q` utilgængelige.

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

  // Degraderet læsning gendanner kun det anmodede område og springer manglende paritetsskår over.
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

  // Baggrundsreparation udfylder de to skår.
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

## Skrivning og læsning

- `Codec::new(k, p)` angiver antallet af data-shards og paritets-shards; begge er positive, og summen må ikke overstige 255. En instans kan genbruges på tværs af striber.
- `encode` kræver, at alle shards har samme længde. Hvis slutningen ikke udgør en hel stribe, udfyldes den af kalderen, som også registrerer den oprindelige længde.
- `reconstruct_data` bruges til degraderet læsning. Alle tilgængelige shards og destinationsbuffere skal dække samme område inden for shardet. Shards, der ikke blev læst, eller hvis kontrolsum fejlede, markeres som `false`. For manglende shards, der ikke skal gendannes, sendes en tom slice; paritets-shards forbliver uændrede.
- `reconstruct` bruges til reparation; for alle manglende shards skal der angives en skrivbar buffer af samme længde. Hvis det samlede antal manglende shards overstiger `p`, returnerer begge gendannelsesinterfaces `TooManyMissing`.

Erasure-kodning kan ikke identificere defekte shards, der fejlagtigt er markeret som tilgængelige. Ved læsning verificeres shard-checksummen først; range-læsning skal dække de relevante paritetsenheder.

## Lagringsformat

Bruger GF(2⁸), primitivt polynomium er `0x11d`. Datakolonne `j` har koordinat `z = p + j`, og koefficienten for paritetsrække `i` er `z / (i XOR z)`; divisionen udføres i det endelige felt, og rækker og kolonner starter ved nul.

Den første paritetsshard er XOR af alle datashards. Dette format er ikke kompatibelt med ikke-normaliserede gamle paritetsshards. Objektmetadata skal registrere kodningsformat, shard-layout og stripestørrelse. Ved migrering skal paritetsshards regenereres ud fra komplette data.

## Beregningsomkostninger

Konstruktion, kodning og gendannelse foretager ingen heap-allokering. Den generelle gendannelsessti bruger et stack-array af fast størrelse til at gemme koordinater og vægte og beregner gendannelseskoefficienterne direkte ud fra placeringen af de manglende shards.

Hver shard behandler `L` bytes, mangler `d` datashards og udsender `r` shards.

- Kodningstiden er O(k + p + kpL).
- Gendannelsestiden er O(k + p + kd + krL). Når kun én datashard mangler, og den første paritets-shard er tilgængelig, kræver gendannelse af den shard kun XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) tilbyder vektoroperationer. De underliggende grænseflader `mul_slice`, `mul_add_slice` og `xor_slice` behandler kun præfikset inden for den overlappende længde af input og output.
