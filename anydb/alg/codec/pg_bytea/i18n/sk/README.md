# Textové kódovanie a dekódovanie binárnych polí

Načíta hexadecimálny text a text so starým spôsobom eskapovania pre binárne polia PostgreSQL. Pri bežnom vstupe sa priamo používa pôvodný úsek, zatiaľ čo pri vstupe s eskapovaním sa opätovne využíva vyrovnávacia pamäť volajúceho. Pri odosielaní hodnôt v binárnom protokole možno priamo odoslať pôvodné bajty.

## Použitie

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

`write` doplní do existujúcej vyrovnávacej pamäte malý hexadecimálny text s prefixom `\x`. `encode` vráti nový reťazec. Ak prefix nie je potrebný, možno použiť `write_hex` alebo `encode_hex`. Na doplnenie čísel bez prefixu do existujúceho reťazca slúži `append_hex`.

`decode` akceptuje prefix `\x` alebo `\X` a vyžaduje, aby každý bajt zodpovedal dvom po sebe idúcim hexadecimálnym číslicám; medzery sa nevynechávajú. Bez prefixu znamenajú dva spätné lomítka jedno spätné lomítko a trojciferné oktálne eskapovanie musí byť v rozmedzí od `\000` do `\377`. V prípade chyby sa dočasne uložený obsah vymaže, pričom sa zachová jeho kapacita.

Ak je potrebné mať výsledok v samostatnom vlastníctve, použite `decode_owned`. Na samostatné spracovanie hexadecimálnych čísel bez prefixu slúži `decode_hex`. Polia a importované súbory môžu už prejsť spracovaním vonkajšieho eskapovania, preto by mal volajúci najprv určiť, v ktorej kódovacej vrstve sa dané pole nachádza.

Pri výstupe hexadecimálneho textu bez prefixu do súboru alebo terminálu `write_hex_to` kóduje dávkovo v zásobníku a naraz zapíše najviac 512 bajtov; ak dôjde k chybe zápisu, funkcia okamžite vráti chybu. Ak pri analýze pripúšťate iba jedno- alebo dvojmiestne hexadecimálne eskapovanie, použite `hex_digit` na načítanie jedného znaku; veľkosť písmen nezáleží.
