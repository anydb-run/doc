# fsst_str

Библиотека за компресију кратких стрингова на основу FSST алгоритма статичке табеле симбола, са подршком за самостално декомпресовање појединачних стрингова и окружење без стандардне библиотеке.

Пригодна за кратке текстове са високим степеном понављања, попут URL-ова, путања фајлова, кључева нарендаца и поља логова.

Користећи [fearless_simd](https://crates.io/crates/fearless_simd) за скенирање escape бајтова, на блоковима без escape-ова креће се безгранским путем копирања симбола.

${ ./bench.md }

## Карактеристике

- Случајна декомпресија појединачних кратких стрингова, без потребе за декомпресијом читавог блока података
- Итеративно тренирање статичке табеле симбола у више пролаза, филтрирање честих кратких стрингова према приносу
- Детерминистичка компактна серијализација табеле симбола са строгим провером формата; оштећен улаз врати грешку без изазивања пада
- Скенерирање escape-ова користи портативан сигурни SIMD; детекција скупа инструкције у време извршења је подразумевано укључена; искључивањем основних карактеристика омогућена је употреба у окружењу без стандардне библиотеке
- Нема небезбедног кода, нема додатних зависности у време извршења

## Демонстрација употребе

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

  // Тренирање статичке табеле симбола из примера
  let compressor = Compressor::train(&sample_li);
  // Серијализација табеле симбола и строга провера десеријализације
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Реупотребља излазног буфера за компресију и декомпресију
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

## Опис интерфејса

### Compressor

- `train`: прима сечешт узорака, извршава вишерундско итеративно тренирање и гради компресор
- `compress`: чисти излазни бафер, затим уписује ток компресованих бајтова, олакшавајући циклишно поновљено коришћење
- `compress_vec`: компримује и враћа новододељени низ бајтова
- `decompressor`: генерише независни декомпресор који дели исти скуп симбола из табеле
- `symbol_count`: враћа број симбола у тренутној симболној табели

### Decompressor

- `to_bytes`: извози симболну табелу као детерминистички низ бајтова
- `from_bytes`: након провере магичног броја, верзије, дужине и граница терета, учитава симболну табелу
- `decompress`: чисти излазни бафер и извршава једно независно декомпресовање
- `decompress_vec`: декомпримује и враћа новододељени низ бајтова
- `symbol_count`: враћа број симбола у тренутној симболној табели

### Error

- `InvalidFormat`: магични број, верзија или распоред завршних бајтова нису валидни
- `Truncated`: метадате табеле, терет табеле или ток ескапираних бајтова су прекинути
- `InvalidSymbolCode`: компресовани ток референцира кодовање ван опсега тренутне симболне табеле
- `InvalidTable`: серијализована симболна табела проглашава невалидну дужину симбола
