# fsst_str

FSST статик символлар таблицасы алгоритмына нигезләнгән кыска юлларны кысу китапханәсе; аерым юлны бәйсез ачуны һәм стандарт китапханәсез мохиттә эшләүне хуплый.

URLлар, файл юллары, тенант ачкычлары һәм журнал кырлары кебек кабатлану дәрәҗәсе югары булган кыска текстлар өчен яраклы.

[fearless_simd](https://crates.io/crates/fearless_simd) ярдәмендә кабарыну байтларын сканерлый һәм кабарыну булмаган мәгълүмат блокларында тармакланусыз символларны күчерү юлын куллана.

${ ./bench.md }

## Мөмкинлекләр

- Аерым кыска юлны очраклы рәвештә ачу, бөтен мәгълүмат блогын ачудан баш тарту
- Статик символлар таблицасын берничә итерация циклында өйрәтү, файдалылык буенча еш очрый торган кыска юлларны сайлап алу
- Билгел
- Баскару сканированиесе күчерүгә яраклы, имин SIMD куллана; эшләү чорында команда җыелмасын ачыклау баштагы рәвештә актив; баштагы үзлекләрне япканнан соң стандарт китәпханасыз мохиттә кулланыла ала
- Имин булмаган код – нуль, өстәмә эшләү чоры бәйлелекләре – нуль

## Кулланылу үрнәге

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

  // Үрнәкләр буенча статик символ таблицасын өйрәтү
  let compressor = Compressor::train(&sample_li);
  // Символ таблицасын сериализацияләү һәм десериализацияне катлаулы тикшерү
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Чыгу буферын кабат кулланып кысу һәм җәяү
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

## Интерфейс аңлатмасы

### Compressor

- `train`：үрнәк кисәкләрен кабул итә, берничә әйләнешле итератив өйрәтүне башкара һәм кысучыны төзи
- `compress`：чыгу буферын тазалагач кысылган байт агымын яза, цикл буенча кабат куллануны җиңелләштерә
- `compress_vec`：кысып яңа бүленгән байт массивын кайтара
- `decompressor`：бер символ таблицасын уртак кулланган бәйсез җәяүчене тудыра
- `symbol_count`：хәзерге символ таблицасына кергән символ санын кайтара

### Decompressor

- `to_bytes`：символ таблицасын билгеле байт тәртибендә экспортлый
- `from_bytes`：магик сан, версия, озынлык һәм җөкләү чикләрен тикшергәннән соң символ таблицасын йөкли
- `decompress`：чыгу буферын тазалагач бер бәйсез җәяүне башкара
- `decompress_vec`：җәеп яңа бүленгән байт массивын кайтара
- `symbol_count`：хәзерге символ таблицасына кергән символ санын кайтара

### Error

- `InvalidFormat`：магик сан, версия яки ахыргы байтлар тәртибе дөрес булмаган
- `Truncated`：таблицаның метадатасы, таблицаның җөкләме яки баскару байт агымы киселгән
- `InvalidSymbolCode`：кысылган агым хәзерге символ таблицасы чигеннән тыш кодны исәпкә ала
- `InvalidTable`：сериализацияләнгән символ таблицасы ярамсыз символ озынлыгын игълан итә
