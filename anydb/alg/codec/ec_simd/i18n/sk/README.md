# ec_simd

Systémový Reed–Solomonov kód na odstraňovanie chýb pre objektové úložisko. Pri zápise sa zachovajú pôvodné dátové fragmenty a vygenerujú sa kontrolné fragmenty. Ak sa pri čítaní narazí na disk v offline stave, stačí obnoviť iba požadovaný rozsah bajtov. Oprava v pozadí dokáže naraz doplniť všetky chýbajúce fragmenty.

## Použitie

Fragmenty sa odovzdávajú v poradí dátové a potom kontrolné. V príklade nie sú k dispozícii dátový fragment `b` a kontrolný fragment `q`.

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

  // Čítanie v zníženom režime obnoví iba požadovaný rozsah a preskočí chýbajúce kontrolné fragmenty.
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

  // Oprava v pozadí doplní dva fragmenty.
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

## Zápis a čítanie

- `Codec::new(k, p)` určuje počet dátových a kontrolných fragmentov. Obe hodnoty musia byť kladné a ich súčet nesmie prekročiť 255. Inštanciu možno opakovane používať naprieč pásikmi.
- `encode` vyžaduje, aby mali všetky fragmenty rovnakú dĺžku. Ak je posledný pásik kratší, volajúci ho doplní a zaznamená pôvodnú dĺžku.
- `reconstruct_data` slúži na čítanie v zníženom režime. Všetky dostupné fragmenty aj cieľový buffer musia pokrývať rovnaký rozsah vo vnútri fragmentu. Fragmenty, ktoré neboli prečítané alebo zlyhali pri overovaní, označte ako `false`. Pre chýbajúce fragmenty, ktoré nie je potrebné obnoviť, odovzdajte prázdny slice; kontrolné fragmenty zostanú nezmenené.
- `reconstruct` slúži na opravu. Pre každý chýbajúci fragment treba poskytnúť zapisovateľný buffer rovnakej dĺžky. Ak počet chýbajúcich fragmentov prekročí `p`, obe rozhrania na obnovu vrátia `TooManyMissing`.

Kód na odstraňovanie chýb nedokáže rozpoznať poškodený fragment, ktorý bol nesprávne označený ako dostupný. Pri čítaní sa najprv overí kontrolný súčet fragmentu; čítanie rozsahu musí pokrývať príslušné kontrolné jednotky.

## Formát ukladania

Používa sa GF(2⁸) s primitívnym polynómom `0x11d`. Súradnica dátového stĺpca `j` je `z = p + j` a koeficient kontrolného riadka `i` je `z / (i XOR z)`. Delenie sa vykonáva v konečnom telese; riadky aj stĺpce sa číslujú od nuly.

Prvý kontrolný fragment je XOR všetkých dátových fragmentov. Tento formát nie je kompatibilný so staršími nenormalizovanými kontrolnými fragmentmi. Metadáta objektu by mali zaznamenávať kódovací formát, rozloženie fragmentov a veľkosť pásika. Pri migrácii treba pomocou úplných dát znova vygenerovať kontrolné fragmenty.

## Výpočtové náklady

Konštrukcia, kódovanie aj obnova nevykonávajú žiadnu alokáciu na kope. Univerzálna obnova používa zásobníkové pole pevnej veľkosti na uchovanie súradníc a váh a koeficienty obnovy vypočítava priamo podľa polohy chýbajúcich fragmentov.

Každý fragment spracuje `L` bajtov, chýba `d` dátových fragmentov a výsledkom je `r` fragmentov.

- Kódovanie trvá O(k + p + kpL).
- Obnova trvá O(k + p + kd + krL). Ak chýba iba jeden dátový fragment a prvý kontrolný fragment je dostupný, na jeho obnovu stačí operácia XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) poskytuje vektorové operácie. Nízkoúrovňové rozhrania `mul_slice`, `mul_add_slice` a `xor_slice` spracúvajú iba prefiksy v rozsahu prekryvanej dĺžky vstupov a výstupov.
