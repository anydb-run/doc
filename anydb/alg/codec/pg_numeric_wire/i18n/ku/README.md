# Kodkirin û dekodkirina hejmarên onçî

Di navbera formata hejmarî ya bînarî ya PostgreSQL û koefîsyentên onçî de veguherandinê pêk tîne. Tenê naveroka qadê dixwîne û dinivîse; prefîksa dirêjahiyê ji aliyê bangker ve tê rêvebirin. Koefîsyentên hejmarên tam ên berbelav rasterast li ser stakê tên komkirin; dekodkirin ji têketinê deyn digire û tenê dema ku ji sînorên hejmarên tam derbas dibe, rêzika onçî tê avakirin.

Ev pakêt `NUMERIC`ê diparêze. Dîrok, dem û navber ji aliyê [pg_temporal_wire](../../../pg_temporal_wire) ve di heman qada xebatê de tên hilgirtin. Veguherandina cureyên daneyan û nexşandina xeletiyên protokolan li `db/pg/proto`ê dimînin.

## Bikaranîn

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

Koefîsyent bi hêza neyînî ya bingeha dehê tê zêdekirin da ku nirxa rastîn bide. `write_i128` skaleyên ne-negatîf qebûl dike; `write_coefficient` rêzika hejmareke tam a onçî bi nîşana erênî an neyînî ya vebijarkî qebûl dike û skaleya neyînî jî piştgirî dike. `Special::write` nirxên ne-hejmarî an bêdawîyên erênî û neyînî dinivîse. Nivîsandin li ser bafereke heyî tê zêdekirin; dema ku parametre nebaş bin, naveroka berê tê parastin.

`Numeric::decode` tevahiya daneyan kontrol dike û koefîsyenta hejmareke tam û skale, nivîsa rastîn a onçî an nirxên taybet vedigere. Skaleya nîşandayî herî zêde 16383 e; giranî wekî hejmareke kurt a bi nîşan tê hilanîn û hejmara koman wekî hejmareke kurt a bê nîşan tê hilanîn. Byteyên zêde, komên neqanûnî û hejmarên ne-sifir ên ku ji hûrbîna nîşandayî derbas dibin, hemû xeletiyê çêdikin.
