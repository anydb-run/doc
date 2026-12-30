# anydb_int

anydb motorrek partekatutako zabalera finkoko zenbaki osoko nukleoa.

`i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` eta `u128` hartzen ditu barne. Eragiketa guztiak egiaztatuta daude: gaindizaketa, zeroz zatitzea eta desplazamendu baliogabeak akats desberdinak itzultzen dituzte.

Ontzi-moten izenak bit-zabaleraren arabera izendatzen dira; `Int16`-k 16 biteko zenbaki osoko sinaduna adierazten du. SQL dialektoetan, `int2`, `int4` eta `int8` byte kopuruaren arabera izendatzen dira, eta ez moduluko bit-zabaleraren arabera — geruza arteko mapaketan, alde hori kontuan hartu behar da.

Ez du kanpoko exekuzio-denborako mendekotasunik; `#![no_std]` erabiliz konpilatzen da. Hamarretako formatuak pilako bufer bat erabiltzen du, eta irteera-helburua deitzaileak zehazten du.

## Erabilera

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Gaindizaketa gertatuz gero, `None` itzultzen du; `try_*`-k akatsaren zergatia zehatza gordetzen du.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Kodetze/deskodetze binarioak zabalera finkoko handi-endiar formatua erabiltzen du.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Testu hamarretakoa `Display` bidez ateratzen da, eta oinarrian pilako bufer berrerabiltzen du.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: hamar zabalera guztiek partekatutako aritmetika egiaztatua, bit-operazioak, desplazamenduak eta testu-/binario-kodetzea eta -deskodetzea.
- `checked_*`: gaindizaketa edo zeroz zatitzea gertatuz gero, `None` itzultzen du, liburutegi estandarraren portaeraren arabera.
- `try_*`: gehikuntzak, kenketek, biderkadurek, zatiketak eta moduluek `ExtIntError` itzultzen dute, eta `OutOfRange` eta `DivisionByZero` bereizten dituzte.
- `parse_text`: hamarretako analisia, zeinu aukeragarria onartzen duena; mota sinadunek zeinu negatiboa baztertzen dute, eta hasierako eta amaierako ASCII zuriak baztertu egiten dira.
- `ExtIntError`: `InvalidInput` (testuaren formatu okerra), `OutOfRange` (mugatik kanpo), `DivisionByZero` (zeroz zatitzea), `InvalidShift` (desplazamendu baliogabea) eta `BufferTooSmall` (helburuko bufer txikiegia).
- `encode_be` / `decode_be`: zabalera finkoko byteen kodetze/deskodetze handi-endiarra; luzerak bat ez badatoz, akatsa itzultzen dute.
- `encode_memcmp` / `decode_memcmp`: ordena mantendutako kodetze handi-endiarra; giltza-indizeetarako eta antzeko egoeretarako berrerabil daiteke.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: zabalera arteko bihurketak; mugatik kanpo badago, `OutOfRange` itzultzen du.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: mota konkretuak.
