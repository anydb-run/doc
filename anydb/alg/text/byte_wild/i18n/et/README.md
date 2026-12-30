# Baitide globi-maski sobitamine

Sobitab otse mis tahes baitide jada, sealhulgas null baiti ja kehtetuid UTF-8-seeriaid, ilma märgist dekodeerimata. Sobib võtmete filtreerimiseks, hostireegliteks ja SQL-i `LIKE` otsusteks. Sobitamine hõlmab kogu sisendit ega eralda kogu käigus mälu.

## Baitide globi-maskid

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` eristab suurt ja väikest tähte. `*` sobitab mis tahes pikkusega jada, `?` aga ühe baiti. `[a-z]` ja `[z-a]` tähistavad sama vahemikku; alguses olev `^` pöörab hulga komplementiks. Pöördslaas teeb järgmise baiti erimärgiks; sulgemata vasak kandiline sulg sobitatakse sõna otseses mõttes.

## SQL-i LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % sobitab mis tahes arvu märke, `_` aga ühte märki, mitte ühte baiti.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Kollitatakse ainult ingliskeelsete tähtede suurt ja väikest tähte.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' muudab sellele järgneva protsendimärgi sõna otseses mõttes märgiks.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Muster ei tohi lõppeda erimärgiga.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: eristab suurt ja väikest tähte; vaikimisi erimärgina pöördslaas.
- `like_match_ci`: ei erista ingliskeelsete tähtede suurt ja väikest tähte; vaikimisi erimärgina pöördslaas.
- `like_match_with`: kohandatud erimärk; `None` keelab erimärgid, `Fold::Ascii` kollitab ingliskeelsed tähed.

`_` loeb Unicode'i koodipunkte; üks hiina märk või üks emotikon moodustab ühe `_`. Erimärgi tuvastamine toimub enne maskisobitamist, mistõttu `ESCAPE '%'` suudab sobitada sõna otseses mõttes protsendimärgi. Täieliku Unicode'i suurtähtede kollitamiseks tuleb mõlemad pooled esmalt teisendada väikesteks tähtedeks ja seejärel kasutada `like_match`.

## Kompromissid

`LIKE` jätab alles ainult viimase `%` tagasiminekukoha; tagasiminek liigub ainult edasi. Fikseeritud mustri puhul kasvab tööaeg lineaarselt teksti pikkusega ning halvim juhul ei ületa teksti pikkust korrutatuna mustri pikkusega. Alguses olevad sõna otseses mõttes osad võrreldakse ühe lõikeoperatsiooniga; `%` järgnevad suurt ja väikest tähte eristavad järjestikused osad leitakse ühe märgiotsinguga.

Baitide globi-maskid salvestavad samuti ainult viimase muutliku pikkusega maski positsiooni, kuid tagasiminek võib sundida mustri lõpposa korduvalt võrdlema, mis pikendab tööaega pika mustri või korduva sisendi korral.

Mõlemad lahendused on mõeldud lühikeste mustrite ja lühikese teksti jaoks. Kui sama mustrit tuleb väga pika teksti peal korduvalt sobitada, tuleks kasutada invertindeksit või eelkompileeritud regulaaravaldist.
