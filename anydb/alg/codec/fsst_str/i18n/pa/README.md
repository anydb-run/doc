# fsst_str

FSST ਸਥਿਰ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਐਲਗੋਰਿਦਮ ’ਤੇ ਆਧਾਰਿਤ ਛੋਟੀਆਂ ਸਟਰਿੰਗਾਂ ਦੀ ਕੰਪ੍ਰੈਸ਼ਨ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ ਇੱਕਲੀ ਸੁਤੰਤਰ ਡੀਕੰਪ੍ਰੈਸ਼ਨ ਅਤੇ ਬਿਨਾਂ ਮਿਆਰੀ ਲਾਇਬ੍ਰੇਰੀ ਵਾਲੇ ਵਾਤਾਵਰਣ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦੀ ਹੈ।

URL, ਫ਼ਾਈਲ ਪਾਥ, ਟੈਨੈਂਟ ਕੁੰਜੀਆਂ ਅਤੇ ਲੌਗ ਫ਼ੀਲਡਾਂ ਵਰਗੇ ਉੱਚ ਦੁਹਰਾਅ ਵਾਲੇ ਛੋਟੇ ਟੈਕਸਟ ਲਈ ਢੁਕਵੀਂ।

[fearless_simd](https://crates.io/crates/fearless_simd) ਦੀ ਵਰਤੋਂ ਨਾਲ ਐਸਕੇਪ ਬਾਈਟਾਂ ਸਕੈਨ ਕਰਦੀ ਹੈ, ਅਤੇ ਬਿਨਾਂ ਐਸਕੇਪ ਵਾਲੇ ਡਾਟਾ ਬਲਾਕਾਂ ’ਤੇ ਬਿਨਾਂ ਬ੍ਰਾਂਚ ਵਾਲਾ ਸੰਕੇਤ-ਕਾਪੀ ਪਥ ਅਪਣਾਉਂਦੀ ਹੈ।

${ ./bench.md }

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਇੱਕਲੀ ਛੋਟੀ ਸਟਰਿੰਗ ਨੂੰ ਬੇਤਰਤੀਬ ਢੰਗ ਨਾਲ ਡੀਕੰਪ੍ਰੈਸ ਕਰੋ, ਪੂਰੇ ਡਾਟਾ ਬਲਾਕ ਨੂੰ ਡੀਕੰਪ੍ਰੈਸ ਕਰਨ ਦੀ ਲੋੜ ਨਹੀਂ
- ਸਥਿਰ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਨੂੰ ਕਈ ਦੌਰਾਂ ਦੀ ਇਟਰੇਸ਼ਨ ਨਾਲ ਸਿਖਲਾਈ ਦਿਓ ਅਤੇ ਲਾਭ ਦੇ ਆਧਾਰ ’ਤੇ ਉੱਚ-ਆਵ੍ਰਿਤੀ ਵਾਲੀਆਂ ਛੋਟੀਆਂ ਸਟਰਿੰਗਾਂ ਚੁਣੋ
- ਨਿਰਧਾਰਤਤਾ-ਯੁਕਤ ਸੰਖੇਪ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਸਖ਼ਤ ਫਾਰਮੈਟ ਜਾਂਚ; ਖ਼ਰਾਬ ਇਨਪੁੱਟ ’ਤੇ ਤਰੁੱਟੀ ਵਾਪਸ ਕਰਦੀ ਹੈ, ਕ੍ਰੈਸ਼ ਨਹੀਂ ਕਰਦੀ
- ਐਸਕੇਪ ਸਕੈਨਿੰਗ ਲਈ ਪੋਰਟੇਬਲ ਅਤੇ ਸੁਰੱਖਿਅਤ SIMD ਵਰਤਦੀ ਹੈ; ਡਿਫਾਲਟ ਤੌਰ ’ਤੇ ਰਨਟਾਈਮ ਇੰਸਟ੍ਰਕਸ਼ਨ-ਸੈੱਟ ਪਛਾਣ ਚਾਲੂ ਹੁੰਦੀ ਹੈ, ਡਿਫਾਲਟ ਵਿਸ਼ੇਸ਼ਤਾ ਬੰਦ ਕਰਨ ’ਤੇ ਬਿਨਾਂ ਮਿਆਰੀ ਲਾਇਬ੍ਰੇਰੀ ਵਾਲੇ ਵਾਤਾਵਰਣ ਵਿੱਚ ਵਰਤੀ ਜਾ ਸਕਦੀ ਹੈ
- ਜ਼ੀਰੋ ਅਸੁਰੱਖਿਅਤ ਕੋਡ, ਜ਼ੀਰੋ ਵਾਧੂ ਰਨਟਾਈਮ ਨਿਰਭਰਤਾਵਾਂ

## ਵਰਤੋਂ ਦਾ ਪ੍ਰਦਰਸ਼ਨ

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

  // ਨਮੂਨਿਆਂ ਤੋਂ ਸਥਿਰ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਨੂੰ ਸਿਖਲਾਈ ਦਿਓ
  let compressor = Compressor::train(&sample_li);
  // ਸੰਕੇਤ-ਤਾਲਿਕਾ ਨੂੰ ਸੀਰੀਅਲਾਈਜ਼ ਕਰੋ ਅਤੇ ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਦੀ ਸਖ਼ਤ ਜਾਂਚ ਕਰੋ
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // ਕੰਪ੍ਰੈਸ਼ਨ ਅਤੇ ਡੀਕੰਪ੍ਰੈਸ਼ਨ ਲਈ ਆਉਟਪੁੱਟ ਬਫ਼ਰ ਦੀ ਮੁੜ ਵਰਤੋਂ ਕਰੋ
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

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

### Compressor

- `train`：ਨਮੂਨਾ ਸਲਾਈਸ ਲੈਂਦਾ ਹੈ, ਕਈ ਦੌਰਾਂ ਦੀ ਇਟਰੇਸ਼ਨ ਨਾਲ ਸਿਖਲਾਈ ਦਿੰਦਾ ਹੈ ਅਤੇ ਕੰਪ੍ਰੈਸਰ ਬਣਾਉਂਦਾ ਹੈ
- `compress`：ਆਉਟਪੁੱਟ ਬਫ਼ਰ ਖਾਲੀ ਕਰਕੇ ਕੰਪ੍ਰੈਸਡ ਬਾਈਟ ਸਟ੍ਰੀਮ ਲਿਖਦਾ ਹੈ, ਜਿਸ ਨਾਲ ਲੂਪ ਵਿੱਚ ਮੁੜ ਵਰਤੋਂ ਸੁਵਿਧਾਜਨਕ ਹੁੰਦੀ ਹੈ
- `compress_vec`：ਕੰਪ੍ਰੈਸ ਕਰਕੇ ਨਵਾਂ ਆਲੋਕਿਤ ਬਾਈਟ ਐਰੇ ਵਾਪਸ ਕਰਦਾ ਹੈ
- `decompressor`：ਇੱਕੋ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਸਾਂਝੀ ਕਰਨ ਵਾਲਾ ਸੁਤੰਤਰ ਡੀਕੰਪ੍ਰੈਸਰ ਬਣਾਉਂਦਾ ਹੈ
- `symbol_count`：ਮੌਜੂਦਾ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਵਿੱਚ ਸ਼ਾਮਲ ਸੰਕੇਤਾਂ ਦੀ ਗਿਣਤੀ ਵਾਪਸ ਕਰਦਾ ਹੈ

### Decompressor

- `to_bytes`：ਸੰਕੇਤ-ਤਾਲਿਕਾ ਨੂੰ ਨਿਰਧਾਰਤਤਾ-ਯੁਕਤ ਬਾਈਟ ਕ੍ਰਮ ਵਿੱਚ ਨਿਰਯਾਤ ਕਰਦਾ ਹੈ
- `from_bytes`：ਮੈਜਿਕ ਨੰਬਰ, ਵਰਜ਼ਨ, ਲੰਬਾਈ ਅਤੇ ਪੇਲੋਡ ਸੀਮਾਵਾਂ ਦੀ ਜਾਂਚ ਕਰਨ ਤੋਂ ਬਾਅਦ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਲੋਡ ਕਰਦਾ ਹੈ
- `decompress`：ਆਉਟਪੁੱਟ ਬਫ਼ਰ ਖਾਲੀ ਕਰਕੇ ਇੱਕਲੀ ਸੁਤੰਤਰ ਡੀਕੰਪ੍ਰੈਸ਼ਨ ਕਰਦਾ ਹੈ
- `decompress_vec`：ਡੀਕੰਪ੍ਰੈਸ ਕਰਕੇ ਨਵਾਂ ਆਲੋਕਿਤ ਬਾਈਟ ਐਰੇ ਵਾਪਸ ਕਰਦਾ ਹੈ
- `symbol_count`：ਮੌਜੂਦਾ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਵਿੱਚ ਸ਼ਾਮਲ ਸੰਕੇਤਾਂ ਦੀ ਗਿਣਤੀ ਵਾਪਸ ਕਰਦਾ ਹੈ

### Error

- `InvalidFormat`：ਮੈਜਿਕ ਨੰਬਰ, ਵਰਜ਼ਨ ਜਾਂ ਅੰਤਲੇ ਬਾਈਟਾਂ ਦਾ ਲੇਆਉਟ ਅਮਾਨ ਹੈ
- `Truncated`：ਤਾਲਿਕਾ ਦਾ ਮੈਟਾਡਾਟਾ, ਪੇਲੋਡ ਜਾਂ ਐਸਕੇਪ ਬਾਈਟ ਸਟ੍ਰੀਮ ਕੱਟਿਆ ਹੋਇਆ ਹੈ
- `InvalidSymbolCode`：ਕੰਪ੍ਰੈਸਡ ਸਟ੍ਰੀਮ ਅਜਿਹੇ ਕੋਡ ਦਾ ਹਵਾਲਾ ਦਿੰਦੀ ਹੈ ਜੋ ਮੌਜੂਦਾ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਦੀ ਸੀਮਾ ਤੋਂ ਬਾਹਰ ਹੈ
- `InvalidTable`：ਸੀਰੀਅਲਾਈਜ਼ ਕੀਤੀ ਸੰਕੇਤ-ਤਾਲਿਕਾ ਨੇ ਅਮਾਨ ਸੰਕੇਤ-ਲੰਬਾਈ ਦਾ ਐਲਾਨ ਕੀਤਾ ਹੈ
