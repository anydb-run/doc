# Binär kodning och avkodning av decimala tal

Konverterar mellan PostgreSQL:s binära numeriska format och decimala koefficienter. Endast fältens innehåll läses och skrivs; längdprefixet hanteras av anroparen. Vanliga heltalskoefficienter grupperas direkt på stacken, avkodningen lånar indata och en decimal sträng konstrueras först när värdet överskrider heltalsintervallet.

Detta paket hanterar `NUMERIC`. Datum, tid och intervall hanteras av [pg_temporal_wire](../../../pg_temporal_wire) i samma arbetsområde. Konvertering av databastyper och mappning av protokollfel ligger kvar i `db/pg/proto`.

## Användning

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

Koefficienten multipliceras med tio upphöjt till den negativa skalan för att ge det faktiska värdet. `write_i128` accepterar en icke-negativ skala, `write_coefficient` accepterar en decimal heltalssträng med valfritt plus- eller minustecken och stöder även negativ skala. `Special::write` skriver icke-tal eller plus/minus oändlighet. Skrivningar läggs till i en befintlig buffert; vid ogiltiga parametrar bevaras det ursprungliga innehållet.

`Numeric::decode` validerar hela databiten och returnerar en heltalskoefficient och skala, en exakt decimaltext eller ett specialvärde. Den visade skalan är högst 16383, vikten är ett teckenförsett kort heltal och antalet grupper ett osignerat kort heltal. Överflödiga byte, ogiltiga grupper och nollskilda siffror som överskrider den visade precisionen ger fel.
