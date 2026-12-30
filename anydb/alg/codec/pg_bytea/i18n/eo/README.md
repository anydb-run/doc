# Teksta kodado kaj malkodado de binaraj kampoj

Legu la deksesuman tekston kaj la malnovstilan eskapitan tekston de binaraj kampoj en PostgreSQL. Por ordinara enigo rekte pruntu la originalan tranĉaĵon; por eskapita enigo reuzu la buferon de la vokanto. Kiam oni sendas valorojn per la binara protokolo, oni povas rekte transdoni la originalajn bajtojn.

## Uzo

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

`write` aldonas al ekzistanta bufero minusklan deksesuman tekston kun la prefikso `\x`. `encode` redonas novan ĉenon. Kiam prefikso ne necesas, oni povas uzi `write_hex` aŭ `encode_hex`. Por aldoni senprefiksajn ciferojn al ekzistanta ĉeno, uzu `append_hex`.

`decode` akceptas la prefiksojn `\x` aŭ `\X` kaj postulas, ke ĉiu bajto estu reprezentata de du sinsekvaj deksesumaj ciferoj; ĝi ne preterlasas blankaĵojn. Sen prefikso, duobla streketo reprezentas unu streketon, kaj tri-cifera okaŭskapaĵo povas troviĝi nur inter `\000` kaj `\377`. Ĉe eraro, ĝi malplenigas la provizoran enhavon sed konservas la kapaciton.

Se necesas memstare teni la rezulton, uzu `decode_owned`. Por aparte trakti senprefiksajn deksesumajn ciferojn, uzu `decode_hex`. Vicoj kaj importitaj dosieroj eble jam procesis la eksteran eskapadon; la vokanto unue devas determini la kodan nivelon, en kiu la kampo troviĝas.

Por elsendi senprefiksan deksesuman tekston al dosiero aŭ terminalo, `write_hex_to` kodas partope en la stako, skribante ĝis 512 bajtoj ĉiufoje; skriba eraro tuj kaŭzas revenon. Kiam dum analizo estas permesataj nur unu- aŭ du-ciferaj deksesumaj eskapaĵoj, uzu `hex_digit` por legi unu znakon; majuskloj kaj minuskloj ambaŭ estas akcepteblaj.
