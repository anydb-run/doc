# anydb_int

Cridhe slàn-àireamhan le leud seasmhach, air a roinneadh leis an innleag anydb.

'S e `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` agus `u128` a tha air an còmhdach. Thèid gach obrachadh a sgrùdadh: thèid mearachd eadar-dhealaichte a thilleadh airson barrachd, roinn le neoni, agus gluasad neo-dhligheach.

Tha ainmean nan seòrsaichean-ghlasair air an ainmeachadh a rèir leud nam bit; tha `Int16` a' ciallachadh slàn-àireamh chomharraichte 16-bit. Ann an diaileactan SQL, tha `int2`, `int4` agus `int8` air an ainmeachadh a rèir àireamh nan bait, a tha eadar-dhealaichte bhon dòigh anns a bheil am modail seo a' cleachdadh leud nam bit—bu chòir dhut aire a thoirt don eadar-dhealachadh seo nuair a thèid mapaichean a dhèanamh thar nan sreathan.

Chan eil eisimeileachd sam bith aige air àrainneachd-ruith a-muigh; thèid a thogail le `#![no_std]`. Cleachdaidh foirmleachadh deicheach buffer stac, agus bidh an neach-gairm a' dearbhadh an t-amaid toraidh.

## Cleachdadh

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Nuair a bheir e barrachd, thèid `None` a thilleadh; cumaidh `try_*` air an t-adhbhar sònraichte air a' mhearachd.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Cleachdaidh còdachadh/de-chòdachadh dàrnaich cruth mòr-endian le leud seasmhach.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Thèid teacsa deicheach a thoirt a-mach tro `Display`, a' cleachdadh an aon bhuffer stac aig an ìre ìosal.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: obrachaidhean aritmeetach le sgrùdadh, obrachaidhean bit, gluasadan, agus còdachadh/de-chòdachadh teacsa/dàrnaich, air an roinneadh leis na deich leudan uile.
- `checked_*`: nuair a bheir e barrachd no roinn le neoni, thèid `None` a thilleadh, co-ionann ri giùlan a' leabharlann àbhaistich.
- `try_*`: airson cur-ris, toirt air falbh, iomadachadh, roinn agus modulo, thèid `ExtIntError` a thilleadh, le diofar eadar `OutOfRange` agus `DivisionByZero`.
- `parse_text`: mìneachadh deicheach, a' gabhail ri comharra roghnach; dhiùlaidh seòrsaichean gun chomharra comharra àicheil, agus thèid falamhachd ASCII aig an toiseach agus aig an deireadh a leigeil seachad.
- `ExtIntError`: `InvalidInput` (teacsa le foirm mhì-làidir), `OutOfRange` (a-muigh air an raon), `DivisionByZero` (roinn le neoni), `InvalidShift` (gluasad neo-dhligheach) agus `BufferTooSmall` (bufer an t-amaid ro bheag).
- `encode_be` / `decode_be`: còdachadh/de-chòdachadh bait mòr-endian le leud seasmhach; thèid mearachd a thilleadh mura h-eil an fhad a' freagairt.
- `encode_memcmp` / `decode_memcmp`: còdachadh mòr-endian a chumas an t-òrdugh, a ghabhas ath-chleachdadh airson iuchraichean clàraich agus suidheachaidhean coltach ris.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: tionndaidhean eadar leudan; nuair a bheir e a-muigh air an raon, thèid `OutOfRange` a thilleadh.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: seòrsaichean sònraichte.
