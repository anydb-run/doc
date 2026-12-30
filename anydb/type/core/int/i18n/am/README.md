# anydb_int

በanydb ኢንጂን የሚካፈል ቋሚ ስፋት ያለው የሙሉ ቁጥር ኮር።

`i8`፣ `u8`፣ `i16`፣ `u16`፣ `i32`፣ `u32`፣ `i64`፣ `u64`፣ `i128` እና `u128` ይሸፍናሉ። ሁሉም ሥራዎች ተቆጣጠረዋል፤ መፈልስ፣ ዜሮ ላይ ማክፈፈግ እና የማይረዳ ሽፋ እያንዳንዱ የተለየ ስህተት ይመልሳል።

የመጋጠሚያ ዓይነቶች ስያሚቸው በቢት ስፋት ይሰየማሉ፤ `Int16` 16 ቢት የመልክታ ኢንቲጀርን ይወክላል። በ SQL ፊዳላት ውስጥ `int2`፣ `int4` እና `int8` በባይት ቁጥር ይሰየማሉ፤ ይህ ከዚህ ኮፎድ ቢት-ስፋት ስም-መስጠት ዘዴ ጋር ይተገበራል። ከደረጃ ደረጃ ገደብ ሲገጠጥ ይህን ልዩነት መመኘት ይገባል።

የግድ ሁለት ጫነ የለም፤ በ `#![no_std]` ተገንባቷል። የዴሲማል ምልክት ምጽሐፍ የኮላ ባፍረሪ ይጠቀማል፤ ውጤት ግብ በሚሰጥኩ ይወሰናል።

## አጠቃቀም

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // መፈልስ በሆነ ወቅት `None` ይመልሳል፤ `try_*` የተወሰነውን የስህተት ምክንያት ይጠብቃል።
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // የባይነሪ ኮዲንግ/ዲኮዲንግ ቋሚ-ስፋት ትልቅ-ሴንያ ቅርጽ ይጠቀማል።
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // የዴሲማል ጽሑፍ በ `Display` ይቀርባል፣ የኮላ ባፍረሪ በታች ይወዳዳራል።
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`፦ ሁሉም አሥራ ስፋቶች የሚጋባቸው በመቆጣጠሪያ ሕዘባዊ ሥራ፣ የቢት ሥራ፣ የሽፋ ሥራ እና ጽሑፍ/ባይነሪ ኮዲንግ ከዲኮዲንግ።
- `checked_*`፦ መፈልስ ወይም ዜሮ ላይ ማክፈፈግ በሆነ ወቅት `None` ይመልሳል፣ ከመደብ ገንዳ ተፈጥሯዊ አመጣጥ ጋር ተመሳሳይ ነው።
- `try_*`፦ ማከል፣ መቀነስ፣ ማባዛት፣ ማካፈል እና መተንፈጁ (modulo) `ExtIntError` ይመልሳሉ፤ `OutOfRange` ከ `DivisionByZero` ጋር ይለያያሉ።
- `parse_text`፦ የዴሲማል ማብራሪያ፣ የመረጭ ምልክት ይቀበላል፤ ከመልክት ያለ (unsigned) ዓይነቶች አሉታዊ ምልክት ይገድባሉ፣ በመጀመሪያ እና በመጨረሻ ላይ ያለ ASCII ባዶ ቦታ ይተማላል።
- `ExtIntError`፦ `InvalidInput` (የተሳሳተ ጽሑፍ)፣ `OutOfRange` (ከወሰን ውጪ)፣ `DivisionByZero` (ዜሮ ላይ ማክፈፈግ)፣ `InvalidShift` (የማይረዳ ሽፋ) እና `BufferTooSmall` (ግብ ባፍረሪ ትንሽ ነው)።
- `encode_be` / `decode_be`፦ ቋሚ-ስፋት ትልቅ-ሴንያ ባይት ኮዲንግ/ዲኮዲንግ፤ ርዝመት ሲዛመድ ስህተት ይመልሳል።
- `encode_memcmp` / `decode_memcmp`፦ ቅደም-ቅዳሜን የሚጠብቅ ትልቅ-ሴንያ ኮዲንግ፣ ለፍትሽ ቁልፎች እና ተመሳሳይ ሁኔታዎች ይወዳዳራል።
- `to_i128` / `to_u128` / `from_i128` / `from_u128`፦ ከስፋት ወደ ስፋት ማቀናጁ፤ ከወሰን ውጪ ሲሆን `OutOfRange` ይመልሳል።
- `Int8`፣ `Uint8`፣ `Int16`፣ `Uint16`፣ `Int32`፣ `Uint32`፣ `Int64`፣ `Uint64`፣ `Int128`፣ `Uint128`፦ ግልጽ (concrete) ዓይነቶች።
