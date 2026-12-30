# Bináris mezők szöveges kódolása és dekódolása

Olvassa be a PostgreSQL bináris mezőinek hexadecimális szövegét és a régi formátumú escape-szövegét. Normál bemenet esetén közvetlenül átveszi az eredeti szeletet, escape-elt bemenet esetén újrahasználja a hívó fél pufferét. Bináris protokollértékek küldésekor közvetlenül átadhatók az eredeti bájtok.

## Használat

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

A `write` függvény `\x` prefixszel ellátott kisbetűs hexadecimális szöveget fűz a meglévő pufferhez. Az `encode` új karakterláncot ad vissza. Prefix nélkül a `write_hex` vagy az `encode_hex` használható. Prefix nélküli számok meglévő karakterlánchoz történő hozzáadásához az `append_hex` szolgál.

A `decode` elfogadja a `\x` vagy `\X` prefixet; minden bájt két egymást követő hexadecimális számjegynek felel meg, a fehérjelegeket nem ugrálja át. Prefix hiányában a dupla vissza perjel egy vissza perjelet jelöl, a háromjegyű oktális escape-ek csak a `\000` és `\377` közötti értékekre korlátozódnak. Hiba esetén törli a gyűjtött tartalmat, de megőrzi a kapacitást.

Ha az eredményt önállóan kell tárolni, a `decode_owned` használható. A prefix nélküli hexadecimális számok külön feldolgozásához a `decode_hex` szolgál. A tömbök és a beimportált fájlok már kezelhették a külső szintű escape-eket, ezért a hívó félnek először meg kell határoznia, hogy a mező mely kódolási rétegben található.

Prefix nélküli hexadecimális szöveg fájlba vagy terminálba történő kiírásakor a `write_hex_to` veremenként, adagonként kódol, és egyszerre legfeljebb 512 bájtot ír; írási hiba esetén azonnal visszatér. Ha az elemzés csak egy- vagy kétjegyű hexadecimális escape-eket engedélyez, az `hex_digit` olvas egyetlen karaktert; a kis- és nagybetűk egyaránt elfogadhatók.
