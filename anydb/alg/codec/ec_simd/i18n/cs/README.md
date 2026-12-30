# ec_simd

Reedův–Solomonův kód pro odstraňování chyb určený pro systémové ukládání objektově orientovaných dat. Při zápisu se zachovávají původní datové fragmenty a generují se kontrolní fragmenty. Pokud je při čtení disk offline, lze obnovit pouze požadovaný rozsah bajtů. Oprava na pozadí může najednou doplnit všechny chybějící fragmenty.

## Použití

Fragmenty předávejte v pořadí: nejdřív datové, poté kontrolní. V příkladu nejsou k dispozici datový fragment `b` a kontrolní fragment `q`.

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

  // Režim sníženého čtení obnoví pouze požadovaný rozsah a přeskočí chybějící kontrolní fragmenty.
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

  // Oprava na pozadí doplní oba fragmenty.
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

## Zápis a čtení

- `Codec::new(k, p)` určuje počet datových a kontrolních fragmentů; oba musí být kladná čísla a jejich součet nesmí překročit 255. Instanci lze znovu použít napříč pásy.
- `encode` vyžaduje, aby všechny fragmenty měly stejnou délku. Pokud na konci není plný pás, doplní ho volající a zaznamená původní délku.
- `reconstruct_data` slouží ke čtení v režimu snížené dostupnosti. Všechny dostupné fragmenty a cílový buffer musí pokrývat stejný rozsah uvnitř fragmentů. Fragmenty, které nebyly načteny nebo u nichž selhala kontrola, označte jako `false`. Pro chybějící fragmenty, které není třeba obnovit, předávejte prázdný řez; kontrolní fragmenty ponechte beze změny.
- `reconstruct` slouží k opravě; pro všechny chybějící fragmenty je třeba poskytnout stejně dlouhé zapisovatelné buffery. Pokud celkový počet chybějících fragmentů překročí `p`, oba rozhraní pro obnovu vrátí `TooManyMissing`.

Kód pro odstraňování chyb nedokáže rozpoznat poškozené fragmenty, které byly chybně označeny jako dostupné. Při čtení se nejprve ověří kontrolní součet fragmentu; čtení rozsahu musí zahrnovat odpovídající kontrolní jednotky.

## Formát ukládání

Používá se GF(2⁸) s primitivním polynomem `0x11d`. Souřadnice datového sloupce `j` je `z = p + j`, koeficient kontrolního řádku `i` je `z / (i XOR z)`; dělení probíhá v konečném tělese. Řádky i sloupce jsou indexovány od nuly.

První kontrolní fragment je XOR všech datových fragmentů. Tento formát není kompatibilní se staršími nenormalizovanými kontrolními fragmenty. Metadata objektu by měla zaznamenávat kódovací formát, rozložení fragmentů a velikost pásu. Při migraci je třeba kontrolní fragmenty znovu vygenerovat z úplných dat.

## Náročnost výpočtů

Konstrukce, kódování i obnova nevyžadují alokaci v haldě. Univerzální cesta obnovy používá zásobníkové pole pevné velikosti k uložení souřadnic a vah a přímo vypočítává koeficienty obnovy podle polohy chybějících fragmentů.

Každý fragment zpracovává `L` bajtů; chybí `d` datových fragmentů a výstupem je `r` fragmentů.

- Čas kódování je O(k + p + kpL).
- Čas obnovy je O(k + p + kd + krL). Pokud chybí pouze jeden datový fragment a první kontrolní fragment je dostupný, k jeho obnovení stačí XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) poskytuje vektorové operace. Nížeúrovňová rozhraní `mul_slice`, `mul_add_slice` a `xor_slice` zpracovávají pouze předponu v rozsahu překryvu vstupu a výstupu.
