# Textové kódování a dekódování binárních polí

Načítá šestnáctkový text a text ve starém způsobu eskapování pro binární pole PostgreSQL. Běžný vstup přímo využívá původní řez, zatímco vstup s eskapováním znovu používá vyrovnávací paměť volajícího. Při odesílání hodnot binárního protokolu lze přímo předat původní bajty.

## Použití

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

`write` přidává do již existující vyrovnávací paměti malá písmena šestnáctkového textu s prefixem `\x`. `encode` vrací nový řetězec. Pokud prefix není potřeba, lze použít `write_hex` nebo `encode_hex`. K přidávání čísel bez prefixu do již existujícího řetězce slouží `append_hex`.

`decode` přijímá prefixy `\x` nebo `\X` a vyžaduje, aby každý bajt odpovídal dvěma po sobě jdoucím šestnáctkovým číslicím; mezery nevynechává. Bez prefixu znamenají dvě zpětná lomítka jedno zpětné lomítko a trojmístná osmičková eskapování mohou být pouze v rozmezí od `\000` do `\377`. Při chybě se dočasně uložený obsah vymaže, ale kapacita se zachová.

Je-li nutné výsledek držet samostatně, použijte `decode_owned`. Pro samostatné zpracování šestnáctkových čísel bez prefixu slouží `decode_hex`. Pole a importované soubory již mohly projít zpracováním vnějších eskapování, takže volající by měl nejprve určit, v jaké kódovací vrstvě se dané pole nachází.

Při výstupu šestnáctkového textu bez prefixu do souboru nebo terminálu `write_hex_to` provádí kódování po dávkách ve zásobníku a pokaždé zapíše nejvýše 512 bajtů; při chybě zápisu okamžitě vrátí výsledek. Pokud analýza umožňuje pouze jedno- nebo dvoumístná šestnáctková eskapování, použijte `hex_digit` ke čtení jednotlivých znaků, přičemž lze použít velká i malá písmena.
