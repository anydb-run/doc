# fsst_str

Pirtûkxaneyek kompresyona rêzikên kurt e ku li ser algorîtmaya tabloya sembolên statîk a FSST ava bûye, piştgirîya derxistina serbixw a yekane û hawîrdorên bê pirtûkxaneyên standard dike.

Ji bo metnên kurt ên dubarebûna wan bilind e wek URL, rêyên pelan, mifteyên kirêkar û qadên logan, guncaw e.

Bi alîkariya [fearless_simd](https://crates.io/crates/fearless_simd) baytên veqetandî dişopîne, li ser blokên bê baytên veqetandî rêya kopîkirina sembolan a bê şaxan dimeşîne.

${ ./bench.md }

## Taybetmendî

- Derxistina rasthatîn a yek rêzika kurt, bêyî ku hemû daneyên blokê bên derxistin
- Perwerdehiya gelek-doran a dubare ya tabloya sembolên statîk, hilbijartina rêzikên kurt ên pir-dubare li gorî qezencê
- Serlêdana tabloya sembolan a diyarker û kompakt bi kontrolkirina hişk a formê; têketina xerab xeletiyê vedigere bêyî ku hilweşînê destpê bike
- Şopandina veqetandinê SIMD-ya ewle û veguhêzbar bi kar tîne; keşifkirina koma fermanan di dema xebitandinê de bi awayê bingehîn çalak e, piştî vemirandina taybetmendiya bingehîn dikare di hawîrdora bê pirtûkxaneyên standard de were bikaranîn
- Sifir kodên neewle, sifir girêdayîbûnên zêde yên dema xebitandinê

## Nîşandana bikaranînê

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

  // Ji nimûneyan tabloya sembolên statîk perwerde bikin
  let compressor = Compressor::train(&sample_li);
  // Tabloya sembolan serlêdin û vegerandina wê bi awayekî hişk kontrol bikin
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Bûferê derketinê ji bo kompresyon û derxistinê ji nû ve bi kar bînin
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

## Şîroveya navgînên APIyê

### Compressor

- `train`: Parçeyek nimûneyan werdigire, perwerdehiya dubare ya gelek doran pêk tîne û kompresorek ava dike
- `compress`: Bûferê derketinê vala dike û paşê herikîna baytên kompreskirî dinivîse, da ku ji bo bikaranîna dubare ya domdar guncaw be
- `compress_vec`: Kompresyonê dike û rêzeke baytên nû veqetandî vedigerîne
- `decompressor`: Derxistineke serbixwe diafirîne ku tabloya sembolan a heman parve dike
- `symbol_count`: Hejmara sembolên ku niha di tabloya sembolan de hatine tomarkirin vedigerîne

### Decompressor

- `to_bytes`: Tabloya sembolan wek rêzek baytên diyarker derdixe
- `from_bytes`: Piştî kontrolkirina jimareya sêhrî, guhertoyê, dirêjahiyê û sînorên barê, tabloya sembolan bar dike
- `decompress`: Bûferê derketinê vala dike û derxistina yekane ya serbixwe pêk tîne
- `decompress_vec`: Derxistinê dike û rêzeke baytên nû veqetandî vedigerîne
- `symbol_count`: Hejmara sembolên ku niha di tabloya sembolan de hatine tomarkirin vedigerîne

### Error

- `InvalidFormat`: Jimareya sêhrî, guhertoyê an jî rêza baytên dawiyê neqanûnî ye
- `Truncated`: Daneyên meta yên tabloyê, barê tabloyê an jî herikîna baytên veqetandî hatine qutkirin
- `InvalidSymbolCode`: Herikîna kompreskirî koda sembolê referans dike ku ji sînorên tabloya sembolan a heyî derbas dibe
- `InvalidTable`: Tabloya sembolan a serlêdarkirî dirêjahiyeke sembolê ya neqanûnî ragihandiye
