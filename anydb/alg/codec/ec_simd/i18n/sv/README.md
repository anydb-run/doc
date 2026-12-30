# ec_simd

Systembaserade Reed–Solomon-erasurekoder för objektlagring. Vid skrivning behålls de ursprungliga datafragmenten och kontrollfragment genereras. Vid en läsförfrågan som stöter på en offline-disk kan endast det erforderliga byteintervallet återställas. Bakgrundsreparation kan komplettera alla saknade fragment på en gång.

## Användning

Skicka in fragmenten i ordningen datafragment först, följt av kontrollfragment. I exemplet är datafragmentet `b` och kontrollfragmentet `q` inte tillgängliga.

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

  // Vid nedgraderad läsning återställs endast det begärda intervallet, och saknade kontrollfragment hoppas över.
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

  // Bakgrundsreparation kompletterar de två fragmenten.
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

## Skrivning och läsning

- `Codec::new(k, p)` anger antalet datafragment respektive kontrollfragment. Båda måste vara positiva tal och deras summa får inte överstiga 255. En instans kan återanvändas över flera band.
- `encode` kräver att alla fragment har samma längd. Om slutet inte når upp till ett helt band ska anroparen fylla på och registrera den ursprungliga längden.
- `reconstruct_data` används för nedgraderad läsning. Alla tillgängliga fragment och målbufferten måste täcka samma intervall inom fragmenten. Markera fragment som inte har lästs eller vars kontroll misslyckats som `false`. För saknade fragment som inte behöver återställas, skicka med en tom slice; kontrollfragment lämnas oförändrade.
- `reconstruct` används för reparation. För alla saknade fragment måste en skrivbar buffert med samma längd tillhandahållas. Om det totala antalet saknade fragment överstiger `p` returnerar båda återställningsgränssnitten `TooManyMissing`.

Erasurekoden kan inte identifiera skadade fragment som felaktigt markerats som tillgängliga. Vid läsning kontrolleras först fragmentens kontrollsumma; vid intervallläsning måste motsvarande kontrollenheter täckas.

## Lagringsformat

GF(2⁸) används med primitivt polynom `0x11d`. Koordinaten för datakolumn `j` är `z = p + j`, och koefficienten för kontrollrad `i` är `z / (i XOR z)`. Divisionen utförs i den ändliga kroppen, och rader samt kolumner indexerar från noll.

Det första kontrollfragmentet är XOR av alla datafragment. Detta format är inte kompatibelt med äldre, icke-normaliserade kontrollfragment. Objektmetadata bör registrera kodningsformat, fragmentlayout och bandstorlek. Vid migrering måste kontrollfragmenten återskapas med fullständiga data.

## Beräkningskostnad

Ingen heapallokering sker vid konstruktion, kodning eller återställning. Den allmänna återställningsvägen använder en stackarray med fast storlek för att lagra koordinater och vikter, och återställningskoefficienterna beräknas direkt utifrån de saknade fragmentens positioner.

Varje fragment bearbetar `L` byte, `d` datafragment saknas och `r` fragment genereras som utdata.

- Kodningstiden är O(k + p + kpL).
- Återställningstiden är O(k + p + kd + krL). Om endast ett datafragment saknas och det första kontrollfragmentet är tillgängligt, krävs endast en XOR-operation för att återställa fragmentet.
- [fearless_simd](https://crates.io/crates/fearless_simd) tillhandahåller vektoroperationer. De underliggande gränssnitten `mul_slice`, `mul_add_slice` och `xor_slice` bearbetar endast prefixet inom den överlappande längden för indata och utdata.
