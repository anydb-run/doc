# Decimālo skaitļu binārā kodēšana un dekodēšana

Konvertē starp PostgreSQL bināro skaitļu formātu un decimālo koeficientu. Tiek lasīts un rakstīts tikai lauka saturs, garuma prefiksu apstrādā izsaucējs. Biežāk lietotie veselo skaitļu koeficienti tiek grupēti tieši stekā, dekodēšana aizņemas ievadi, un decimālā virkne tiek konstruēta tikai tad, kad vērtība pārsniedz veselo skaitļu diapazonu.

Šī pakotne apstrādā `NUMERIC`. Datumu, laiku un intervālus apstrādā tās pašas darbvietas [pg_temporal_wire](../../../pg_temporal_wire). Datubāzes tipu konversija un protokola kļūdu kartēšana paliek `db/pg/proto`.

## Lietošana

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

Koeficientu reizinot ar desmit negatīvo skalas pakāpi, iegūst faktisko vērtību. `write_i128` pieņem nenegatīvu skalu, `write_coefficient` pieņem decimālu vesela skaitļa virkni ar neobligātu plusa vai mīnusa zīmi un atbalsta arī negatīvu skalu. `Special::write` ieraksta NaN vai plus/mīnus bezgalību. Ierakstīšana tiek pievienota esošajam buferim; ja parametri nav derīgi, sākotnējais saturs tiek saglabāts.

`Numeric::decode` pārbauda visus datus un atgriež veselo skaitļu koeficientu un skalu, precīzu decimālo tekstu vai īpašo vērtību. Attēlojamā skala ir ne vairāk kā 16383, svars ir parakstīts īsais veselais skaitlis, bet grupu skaits — neparakstīts īsais veselais skaitlis. Lieki baiti, nederīgas grupas un cipari, kas nav nulle un pārsniedz attēlojamo precizitāti, rada kļūdu.
