# Binario-sailen testu-kodekatzea eta -deskodekatzea

PostgreSQL-eko binario-sailen testu hexadecimala eta ihes-testu zaharra irakurtzen ditu. Sarrera arruntak zuzenean hartzen du jatorrizko slice-a; ihes-sarrerek, berriz, deitzailearen buferrean berrerabiltzen dute. Protokolo binarioko balioak bidaltzean, jatorrizko byte-ak zuzenean pasa daitezke.

## Erabilera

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

`write` funtzioak `\x` prefiksoa duen testu hexadecimal xehea gehitzen dio bufer existenti bati. `encode` funtzioak kate berri bat itzultzen du. Prefiksorik behar ez denean, `write_hex` edo `encode_hex` erabil daitezke. Prefiksorik gabeko zenbakiak kate existenti bati gehitzeko, `append_hex` erabili behar da.

`decode` funtzioak `\x` edo `\X` prefiksoak onartzen ditu; byte bakoitzak jarraian datozkeen bi digitu hexadecimal izan behar ditu, eta ez ditu hutsuneak saltatzen. Prefiksorik gabe, bi barra atzerek barra atzera bat adierazten du; hiru digituko ihes octalaren balioak `\000` eta `\377` artean egon behar dira. Akats bat gertatzean, behin-behineko edukia garbitzen da, baina edukiera mantentzen da.

Emaitza bereizita eduki behar bada, `decode_owned` erabili behar da. Prefiksorik gabeko zenbaki hexadecimalak bereizki prozesatzeko, `decode_hex` erabili behar da. Artxiboek eta inportatutako fitxategiek kanpoko ihesak prozesatuak izan ditzakete; beraz, deitzaileak lehenik zehaztu behar du sailak duen kodeatze-geruza.

Prefiksorik gabeko testu hexadecimala fitxategi edo terminal batera irteeratzeko, `write_hex_to` funtzioak taldetan kodeatzen ditu stack-en, eta aldi bakoitzean gehienez 512 byte idazten ditu; idaztean akatsik gertatuz gero, berehala itzultzen du. Analisian digitu hexadecimal bakar bat edo bi dituzten ihesak soilik onartzen badira, `hex_digit` erabili behar da karaktere bakarra irakurtzeko; maiuskulak nahiz minuskulak onartzen ditu.
