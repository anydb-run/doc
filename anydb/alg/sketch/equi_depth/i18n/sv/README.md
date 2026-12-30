# Histogram med lika djupa intervall

`equi_depth` komprimerar numeriska prover till ordnade intervall för att uppskatta punktdensitet, andelar inom intervall och statistik för sammanslagning av partitioner. Varje intervall registrerar en övre gräns och ett antal, medan histogrammet separat sparar minimivärdet.

## Sammanslagning av partitioner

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

## Välj gränssnitt

- `build` tar emot osorterade prover, tar bort icke-ändliga värden och sorterar dem sedan in situ. `from_sorted` använder redan stigande ordnade, ändliga prover. Intervall med samma övre gräns slås samman, så det faktiska antalet intervall kan bli färre än maxgränsen.
- `merge` använder två markörer som successivt flyttas framåt enligt de övre gränserna. Inom varje intervall uppskattas det kumulativa antalet utifrån en jämn fördelning, varefter skillnaderna mellan intilliggande intervall beräknas. Sammanslagningstiden ökar linjärt med antalet indatointervall, och endast utrymme för resultatet allokeras. Totalantalet förblir oförändrat, men omfördelning av intervall försämrar precisionen, och sammanläggningsordningen kan påverka fördelningen.
- `selectivity_eq` lokaliserar med binär sökning vilket intervall ett numeriskt värde tillhör. Ett intervall som endast innehåller en punkt matchar endast det värdet; om värdet ligger utanför intervallet används densiteten hos det yttersta intervallet. `selectivity_range` uppskattar andelen som täcks av ett slutet intervall; en saknad ände indikerar att intervallet är obegränsat.
- Använd `lower()` och `bucket_li()` för att läsa minimivärdet och intervallen. Ett tomt histogram skapas med `Histogram::default()`. Vid återställning av ett icke-tomt histogram verifierar `restore` att de övre gränserna är stigande, att antalen är positiva och att totalantalet inte överflödar.
