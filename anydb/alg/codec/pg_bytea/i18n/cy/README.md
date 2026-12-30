# Codio a dde-codio testun ar gyfer meysydd binaraidd

Darllen testun hexsaidegaidd ac echfynnu hen-ffurf meysydd binaraidd PostgreSQL. Mewn mewnbwn arferol, tynnir y ddarn wreiddiol yn uniongyrchol; mewn mewnbwn wedi'i echfynnu, ailddefnyddir cwpan y galw. Gellir anfon y baidiau gwreiddiol yn uniongyrchol wrth gyflwyno gwerth protocol binaraidd.

## Defnydd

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

Mae `write` yn ychwanegu testun hexsaidegaidd mewn llythrennau isel â rhagflaenydd `\x` at y cwpan presennol. Mae `encode` yn dychwelyn llinell newydd. Pan nad oes angen rhagflaenydd, defnyddiwch `write_hex` neu `encode_hex`. Defnyddiwch `append_hex` i ychwanegu rhifau hexsaidegaidd heb ragflaenydd at llinell bresennol.

Mae `decode` yn derbyn rhagflaenydd `\x` neu `\X`, yn gofyn bod pob bait yn cyfateb i ddau ddigid hexsaidegaidd olynol, heb neilltuo gwareidd-dra. Pan nad oes rhagflaenydd, mae dwy flash yn golygu un flash, a dim ond rhwng `\000` a `\377` y gellir defnyddio echfynnu tridigwyddol. Ar gamgymeriad, clirir y cynnwys dros dro yn cadw'r gallu.

Defnyddiwch `decode_owned` pan fo angen cadw'r canlyniad yn annibynnol. Defnyddiwch `decode_hex` i drin rhifau hexsaidegaidd heb ragflaenydd ar wahân. Gallai meini a ffeiliau mewnforio fod wedi trin echfynnu allanol yn barod; dyleai'r galw bennaf bennu pa haen godi y mae'r maes ynddi'n gyntaf.

Wrth allbynnu testun hexsaidegaidd heb ragflaenydd i ffeil neu derminal, mae `write_hex_to` yn codio mewn darnau ar y stac, gan ysgrifennu hyd at 512 bait bob tro, ac os bydd ysgrifennu'n methu, dychwylir ar unwaith. Os yw'r dadansoddiad dim ond yn derbyn echfynnu un neu ddau ddigid hexsaidegaidd, defnyddiwch `hex_digit` i ddarllen un cymeriad, mai neu falf yn dderbyniol.
