# Binaarväljade tekstikodeerimine ja -dekodeerimine

Loeb PostgreSQLi binaarväljade kuuekümnendkuuekohalist teksti ja vanemate escape-vormidega tekste. Tavalise sisendi puhul kasutatakse otse algset lõigist, escape-sisendi puhul taaskasutatakse väljakutsuja puhverit. Binaarprotokolli väärtusi saatmisel saab otse edastada algseid baite.

## Kasutamine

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

`write` lisab olemasolevale puhvrile `\x` eesliitega väiketähtedega kuuekümnendkuuekohalist teksti. `encode` tagastab uue stringi. Kui eesliide pole vajalik, võib kasutada `write_hex` või `encode_hex`. Olemasolevale stringile eesliideta numbrite lisamiseks kasutatakse `append_hex`.

`decode` aktsepteerib `\x` või `\X` eesliiteid ning nõuab, et iga bait vastaks kahele järjestikusele kuuekümnendkuuekohalisele numbrile; tühikuid ei hüpatata. Eesliideta puhul tähistab kaks tagasilõiket ühte tagasilõike ja kolmekohaline oktaalne escape peab jääma vahemikku `\000` kuni `\377`. Vea korral tühjendatakse ajutine sisu, kuid mahutavus säilitatakse.

Kui tulemust tuleb eraldi hoida, kasutatakse `decode_owned`. Eesliideta kuuekümnendkuuekohaliste numbrite eraldiseisva töötlemiseks kasutatakse `decode_hex`. Massiivid ja imporditud failid võivad olla juba välimist escape'i töödeldud; väljakutsuja peab esmalt kindlaks määrama, millises kodeerimistasemes väli asub.

Eesliideta kuuekümnendkuuekohalist teksti faili või terminali väljastamisel kasutab `write_hex_to` stack'il korrulist kodeerimist, kirjutades korraga maksimaalselt 512 baiti; kirjutamisvea korral tagastatakse viga kohe. Kui analüüsimisel on lubatud ainult ühe- või kahekohalised kuuekümnendkuuekohalised escape'id, loetakse üks täht `hex_digit` abil; nii suured kui väikesed tähed on lubatud.
