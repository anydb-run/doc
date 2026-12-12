# anydb_int

Cridhe slàn-àireamhach leud-suidhichte a tha coitcheann do na h-einnseanan anydb.

A' còmhdach `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Tha sgrùdadh air gach obrachadh: ma thachras sàrachadh, roinnadh le neoni no gluasad mì-laghail, thèid mearachd shoilleir a thoirt air ais gu sònraichte.

Tha ainmean nan seòrsaichean pasgain air an cur a rèir leud-bhìot: is e àireamh chomharraichte 16-bit a th' ann an `Int16`. Ann an dioleactan SQL, tha `int2`, `int4` agus `int8` air an ainmeachadh a rèir àireamh bhait, eadar-dhealaichte bho ainmeachadh leud-bhìot a' mhodail seo; thoir aire don eadar-dhealachadh nuair a thathar a' mapadh thar nan sreathan.

Chan eil eisimeileachd sam bith ruith-ùine bhon taobh a-muigh ann; thathar a' cleachdadh `#![no_std]`. Tha cruthachadh deicimail a' cleachdadh bhufair stac, agus bidh an neach-gairm a' dearbhadh an t-slighe-taice.

## Cleachdadh

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ma thachras sàrachadh, thèid None a thoirt air ais; cumaidh try_* an t-adhbhar sònraichte ann.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Tha an còdachadh is an dì-chòdachadh dàrna-chiùil a' leantainn mòr-endian leud-suidhichte.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Thèid teacsa deicimail a chur a-mach tro Display, agus thathar a' re-cleachdadh a' bhufair stac.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Eadar-aghaidh

- `ExtInt`: obrachaidhean sgrùdaichte, obrachaidhean bìot, gluasadan, còdachadh is dì-chòdachadh teacsa is dàrna-chiùil a tha coitcheann do na deich leudan.
- `checked_*`: ma thachras sàrachadh no roinnadh le neoni, thèid `None` a thoirt air ais, mar a tha e anns an leabharlann àbhaisteach.
- `try_*`: thèid `ExtIntError` a thoirt air ais airson cur-ris, toirt-air falbh, iomadachadh, roinnadh is modhulo, a' sgaradh `OutOfRange` bho `DivisionByZero`.
- `parse_text`: mìneachadh deicimail, a' gabhail ri comharra roghnach; cha ghabh seòrsaichean gun chomharra ri comharra àicheil, agus thèid spàs-falamh ASCII aig an toiseach is aig an deireadh a leigeil seachad.
- `ExtIntError`: `InvalidInput` (teacsa mì-laghail), `OutOfRange` (a-muigh air an raon), `DivisionByZero`, `InvalidShift` is `BufferTooSmall` (bufair a-mhàin ro bheag).
- `encode_be` / `decode_be`: còdachadh is dì-chòdachadh bait mòr-endian leud-suidhichte; ma tha an fad mì-chòrdail, thèid mearachd a thoirt air ais.
- `encode_memcmp` / `decode_memcmp`: còdachadh mòr-endian a chumas an t-òrdugh, airson re-cleachdadh ann an suidheachaidhean leithid iuchraichean clàr-innse.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: tionndadh eadar leudan; ma tha e a-muigh air an raon, thèid `OutOfRange` a thoirt air ais.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: na seòrsaichean sònraichte.
