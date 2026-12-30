# Dešimtainių skaičių binarinis kodavimas ir dekodavimas

Konvertuojama tarp PostgreSQL binarinio skaitmeninio formato ir dešimtainių koeficientų. Skaitomas ir rašomas tik lauko turinys, o ilgio prefiksą apdoroja kviečiantysis. Įprasti sveikaskaitiniai koeficientai grupuojami tiesiogiai krūvoje; dekoduojant pasiskolinama įvestis, o dešimtainė eilutė sukuriama tik tada, kai viršijamas sveikaskaitinių reikšmių intervalas.

Šis paketas apdoroja `NUMERIC`. Datos, laiko ir intervalus apdoroja tos pačios darbo srities [pg_temporal_wire](../../../pg_temporal_wire). Duomenų bazės tipų konvertavimas ir protokolo klaidų atvaizdavimas paliekami `db/pg/proto`.

## Naudojimas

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

Koeficientas padaugintas iš dešimties neigiamo mastelio laipsnio duoda faktinę reikšmę. `write_i128` priima neneigiamą mastelį, `write_coefficient` priima dešimtainę sveikaskaitinės reikšmės eilutę su neprivalomu teigiamu ar neigiamu ženklu ir taip pat palaiko neigiamą mastelį. `Special::write` įrašo ne skaičių arba teigiamą ar neigiamą begalybę. Įrašymas papildomas prie esamo buferio; netaisyklingiems parametrams išlieka ankstesnis turinys.

`Numeric::decode` patikrina visą duomenų seką ir grąžina sveikaskaitinį koeficientą bei mastelį, tikslią dešimtainės dalies eilutę arba specialią reikšmę. Rodomas mastelis ne didesnis kaip 16383, svoris yra žymimasis trumpasis sveikasis skaičius, o grupių skaičius – nežymimasis trumpasis sveikasis skaičius. Pertekliniai baitai, netaisyklingos grupės ir nuliniai skaitmenys, viršijantys rodomą tikslumą, sukelia klaidą.
