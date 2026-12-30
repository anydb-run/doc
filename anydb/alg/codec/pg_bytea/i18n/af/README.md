# Tekskodeer- en -ontkodeer van binêre velde

Lees die heksadecimale teks en ou-styl-ontsnapte teks van PostgreSQL-binêre velde. Gewone invoer leen die oorspronklike skyf direk; ontsnapte invoer hergebruik die aanroeper se buffer. Wanneer binêre protokolwaardes gestuur word, kan die oorspronklike grepe direk oorgedra word.

## Gebruik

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

`write` voeg kleinletter-heksadecimale teks met die `\x`-voorvoegsel by 'n bestaande buffer. `encode` gee 'n nuwe string terug. Wanneer geen voorvoegsel nodig is nie, kan `write_hex` of `encode_hex` gebruik word. Gebruik `append_hex` om getalle sonder 'n voorvoegsel by 'n bestaande string te voeg.

`decode` aanvaar die `\x`- of `\X`-voorvoegsel en vereis dat elke greep deur twee aaneenlopende heksadecimale syfers voorgestel word; witruimte word nie oorgeslaan nie. Sonder 'n voorvoegsel dui 'n dubbele agteroorstreep op een agteroorstreep, en drie-syfer-ooktal-ontsnappings mag slegs tussen `\000` en `\377` wees. Wanneer 'n fout voorkom, word die tydelike inhoud gewis terwyl die kapasiteit behoue bly.

Gebruik `decode_owned` wanneer die resultaat afsonderlik besit moet word. Gebruik `decode_hex` om heksadecimale getalle sonder 'n voorvoegsel afsonderlik te verwerk. Rye en ingevoerde lêers kan reeds die buitenste ontsnappings verwerk het; die aanroeper moet eers vasstel in watter koderingslaag die veld geleë is.

Wanneer heksadecimale teks sonder 'n voorvoegsel na 'n lêer of terminaal uitgevoer word, kodereer `write_hex_to` dit in porsies op die stekel, met 'n maksimum van 512 grepe per skryfoperasie; enige skryffout word onmiddellik teruggegee. Wanneer ontleding slegs ontsnappings met een of twee heksadecimale syfers toelaat, gebruik `hex_digit` om 'n enkele karakter te lees; hoof- en kleinletters word albei aanvaar.
