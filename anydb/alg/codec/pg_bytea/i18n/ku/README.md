# Kodkirin û vekodkirina nivîskî ya qadên bînarî

Nivîsa heksadesîmal a qadên bînarî yên PostgreSQL û nivîsa kevn a bi veşartinê dixwîne. Ji bo têketina asayî, slice-a orîjînal rasterast tê bikaranîn; ji bo têketina bi veşartinê, buffer-a aliyê bangker ji nû ve tê bikaranîn. Dema nirxên protokola bînarî tên şandin, byteên orîjînal rasterast têne şandin.

## Bikaranîn

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` nivîsa heksadesîmal a biçûk bi pêşgirê `\x` li buffer-a heyî zêde dike. `encode` strîng-eke nû vedigerîne. Dema pêşgir ne pêwîst e, dikare `write_hex` an `encode_hex` bê bikaranîn. Dema hejmarên bê pêşgir li strîng-eke heyî tên zêdekirin, `append_hex` bi kar bînin.

`decode` pêşgirên `\x` an `\X` qebûl dike; her byte divê bi du hejmarên heksadesîmal ên li pey hev re têkildar be û valahî nayên derbas kirin. Bê pêşgir, du backslash-yek backslash-yek nîşan dide; veşartina sêhêjmarî ya oktalî tenê di navbera `\000` û `\377` de destûrdayî ye. Dema xeletiyek çêdibe, naveroka demkî tê paqijkirin lê kapasîte tê parastin.

Dema hewceye ku encam bi awayekî serbixwe bê xwedîderketin, `decode_owned` bi kar bînin. Ji bo tenê çareserkirina hejmarên heksadesîmal ên bê pêşgir, `decode_hex` bi kar bînin. Dibe ku rêzike û pelên importkirî veşartina derveyî pêşwext çareser kiribe; aliyê bangker divê pêşî diyar bike ku qad di kîjan qata kodkirinê de ye.

Dema nivîsa heksadesîmal a bê pêşgir tê berdan bo pel an terminalê, `write_hex_to` li ser stackê bi parçeyan kod dike û her carê herî zêde 512 byte dinivîse; heke di dema nivîsandinê de xeletiyek çêbibe, yekser vedigere. Dema di dema vekodandinê de tenê veşartina bi yek an du hejmarên heksadesîmal destûrdayî ye, ji bo xwendina karakterekê `hex_digit` bi kar bînin; hem tîpên mezin hem jî yên biçûk qebûl dike.
