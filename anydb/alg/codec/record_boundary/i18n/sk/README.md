# Hľadánie hraníc záznamov cez bloky

Vyhľadáva celé záznamy v ľubovoľne sekcionovanom toku bajtov. Skener udržiava stav začiatku poľa, citovania a escapovania, neskladá vstup a nealokuje pamäť. Vhodné na čítanie oddelovaného textu blok po bloku alebo na posielsťovanie zakódovaných záznamov riadok po riadku.

## Použitie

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

`Scanner::csv` v poradí prijíma oddeľovač, úvodzovky a znak escapovania. Citovanie sa aktivuje len úvodzovkou na začiatku poľa. Ak sa úvodzovka zhoduje so znakom escapovania, dva po sebe nasledujúce úvodzovky vyjadrujú doslovnú úvodzovku. Správne rozhodnutie sa vykoná aj vtedy, keď tieto dva bajty patria do rôznych dátových blokov. `Scanner::text` preskočí jeden bajt po značke escapovania.

`feed` prijíma len časť, ktorá ešte nebola skenovaná. Vrátená dĺžka sa počíta od začiatku aktuálneho úseku a zahŕňa ukončujúci prelom riadka. Pri detekcii hranice sa stav automaticky reštartuje a zvyšný úsek sa dá ďalej odovzdávať. Návratová hodnota `None` znamená, že aktuálny blok sa vyčerpal; po zachovaní stavu sa odovzdá ďalší blok. Pre zrieknutie sa aktuálneho záznamu sa volá `reset`.

`split` priamo požičiava záznamy z úplného buffera, zachová koncové znaky riadkov aj poslednú časť bez prelomu riadka. Iba rozdeľuje hranice. Či sa na konci vstupu akceptujú neuzavreté úvodzovky a ako sa hlásia chyby polí, určuje vrchný analyzátor.
