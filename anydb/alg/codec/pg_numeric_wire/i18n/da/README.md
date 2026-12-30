# Binær kodning og afkodning af decimaltal

Konvertering mellem PostgreSQLs binære talformat og decimalkoefficienter. Der læses og skrives kun feltindhold; længdepræfikset håndteres af den kaldende part. Almindelige heltalskoefficienter grupperes direkte på stakken, afkodningen låner indtastningen, og en decimaltekst oprettes kun, når værdien ligger uden for heltalsområdet.

Denne pakke håndterer `NUMERIC`. Datoer, klokkeslæt og intervaller håndteres af [pg_temporal_wire](../../../pg_temporal_wire) i det samme arbejdsområde. Konvertering af databasetyper og kortlægning af protokolfejl forbliver i `db/pg/proto`.

## Anvendelse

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

Koefficienten multipliceres med ti ophøjet til den negative potens af skalaen for at få den faktiske værdi. `write_i128` accepterer en ikke-negativ skala, og `write_coefficient` accepterer en decimaltalsstreg med et valgfrit fortegn samt understøtter negativ skala. `Special::write` skriver ikke-tal eller plus- og minusuendelighed. Skrivning tilføjes til den eksisterende buffer, og ved ugyldige parametre bevares det oprindelige indhold.

`Numeric::decode` validerer hele datablokken og returnerer en heltalskoefficient og skala, en præcis decimaltekst eller en specialværdi. Den viste skala er højst 16383, vægten er et fortegnet kort heltal, og antallet af grupper er et usigneret kort heltal. Overflødige bytes, ugyldige grupper og ikke-nulcifre, der overskrider den viste præcision, giver fejl.
