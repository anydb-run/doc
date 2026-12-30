# Kümendarvude binaarne kodeerimine ja dekodeerimine

Teisendab PostgreSQLi binaarse arvuvormingu ja kümnekoefitsientide vahel. Kirjutatakse ainult väljade sisu, pikkuse eesliidega tegeleb kutsuv pool. Levinud täisarvulised koefitsiendid grupeeritakse otse hunnikus; dekodeerimisel kasutatakse sisendandmeid laenuna ning kümnearvuline string konstrueeritakse ainult siis, kui väärtus ületab täisarvu vahemikku.

See pakett töötleb tüüpi `NUMERIC`. Kuupäevad, kellaajad ja ajaintervallid töötleb sama tööruumi [pg_temporal_wire](../../../pg_temporal_wire). Andmebaasi tüüpide teisendamine ja protokollevirgete kaardistamine jäävad moodulisse `db/pg/proto`.

## Kasutamine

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

Koefitsient, korrutatud kümne miinuskalaga astmega, annab tegeliku väärtuse. `write_i128` võtab vastu mittenegatiivse skaala, `write_coefficient` võtab vastu valikulise pluss- või miinusmärgiga kümnearvulise täisarvu stringi ning toetab ka negatiivset skaalat. `Special::write` kirjutab mittearvu või pluss- või miinuslõpmatuse. Kirjutamine lisatakse olemasolevale puhvrile; kehtetu parameetri korral säilitatakse senine sisu.

`Numeric::decode` kontrollib kogu andmeplokki ning tagastab täisarvulise koefitsiendi ja skaala, täpse kümnendkomaarvu teksti või eriväärtuse. Näidatava skaala maksimaalne väärtus on 16383; kaal on märgiga lühitäisarv ja rühmade arv on märkevaba lühitäisarv. Liigsed baitid, kehtetud rühmad ning nullist erinevad numbrid, mis ületavad näidatava täpsuse, põhjustavad vea.
