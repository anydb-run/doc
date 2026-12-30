# Cyfateb gwyliau baitiau

Mae'n cyfateb unrhyw ddilyniant baitiau yn uniongyrchol, gan gynnwys baitiau sero a UTF-8 annilys, heb orfod dadgodi nodiannau. Addas ar gyfer hidlo allweddi, rheolau gwesteiwr a chymhariaethau `LIKE` mewn SQL. Mae'r cyfateb yn cwmpasu'r holl fewnbwn ac nid yw'n neilltuo cof ar hyd y broses.

## Gwyliau baitiau

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

Mae `glob_match` yn wahaniaethu rhwng mai a bach. Mae `*` yn cyfateb i hyd unrhyw un, ac mae `?` yn cyfateb i un bait. Mae `[a-z]` a `[z-a]` yn dynodi'r un ystod, ac mae `^` ar ddechrau'r set yn ei gwrthdroi. Mae'r llinell waelod yn trosglwyddo'r bait nesaf, ac cyfatebir llachrych chwith heb ei gau fel llythrennau llythrennol.

## LIKE mewn SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // Mae % yn cyfateb i unrhyw nifer o nodiannau, tra bod _ yn cyfateb i un nodiann, nid un bait.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Dim ond llythrennau Saesneg y caiff eu cyfuno ar gyfer mai/bach.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // Mae ESCAPE '%' yn trosglwyddo'r symbol y cant sy'n dilyn yn syth i werth llythrennol.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Ni all y patrwm ddod i ben â nod trosglwyddo.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: yn wahaniaethu rhwng mai a bach, yn defnyddio'r llinell waelod i drosglwyddo yn ddiofyn.
- `like_match_ci`: heb wahaniaethu rhwng mai a bach o lythrennau Saesneg, yn defnyddio'r llinell waelod i drosglwyddo yn ddiofyn.
- `like_match_with`: yn caniatáu nod trosglwyddo addasol; pasio `None` i ddatgymru trosglwyddo, a defnyddio `Fold::Ascii` i gyfuno llythrennau Saesneg.

Mae `_` yn cyfrif yn ôl pwyntiau cod Unicode, gyda phob nod Tsieineaidd neu emoji yn cymryd un `_`. Gwneir y prawf trosglwyddo cyn y gwyliau, felly gall `ESCAPE '%'` gyfateb i'r symbol y cant ei hun fel llythrennau. Pan fo angen cyfuno mai a bach Unicode yn llawn, trowsgwch y ddau ben i lai yn gyntaf, yna defnyddiwch `like_match`.

## Dewisiadau

Mae `LIKE` yn cadw dim ond safle cefnodiad y `%` olaf, ac mae'r cefnodiad yn symud ymlaen yn unig. Pan fydd y patrwm yn sefydlog, mae'r amser yn cynyddu'n llinol â hyd y testun, ac yn y sefyllfa waethaf ni fydd yn fwy na hyd y testun wedi'i luosi â hyd y patrwm. Defnyddir cymhariaeth torri unwaith ar gyfer y llythrennau llythrennol ar y dechrau, ac ar gyfer llythrennau llythrennol cydlynol ar ôl `%` sy'n gwahaniaethu rhwng mai a bach, defnyddir chwiliad nod unwaith i'w leoli.

Mae gwyliau baitiau hefyd yn cofio dim ond safle'r gwyliau hyd amrywiol olaf, ond gall y cefnodiad ailadrodd cymhariaeth o ôl-ran y patrwm, gan gynyddu amser pan fydd y patrwm yn hir neu'r mewnbwn yn ailadroddol.

Mae'r ddau wedi'u hanelu at batrymau byrion a thestunau byrion. Os oes angen cyfateb yr un patrwm droeon dros destun hir, dylid defnyddio mynegai gwrthdro neu fynegai rheolaidd wedi'i gyfansodio ymlaen llaw yn lle hynny.
