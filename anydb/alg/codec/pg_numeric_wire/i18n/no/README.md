# Dekoding og koding av desimaltall i binærformat

Konverterer mellom Postgres sitt binære tallformat og desimalkoeffisienter. Bare innholdet i lesefast felt blir skrevet til og lest fra; lengdeprefikset håndteres av den som kaller. Vanlige heltallskoeffisienter grupperes direkte på stakken. Dekodingen låner inndataene, og en desimalstreng konstrueres bare når verdien ligger utenfor heltallsområdet.

Denne pakken håndterer `NUMERIC`. Dato, klokkeslett og tidsintervaller håndteres av [pg_temporal_wire](../../../pg_temporal_wire) i samme arbeidsområde. Konvertering mellom databasetyper og kartlegging av protokollfeil blir liggende i `db/pg/proto`.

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

Koeffisienten multiplisert med ti opphøyd i den negative skalaen gir den faktiske verdien. `write_i128` godtar ikke-negativ skala, mens `write_coefficient` godtar en desimal heltallsstreng med valgfritt fortegn og støtter også negativ skala. `Special::write` skriver inn ikke-tall eller positiv og negativ uendelighet. Skrivingen legges til i en eksisterende buffer; hvis parameterne er ugyldige, beholdes det opprinnelige innholdet.

`Numeric::decode` validerer hele datamengden og returnerer en heltallskoeffisient og skala, en nøyaktig desimaltekst eller en spesialverdi. Den viste skalaen er maksimalt 16383, vekten er et tegnet kort heltall, og antallet grupper er et utegnet kort heltall. Overflødige byteer, ugyldige grupper og nullskilte tall utenfor den viste presisjonen gir feil.
