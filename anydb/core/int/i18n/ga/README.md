# anydb_int

An croí slánuimhreacha le leithead fosaithe a roinntear ag an inneall anydb.

Cumhdaíonn sé `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` agus `u128`. Déantar gach oibríocht a sheiceáil: returnaíonn rósháruithe, roinnadh le nialas agus gluaiseacht neamhbhailí botúin éagsúla.

Tugtar ainmneacha ar na cineálacha pacáistithe de réir leithead na mbití; seasann `Int16` do shlánuimhir shínithe 16 bhít. I dtréithcheantair SQL, tugtar ainmneacha ar `int2`, `int4` agus `int8` de réir líon na mbeart, rud atá éagsúil le córas ainmniúcháin na mbití sa mhodúl seo — tabhair faoi deara an difríocht seo agus tú ag déanamh mapálta idir leibhéil.

Gan spleáchais sheachtracha ag an am rite; tógadh é le `#![no_std]`. Úsáidtear bufer stacaí le haghaidh formáidiú deiciméil, agus socraíonn an ghlaoiteoir an sprioc aschuir.

## Úsáid

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Returnaíonn None nuair a tharlaíonn rósháruithe; coinníonn try_* an chúis bhunaidh leis an botún.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Úsáidtear formáid mhór-endian le leithead fosaithe le haghaidh códú/díchódú déthaobhach.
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

## API

- `ExtInt`: oibríochtaí aritméiteacha seiceáilte, oibríochtaí bití, gluaiseachtaí, agus códú/díchódú téacs/déthaobhach a roinntear idir na deich leithead ar fad.
- `checked_*`: returnaíonn `None` nuair a tharlaíonn rósháruithe nó roinnadh le nialas, ag teacht le hiompar na stábla caighdeánaí.
- `try_*`: returnaíonn suimiú, díothú, iolrú, roinnadh agus modúlóireacht `ExtIntError`, agus déantar idirdhealú idir `OutOfRange` agus `DivisionByZero`.
- `parse_text`: anailís deiciméil a thacaíonn le comhartha roghnach; diúltóidh cineálacha gan shíneadh do chomhartha diúltach, agus déanfar spásanna bán ASCII ag an tús agus ag an deireadh a neamhaird.
- `ExtIntError`: `InvalidInput` (téacs mífhormáidithe), `OutOfRange` (asraon), `DivisionByZero` (roinnadh le nialas), `InvalidShift` (gluaiseacht neamhbhailí) agus `BufferTooSmall` (bufer sprioc róbheag).
- `encode_be` / `decode_be`: códú/díchódú beart mór-endian le leithead fosaithe; returnaítear botún mura n-oireann na fadanna.
- `encode_memcmp` / `decode_memcmp`: códú mór-endian a choinníonn an t-ord, agus is féidir é a athúsáid le haghaidh eochairí innéacsaithe agus cásanna comhchosúla.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: tiontaí idir leitheadanna; returnaítear `OutOfRange` nuair a tharlaíonn rósháruithe.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: cineálacha concréite.
