# fsst_str

Komprila biblioteko por mallongaj ĉenoj, bazita sur la statika simbolatala algoritmo FSST, subtenanta unuopaĵan sendependan malkomprimadon kaj uzon en medio sen norma biblioteko.

Taŭga por mallongaj tekstoj kun alta ripetiĝo, kiel URL-oj, dosieraj vojoj, inquilaj ŝlosiloj kaj ĵurnalkampoj.

Per [fearless_simd](https://crates.io/crates/fearless_simd) ĝi skanas eskapajn bajtojn kaj, por datumblokoj sen eskapaj signoj, sekvas senbranĉan vojon de simbola kopiado.

${ ./bench.md }

## Trajtoj

- Hazarda malkomprimado de unuopa mallonga ĉeno, sen neceso malkomprimi la tutan datumblokon
- Plurcirkla iteracia trejnado de statika simbolatabelo, kun filtrado de oftaj mallongaj ĉenoj laŭ rendimento
- Determinisma kunpremita serializado de la simbolatabelo kaj strikta formatkontrolo; difektita enigaĵo donas eraron sen kaŭzi kraŝon
- La eskap-skanado uzas porteblan kaj sekuran SIMD-on; defaŭlte estas aktivigita detekto de instrukciaj araroj dum funkciado, kaj post malŝalto de la defaŭltaj trajtoj la biblioteko funkcias ankaŭ en medio sen norma biblioteko
- Nul nesekura kodo, nul kromaj dependecoj dum funkciado

## Ekzemplo de uzo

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

  // Trejni statikan simbolatabelon el specimenoj
  let compressor = Compressor::train(&sample_li);
  // Serializi la simbolatabelon kaj strikte kontroli ĝian malserializon
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reuzi la eligan buferon por komprimado kaj malkomprimado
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

## Interfaca priskribo

### Compressor

- `train`: ricevas tranĉaĵon de specimenoj, plenumas plurcirklan iteracian trejnadon kaj konstruas komprimilon
- `compress`: malplenigas la eligan buferon kaj poste skribas en ĝin la komprimitan bajtfluon, por faciligi ĝian reuzadon en ciklo
- `compress_vec`: komprimas kaj returnas nove asignitan bajtaran
- `decompressor`: generas sendependan malkomprimilon, kiu dividas la saman simbolatabelon
- `symbol_count`: returnas la nombron de simboloj nun enhavataj en la simbolatabelo

### Decompressor

- `to_bytes`: eksportas la simbolatabelon kiel deterministan bajtsekvon
- `from_bytes`: post kontrolo de la magia numero, versio, longo kaj limoj de la ŝarĝo, ŝargas la simbolatabelon
- `decompress`: malplenigas la eligan buferon kaj plenumas unuopaĵan sendependan malkomprimadon
- `decompress_vec`: malkomprimas kaj returnas nove asignitan bajtaran
- `symbol_count`: returnas la nombron de simboloj nun enhavataj en la simbolatabelo

### Error

- `InvalidFormat`: la magia numero, versio aŭ aranĝo de la finaj bajtoj estas nevalidaj
- `Truncated`: la tabelaj metadatoj, la tabelŝarĝo aŭ la fluo de eskapaj bajtoj estas tranĉitaj
- `InvalidSymbolCode`: la komprimita fluo referencas kodon ekster la gamo de la nuna simbolatabelo
- `InvalidTable`: la serializita simbolatabelo deklaras nevalidan simbololongon
