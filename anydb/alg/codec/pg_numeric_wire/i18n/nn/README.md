# Dekoding og koding av desimaltal i binærformat

Konverterer mellom det binære talfomatet i PostgreSQL og desimalkoeffisientar. Berre skriv innhaldet i lesefaste felt; kallaren handterer lengdeprefikset. Vanlege heiltalskoeffisientar blir grupperte direkte på stabelen. Dekodinga lånar inndata, og ein desimalstreng blir først konstruert når talet fell utanfor heiltalsområdet.

Pakken handterer `NUMERIC`. Dato, klokkeslett og tidsintervall blir handterte av [pg_temporal_wire](../../../pg_temporal_wire) i same arbeidsområde. Konvertering av databasetypar og kartlegging av protokollfeil blir liggjande att i `db/pg/proto`.

## Bruk

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Multipliser koeffisienten med ti opphøgd til den negative skalaen for å få den faktiske verdien. `write_i128` tek imot ein ikkje-negativ skala, medan `write_coefficient` tek imot ein desimal heiltalsstreng med valfritt forteikn og òg støttar negativ skala. `Special::write` skriv ikkje-tal eller pluss- og minusuendeleg. Skrivinga blir lagd til den eksisterande bufferten, og dersom parameterane er ugyldige, blir det opphavlege innhaldet bevart.

`Numeric::decode` validerer heile datablokket og returnerer heiltalskoeffisienten og skalaen, ein nøyaktig desimaltekst eller ein spesialverdi. Den viste skalaen kan vere på høgst 16383, vekta er eit forteikna kort heiltal, og talet på grupper er eit ulteikna kort heiltal. Overflødige byte, ugyldige grupper og nullskilande siffer som overstig den viste presisjonen, fører til feil.
