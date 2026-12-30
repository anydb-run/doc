# Hevpeyvîna wildcardên byteyan

Rastî her rêzebyteyekê hevpêk dike, di nav de sifir byte û UTF-8-ê nebaş, bêyî vekodkirina karakteran. Ji bo parzûnkirina mifteyan, qaîdeyên hostê û kontrolên `LIKE` yên SQLê guncaw e. Hevpeyvîn tevahiya têketinê digire; di tevahiya pêvajoyê de bîranînê veqetîne nake.

## Wildcardên byteyan

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` tîpên biçûk û mezin cuda dike. `*` her dirêjahiyê hevpêk dike, `?` yek byte hevpêk dike. `[a-z]` û `[z-a]` heman navberê nîşan didin; `^` ya destpêkê komê berevajî dike. Backslash byteya piştre veqetîne; paranteza çepê ya bêqefil bi awayê resen hevpêk dike.

## LIKE ya SQLê

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % her hejmara karakteran hevpêk dike, _ yek karakter hevpêk dike, ne yek byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Tenê mezin û biçûkbûna tîpên îngilîzî yekdike.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' nîşana sedî ya rastî paş dibe nîşana resen.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Şêwe nikare bi tîpa veqetîner biqede.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: tîpên biçûk û mezin cuda dike, bi awayê standard bi backslash veqetîner dike.
- `like_match_ci`: mezin û biçûkbûna tîpên îngilîzî cuda nake, bi awayê standard bi backslash veqetîner dike.
- `like_match_with`: tîpa veqetîner a xweser diyar dike; `None` veguherîne da ku veqetandinê bigire, bi `Fold::Ascii` tîpên îngilîzî yekdike.

`_` li gorî koda Unicodeyê tê jimartin; her tîpeke çînî an emojiyek yek `_` digire. Kontrola veqetandinê berî wildcardan tê kirin, ji ber vê yekê `ESCAPE '%'` dikare nîşana sedî ya resen hevpêk bike. Ji bo yekkirina temam a mezin û biçûkbûna Unicodeyê, pêşî her du aliyan biçûk bikin, paşê `like_match` bi kar bînin.

## Hilbijartin

`LIKE` tenê cihê vegerê yê `%` ya dawî diparêze; veger tenê ber bi paş ve diçe. Dema şêwe sabît be, dema pêvajoyê bi dirêjahiya metnê re xêzî zêde dibe; di rewşa herî xirab de ji berheva dirêjahiya metnê û dirêjahiya şêweyê zêdetir nabe. Pêşgotinên resen bi yek berawirdkirina parçeyê tên kontrolkirin; piştî `%`, rêzgotinên resen ên ku tîpên biçûk û mezin cuda dikin bi yek lêgerîna karakteran tên dîtin.

Wildcardên byteyan jî tenê cihê wildcarda dawî ya dirêjahî-guhêrbar tomar dikin, lê veger dikare dawîya şêweyê gelek caran berawird bike; şêweyên dirêj û têketinên dubare dema pêvajoyê zêde dikin.

Her du jî ji bo şêweyên kurt û metnên kurt hatine çêkirin. Heke heman şêwe divê gelek caran li ser metneke pir dirêj were hevpêkirin, divê cihê wê indeksa berevajî an jî regexên pêş-derxistî bên bikaranîn.
