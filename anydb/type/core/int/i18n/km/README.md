# anydb_int

ផ្នែកស្នូលចំនួនគត់ទទឹងថេរ ដែល anydb engine ចែករំវែង។

រួមបញ្ចូល `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` និង `u128`។ ការប្រើប្រាស់ទាំងអស់ត្រូវបានពិនិត្យ៖ overflow, ចែកដោយសូន្យ និង invalid shift ឈ្មោះនីមួយៗត្រឡប់ error ផ្សេងគ្នា។

ឈ្មោះប្រភេទ wrapper ត្រូវបានដាក់ឈ្មោះតាមទទឹង bit៖ `Int16` គឺជា signed 16-bit integer។ ក្នុង SQL dialect ឯ `int2`, `int4` និង `int8` ត្រូវបានដាក់ឈ្មោះតាមចំនួន byte ខុសពីរបៀបដាក់ឈ្មោះទទឹង bit របស់ module នេះ—ពេល mapping ឆ្លង layer គួរកត់សម្គាល់ពីភាពខុសគ្នានេះ។

គ្មាន dependency external runtime៖ កសាងដោយ `#![no_std]`។ ការ format decimal ប្រើ stack buffer ហើយ output target ត្រូវបានកំណត់ដោយ caller។

## របៀបប្រើ

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // ពេល overflow ត្រឡប់ None៖ try_* រក្សាហេតុផល error ជាក់លាក់។
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // ការ encode/decode binary ប្រើទម្រង់ big-endian ទទឹងថេរ។
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // អក្សរសរសេរ decimal ត្រូវបាន output តាមរយៈ Display ហើយ layer ខាងក្រោម reuse stack buffer។
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`៖ ការគណនា arithmetic ដែលពិនិត្យ វិធីសាស្ត្រ bitwise ការ shift និង encoding/decoding អក្សរ/binary ដែលប្រើរួមគ្នារបស់ទទឹងទាំង 10 ប្រភេទ។
- `checked_*`៖ ពេល overflow ឬ ចែកដោយសូន្យ ត្រឡប់ `None` ដូច conduct របស់ std library។
- `try_*`៖ addition, subtraction, multiplication, division និង modulo ត្រឡប់ `ExtIntError` ហើយបែងចែក `OutOfRange` ពី `DivisionByZero`។
- `parse_text`៖ ការ parse decimal គាំទ្រសញ្ញា tùy option៖ unsigned type ដាក់ negative ហើយ ASCII whitespace នៅដើម និងបញ្ចប់ ត្រូវបាន ignore។
- `ExtIntError`៖ `InvalidInput` (អក្សរខុស format), `OutOfRange` (ចេញពី range), `DivisionByZero` (ចែកដោយសូន្យ), `InvalidShift` (invalid shift) និង `BufferTooSmall` (target buffer តូចពេក)។
- `encode_be` / `decode_be`៖ ការ encode/decode byte big-endian ទទឹងថេរ៖ ពេល length មិន match ត្រឡប់ error។
- `encode_memcmp` / `decode_memcmp`៖ ការ encode big-endian ដែលរក្សា order អាច reuse សម្រាប់ index key និងករណីស្រដៀងគ្នា។
- `to_i128` / `to_u128` / `from_i128` / `from_u128`៖ ការ convert ឆ្លង width៖ ពេលចេញពី range ត្រឡប់ `OutOfRange`។
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: ប្រភេទជាក់លាក់។
