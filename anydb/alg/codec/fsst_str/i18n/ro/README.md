# fsst_str

O bibliotecă de compresie pentru șiruri scurte, bazată pe algoritmul FSST de tabele statice de simboluri, care suportă decompresia independentă a unui singur șir și medii fără bibliotecă standard.

Potrivită pentru texte scurte cu grad ridicat de repetiție, cum ar fi URL-uri, căi de fișiere, chei de tenant și câmpuri de jurnalizare.

Folosește [fearless_simd](https://crates.io/crates/fearless_simd) pentru a scana octeții de evadare și, în blocurile de date fără evadare, urmează o cale de copiere a simbolurilor fără ramificații.

${ ./bench.md }

## Caracteristici

- Decompresie aleatorie a unui singur șir scurt, fără a fi necesară decompresia întregului bloc de date
- Antrenare iterativă pe mai multe runde a tabelului static de simboluri, cu filtrarea șirurilor scurte frecvente în funcție de beneficiu
- Serializare deterministă și compactă a tabelului de simboluri, împreună cu validare strictă a formatului; datele de intrare corupte returnează o eroare fără a declanșa prăbușiri
- Scanarea evadărilor utilizează SIMD portabil și sigur; detectarea setului de instrucțiuni la rulare este activată implicit, iar dezactivarea caracteristicilor implicite permite utilizarea în medii fără bibliotecă standard
- Zero cod nesigur, zero dependențe suplimentare la rulare

## Exemplu de utilizare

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

  // Antrenarea tabelului static de simboluri pe baza unor eșantioane
  let compressor = Compressor::train(&sample_li);
  // Serializarea tabelului de simboluri și validarea strictă a deserializării
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reutilizarea bufferului de ieșire pentru compresie și decompresie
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

## Descrierea interfeței

### Compressor

- `train`: primește o secvență de eșantioane, execută antrenare iterativă pe mai multe runde și construiește compresorul
- `compress`: golește bufferul de ieșire și scrie fluxul de octeți comprimați, permițând reutilizarea în buclă
- `compress_vec`: comprimă și returnează un tablou de octeți alocat nou
- `decompressor`: generează un decompresor independent care partajează același tabel de simboluri
- `symbol_count`: returnează numărul de simboluri incluse în tabelul curent

### Decompressor

- `to_bytes`: exportă tabelul de simboluri ca secvență deterministă de octeți
- `from_bytes`: încarcă tabelul de simboluri după validarea numărului magic, a versiunii, a lungimii și a limitelor încărcăturii utile
- `decompress`: golește bufferul de ieșire și execută decompresia independentă a unui singur șir
- `decompress_vec`: decompresionează și returnează un tablou de octeți alocat nou
- `symbol_count`: returnează numărul de simboluri incluse în tabelul curent

### Error

- `InvalidFormat`: numărul magic, versiunea sau aranjamentul octeților de final sunt invalide
- `Truncated`: metadatele tabelului, încărcătura utilă a tabelului sau fluxul de octeți de evadare sunt trunchiate
- `InvalidSymbolCode`: fluxul comprimat face referire la un cod care depășește intervalul tabelului curent de simboluri
- `InvalidTable`: tabelul de simboluri serializat declară o lungime ilegală a simbolurilor
