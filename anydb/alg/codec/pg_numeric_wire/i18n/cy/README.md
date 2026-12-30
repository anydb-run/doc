# Amgodi a Dargoddi Binërol Rhifau Degol

Troi rhwng fformat rhifol binërol PostgreSQL a chyfernodau degol. Mae dim ond cynhwysiad y meysau yn cael ei darllen a'i ysgrifennu; mae'r galwodd yn trin y cyfran cyhyder. Mae cyfernodau cyfanrif cyffredin yn cael eu grwpio ar y stac yn uniongyrchol; mae dargoddi'n bonti'r mewnbwn, ac dim ond pryd mae gorgyffwrdd ystod y cyfanrif y mae llinell destun degol yn cael ei hadeiladu.

Mae'r pecyn hwn yn trin `NUMERIC`. Mae dyddiadau, amserau a chyfnodau amser yn cael eu trin gan [pg_temporal_wire](../../../pg_temporal_wire) yn y un gweithle. Mae trosi mathau databasia a map gwallau protocol yn aros yn `db/pg/proto`.

## Defnydd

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

Mae'r gwerth gwirioneddol yn cael ei gyfrif trwy luosi'r cyfernod â deg i bŵer negatif y raddfa. Mae `write_i128` yn derbyn graddfa nad yw'n negatif; mae `write_coefficient` yn derbyn llinyn o gyfanrifau degol gydag arwydd plws neu finws dewisol, ac mae hefyd yn cefnogi graddfa negatif. Mae `Special::write` yn ysgrifennu "dim rhif" neu anfeidredd positif neu negatif. Mae ysgrifennu yn atodi at y byffer presennol; os yw'r paramedrau'n annilys, cedwir y cynnwys gwreiddiol.

Mae `Numeric::decode` yn dilysu'r data cyfan, gan ddychwelyd cyfernod cyfan a graddfa, testun degol manwl gywir, neu werth arbennig. Mae'r raddfa arddangos yn 16383 ar y mwyaf; mae'r pwysau yn gyfanrif byr wedi'i lofnodi, ac mae nifer y grwpiau yn gyfanrif byr heb ei lofnodi. Bydd bytes ychwanegol, grwpiau annilys, a digidau nad ydynt yn sero sy'n rhagori ar fanwl gywirdeb yr arddangosfa i gyd yn achosi gwall.
