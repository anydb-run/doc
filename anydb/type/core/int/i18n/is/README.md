# anydb_int

Fast breidda heiltölukjarni sem deilt er milli anydb-hreyflis.

Fjallar um `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` og `u128`. Allar aðgerðir eru skoðaðar: ofurflæði, deiling með núlli og ógild bitaskipti skila hvor um sig mismunandi villu.

Vafra-egðarnöfn eru nefnd eftir bitabreidd; `Int16` stendur fyrir 16 bíta táknaða heiltölu. Í SQL-málskúrum eru `int2`, `int4` og `int8` nefndar eftir bytefjölda, í mótsögn við bitabreiddarnefninguna í þessum eininga — þann mun skal hafa í huga við þverlagsmiðun.

Engar ytri keyrslutíma-áætlanir; safnað með `#![no_std]`. Tíundaskipan notar stækibúðir, útgangsmarkmið ákveðið af köllum.

## Notkun

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Skilar None við ofurflæði; try_* varðveitir tiltekna villumöguleika.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Tvíundakóðun/afkóðun notar fasta breidd með stóra endanum fyrst.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Tíundartexti gefinn út með Display, endurnýtir stækibúðir að grunni.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Skilyrðatíðkaðar reikniaðgerðir, bitaaðgerðir, skipta-aðgerðir og texta/tvíundakóðun/afkóðun sem deilt er milli allra tíu breidda.
- `checked_*`: Skilar `None` við ofurflæði eða deilingu með núlli, í samræmi við hegðun staðalbókasafnsins.
- `try_*`: Sama, draga, margfalda, deila og hlutfall skila `ExtIntError` og greina á milli `OutOfRange` og `DivisionByZero`.
- `parse_text`: Tíundalestra, styður valfrjáls tákna; ótáknar tegndir hata mínusmerki, ASCII-þök á upphalli og loingi eru úrskilaðir.
- `ExtIntError`: `InvalidInput` (illframliður texti), `OutOfRange` (fram yfir mörk), `DivisionByZero` (deiling með núlli), `InvalidShift` (ógild skipti) og `BufferTooSmall` (markbúðir of litlar).
- `encode_be` / `decode_be`: Fasta breidd stóra-endi bytekóðun/afkóðun; skilar villu við lengdarómun.
- `encode_memcmp` / `decode_memcmp`: Röðunarvönduð stóra-endi kóðun, endurnýtanleg fyrir vísunarslyngju og svipað.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Þverbreitt breyting; skilar `OutOfRange` við ofurflæði.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: ákveðnar gerðir.
