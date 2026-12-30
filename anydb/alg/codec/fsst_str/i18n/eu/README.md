# fsst_str

FSST sinbolo-taula estatiako algoritmoan oinarritutako zeri laburren konprimazio-liburutegia; banako deskomprimio independentea eta estandar-liburutegi gabeko inguruneak onartzen ditu.

Errepikapen maila handiko testu laburrientzat egokia da, hala nola URLak, fitxategi-bideak, inquilino-gakoak eta erregistro-eremuak.

[fearless_simd](https://crates.io/crates/fearless_simd) erabiltzen du ihes-byteak eskaneatzeko, ihesik gabeko datu-txostenetan adarrarik gabeko sinbolo-kopiatze bidea jarraitzeko.

${ ./bench.md }

## Ezaugarriak

- Zeri labur banakoen sarbide ausazko deskomprimioa, datu-txostera osoa deskomprimitu gabe
- Estatiako sinbolo-taularen bira anitzeko iteraziozko entrenamendua, etekinetan oinarrituta mailetasun handiko zeri laburrak hautatzen dituena
- Estatiako sinbolo-taularen seriarizazio trinko eta determinista, formatu-egiaztapen zorrotza; kaltetutako sarrerak akatsa itzultzen du krastatzerik gabe
- Ihes-hizkien eskaneoketa SIMDe portagarri eta segurua erabiltzen du; martxan-unearen agindu-multzoaren detekzioa lehenetsita gaituta dago, lehenetsitako ezaugarriak desgaituta estandar-liburutegi gabeko ingurunean erabil daiteke
- Kodera seguru gabearik ez, martxan-unearen menpekotasun gehigarrikerik ez

## Erabilera-demoa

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

  // Estatiako sinbolo-taula laginetatik trentzen
  let compressor = Compressor::train(&sample_li);
  // Sinbolo-taula seriarizatu eta des-seriarizazioa zorrotz egiaztatu
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Sortza-buferra berrerabili konprimioa eta deskonprimioa egiteko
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

## Interfazea

### Compressor

- `train`: Laginen zati bat jasotzen du, bira anitzeko iteraziozko entrenamendua exekutatzen du eta konprimatzailea eraikitzen du
- `compress`: Sortza-buferra garbitu ondoren konprimatutako byte-erraula idazten du, ziklo berrerabilera errazteko
- `compress_vec`: Konprimatu eta byte-tasle berria itzuli
- `decompressor`: Berdin sinbolo-taula partekatzen duen deskonprimatzaile banakoa sortzen du
- `symbol_count`: Korronteko sinbolo-taulan bildutako sinbolo kopurua itzultzen du

### Decompressor

- `to_bytes`: Sinbolo-taula byte-sekuentzia deterministatzat esportatzen du
- `from_bytes`: Magi-zenbakia, bertsioa, luzera eta karga-mugak egiaztatuta sinbolo-taula kargatzen du
- `decompress`: Sortza-buferra garbitu ondoren banako deskonprimioa exekutatzen du
- `decompress_vec`: Deskonprimatu eta byte-tasle berria itzuli
- `symbol_count`: Korronteko sinbolo-taulan bildutako sinbolo kopurua itzultzen du

### Error

- `InvalidFormat`: Magi-zenbakia, bertsioa edo bukaerako byte-antolamendua baliogabea da
- `Truncated`: Taularen metadatuak, taularen karga edo ihes byte-erraula moztuta daude
- `InvalidSymbolCode`: Konprimatutako erraulak korronteko sinbolo-taularen murretik kanpoko kodea erreferentzatzen du
- `InvalidTable`: Seriarizaturiko sinbolo-taulak sinbolo-luzera baliogabea adierazten du
