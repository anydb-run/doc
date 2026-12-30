# Pag-encode at pag-decode ng text para sa mga binary field

Binabasa ang hexadecimal text at lumang escaped text ng mga binary field sa PostgreSQL. Para sa ordinaryong input, direktang ginagamit ang orihinal na slice; para sa escaped input, muling ginagamit ang buffer ng tumatawag. Kapag nagpapadala ng mga value sa binary protocol, maaaring direktang ipasa ang orihinal na mga byte.

## Paggamit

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

Idinaragdag ng `write` sa isang umiiral na buffer ang lowercase hexadecimal text na may prefix na `\x`. Nagbabalik ang `encode` ng bagong string. Kung hindi kailangan ng prefix, maaaring gamitin ang `write_hex` o `encode_hex`. Para magdagdag ng mga numerong walang prefix sa isang umiiral na string, gamitin ang `append_hex`.

Tinatanggap ng `decode` ang prefix na `\x` o `\X`, at kailangang tumugma ang bawat byte sa dalawang magkasunod na hexadecimal digit; hindi nito nilalaktawan ang mga whitespace. Kung walang prefix, ang dalawang backslash ay kumakatawan sa isang backslash, at ang tatlong-digit na octal escape ay dapat nasa pagitan lamang ng `\000` at `\377`. Kapag may error, nililinis ang pansamantalang nilalaman habang pinapanatili ang kapasidad.

Gamitin ang `decode_owned` kung kailangang magkaroon ng hiwalay na pagmamay-ari sa resulta. Gamitin ang `decode_hex` para sa pagproseso lamang ng mga hexadecimal numerong walang prefix. Maaaring naproseso na ng mga array at imported na file ang panlabas na escaping, kaya dapat munang tukuyin ng tumatawag kung nasaang layer ng encoding matatagpuan ang field.

Kapag naglalabas ng hexadecimal text na walang prefix sa isang file o terminal, ang `write_hex_to` ay nag-e-encode nang paunti-unti sa stack, na nagsusulat ng hanggang 512 bytes sa bawat pagkakataon; agad itong magbabalik kung magkaroon ng error sa pagsulat. Kapag ang parsing ay pinapayagan lamang ang isa o dalawang hexadecimal digit sa escape, gamitin ang `hex_digit` para basahin ang isang karakter; katanggap-tanggap ang parehong malaki at maliit na titik.
