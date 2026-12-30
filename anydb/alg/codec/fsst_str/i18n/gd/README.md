# fsst_str

Leabharlann chomhshreacadh sreangan gairid stèidhichte air algairim clàir-shionbail statach FSST, a' toirt taic do dhì-chomhshreacadh fa-leth aon-sreinge agus do àrainneachdan gun leabharlann àbhaisteach.

Freagarrach do theacsa gairid aig a bheil ìre àrd ath-aithrise, leithid URLan, slighean-faidhlichean, iuchraichean-seilgearan is raointean-loidhne.

A' cleachdadh [fearless_simd](https://crates.io/crates/fearless_simd) gus bytes teich a sganadh, a' gabhail slighe còip shionbail gun sgaoil air bloigean dàta gun theich.

${ ./bench.md }

## Feartan

- Dì-chomhshreacadh air thuaiream aon sreing ghear, gun fheum air a' bhloc dàta gu lèir a dhì-chomhshreacadh
- Trèanadh ioma-thùr aibitireach air a' chlàr-shionbail statach, a' taghadh sreangan ghear àrd-àirde a rèir buannachd
- Seòlaidh cinnteach dlùth air a' chlàr-shionbail is dearbhadh teann air a' chumadh; thèid mearachd a thilleadh air urra mhillte seach croladh a chur an sàs
- Sgrùdadh teich le SIMD iom-pàirteach sàbhailte, lorg seata-òrdughean aig-àm-ruith air a chur an sàs mar às-reachd; faodar a chleachdadh ann an àrainneachd gun leabharlann àbhaisteach nuair a thèid na feartan às-reachd a chur dheth
- Gun chòd neo-shàbhailte, gun eisimeileachd a bharrachd aig-àm-ruith

## Demo cleachdaidh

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

  // Trèan clàr-shionbail statach bho shamplaichean
  let compressor = Compressor::train(&sample_li);
  // Seòl a' chlàr-shionbail is dearbhaich dì-seòlaidh gu teann
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Ath-chleachd buffear-as-bharr gus comhshreacadh is dì-chomhshreacadh a choileadh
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

## Mìneachadh eadar-aghaidh

### Compressor

- `train`: Gabhaidh sliseag-dàta, nì trèanadh ioma-thùr aibitireach agus togaidh comhshreacadair
- `compress`: Fàsaidh am buffear-as-bharr falamh an dèidh sin sgrìobh an srutha baithean-chomhshreasta, gus ath-chleachdadh ann an cearcall a dhèanamh furasta
- `compress_vec`: Comhshreacaich agus till array baithean ùr
- `decompressor`: Cruthaich dì-chomhshreacadair fa-leth a cho-roinneas an aon chlàr-shionbail
- `symbol_count`: Till àireamh nan sionbail a tha sa chlàr-shionbail làithreach

### Decompressor

- `to_bytes`: Eas-pòrtaich a' chlàr-shionbail mar shreath baithean cinnteach
- `from_bytes`: Dearbhaich àireamh-mhadraich, ìre, fad is crìochan-ullaidh an dèidh sin luchdaich a' chlàr-shionbail
- `decompress`: Fàsaidh am buffear-as-bharr falamh an dèidh sin nì dì-chomhshreacadh fa-leth aon-sreinge
- `decompress_vec`: Dì-chomhshreacaich agus till array baithean ùr
- `symbol_count`: Till àireamh nan sionbail a tha sa chlàr-shionbail làithreach

### Error

- `InvalidFormat`: Chan eil àireamh-mhadraich, ìre no structar baithean-deireannach dligheach
- `Truncated`: Chaidh meata-dàta a' chlàir, ulladh a' chlàir no sruth baithean teich a ghearradh
- `InvalidSymbolCode`: Tha an sruth-chomhshreasta a' toirt iomradh air còd taobh a-muigh raon a' chlàir-shionbail làithrich
- `InvalidTable`: Tha a' chlàr-shionbail sheòlta a' gabhail ri fhad sionbail mì-laghail
