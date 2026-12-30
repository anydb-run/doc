# Wildcard-matching op byte-niveau

Past direct toe op elke willekeurige byte-string, inclusief nul bytes en ongeldige UTF-8, zonder tekendecodering. Geschikt voor sleutelfiltratie, hostregels en `LIKE`-checks in SQL. De matching beslaat de volledige invoer en er wordt gedurende het hele proces geen geheugen toegewezen.

## Wildcards op byte-niveau

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` is hoofdlettergevoelig. `*` matcht elke lengte, `?` matcht één byte. `[a-z]` en `[z-a]` vertegenwoordigen hetzelfde bereik; een inleidende `^` ontkent de verzameling. Een backslash escape-t de volgende byte; een ontbrekende rechter vierkante haak wordt letterlijk gematcht.

## SQL LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % matcht een willekeurig aantal tekens, terwijl _ één teken matcht in plaats van één byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Alleen Engelse letters worden in hoofd-/kleinelettervorm samengevoegd.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' zet het daaropvolgende procentteken om in een letterlijk teken.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Het patroon mag niet eindigen met een escape-teken.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: hoofdlettergevoelig, gebruikt standaard een backslash als escape-teken.
- `like_match_ci`: niet hoofdlettergevoelig voor Engelse letters, gebruikt standaard een backslash als escape-teken.
- `like_match_with`: maakt een aangepast escape-teken mogelijk; geef `None` om escaping uit te schakelen, of gebruik `Fold::Ascii` om Engelse letters in hoofd-/kleinelettervorm samen te voegen.

`_` telt op basis van Unicode-codepunten: één Chinees teken of emoji telt als één `_`. Escape-evaluatie gaat vooraf aan wildcard-evaluatie, zodat `ESCAPE '%'` een letterlijk procentteken kan matchen. Voor volledige Unicode-samenvoeging van hoofd- en kleine letters moet u eerst beide kanten naar kleine letters omzetten en vervolgens `like_match` gebruiken.

## Afwegingen

`LIKE` onthoudt alleen de terugkeerpositie van het laatste `%` en de terugkeer gaat alleen voorwaarts. Bij een vast patroon groeit de benodigde tijd lineair met de lengte van de tekst; in het slechtste geval overschrijdt deze niet de lengte van de tekst vermenigvuldigd met de lengte van het patroon. Inleidende letterlijke tekens worden in één keer vergeleken met een slice; aaneengesloten letterlijke tekens na `%` die hoofdlettergevoelig zijn, worden in één keer gelokaliseerd met een tekenszoekopdracht.

Wildcards op byte-niveau onthouden eveneens alleen de positie van de laatste variabele-lengte-wildcard, maar bij terugkeer kunnen de achtervoegsels van het patroon herhaaldelijk worden vergeleken; lange patronen en herhaalde invoer verhogen de benodigde tijd.

Beide methoden zijn gericht op korte patronen en korte teksten. Wanneer hetzelfde patroon herhaaldelijk op een zeer lange tekst moet worden toegepast, dient u in plaats daarvan een omgekeerde index of een vooraf gecompileerde reguliere expressie te gebruiken.
