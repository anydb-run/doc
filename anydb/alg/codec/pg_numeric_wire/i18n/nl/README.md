# Binair coderen en decoderen van decimale getallen

Converteert tussen het binaire getalsformaat van PostgreSQL en decimale coëfficiënten. Alleen leesbare en schrijfbare veldinhoud wordt verwerkt; de lengteprefix wordt door de aanroeper afgehandeld. Veelgebruikte gehele getallen worden direct in de stack gegroepeerd. Bij het decoderen wordt de invoer hergebruikt; pas wanneer de waarde buiten het bereik van gehele getallen valt, wordt een decimale string aangemaakt.

Dit pakket verwerkt `NUMERIC`. Datum, tijd en interval worden verwerkt door [pg_temporal_wire](../../../pg_temporal_wire) in dezelfde werkruimte. Conversie van databasetypen en mapping van protocolfouten blijven in `db/pg/proto`.

## Gebruik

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

Door een coëfficiënt te vermenigvuldigen met tien tot de macht van de negatieve schaal, wordt de werkelijke waarde verkregen. `write_i128` accepteert een niet-negatieve schaal, terwijl `write_coefficient` een decimale gehele-getalstring met optioneel plusteken of minteken accepteert en ook een negatieve schaal ondersteunt. `Special::write` schrijft een niet-getal of plus- of minoneindig. Schrijfoperaties worden toegevoegd aan een bestaande buffer; bij ongeldige parameters blijft de oorspronkelijke inhoud behouden.

`Numeric::decode` valideert de volledige data en retourneert een geheel getal als coëfficiënt en schaal, een nauwkeurige decimale tekst of een speciale waarde. De weergegeven schaal mag maximaal 16383 zijn, het gewicht is een getekend kort geheel getal en het aantal groepen is een ongetekend kort geheel getal. Overbodige bytes, ongeldige groepen en niet-nulcijfers die de weergegeven precisie overschrijden, resulteren in een fout.
