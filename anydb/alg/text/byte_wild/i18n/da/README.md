# Matchning med byte-wildcards

Matcher direkte enhver byte-sekvens, herunder nul bytes og ugyldig UTF-8, uden at der kræves tegnkodningsdekodning. Velegnet til nøglefiltrering, værtregler og SQL's `LIKE`-bedømmelser. Matchningen dækker hele indtastningen og tildeleger ingen hukommelse undervejs.

## Byte-wildcards

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` er skiftstølsfølsom. `*` matcher en vilkårlig længde, mens `?` matcher én byte. `[a-z]` og `[z-a]` angiver samme interval, og et indledende `^` negerer mængden. En backslash eskapere den følgende byte; en ublukket venstre kramme matcher bogstavligt.

## SQL's LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % matcher ethvert antal tegn, mens _ matcher ét tegn i stedet for én byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Kun engelske bogstavers skiftstil foldes.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' eskapere det efterfølgende procenttegn, så det matcher som et bogstavligt tegn.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Mønstret må ikke slutte med et eskapetegn.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Skiftstølsfølsom, bruger som standard backslash til escaping.
- `like_match_ci`: Ikke skiftstølsfølsom for engelske bogstaver, bruger som standard backslash til escaping.
- `like_match_with`: Brugerdefineret eskapetegn. Overfør `None` for at deaktivere escaping, eller brug `Fold::Ascii` til at folde engelske bogstaver.

`_` tæller efter Unicode-kodepunkter: ét kinesisk tegn eller én emoji optager ét `_`. Escaping vurderes før wildcards, så `ESCAPE '%'` kan matche et bogstavligt procenttegn. Kræves fuld Unicode-folding af skiftstil, skal begge sider først konverteres til små bogstaver, hvorefter `like_match` anvendes.

## Afvejninger

`LIKE` gemmer kun tilbageslagspositionen for det sidste `%`, og tilbageslaget fremskridter kun bagud. Når mønstret er fast, vokser køretiden lineært med tekstens længde og overstiger i værste fald ikke tekstlængden gange mønstrets længde. Indledende bogstavelige dele sammenlignes med ét slicesammenligningskald, mens sammenhængende skiftstølsfølsomme bogstavelige dele efter `%` lokaliseres med én tegnsøgning.

Byte-wildcards registrerer ligeledes kun positionen for det sidste wildcard med variabel længde, men tilbageslaget kan medføre gentagne sammenligninger af mønstrets suffix. Lange mønstre og gentagne indtastninger øger køretiden.

Bege metoder er beregnet til korte mønstre og kort tekst. Skal det samme mønster matches gentagne gange i meget lang tekst, bør man i stedet anvende en omvendt indeks eller et forkompileret regulært udtryk.
