# fsst_str

Llyfrgell gwasgu strynau byrion sy'n seiliedig ar algorithm tabl symbolau sefydlog FSST, sy'n cefnogi dadwasgu un stryn yn annibynnol ac amgylcheddau heb lyfrgell safonol.

Addas ar gyfer testunau byrion â lefel uchel o ailadrodd, fel URLau, llwybrau ffeiliau, allweddi tenantiaid a ffeldiau log.

Gan ddefnyddio [fearless_simd](https://crates.io/crates/fearless_simd) i sganio baitiau ymadael, mae'n dilyn llwybr copïo symbolau heb ganghennau ar flociau data heb ymadael.

${ ./bench.md }

## Nodweddion

- Dadwasgu stryn byr unigol ar hap, heb angen dadwasgu'r holl ddata
- Hyfforddi tabl symbolau sefydlog mewn crwydrau, gan ddewis strynau byrion aml-achos yn ôl y budd
- Trefnu tabl symbolau dynodedig a chryno, ynghyd â gwirio fformat yn fanwl; os yw'r mewnbwn wedi'i ddifrodi, mae'n dychwelyd gwall yn hytrach na chymell chwalu
- Mae'r sganio ymadael yn defnyddio SIMD diogel a phorthadwy, gyda darganfod set gorchmynion ar adeg rhedeg wedi'i alluogi yn ddiofyn; ar ôl analluogi'r nodweddion diofyn, gellir ei ddefnyddio mewn amgylcheddau heb lyfrgell safonol
- Dim cod anegyrchiol, dim dibyniaethau ychwanegol ar adeg rhedeg

## Dangosiad defnydd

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

  // Hyfforddi tabl symbolau sefydlog o samplau
  let compressor = Compressor::train(&sample_li);
  // Trefnu'r tabl symbolau a gwirio'r dadseilio yn fanwl
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Aildefnyddio'r bwffer allbwn i weithredu gwasgu a dadwasgu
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

## Esboniad o'r rhyngwyneb

### Compressor

- `train`：Derbyn hiniad samplau, gweithredu hyfforddiant crwydrol aml a chreu'r gwasgydd
- `compress`：Clirio'r bwffer allbwn ac yna ysgrifennu'r llif baitiau wedi'i wasgu, gan ei gwneud hi'n hawdd ei haildefnyddio mewn cylchoedd
- `compress_vec`：Gwasgu a dychwelyd trefn baitiau newydd a neilltudir
- `decompressor`：Creu dadwasgydd annibynnol sy'n rhannu'r un tabl symbolau
- `symbol_count`：Dychwelyd nifer y symbolau sydd wedi'u cynnwys yn y tabl symbolau presennol

### Decompressor

- `to_bytes`：Arallgyfeirio'r tabl symbolau i ddilyniant baitiau dynodedig
- `from_bytes`：Lwytho'r tabl symbolau ar ôl gwirio'r rhif hud, y fersiwn, yr hyd a ffiniau'r llwyth
- `decompress`：Clirio'r bwffer allbwn ac yna gweithredu dadwasgu un stryn yn annibynnol
- `decompress_vec`：Dadwasgu a dychwelyd trefn baitiau newydd a neilltudir
- `symbol_count`：Dychwelyd nifer y symbolau sydd wedi'u cynnwys yn y tabl symbolau presennol

### Error

- `InvalidFormat`：Mae'r rhif hud, y fersiwn neu drefn y baitiau olaf yn anghyfreithlon
- `Truncated`：Mae metaddata'r tabl, llwyth y tabl neu'r llif baitiau ymadael wedi'i dorri
- `InvalidSymbolCode`：Mae'r llif wedi'i wasgu'n cyfeirio at god sydd y tu hwnt i ystod y tabl symbolau presennol
- `InvalidTable`：Mae'r tabl symbolau wedi'i drefnu'n datgan hyd symbol anghyfreithlon
