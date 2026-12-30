# fsst_str

FSST статикалык символдук таблица алгоритмына негизделген кыска саптарды кысуу китепканасы; бир даана сапты өз алдынча декомпрессиялоону жана no_std чөйрөнү колдойт.

URL даректери, файл жолдору, tenant ачкычтары жана лог талаалары сыяктуу кайталануучулугу жогору кыска тексттерге ылайыктуу.

[fearless_simd](https://crates.io/crates/fearless_simd) аркылуу escape байттарын сканерлеп, escape жок маалымат блоктору үчүн бутаксуз символдук көчүрүү жолун колдонот.

${ ./bench.md }

## Өзгөчөлүктөр

- Бир даана кыска сапты өз алдынча декомпрессиялоо; бүткүл маалымат блогун декомпрессиялоо талап кылынбайт
- Статикалык символдук таблицаны бир нече итерациялуу окутуу; пайдалуулугуна жараша жыш кездешкен кыска саптарды тандайт
- Анык, тыгыз символдук таблицаны сериалдаштыруу жана катуу форматтык текшерүү; бузулган киргизүү катаны кайтарат, crash болбойт
- Escape сканерлөө портативдүү коопсуз SIMDди колдонот; демейки түрдө иштөө убактысындагы ISA аныктоо иштетилет, демейки ыңгайлуулуктарды өчүргөндөн кийин no_std чөйрөдө колдонууга болот
- Коопсуз эмес код жок, кошумча runtime көз карандылыгы жок

## Колдонуу мисалы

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

  // Үлгүлөрдөн статикалык символдук таблицаны окутуу
  let compressor = Compressor::train(&sample_li);
  // Символдук таблицаны сериалдаштыруу жана десериалдаштырууну катуу текшерүү
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Чыгаруу буферин кайра колдонуу менен кысуу жана декомпрессиялоо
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

## Интерфейстердин түшүндүрмөсү

### Compressor

- `train`: үлгүлөрдүн слайсын кабыл алып, бир нече итерациялуу окутууну аткарып, кысуучуну түзөт
- `compress`: чыгаруу буферин бошотуп, кысылган байт агымын жазат; бул аны кайталап колдонууну жеңилдетет
- `compress_vec`: кысып, жаңы бөлүнгөн байт массивин кайтарат
- `decompressor`: бир символдук таблицаны бөлүшкөн өз алдынча декомпрессорду түзөт
- `symbol_count`: учурдагы символдук таблицада камтылган символдордун санын кайтарат

### Decompressor

- `to_bytes`: символдук таблицаны анык байт иретине экспорттойт
- `from_bytes`: магиялык сан, версия, узундук жана жүктүн чегин текшергенден кийин символдук таблицаны жүктөйт
- `decompress`: чыгаруу буферин бошотуп, бир даана сапты өз алдынча декомпрессиялайт
- `decompress_vec`: декомпрессиялап, жаңы бөлүнгөн байт массивин кайтарат
- `symbol_count`: учурдагы символдук таблицада камтылган символдордун санын кайтарат

### Error

- `InvalidFormat`: магиялык сан, версия же аягындагы байттардын жайгашуусу туура эмес
- `Truncated`: таблицанын метамаалыматы, жүгү же escape байт агымы кыскартылган
- `InvalidSymbolCode`: кысылган агым учурдагы символдук таблицанын чегинен сыртка коддоону шилтеме кылат
- `InvalidTable`: сериалдаштырылган символдук таблица мыйзамсыз символ узундугун билдирет
