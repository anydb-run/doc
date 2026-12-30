# fsst_str

Þjörunarsafn stuttra strengja sem byggir á fastri merkjatöflu FSST, styður óháða afþjörun eina strengs og virkar í umhverfi án staðlasafns.

Hentar vel fyrir stuttan texta með háu endurtakningarhlutfalli, t.d. URL, skráarslóðir, leiguleykir og skráningsreiti.

Notar [fearless_simd](https://crates.io/crates/fearless_simd) til að skanna flóðbifur og fer í greinlausa merkjahöfðunarleið yfir gagnablökk án flóðbifa.

${ ./bench.md }

## Eiginleikar

- Óháð afþjörun stuttra strengja, án þess að þurfa að afþjóa allan gagnablaðinn
- Fjölíma ítrúningaþjálfun fastri merkjatöflu, velir mikið-notaða stutta strengi eftir ávinnum
- Endurtekjanleg þétt röðun merkjatöflu og ströng formgildung, skemmt inntak skilar villu án niðurslags
- Flóðskrun notar flyttanlegan öruggan SIMD, sjálfgefið er keyrsluburður skipanalista virkjaður, eftir að sjálfgefnir eiginleikar eru lokaðir er hægt að nota í umhverfi án staðlasafns
- Enginn óöruggur kóði, engar auka keyrsluburðar

## Notandadými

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

  // Þjálfar fastri merkjatafla úr sýnum
  let compressor = Compressor::train(&sample_li);
  // Ræðir merkjatafla og gildar afturröðun strengt
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Endurnýtir úttaksminju til þjörunar og afþjörunar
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

## Skilflæðiskróking

### Compressor

- `train`: tekur við sýnarsniði, keyrir fjölíma ítrúningaþjálfun og myndar þjöruna
- `compress`: eyðir úttaksminju og skrifar þjótan byltahnúta, til endurnýtingar í hring
- `compress_vec`: þjotar og skilar nýrri byltahnútabirki
- `decompressor`: myndar óháð afþjörun sem deilir sömu merkjatafluna
- `symbol_count`: skilar fjölda merkja í núverandi merkjataflu

### Decompressor

- `to_bytes`: flytur merkjatafla út sem skýra byltahnútaröð
- `from_bytes`: gildar möguröð, útgáfu, lengd og byrðarmörk áður en merkjatafla er lesin
- `decompress`: eyðir úttaksminju og keyrir óháða afþjörun eina strengs
- `decompress_vec`: afþjótir og skilar nýrri byltahnútabirki
- `symbol_count`: skilar fjölda merkja í núverandi merkjataflu

### Error

- `InvalidFormat`: möguröð, útgáfa eða loka-byltahraðan er ólögleg
- `Truncated`: töfluupplýsingar, töflubyrgi eða flóðstreymi er skoran
- `InvalidSymbolCode`: þjótarstreymi vísar að kóða sem fellur utan mörkanna í merkjataflunni
- `InvalidTable`: röðað merkjatafla lýsir ólöglegri merkjalengd
