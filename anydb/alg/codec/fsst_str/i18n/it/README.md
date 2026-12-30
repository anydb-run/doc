# fsst_str

Libreria di compressione per stringhe brevi basata sull'algoritmo FSST per tabelle di simboli statiche, con supporto per la decompressione indipendente di singole stringhe e per ambienti senza librerie standard.

Adatta a testi brevi ad alta ripetitività, come URL, percorsi di file, chiavi tenant e campi di log.

Sfrutta [fearless_simd](https://crates.io/crates/fearless_simd) per scansionare i byte di escape ed eseguire il percorso di copia dei simboli senza branch su blocchi di dati privi di escape.

${ ./bench.md }

## Caratteristiche

- Decompressione casuale di singole stringhe brevi, senza necessità di decomprimere l'intero blocco di dati
- Addestramento iterativo su più cicli della tabella di simboli statica, con selezione delle stringhe brevi ad alta frequenza in base al guadagno
- Serializzazione deterministica e compatta della tabella di simboli, con rigorosa convalida del formato: un input danneggiato restituisce un errore senza causare un crash
- La scansione degli escape utilizza SIMD sicuro e portabile; per impostazione predefinita è abilitata la rilevazione del set di istruzioni a runtime, ma disattivando le feature predefinite è utilizzabile in ambienti senza librerie standard
- Zero codice non sicuro, zero dipendenze aggiuntive a runtime

## Esempio d'uso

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

  // Addestra la tabella di simboli statica a partire da un campione
  let compressor = Compressor::train(&sample_li);
  // Serializza la tabella di simboli e ne convalida rigorosamente la deserializzazione
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Riutilizza il buffer di output per eseguire compressione e decompressione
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

## Descrizione delle interfacce

### Compressor

- `train`: accetta uno slice di campioni, esegue l'addestramento iterativo su più cicli e costruisce il compressore
- `compress`: svuota il buffer di output e vi scrive lo stream di byte compressi, consentendone il riutilizzo ciclico
- `compress_vec`: comprime e restituisce un nuovo array di byte allocato
- `decompressor`: genera un decompressore indipendente che condivide la stessa tabella di simboli
- `symbol_count`: restituisce il numero di simboli attualmente presenti nella tabella

### Decompressor

- `to_bytes`: esporta la tabella di simboli come sequenza deterministica di byte
- `from_bytes`: carica la tabella di simboli dopo aver convalidato il magic number, la versione, la lunghezza e i confini del payload
- `decompress`: svuota il buffer di output ed esegue la decompressione indipendente di una singola stringa
- `decompress_vec`: decomprime e restituisce un nuovo array di byte allocato
- `symbol_count`: restituisce il numero di simboli attualmente presenti nella tabella

### Error

- `InvalidFormat`: il magic number, la versione o la disposizione dei byte finali non sono validi
- `Truncated`: i metadati della tabella, il payload o lo stream di byte di escape sono stati troncati
- `InvalidSymbolCode`: lo stream compresso fa riferimento a un codice che esula dall'ambito della tabella di simboli corrente
- `InvalidTable`: la tabella di simboli serializzata dichiara una lunghezza di simbolo non valida
