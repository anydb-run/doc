# fsst_str

Компресионна библиотека за кратки низове, базирана на алгоритъма за статична таблица със символи FSST, с поддръжка на независимо декомпресиране на отделни низове и работа в среда без стандартна библиотека.

Подходяща за кратък текст с висока степен на повторение, като URL-и, файлови пътища, ключове на наематели и полета в лога.

Използва [fearless_simd](https://crates.io/crates/fearless_simd) за сканиране на ескейп байтове; върху данъчни блокове без ескейп извършва копие на символи по безразклонен път.

${ ./bench.md }

## Функционалности

- Случаен достъп за декомпресиране на отделен кратък низ, без необходимо декомпресиране на целия блок данни
- Многократна итеративна тренировка на статичната таблица със символи; избор на чести кратки низове според ползата
- Детерминирана компактна сериализация на таблицата със символи със строга проверка на формата; повреден вход връща грешка, без да предизвиква срив
- Сканерирането на ескейп използва портативно безопасен SIMD; по подразбиране е включено откриване на инструкционен набор в runtime; при изключване на стандартните функции библиотеката е подходяща за среда без стандартна библиотека
- Нула небезопасен код, нула допълнителни runtime зависимости

## Пример за използване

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

  // Трениране на статичната таблица със символи от примери
  let compressor = Compressor::train(&sample_li);
  // Сериализация на таблицата със символи и строга проверка на десериализацията
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Повторно използване на изходния буфер за компресия и декомпресия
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

## Описание на интерфейса

### Compressor

- `train`: приема срез с примери, изпълнява многократна итеративна тренировка и изгражда компресор
- `compress`: изчиства изходния буфер и записва компресирания байтов поток, което улеснява цикличното повторно използване
- `compress_vec`: компресира и връща новопридобен байтов масив
- `decompressor`: генерира независим декомпресор, споделящ същата таблица със символи
- `symbol_count`: връща броя на символите в текущата таблица със символи

### Decompressor

- `to_bytes`: експортира таблицата със символи като детерминирана байтова последователност
- `from_bytes`: валидира магическото число, версията, дължината и границите на товара, след което зарежда таблицата със символи
- `decompress`: изчиства изходния буфер и изпълнява независимо декомпресиране на отделен низ
- `decompress_vec`: декомпресира и връща новопридобен байтов масив
- `symbol_count`: връща броя на символите в текущата таблица със символи

### Error

- `InvalidFormat`: магическото число, версията или разположението на крайните байтове са невалидни
- `Truncated`: метаданните на таблицата, товарът на таблицата или потокът от ескейп байтове са отрязани
- `InvalidSymbolCode`: компресираният поток цитира код извън обхвата на текущата таблица със символи
- `InvalidTable`: сериализираната таблица със символи декларира невалидна дължина на символи
