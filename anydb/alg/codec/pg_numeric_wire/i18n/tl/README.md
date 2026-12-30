# Binary na pag-encode at pag-decode ng mga decimal number

Nagko-convert sa pagitan ng binary na numeric na format ng PostgreSQL at ng mga decimal coefficient. Binabasa at isinusulat lamang ang mga nilalaman ng field; ang mga length prefix ay pinangangasiwaan ng tumatawag. Ang mga karaniwang integer coefficient ay direktang ipinapangkat sa stack; ang pag-decode ay humihiram sa input; gagawa lamang ng decimal string kapag lumampas sa saklaw ng integer.

Ang package na ito ay humahawak sa `NUMERIC`. Ang petsa, oras, at interval ay hinahawakan ng [pg_temporal_wire](../../../pg_temporal_wire) sa parehong workspace. Ang conversion ng uri ng database at pagmamapa ng mga error sa protocol ay nananatili sa `db/pg/proto`.

## Paggamit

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

Ang koepisyent na pinarami ng sampung nakataas sa negatibong iskala ay nagbibigay ng aktwal na halaga. Tumatanggap ang `write_i128` ng hindi negatibong iskala, tumatanggap ang `write_coefficient` ng decimal na string ng integer na may opsyonal na tandang positibo o negatibo, at sumusuporta rin ito ng negatibong iskala. Isinusulat ng `Special::write` ang NaN o positibo/negatibong infinity. Ang pagsulat ay idinadagdag sa umiiral na buffer, at pinapanatili ang orihinal na nilalaman kapag hindi valid ang mga parameter.

Ini-validate ng `Numeric::decode` ang buong data, at ibinabalik ang integer na koepisyent at iskala, eksaktong tekstong desimal, o espesyal na halaga. Ang iskalang ipinapakita ay hanggang 16383, ang timbang ay signed short integer, at ang bilang ng grupo ay unsigned short integer. Magbabalik ng error ang mga labis na byte, hindi valid na grupo, at mga di-zerong digit na lumalampas sa katumpakan ng pagpapakita.
