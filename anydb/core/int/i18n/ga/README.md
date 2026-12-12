# anydb_int

Croí slánuimhreacha leathanais seasta a roinntear ag an inneall anydb.

Clúdaíonn sé `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` agus `u128`. Tá seiceáil ar gach oibríocht: tugtar earráid shoiléir ar ais do sháinn, do roinnt le nialas agus do shéimh mhídhleathach ar leith.

Ainmnítear na cineálacha bratúir de réir a leathain bhits; is uimhir shínithe 16 bhits é `Int16`. Ainmnítear `int2`, `int4` agus `int8` sna canúintí SQL de réir líon na mbait, rud atá éagsúil ó ainmniú leathain bhits an mhodúil seo; tabhair aire don difríocht ag mapáil idir leibhéil.

Níl aon spleáchas seachtrach ag an rún; úsáidtear `#![no_std]`. Úsáidtear bufer stacaí le haghaidh formáidiú deiciméil, agus is é an t-úsáideoir a chinneann an sprioc aschuir.

## Úsáid

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Tugtar None ar ais i gcás rósháinne; coinníonn try_* an chúis shonrach.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Déantar códú agus díchódú déagach mar leathanas seasta mór-bhata.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Aschuirtear an téacs deiciméil trí Display; athúsáidtear bufer stacaí ag an leibhéal íochtarach.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Comhéadan

- `ExtInt`: oibríochtaí seiceála, oibríochtaí bits, gluaiseachtaí agus códú/díchódú téacs agus déagach a roinntear idir na deich leathanas.
- `checked_*`: tugtar `None` ar ais i gcás rósháinne nó roinnte le nialas, ag teacht leis an leabharlann chaighdeánach.
- `try_*`: tugtar `ExtIntError` ar ais ó shuimiú, díothú, iolrú, roinnt agus fotheng; déantar idirdhealú idir `OutOfRange` agus `DivisionByZero`.
- `parse_text`: déanann sé anailís uimhreach deiciméil, agus tacaíonn sé le comhartha plús nó lúide roghnach; diúltóidh cineálacha gan shíneadh do chomhartha lúide, agus déanfar spásanna bán ASCII ag an tús agus ag an deireadh a neamhaird.
- `ExtIntError`: `InvalidInput` (téacs mídhleathach), `OutOfRange` (asraon), `DivisionByZero`, `InvalidShift` agus `BufferTooSmall` (bufer neamhdhóthanach).
- `encode_be` / `decode_be`: códú agus díchódú bait mór-bhata leathanais seasta; tugtar earráid ar ais mura n-oireann an fad.
- `encode_memcmp` / `decode_memcmp`: códú mór-bhata a choinníonn an t-ord, d'athúsáid i gcásanna eile mar eochracha innéacs.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: tiontuithe idir leathain éagsúla; tugtar `OutOfRange` ar ais i gcás asraon.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: na cineálacha sonracha.
