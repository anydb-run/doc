# fsst_str

FSST ଷ୍ଟାଟିକ୍ ସିମ୍ବଲ୍ ଟେବୁଲ୍ ଆଲଗୋରିଦମ୍‌ ଉପରେ ଆଧାରିତ ଛୋଟ ଷ୍ଟ୍ରିଙ୍ଗ୍ କମ୍ପ୍ରେସନ୍ ଲାଇବ୍ରାରି, ଯାହା ଏକକ ସ୍ୱାଧୀନ ଡିକମ୍ପ୍ରେସନ୍ ଏବଂ ଷ୍ଟାଣ୍ଡାର୍ଡ ଲାଇବ୍ରାରି ବିହୀନ ପରିବେଶକୁ ସମର୍ଥନ କରେ।

URL, ଫାଇଲ୍ ପାଥ୍, ଟେନାଣ୍ଟ କୀ ଏବଂ ଲଗ୍ ଫିଲ୍ଡ ଭଳି ଅଧିକ ପୁନରାବୃତ୍ତି ଥିବା ଛୋଟ ଟେକ୍ସ୍ଟ ପାଇଁ ଉପଯୁକ୍ତ।

[fearless_simd](https://crates.io/crates/fearless_simd) ସାହାଯ୍ୟରେ ଏସ୍କେପ୍ ବାଇଟ୍‌ଗୁଡ଼ିକୁ ସ୍କାନ୍ କରି, ଏସ୍କେପ୍ ବିହୀନ ଡାଟା ବ୍ଲକ୍‌ଗୁଡ଼ିକ ଉପରେ ବ୍ରାଞ୍ଚ୍-ରହିତ ସିମ୍ବଲ୍ କପି ପାଥ୍ ଅନୁସରଣ କରେ।

${ ./bench.md }

## ବୈଶିଷ୍ଟ୍ୟ

- ଏକକ ଛୋଟ ଷ୍ଟ୍ରିଙ୍ଗ୍‌କୁ ଯାଦୃଚ୍ଛିକ ଭାବେ ଡିକମ୍ପ୍ରେସ୍ କରିପାରେ, ସମଗ୍ର ଡାଟା ବ୍ଲକ୍ ଡିକମ୍ପ୍ରେସ୍ କରିବା ଆବଶ୍ୟକ ନୁହେଁ
- ଷ୍ଟାଟିକ୍ ସିମ୍ବଲ୍ ଟେବୁଲ୍‌କୁ ଏକାଧିକ ପର୍ଯ୍ୟାୟରେ ଇଟରେଟିଭ୍ ଭାବେ ଟ୍ରେନ୍ କରେ ଏବଂ ଲାଭ ଆଧାରରେ ଉଚ୍ଚ-ଆବୃତ୍ତିର ଛୋଟ ଷ୍ଟ୍ରିଙ୍ଗ୍‌ଗୁଡ଼ିକୁ ଚୟନ କରେ
- ନିର୍ଦ୍ଧାରିତ ଓ ସଂକୁଚିତ ସିମ୍ବଲ୍ ଟେବୁଲ୍ ସିରିଆଲାଇଜେସନ୍ ସହିତ କଠୋର ଫର୍ମାଟ୍ ଯାଞ୍ଚ; କ୍ଷତିଗ୍ରସ୍ତ ଇନ୍‌ପୁଟ୍‌ରେ କ୍ରାଶ୍ ଘଟାଇବା ପରିବର୍ତ୍ତେ ତ୍ରୁଟି ଫେରାଏ
- ଏସ୍କେପ୍ ସ୍କାନିଂ ପାଇଁ ପୋର୍ଟେବଲ୍ ଓ ସୁରକ୍ଷିତ SIMD ବ୍ୟବହାର କରେ; ଡିଫଲ୍ଟରେ ରନ୍‌ଟାଇମ୍ ଇନ୍‌ଷ୍ଟ୍ରକ୍ସନ୍ ସେଟ୍ ଚିହ୍ନଟ ସକ୍ରିୟ ଥାଏ, ଡିଫଲ୍ଟ ବୈଶିଷ୍ଟ୍ୟ ବନ୍ଦ କଲେ ଷ୍ଟାଣ୍ଡାର୍ଡ ଲାଇବ୍ରାରି ବିହୀନ ପରିବେଶରେ ବ୍ୟବହାର କରିହେବ
- ଶୂନ୍ୟ ଅସୁରକ୍ଷିତ କୋଡ୍, ଶୂନ୍ୟ ଅତିରିକ୍ତ ରନ୍‌ଟାଇମ୍ ନିର୍ଭରତା

## ବ୍ୟବହାର ପ୍ରଦର୍ଶନ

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

  // ନମୁନାଗୁଡ଼ିକୁ ନେଇ ଷ୍ଟାଟିକ୍ ସିମ୍ବଲ୍ ଟେବୁଲ୍‌କୁ ଟ୍ରେନ୍ କରନ୍ତୁ
  let compressor = Compressor::train(&sample_li);
  // ସିମ୍ବଲ୍ ଟେବୁଲ୍‌କୁ ସିରିଆଲାଇଜ୍ କରନ୍ତୁ ଏବଂ ଡିସିରିଆଲାଇଜେସନ୍‌ର କଠୋର ଯାଞ୍ଚ କରନ୍ତୁ
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // କମ୍ପ୍ରେସନ୍ ଓ ଡିକମ୍ପ୍ରେସନ୍ ପାଇଁ ଆଉଟ୍‌ପୁଟ୍ ବଫର୍‌କୁ ପୁନଃବ୍ୟବହାର କରନ୍ତୁ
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

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### Compressor

- `train`: ନମୁନା ସ୍ଲାଇସ୍ ଗ୍ରହଣ କରି ଏକାଧିକ ପର୍ଯ୍ୟାୟର ଇଟରେଟିଭ୍ ଟ୍ରେନିଂ କରେ ଏବଂ କମ୍ପ୍ରେସର୍ ଗଠନ କରେ
- `compress`: ଆଉଟ୍‌ପୁଟ୍ ବଫର୍‌କୁ ଖାଲି କରି କମ୍ପ୍ରେସ୍‌ଡ ବାଇଟ୍ ଷ୍ଟ୍ରିମ୍ ଲେଖେ, ଯାହା ଲୁପ୍‌ରେ ପୁନଃବ୍ୟବହାରକୁ ସୁବିଧାଜନକ କରେ
- `compress_vec`: କମ୍ପ୍ରେସ୍ କରି ନୂଆ ଆଲୋଚିତ ବାଇଟ୍ ଆରେ ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରେ
- `decompressor`: ସମାନ ସିମ୍ବଲ୍ ଟେବୁଲ୍ ସେୟାର୍ କରୁଥିବା ସ୍ୱାଧୀନ ଡିକମ୍ପ୍ରେସର୍ ସୃଷ୍ଟି କରେ
- `symbol_count`: ବର୍ତ୍ତମାନ ସିମ୍ବଲ୍ ଟେବୁଲ୍‌ରେ ସାମିଲ୍ ସିମ୍ବଲ୍‌ର ସଂଖ୍ୟା ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରେ

### Decompressor

- `to_bytes`: ସିମ୍ବଲ୍ ଟେବୁଲ୍‌କୁ ନିର୍ଦ୍ଧାରିତ ବାଇଟ୍ ଅନୁକ୍ରମରେ ଏକ୍ସପୋର୍ଟ କରେ
- `from_bytes`: ମ୍ୟାଜିକ୍ ନମ୍ବର, ଭର୍ସନ୍, ଲମ୍ବ ଏବଂ ପେଲୋଡ୍ ସୀମା ଯାଞ୍ଚ କରି ସିମ୍ବଲ୍ ଟେବୁଲ୍ ଲୋଡ୍ କରେ
- `decompress`: ଆଉଟ୍‌ପୁଟ୍ ବଫର୍‌କୁ ଖାଲି କରି ଏକକ ସ୍ୱାଧୀନ ଡିକମ୍ପ୍ରେସନ୍ କରେ
- `decompress_vec`: ଡିକମ୍ପ୍ରେସ୍ କରି ନୂଆ ଆଲୋଚିତ ବାଇଟ୍ ଆରେ ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରେ
- `symbol_count`: ବର୍ତ୍ତମାନ ସିମ୍ବଲ୍ ଟେବୁଲ୍‌ରେ ସାମିଲ୍ ସିମ୍ବଲ୍‌ର ସଂଖ୍ୟା ପ୍ରତ୍ୟାବର୍ତ୍ତନ କରେ

### Error

- `InvalidFormat`: ମ୍ୟାଜିକ୍ ନମ୍ବର, ଭର୍ସନ୍ କିମ୍ବା ଶେଷ ବାଇଟ୍‌ର ଲେଆଉଟ୍ ଅବୈଧ
- `Truncated`: ଟେବୁଲ୍ ମେଟାଡାଟା, ଟେବୁଲ୍ ପେଲୋଡ୍ କିମ୍ବା ଏସ୍କେପ୍ ବାଇଟ୍ ଷ୍ଟ୍ରିମ୍ ଟ୍ରଙ୍କେଟ୍ ହୋଇଛି
- `InvalidSymbolCode`: କମ୍ପ୍ରେସ୍‌ଡ ଷ୍ଟ୍ରିମ୍ ବର୍ତ୍ତମାନ ସିମ୍ବଲ୍ ଟେବୁଲ୍‌ର ପରିସର ବାହାରେ ଥିବା ଏନ୍‌କୋଡିଂକୁ ସନ୍ଦର୍ଭ କରେ
- `InvalidTable`: ସିରିଆଲାଇଜ୍ କରାଯାଇଥିବା ସିମ୍ବଲ୍ ଟେବୁଲ୍ ଅବୈଧ ସିମ୍ବଲ୍ ଲମ୍ବ ଘୋଷଣା କରେ
