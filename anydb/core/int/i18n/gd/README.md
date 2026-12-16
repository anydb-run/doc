# anydb_int

Cridhe shlàn-àireamhach le farsaingeachd stèidhichte a cho-roinneas einnsean anydb.

Còmhdaichidh e `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, agus `u128`. Thathar a' sgrùdadh gach obrachadh: ma thachras sàrachadh, roinn le neoni, no gluasad mì-dhligheach, thèid mearachd eadar-dhealaichte a thoirt air ais.

Tha ainmean nan seòrsaichean-còmhdaich a' leantainn farsaingeachd nam bits; 's e slàn-àireamh shoidhnichte 16-bit a th' ann an `Int16`. Ann an diaileactan SQL, canar `int2`, `int4`, agus `int8` riutha a rèir àireamh nan bait, rud a tha eadar-dhealaichte bho chleachdadh farsaingeachd nam bits san mhodail seo—cuimhnich air an eadar-dhealachadh nuair a bhios tu a' mapadh thar nan sreathan.

Gun eisimeileachdan taobh a-muigh aig àm ruith; air a thogail le `#![no_std]`. Cleachdaidh foirmleachadh deicheach buifear stac, agus taghaidh an neach-chumhachaidh an t-àite-tasgaidh airson an toraidh.

## Cleachdadh

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Ma thachras sàrachadh, thèid None a thoirt air ais; cumaidh try_* air adhart leis an adhbhar sònraichte.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Cleachdaidh eòlasachadh/deas-eòlasachadh binreach big-endian le farsaingeachd stèidhichte.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Thèid teacsa deicheach a chur a-mach tro Display, agus cleachdaidh e buifear stac fon chùl.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: àireamhachadh sgrùdaichte, obrachaidhean bit, gluasadan, agus eòlasachadh/deas-eòlasachadh teacsa/binreach a cho-roinneas na deich farsaingeachdan uile.
- `checked_*`: ma thachras sàrachadh no roinn le neoni, thèid `None` a thoirt air ais, a rèir a' leabharlainn àbhaisteach.
- `try_*`: airson suim, foigheann, iomadachadh, roinn, agus iarmad, thèid `ExtIntError` a thoirt air ais, a' sgaradh `OutOfRange` bho `DivisionByZero`.
- `parse_text`: deas-ghnàthachadh deicheach le comharra roghnach; cha ghabh seòrsaichean gun chomharra ri comharra lùb, agus thèid spàs falamh ASCII aig toiseach no deireadh a leigeil seachad.
- `ExtIntError`: `InvalidInput` (teacsa neo-riaghailteach), `OutOfRange` (a-mach à raon), `DivisionByZero`, `InvalidShift`, agus `BufferTooSmall` (buifear tasgaidh ro bheag).
- `encode_be` / `decode_be`: eòlasachadh/deas-eòlasachadh bait big-endian le farsaingeachd stèidhichte; ma tha an fhad mì-chofhlareach, thèid mearachd a thoirt air ais.
- `encode_memcmp` / `decode_memcmp`: eòlasachadh big-endian a chumas an t-òrdugh, a ghabhas ath-chleachdadh airson iuchraichean clàraich agus cùisean coltach ris.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: tionndaidhean eadar farsaingeachdan; ma tha an luach a-mach à raon, thèid `OutOfRange` a thoirt air ais.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: seòrsaichean sònraichte.
