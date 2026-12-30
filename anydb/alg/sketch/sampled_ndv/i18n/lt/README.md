# Srautinis pasikartojančių elementų skaičiavimas

`sampled_ndv` priima tolygiai pasiskirsčiusius 64 bitų maišos kodus ir pagal talpos limitą laiko imtį. Tinka lankytojų, indeksų raktų ar įvykių tipų skaičiavimui fragmentais.

## Naudojimas

Dviem fragmentams yra dalis bendrų raktų. Sujungus kiekvienas maišos kodas bus suskaičiuotas tik vieną kartą.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Tikslumas ir sujungimas

Pirmą kartą viršijus talpą rezultatas atitinka skirtingų maišos kodų skaičių. Maišos susidūrimai sujungia skirtingus raktus. Viršijus limitą palaipsniui didinamas reikalavimas dėl mažesniųjų bitų tęstinių nulių, o bazinis dydis įvertinamas išlaikytų elementų skaičių padauginus iš atrankos koeficiento atvirkštinio dydžio. Talpa labai maža imtis gali būti tuščia, todėl rezultatas gali būti nulis. Tiesiogiai nenaudokite didėjančių numerių.

Fragmentai bendro naudoja tą patį talpos limitą, raktų kodavimą, maišos algoritmą ir sėklą. `merge` taiko griežtesnes atrankos sąlygas, o tada pašalina pasikartojimus. Tą pačią imtį pakartotinai sujungus, skaičiavimas nebus pakartotas.

Būseną išsaugokite naudodami `mask()` ir `sample()`, iteravimo tvarka nėra fiksuota. `Sketch::restore` atmeta netolydžius mažesniųjų bitų kaukes, pasikartojančius maišos kodus, maišos kodus, neatitinkančius atrankos sąlygų, ir momentines nuotraukas, viršijančias talpos limitą. Kviečiantysis atsako už algoritmo, sėklos ir talpos limito užrašymą.
