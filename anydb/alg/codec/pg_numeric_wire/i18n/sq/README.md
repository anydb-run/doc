# Kodimi dhe dekodimi binar i numrave dhjetorë

Konverton mes formatit binar numerik të PostgreSQL-it dhe koeficientit dhjetor. Lexon dhe shkruan vetëm përmbajtjen e fushave; prefiksi i gjatësisë trajtohet nga thirrësi. Koeficientët e zakonshëm të plotë grupohen drejtpërdrejt në stivë; dekodimi huazon hyrjen dhe vargu dhjetor ndërtohet vetëm kur tejkalon diapazonin e numrave të plotë.

Ky paket trajton `NUMERIC`. Datat, orët dhe intervalet trajtohen nga [pg_temporal_wire](../../../pg_temporal_wire) në të njëjtin hapësirë pune. Konvertimi i llojeve të bazës së të dhënave dhe hartimi i gabimeve të protokollit mbeten në `db/pg/proto`.

## Përdorimi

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

Koeficienti shumëzohet me dhjetë në fuqinë e shkallës negative për të marrë vlerën aktuale. `write_i128` pranon shkallë jo negative; `write_coefficient` pranon një varg numri të plotë dhjetor me shenjë plus ose minus opsionale dhe mbështet gjithashtu shkallë negative. `Special::write` shkruan vlera jo-numerike ose plus/minus pafundësi. Shkrimi shtohet në bufferin ekzistues; kur parametrat janë të pavlefshëm, përmbajtja origjinale ruhet.

`Numeric::decode` verifikon të gjithë pjesën e të dhënave dhe kthen koeficientin e plotë dhe shkallën, tekstin e saktë dhjetor ose një vlerë të veçantë. Shkalla e shfaqur është maksimumi 16383; pesha është një numër i plotë i shkurtër me shenjë, ndërsa numri i grupeve është një numër i plotë i shkurtër pa shenjë. Bajtët e tepërt, grupet e pavlefshme dhe shifrat jozero që tejkalojnë saktësinë e shfaqur shkaktojnë gabim.
