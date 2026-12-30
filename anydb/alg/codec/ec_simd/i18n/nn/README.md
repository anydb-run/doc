# ec_simd

Ein systembasert Reed–Solomon-erasurekode for objektlagring. Ved skriving bevarest dei opphavlege databrikkane, og det blir genererte kontrollbrikkar. Dersom ein leseforespurnad møter ein fråkopla disk, kan ein berre gjenopprette det nødvendige byteområdet. Bakgrunnsreparasjon kan på éin gong fylla inn alle manglande brikkar.

## Bruk

Overfør brikkene i rekkjefølgda med databrikker først og kontrollbrikker etter. I dømet er databrikka `b` og kontrollbrikka `q` utilgjengelege.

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

  // Nedgradert lesing gjenoprettar berre det forespurde området og hoppar over manglande kontrollbrikkar.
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

  // Bakgrunnsreparasjon fyller inn dei to brikkene.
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

## Skriving og lesing

- `Codec::new(k, p)` spesifiserer talet på databrikker og kontrollbrikker. Begge må vere positive, og summen deira må ikkje overstige 255. Instansar kan delast mellom stripe.
- `encode` krev at alle brikkene har same lengd. Dersom slutten ikkje fyller ei heil stripe, skal kallaren fylle ut og registrere den opphavlege lengda.
- `reconstruct_data` blir brukt til nedgradert lesing. Alle tilgjengelege brikkar og målbufferten må dekkje same område innanfor brikkene. Merk brikkar som ikkje er lesne eller som feila kontrollsum med `false`. For manglande brikkar som ikkje treng gjenopprettast, sender du ein tom slice; kontrollbrikkene blir uendra.
- `reconstruct` blir brukt til reparasjon, og for alle manglande brikkar må ein oppgjere ein skrivbar buffer med same lengd. Dersom talet på manglande brikkar overstig `p`, returnerer begge gjenopprettingsgrensesnittet `TooManyMissing`.

Erasurekoden kan ikkje skilje mellom skadde brikkar som er feilaktig merkte som tilgjengelege. Ved lesing må ein først verifisere kontrollsummen for kvar brikke, og områdelesing må dekkje dei tilhøyrande kontrollenheitene.

## Lagringsformat

Formatet nyttar GF(2⁸) med det primitive polynomet `0x11d`. Koordinaten til datakolonne `j` er `z = p + j`, og koeffisienten for kontrollrad `i` er `z / (i XOR z)`. Delinga skjer i den endelege kroppen, og både rekkjar og kolonnar tel frå null.

Den første kontrollbrikka er XOR-en av alle databrikkene. Dette formatet er ikkje kompatibelt med tidlegare ikkje-normaliserte kontrollbrikkar. Objektmetadata bør registrere kodingsformatet, brikkeoppsettet og stripestorleiken. Ved migrering må kontrollbrikkene regenererast med heile datamengda.

## Berekningskostnad

Konstruksjon, koding og gjenoppretting gjer ingen heap-tilordning. Den generelle gjenopprettingsstien nyttar ein stabelarray med fast storleik til å lagre koordinatar og vektar, og reknar ut gjenopprettingskoeffisientane direkte ut frå plasseringa til dei manglande brikkene.

Kvar brikke handterer `L` byte, det manglar `d` databrikker, og det blir produsert `r` brikkar.

- Koding tek O(k + p + kpL) tid.
- Gjenopretting tek O(k + p + kd + krL) tid. Dersom berre éi databrikke manglar og den første kontrollbrikka er tilgjengeleg, treng gjenoprettinga av denne brikka berre XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) tilbyr vektoroperasjonar. Grensesnittet på lågt nivå, `mul_slice`, `mul_add_slice` og `xor_slice`, handlar berre prefikset innanfor overlappingslengda mellom inndata og utdata.
