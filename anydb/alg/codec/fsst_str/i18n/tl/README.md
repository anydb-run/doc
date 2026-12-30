# fsst_str

Isang library sa pag-compress ng maiikling string na nakabatay sa static symbol table algorithm ng FSST, na sumusuporta sa independent na pag-decompress ng iisang item at sa no-stdlib environment.

Angkop sa mga maiikling teksto na may mataas na pag-uulit, tulad ng URL, file path, tenant key, at log field.

Gumagamit ng [fearless_simd](https://crates.io/crates/fearless_simd) upang i-scan ang mga escape byte, at sa mga data block na walang escape, ginagamit ang no-branch symbol copy path.

${ ./bench.md }

## Mga Tampok

- Random na pag-decompress ng iisang maiikling string nang walang kailangan i-decompress ang buong data block
- Multi-round iterative training ng static symbol table, na pumipili ng mga high-frequency na maiikling string batay sa benepisyo
- Deterministic na compact symbol table serialization at mahigpit na format validation; kung sira ang input, bumabalik ng error sa halip na mag-crash
- Ang escape scan ay gumagamit ng portable at safe na SIMD; naka-enable sa default ang runtime instruction set detection, at maaaring gamitin sa no-stdlib environment kapag pinatay ang default na feature
- Walang unsafe code, walang karagdagang runtime dependency

## Halimbawa ng Paggamit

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

  // Sanayin ang static symbol table gamit ang mga sample
  let compressor = Compressor::train(&sample_li);
  // I-serialize ang symbol table at mahigpit na i-validate ang deserialization
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Gamitin muli ang output buffer para sa compression at decompression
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

## Paglalarawan ng Interface

### Compressor

- `train`: Tumatanggap ng sample slice, nagsasagawa ng multi-round iterative training, at bumubuo ng compressor
- `compress`: Nililinis ang output buffer bago i-write ang compressed byte stream para sa paulit-ulit na paggamit
- `compress_vec`: Nagco-compress at nagbabalik ng bagong-allocate na byte array
- `decompressor`: Bumubuo ng isang standalone na decompressor na gumagamit ng parehong symbol table
- `symbol_count`: Nagbabalik ng bilang ng mga symbol na nasa kasalukuyang symbol table

### Decompressor

- `to_bytes`: Ine-export ang symbol table bilang isang deterministic na byte sequence
- `from_bytes`: Naglo-load ng symbol table matapos i-validate ang magic number, bersyon, haba, at mga hangganan ng payload
- `decompress`: Nililinis ang output buffer bago i-decompress ang iisang item nang standalone
- `decompress_vec`: Nagde-decompress at nagbabalik ng bagong-allocate na byte array
- `symbol_count`: Nagbabalik ng bilang ng mga symbol na nasa kasalukuyang symbol table

### Error

- `InvalidFormat`: Hindi wasto ang magic number, bersyon, o layout ng mga trailing byte
- `Truncated`: Naputol ang metadata ng table, payload ng table, o escape byte stream
- `InvalidSymbolCode`: Ang compressed stream ay tumutukoy sa code na lampas sa saklaw ng kasalukuyang symbol table
- `InvalidTable`: Ang na-serialize na symbol table ay nagdeklara ng hindi wastong haba ng symbol
