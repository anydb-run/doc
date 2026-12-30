# Përputhja me shenjat e përgjithshme të byte-ve

Përputh drejtpërdrejt çdo varg byte-ësh, përfshirë zero byte dhe UTF-8 të pavlefshëm, pa nevojë për dekodimin e karaktereve. E përshtatshme për filtrimin e çelësave, rregullat e hostit dhe gjykimet `LIKE` në SQL. Përputhja mbulon të gjithë hyrjen dhe nuk ndan memorie gjatë gjithë procesit.

## Shenjat e përgjithshme të byte-ve

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` është i ndjeshëm ndaj madhësisë së shkronjave. `*` përputhet me çdo gjatësi, `?` përputhet me një byte. `[a-z]` dhe `[z-a]` shprehin të njëjtin interval; `^` në fillim e anashkalon bashkësinë. Përkrenja i shenjëzon byte-in pasues. Një kllapë e majtë pa mbyllje përputhet si karakter i zakonshëm.

## LIKE në SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % përputhet me çdo numër karakteresh, _ përputhet me një karakter dhe jo me një byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Vetëm shkronjat angleze i konvertohen midis madhësisë së shkronjave.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' e kthen shenjën e përqindjes që e ndjek në një karakter të zakonshëm.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Modeli nuk mund të përfundojë me një karakter shenjëzues.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: i ndjeshëm ndaj madhësisë së shkronjave; si parazgjedhje përdor përkrenjen për shenjëzimin.
- `like_match_ci`: i pavarur nga madhësia e shkronjave angleze; si parazgjedhje përdor përkrenjen për shenjëzimin.
- `like_match_with`: karakter i personalizuar i shenjëzimit; kalimi i `None` e çaktivizon shenjëzimin, `Fold::Ascii` i konverton shkronjat angleze midis madhësisë.

`_` numërohet sipas pikave Unicode; një karakter kinez ose një emoji zë nga një `_`. Kontrolli i shenjëzimit kryhet përpara shenjave të përgjithshme, prandaj `ESCAPE '%'` mund të përputhet me shenjën e zakonshme të përqindjes. Për konvertimin e plotë të madhësisë së shkronjave Unicode, shndërro fillimisht të dyja anët në shkronja të vogla dhe pastaj përdor `like_match`.

## Kompromiset

`LIKE` ruan vetëm pozicionin e kthimit për `%`-in e fundit; kthimi prapa zhvillohet vetëm në drejtimin e përparimtar. Kur modeli është i pandryshueshëm, koha e nevojshme rritet linearisht me gjatësinë e tekstit dhe, në rastin më të keq, nuk e tepron gjatësinë e tekstit të shumëzuar me gjatësinë e modelit. Pjesa hyrëse e përbërë nga karaktere të zakonshme krahasohet një herë me anë të prerjes; vargjet e vazhdueshme të karaktereve të zakonshme pas `%`, të ndjeshme

Shenjat e përgjithshme të byte-ave gjithashtu regjistrojnë vetëm pozicionin e shenjës së fundit të përgjithshme me gjatësi të ndryshueshme, por kthimi prapa mund të përsërisë krahasimin e prapashtesës së modelit; modelet e gjata dhe hyrjet e përsëritura e rrisin kohën e konsumuar.

Të dyja janë të orientuara për modele dhe tekste të shkurtra. Kur i njëjti model duhet të përshtatet përsëritur mbi një tekst shumë të gjatë, duhet përdorur një indeks i përmbysur ose një shprehje e rregullt e parakompiluar.
