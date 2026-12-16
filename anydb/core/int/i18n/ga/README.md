# anydb_int

Crú intigeara fad-sheasta a roinntear idir inneall anydb.

Cuimsíonn sé `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, agus `u128`. Déantar gach oibríocht a sheiceáil: tugann rósháinn, roinnt le nialas, agus gluaiseachtaí neamhbhailí earráid shonrach ar ais, gach ceann acu.

Leanann ainmneacha na gcineálacha mbréige le fad na mbit; is intigear comharthaite 16-bit é `Int16`. I dtaidil SQL, ainmnítear `int2`, `int4`, agus `int8` de réir líon na mbeart, rud atá difriúil ó ainmniúchán fad-bit an mhoduíl seo—cuimhnigh ar an difríocht nuair a bhíonn tú ag mapáil idir ciseálacha.

Níl aon spleáchas seachtrach ag an am rith ann; tógtha le `#![no_std]`. Úsáideann formáidiú deiciméil buiféar staca, agus roghnaíonn an glaoiteoir an spionnais aschuir.

## Úsáid

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Tugann rósháinn None ar ais; coinníonn try_* an chúis shonrach.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Úsáideann códú/díchódú bitheach fad-seasta mór-deiridh.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Eisítear téacs deiciméil trí Display, agus athúsáidtear buiféar staca faoina bhun.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: arithmeac seiceáilte, oibríochtaí bitéise, gluaiseachtaí, agus códú/díchódú téacs/bithe a roinntear ar fud na ndé bhfad go léir.
- `checked_*`: tugann `None` ar ais i gcás rósháinne nó roinnte le nialas, de réir na leabhair chaighdeánaí.
- `try_*`: tugann suimiú, díothú, iolrú, roinnt, agus fadhb `ExtIntError` ar ais, agus déantar idirdhealú idir `OutOfRange` agus `DivisionByZero`.
- `parse_text`: parsáil deiciméil le comhartha roghnach; diúltóidh cineálacha neamhcomharthaite comhartha mionais, agus déantar neamhaird de spásanna bán ASCII tosaigh/dheiridh.
- `ExtIntError`: `InvalidInput` (téacs míshraithe), `OutOfRange` (as raon), `DivisionByZero`, `InvalidShift`, agus `BufferTooSmall` (buiféar spionnais ró-bheag).
- `encode_be` / `decode_be`: códú/díchódú beart mór-deiridh fad-seasta; tugtar earráid ar ais má bhíonn míthompostáil fad ann.
- `encode_memcmp` / `decode_memcmp`: códú mór-deiridh a choinníonn ord, in-athúsáid do eochracha innéacs agus cásanna comhchosúla.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: aistrithe idir fhadanna; má bhíonn luach as raon, tugtar `OutOfRange` ar ais.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: cineálacha concréite.
