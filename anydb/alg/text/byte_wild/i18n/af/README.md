# Byt-wildcard-ooreenkoms

Pas direk enige bytestring toe, insluitend nul-bytes en ongeldige UTF-8, sonder karaktersonthouding. Geskik vir sleutelfiltrering, gasheerreëls en SQL se `LIKE`-beoordeling. Die ooreenkoms dek die hele invoer en verseur geen geheue nie.

## Byt-wildcards

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` is hooflettergevoelig. `*` pas enige lengte toe; `?` pas een byte toe. `[a-z]` en `[z-a]` verteenwoordig dieselfde reeks; `^` aan die begin ontkoppel die versameling. ’n Terugskuif ontsluit die volgende byte; ’n oop vierkante haak sonder sluitende haak word letterlik getref.

## SQL se LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % pas enige aantal karakters toe; _ pas een karakter toe, nie een byte nie.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Vou slegs Engelse letters se hoofletters en kleinletters saam.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' omskep die persentasieteken wat direk daarop volg in ’n letterlike teken.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Die patroon mag nie met ’n ontsluiter eindig nie.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: hooflettergevoelig; gebruik standaard ’n terugskuif as ontsluiter.
- `like_match_ci`: nie hooflettergevoelig vir Engelse letters nie; gebruik standaard ’n terugskuif as ontsluiter.
- `like_match_with`: pas die ontsluiter aan; gee `None` om ontsluiting af te skakel; gebruik `Fold::Ascii` om Engelse letters saam te vou.

`_` tel volgens Unicode-kodepunte: een Chinese karakter of een emoji tel as een `_`. Ontsluiting word voor wildcards beoordeel, sodat `ESCAPE '%'` die letterlike persentasieteken kan tref. Vir volledige Unicode-hoofletter- en kleinlettersaamvouing, omskep eers albei kante na kleinletters en gebruik dan `like_match`.

## Afwegings

`LIKE` behou slegs die terugvoerposisie van die laaste `%`; terugvoer beweeg net vorentoe. By ’n vas patroon neem die verwerkingstyd lineêr met die tekslengte toe; in die ergste geval oorskry dit nie die tekslengte keer die patroonlengte nie. Letterlike beginstukke word een keer met ’n snitvergelyking getref; aaneenlopende hooflettergevoelige letterlike dele ná `%` word een keer met ’n karaktersoektog gelokaliseer.

Byt-wildcards onthou ook slegs die posisie van die laaste wildcard met veranderlike lengte, maar terugvoer kan die patroon se agterdeel herhaaldelik vergelyk; lang patrone en herhaalde invoer verhoog die verwerkingstyd.

Albei is vir kort patrone en kort teks bedoel. As dieselfde patroon herhaaldelik oor baie lang teks toegepas moet word, moet ’n omgekeerde indeks of ’n vooraf gekompileerde reguliere uitdrukking eerder gebruik word.
