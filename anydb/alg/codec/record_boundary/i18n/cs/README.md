# Skenování hranic záznamů napříč bloky

Určuje úplné záznamy v libovolně rozděleném toku bajtů. Skener uchovává stav počátku pole, uvozování a eskapování, neponechává si vstup a nealokuje paměť. Vhodné pro čtení odděleného textu blok po bloku nebo pro odesílání zakódovaných záznamů řádek po řádku.

## Použití

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` po sobě přijímá oddělovač, uvozovku a eskapovací znak. Uvozování se aktivuje pouze uvozovkou na počátku pole. Pokud uvozovka a eskapovací znak jsou stejné, dva po sobě jdoucí uvozovky označují doslovnou uvozovku. Správně se to rozpozná i tehdy, když tyto dva bajty patří do různých datových bloků. `Scanner::text` přeskočí jeden bajt za eskapovacím znakem.

`feed` přijímá pouze dosud neskenerovanou část. Vrácená délka se počítá od počátku aktuálního řezu a zahrnuje koncový nový řádek. Po dosažení hranice se stav automaticky zresetuje a zbývající řez lze předat dále. Návrat `None` znamená, že je aktuální blok spotřebován; po zachování stavu se předá další blok. Při zavržení aktuálního záznamu zavolejte `reset`.

`split` přímo vypůjčí záznamy z kompletního bufferu a zachová koncové řádky i poslední úsek bez nového řádku. Rozděluje pouze hranice. Zda se na konci vstupu akceptují neuzavřené uvozovky a jak se hlásí chyby v polích, rozhoduje nadřazený parser.
