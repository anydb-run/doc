# anydb_int

ቋሚ ስፋት ሙሉ ቁጥር ግንብ፣ በ anydb ምክያ ይጋራል።

`i8`፣ `u8`፣ `i16`፣ `u16`፣ `i32`፣ `u32`፣ `i64`፣ `u64`፣ `i128` እና `u128`ን ይሸፍናል። ሁሉም ስሌቶች የተፈተሹ ናቸው፦ ምልዠት፣ በሴሮ ዘሮ መካፈል እና ውጥረታ ፍሳሽ ለእያንዳንዱ የተለየ ስህተት ይመልሳሉ።

የመከፋፈያ ዓይነት ስማት በቢት ስፋት ይከተላሉ፤ `Int16` 16-ቢት ጋሻ ሙሉ ቁጥር ነው። በ SQL ዘንግ ልሳት፣ `int2`፣ `int4` እና `int8` በባይት ቁጥር ይሰየማሉ፣ ይህም ከዚህ ሞጁለ የቢት-ስፋት ስያሚ የተለያየ ነው—ከተለያዩ ደረጃዎች በላይ በመገናኘት ጊዜ ይህን ልዩነት ያስቡ።

ውጫዊ ምርጥ-ጊዜ ዝምድናዎች የሉም፤ በ `#![no_std]` የተገነባ ነው። የአስርዬ ማስተካካያ ስታክ ቤፈር ይጠቀማል፣ ውጤት መድረሻ በሚጥላ ይምረጣል።

## አጠቃቀም

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // ምልዠት None ይመልሳል፤ try_* የተወሰነ ምክንያት ያቀጥላል።
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // ዳይናሪ ገባት/ከተው ቋሚ-ስፋት ቢግ-ኢንዲያን ይጠቀማል።
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // የአስርዬ ጽሕፈት በ Display በኩል ይሰጣል፣ በታች ስታክ ቤፈር ይደጋገማል።
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`፦ የተፈተሻ ስሌት፣ የቢት-ደረጃ ስሌቶች፣ ፍሳሽ እና በሁሉም አሥር ስፋቶች የተጋራ ጽሕፈት/ዳይናሪ ገባት/ከተው።
- `checked_*`፦ በምልዠት ወይም በሴሮ ዘሮ መካፈል ጊዜ `None` ይመልሳል፣ ይህም ከመደበኛ ቤተ መጻሕፍት ጋር ስር ይስማማል።
- `try_*`፦ መድመጥ፣ ማጠቃለል፣ ማባዛት፣ መካፈል እና ሌሚ `ExtIntError` ይመልሳሉ፣ `OutOfRange` ከ `DivisionByZero` የሚለያዩበት።
- `parse_text`፦ አማራጭ ምልክት ያለው የአስርዬ ማጣሻ፤ ያለ-ግንዣ ዓይነቶች ነላይ ምልክትን ይግድ፣ ፊት/መጨረሻ የ ASCII ባዶ ቦታ ይዘገዳል።
- `ExtIntError`፦ `InvalidInput` (የተበላሸ ጽሕፈት)፣ `OutOfRange` (ከዶሮ ጫፍ ውጭ)፣ `DivisionByZero`፣ `InvalidShift`፣ እና `BufferTooSmall` (መድረሻ ቤፈር በጣም ትንሽ)።
- `encode_be` / `decode_be`፦ ቋሚ-ስፋት ቢግ-ኢንዲያን ባይት ገባት/ከተው፤ የቁመት ልዩነት ስህተት ይመልሳል።
- `encode_memcmp` / `decode_memcmp`፦ ቅድመ-ትኩሳት የሚጠብቅ ቢግ-ኢንዲያን ገባት፣ ለፍለጋ ቁልፍ እና ተመሳሳይ አጠቃቀም ጉዳዮች ይጠቀማል።
- `to_i128` / `to_u128` / `from_i128` / `from_u128`፦ ከተለያዩ ስፋቶች ቀላቅ ለውጦች፤ ከዶሮ ጫፍ ውጭ `OutOfRange` ይመልሳል።
- `Int8`፣ `Uint8`፣ `Int16`፣ `Uint16`፣ `Int32`፣ `Uint32`፣ `Int64`፣ `Uint64`፣ `Int128`፣ `Uint128`፦ ግልጽ (concrete) ዓይነቶች።
