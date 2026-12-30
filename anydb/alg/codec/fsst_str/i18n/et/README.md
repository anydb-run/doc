# fsst_str

FSST staatilise sümbolitabeli algoritmil põhinev lühike stringide kompressiooniraamatukogu, toetab iseseisvat üksikdekompressiooni ning keskkonda ilma standardraamatukoguta.

Sobib kõrgendatud korduvusega lühitekstiks nagu URL-id, failiteed, tenanti võti ja logiväljad.

Kasutab [fearless_simd](https://crates.io/crates/fearless_simd) pääsesõnade skannimiseks, järgides haruta sümbolikoopia teed pääsuvabades andmeblokkides.

${ ./bench.md }

## Omadused

- Üksiku lühike stringi juhuslik dekompressioon, ilma kogu andmeblokki dekompressioonita
- Mitme vooru iteratiivne staatilise sümbolitabeli treenimine, sagedaste lühike stringide valik kasu järgi
- Deterministlik tihenenud sümbolitabeli serialiseerimine ja range formaadi valideerimine; kahjustatud sisemärgistuse korral tagastatakse viga ilma krahhi tekitamata
- Pääsesõnade skannimisel kasutatakse portaatlikku ohutut SIMD-i; ajahetkel instruktsioonide komplekti tuvastamine on vaikimisi lubatud; vaikimiste funktsioonide keelamisel toimib keskkonnas ilma standardraamatukoguta
- Ohutut koodi ei sisalda, lisaruntime sõltuvusi ei ole

## Kasutamise näide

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

  // Treeni staatilist sümbolitabelit näidete põhjal
  let compressor = Compressor::train(&sample_li);
  // Serialiseeri sümbolitabel ja valideeri deserialiseerimist rangelt
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Kasuta korduvat väljumispuhvrit kompressiooni ja dekompressiooni jaoks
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

## Liidese kirjeldus

### Compressor

- `train`: võtab näidete lõigu, viib läbi mitme vooru iteratiivse treenimise ja loob kompressori
- `compress`: tühjeneb väljumispuhver ja kirjutab kompressioonitoote, võimaldades korduvat kasutamist
- `compress_vec`: kompressioon ja tagastab uue eraldatud baitimaarde
- `decompressor`: loob iseseisva dekompressori, mis jagab sama sümbolitabelit
- `symbol_count`: tagastab praeguse sümbolitabeli sümboolide arvu

### Decompressor

- `to_bytes`: eksportib sümbolitabeli deterministlikuks baiteks
- `from_bytes`: valideerib maagiaarvu, versiooni, pikkuse ja koormuse piire enne sümbolitabeli laadimist
- `decompress`: tühjeneb väljumispuhver ja viib läbi iseseisev üksikdekompressioon
- `decompress_vec`: dekompressioon ja tagastab uue eraldatud baitimaarde
- `symbol_count`: tagastab praeguse sümbolitabeli sümboolide arvu

### Error

- `InvalidFormat`: maagiaarv, versioon või lõppbaitide paigutus on kehtetu
- `Truncated`: tabeli metaandmed, tabeli koormus või pääsesõnade voog on lõike
- `InvalidSymbolCode`: kompressioonivoog viitab kodeeringule, mis on väljaspool praeguse sümbolitabeli vahemikku
- `InvalidTable`: serialiseeritud sümbolitabel deklareerib kehtetud sümbooli pikkuse
