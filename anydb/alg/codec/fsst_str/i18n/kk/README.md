# fsst_str

FSST статикалық таңбалар кестесі алгоритміне негізделген қысқа жолдарды сығу кітапханасы; бір жолды дербес шешуді және no_std ортасын қолдайды.

URL-дер, файл жолдары, тенант кілттері және журнал өрістері сияқты қайталануы жоғары қысқа мәтіндерге қолайлы.

[fearless_simd](https://crates.io/crates/fearless_simd) арқылы эскейп-байттарды сканерлеп, эскейпсіз деректер блоктарында тармақсыз таңба көшіру жолымен жұмыс істейді.

${ ./bench.md }

## Сипаттамалар

- Бір қысқа жолды кез келген орнынан шешу, бүкіл деректер блогын шешудің қажеті жоқ
- Статикалық таңбалар кестесін бірнеше раунд бойы итеративті оқыту, тиімділік бойынша жиі кездесетін қысқа жолдарды іріктеу
- Детерминативті ықшам таңбалар кестесін сериалдау және қатаң формат тексеру; зақымдалған кіріс қате қайтарады, қиырылуға әкелмейді
- Эскейп сканерлеуі портативті қауіпсіз SIMD арқылы жүзеге асырылады; стандартты режимде іске қосу кезеңінде нұсқаулар жиынын анықтау қосылады, стандартты сипаттамаларды өшіргеннен кейін no_std ортасында қолдануға болады
- Ешқандай қауіпсіз емес код, қосымша іске қосу кезеңіндегі тәуелділіктер жоқ

## Қолдану мысалы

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

  // Үлгілерден статикалық таңбалар кестесін оқыту
  let compressor = Compressor::train(&sample_li);
  // Таңбалар кестесін сериалдау және десериалдауды қатаң тексеру
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Сығу мен шешу кезінде шығыс буферін қайта пайдалану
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

## Интерфейстер сипаттамасы

### Compressor

- `train`: үлгілер слайсын қабылдап, бірнеше раунд бойы итеративті оқыту жүргізіп, сығу құралын құрады
- `compress`: шығыс буферін тазалап, сығылған байттар ағынын жазады; қайта-қайта пайдалануға ыңғайлы
- `compress_vec`: сығып, жаңа бөлінген байттар массивін қайтарады
- `decompressor`: бір таңбалар кестесін бөлісетін дербес шешу құралын жасайды
- `symbol_count`: қазіргі таңбалар кестесіндегі таңбалар санын қайтарады

### Decompressor

- `to_bytes`: таңбалар кестесін детерминативті байттар тізбегіне экспорттайды
- `from_bytes`: магиялық санды, нұсқаны, ұзындықты және жүктеме шекарасын тексерген соң таңбалар кестесін жүктейді
- `decompress`: шығыс буферін тазалап, бір жолды дербес шешуді орындайды
- `decompress_vec`: шешіп, жаңа бөлінген байттар массивін қайтарады
- `symbol_count`: қазіргі таңбалар кестесіндегі таңбалар санын қайтарады

### Error

- `InvalidFormat`: магиялық сан, нұсқа немесе соңғы байттардың орналасуы жарамсыз
- `Truncated`: кесте метадеректері, кесте жүктемесі немесе эскейп-байттар ағыны қысқартылған
- `InvalidSymbolCode`: сығылған ағым қазіргі таңбалар кестесінің ауқымынан тыс кодқа сілтемесін береді
- `InvalidTable`: сериалданған таңбалар кестесі жарамсыз таңба ұзындығын көрсетеді
