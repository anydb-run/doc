# Dvjetainių laukų tekstinis kodavimas ir dekodavimas

Skaitymas PostgreSQL dvjetainių laukų šeštaprožinio teksto ir senojo stiliaus pabėgimo sekos. Įprastiniam įvedimui tiesiog paskolinamas pirminis pjaustys, pabėgimo įvedimui – skambintojo buferis. Siunčiant dvjetainius protokolo reikšmes galima tiesiog perduoti pirminius bajtus.

## Naudojimas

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

`write` prie esamo buferio prideda mažosiomis raidėmis užrašytą šeštaprožinį tekstą su `\x` prefiksu. `encode` grąžina naują eilutę. Jei prefiksas nereikalingas, tinka `write_hex` arba `encode_hex`. Prie esamos eilutės pridedant be prefikso skaitmenis, naudoti `append_hex`.

`decode` priima `\x` arba `\X` prefiksą; kiekvienas baitas turi atitikti dvi iš eiles esančias šeštaprožines skaitmenis, baltų vietų nepameta. Be prefikso dvigubas atgalinis paslankys reiškia vieną atgalinį paslankį, o tris skaitmenis aštuntinė pabėgimo seka gali būti tik `\000`–`\377` ribose. Klaidos atveju išvalomas laikinas turinys, talpa išsaugoma.

Jei rezultatas turi būti laikomas nepriklausomai, naudoti `decode_owned`. Atskirai apdorojant be prefikso šeštaprožinius skaitmenis, naudoti `decode_hex`. Masyvai ir importavimo failai gali jau būti ap

Kai į failą arba terminalą išvedamas šešioliktainis tekstas be prefikso, funkcija `write_hex_to` koduoja duomenis dalimis steko srityje, per vieną kartą įrašydama ne daugiau kaip 512 baitų; įrašymo klaida sukelia neatidėliotiną grąžinimą. Kai analizavimo metu leidžiami tik vieno arba dviejų šešioliktainių skaitmenų escape sekos, vienas simbolis skaitomas naudojant `hex_digit`; didžiosios ir mažosios raidės laikomos lygiavertėmis.
