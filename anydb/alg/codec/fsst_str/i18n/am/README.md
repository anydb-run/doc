# fsst_str

በFSST የስታቲክ ምልክት ሰንጠረዥ አልጎሪዝም ላይ የተመሠረተ የአጭር ጽሑፍ ማጠቃለያ ላይብረሪ፣ የአንድን ጽሑፍ በተናጠል ማጥለልን እና የመደበኛ ላይብረሪ የሌለባትን አካባቢ ይደግፋል።

ለURL፣ ለፋይል መንገዶች፣ ለተካኪ ቁልፎች እና ለብዙ ጊዜ የሚደጋገሙ የመዝገብ ሜዳዎች ያሉ አጭር ጽሑፎች ተስማሚ ነው።

[fearless_simd](https://crates.io/crates/fearless_simd)ን በመጠቀም የተጠለፉ ባይቶችን ይመረምራል፤ የተጠለፈ ውሃዳ የሌላቸውን ውሃዳዎች ላይ ጊዘ ያልባውን የምልክት ኮፒ መንገድ ይከተላል።

${ ./bench.md }

## ባህሪያት

- የአንድ አጭር ጽሑፍ በዘፈቀደ ማጥለል፣ መላውን ውሃዳ ማጥለል አያስፈልግም
- ስታቲክ ምልክት ሰንጠረዡን በብዙ ዙሮች ማሰልጠን፣ በጥቅም መሠረት ብዙ ጊዜ የሚታዩ አጭር ጽሑፎችን መምረጥ
- የተወሰነና ጠባብ የምልክት ሰንጠረዥ ሰርያላይዜሽን እና ጥብቅ የቅርጽ ማረጋገጫ፤ የተበላሸ ግብዓት ስህተትን ይመልሳል ደግሞ መፈንጠት አያስከትል
- የተጠለፈ ምርመራ ተሸካሚ እና ደህና SIMDን ይጠቀማል፤ በነባሪ የሥራ ጊዜ የመመሪያ ስብስብ ማዳሰስ ይከፈታል፣ የነባሪ ባህሪን ሲዘግሩ ደግሞ የመደበኛ ላይብረሪ የሌለበት አካባቢ ውስጥ ሊጠቀሙበት ይችላሉ
- ደህና ያልሆነ ኮድ የለም፣ ተጨማሪ የሥራ ጊዜ ጥገኝነቶችም የለም

## የአጠቃቀም ምሳሌ

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // ከናሙናዎች ስታቲክ ምልክት ሰንጠረዥን ማሰልጠን
  let compressor = Compressor::train(&sample_li);
  // ምልክት ሰንጠረዡን ሰርያላይዝ ማድረግ እና ዲሰርያላይዜሽኑን በጥብቅ ማረጋገጥ
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // ለማጠቃለያና ለማጥለል የውጤት ቡፈሩን እንደገና መጠቀም
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## የመገናኛ ማብራሪያ

### Compressor

- `train`：ናሙና ስሌሶችን ተቀብሎ በብዙ ዙሮች ማሰልጠን አድርጎ የማጠቃለያ መሣሪያውን ይገንባል
- `compress`：የውጤት ቡፈሩን ካጸዳ በኋላ የተጠቃለሉ ባይቶችን ያጻፋል፤ ይህም ደጋግሞ እንዲጠቀሙበት ያስችላል
- `compress_vec`：ማጠቃለያ አድርጎ አዲስ የተመደበ የባይቶች ስብስብ ይመልሳል
- `decompressor`：በአንድ ምልክት ሰንጠረዥ የሚካፈሉ ነጻ የማጥለያ መሣሪያዎችን ያመንጫል
- `symbol_count`：በአሁኑ ምልክት ሰንጠረዥ ውስጥ የተካተቱትን የምልክት ብዛት ይመልሳል

### Decompressor

- `to_bytes`：ምልክት ሰንጠረዡን ወደ የተወሰነ የባይቶች ቅደም ተከተል ያውጣል
- `from_bytes`：ማግክ ቁጥርን፣ ስሪትን፣ ርዝመትን እና የተጭነት ዳርቻን ካረጋገጠ በኋላ ምልክት ሰንጠረዡን ያጫናል
- `decompress`：የውጤት ቡፈሩን ካጸዳ በኋላ የአንድን ጽሑፍ በተናጠል ያጥላል
- `decompress_vec`：ማጥለያ አድርጎ አዲስ የተመደበ የባይቶች ስብስብ ይመልሳል
- `symbol_count`：በአሁኑ ምልክት ሰንጠረዥ ውስጥ የተካተቱትን የምልክት ብዛት ይመልሳል

### Error

- `InvalidFormat`：ማግክ ቁጥር፣ ስሪት ወይም የመጨረሻ ባይቶች አቀማመጥ ሕጋዊ አይደለም
- `Truncated`：የሰንጠረዡ መታወቂያ መረጃ፣ የሰንጠረዡ ተጭነት ወይም የተጠለፈ የባይቶች ፍሰት ተቋርጧል
- `InvalidSymbolCode`：የተጠቃለለው ፍሰት ከአሁኑ ምልክት ሰንጠረዥ ወሰን ውጭ ያለ ኮድ ይጠቅሳል
- `InvalidTable`：የተሰርያላይዝ የተደረገው ምልክት ሰንጠረዥ ሕገወጥ የምልክት ርዝመትን ይገልጻል
