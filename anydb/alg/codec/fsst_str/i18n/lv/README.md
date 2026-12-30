# fsst_str

FSST statiskās simbolu tabulas algoritma pamatā izveidota īsu virkņu saspiešanas bibliotēka, kas atbalsta atsevišķu virkņu dekompresiju un darbību bez standarta bibliotēkām.

Piemērota īsiem tekstiem ar augstu atkārtošanās pakāpi, piemēram, URL, failu ceļiem, klientu atslēgām un žurnāla laukiem.

Izmantojot [fearless_simd](https://crates.io/crates/fearless_simd), tiek skenēti ekšapeizēti baiti, un blokos bez ekšapeizējumiem tiek izmantots bezzaru simbolu kopēšanas ceļš.

${ ./bench.md }

## Iespējas

- Atsevišķu īsu virkņu nejauša dekompresija, nevajadzot dekodēt visus datus
- Statiskās simbolu tabulas daudzpakāpju iteratīva apmācīšana un bieži sastopamo īšo virkņu atlase pēc ieguvuma
- Deterministiska kompakta simbolu tabulas serializācija un stingra formāta validācija; bojāts ievads izraisa kļūdu, nevis avāriju
- Ekšapeizējumu skenēšanai tiek izmantots portatīvs un drošs SIMD; pēc noklusējuma ir iespējota instrukciju kopu noteikšana izpildlaikā, bet, atspējojot noklusējuma iespējas, bibliotēku var izmantot bez standarta bibliotēkām
- Nulles nedrošas koda daļas, nulles papildu izpildlaika atkarības

## Lietošanas piemērs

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

  // Apmācīt statisko simbolu tabulu no paraugiem
  let compressor = Compressor::train(&sample_li);
  // Serializēt simbolu tabulu un stingri validēt tās deserializāciju
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Atkārtoti izmantot izvades buferi saspiešanai un dekompresijai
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

## Saskarnes apraksts

### Compressor

- `train` — pieņem paraugu šķēlumus, veic daudzpakāpju iteratīvu apmācīšanu un izveido saspiedēju
- `compress` — iztīra izvades buferi un ieraksta saspiedto baitu plūsmu, ļaujot to atkārtoti izmantot ciklos
- `compress_vec` — saspiež un atgriež jaunu piešķirtu baitu masīvu
- `decompressor` — izveido neatkarīgu dekompresoru, kas izmanto vienu un to pašu simbolu tabulu
- `symbol_count` — atgriež pašlaik simbolu tabulā iekļauto simbolu skaitu

### Decompressor

- `to_bytes` — eksportē simbolu tabulu deterministiskā baitu secībā
- `from_bytes` — pēc maģiskā numura, versijas, garuma un slodzes robežu validācijas ielādē simbolu tabulu
- `decompress` — iztīra izvades buferi un veic atsevišķas virknes dekompresiju
- `decompress_vec` — dekodē un atgriež jaunu piešķirtu baitu masīvu
- `symbol_count` — atgriež pašlaik simbolu tabulā iekļauto simbolu skaitu

### Error

- `InvalidFormat` — maģiskais numurs, versija vai beigās esošo baitu izkārtojums nav derīgs
- `Truncated` — tabulas metadati, tabulas slodze vai ekšapeizēto baitu plūsma ir apgriezta
- `InvalidSymbolCode` — saspiedtā plūsma atsaucas uz kodu, kas pārsniedz pašreizējās simbolu tabulas diapazonu
- `InvalidTable` — serializētajā simbolu tabulā norādīts nelikumīgs simbolu garums
