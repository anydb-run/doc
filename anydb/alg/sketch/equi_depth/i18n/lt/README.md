# Vienodo gylio histograma

`equi_depth` suspaudžia skaitinius pavyzdžius į tvarkingus kibirus, skirtus taško tankiui, intervalų dalims ir sujungiamų fragmentų statistikai įvertinti. Kiekviename kibire registruojama viršutinė riba ir skaičius, o histogramoje atskirai išsaugoma mažiausia reikšmė.

## Fragmentų sujungimas

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Pasirenkama sąsaja

- `build` priima nesurūšiuotus pavyzdžius, pašalina nebaigtines reikšmes ir jas surūšiuoja vietoje. `from_sorted` naudoja jau didėjančia tvarka surūšiuotus baigtinius pavyzdžius. Identifiškos viršutinės ribos sujungiamos, todėl faktinis kibirų skaičius gali būti mažesnis už viršutinę ribą.
- `merge` su dviem žymenimis nuosekliai juda pagal viršutines ribas. Kibire kaupiamas skaičius įvertinamas pagal tolygų pasiskirstymą, tada apskaičiuojami gretimų kibirų skirtumai. Sujungimo laikas tiesiškai didėja pagal įvesties kibirų skaičių, skiriama tik rezultatų erdvė. Bendras skaičius išlieka nepakitęs, perskirstant kibirus prarandamas tikslumas, o sujungimo tvarka gali paveikti pasiskirstymą.
- `selectivity_eq` dvejetainiu paieškos būdu nustato, kuriame kibire yra reikšmė. Vieno taško kibiras atitinka tik tą tašką, o viršijus ribas naudojamas kraštinio kibiro tankis. `selectivity_range` įvertina uždaro intervalo padengtą dalį; trūkstamas galas reiškia neribotumą.
- Mažiausią reikšmę ir kibirus galima perskaityti naudojant `lower()` ir `bucket_li()`. Tuščia histograma sukuriamą per `Histogram::default()`. Atkuriant ne tuščią histogramą, `restore` patikrina, ar viršutinės ribos didėja, skaičiai teigiami, o bendras kiekis neperžengia ribos.
