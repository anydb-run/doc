# fsst_str

Komprimeringsbibliotek for korte strenger basert på FSST-algoritmen for statiske symboltabeller, med støtte for uavhengig dekompresjon av enkeltstrenger og bruk i no_std-miljøer.

Velegnet for korttekst med høy repetisjon, for eksempel URL-er, filstier, leietakernøkler og loggfelt.

Bruker [fearless_simd](https://crates.io/crates/fearless_simd) til å skanne etter escapede bytes og kjører en forgreningsfri symbolkopieringssti for datablokker uten escaping.

${ ./bench.md }

## Funksjoner

- Dekompresjon av valgfrie, korte strenger uten at hele datablokken må dekompreseres
- Statisk symboltabell trenes i flere iterasjoner, og hyppige korte strenger velges ut basert på gevinst
- Deterministisk og kompakt serialisering av symboltabellen med streng formatvalidering; skadet inndata gir feil i stedet for krasj
- Escaping-skanningen bruker portabel, sikker SIMD. Deteksjon av instruksjonssett ved kjøretid er aktivert som standard, men kan slås av for bruk i no_std-miljøer
- Null usikker kode og null ekstra kjøretidsavhengigheter

## Brukseksempel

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

  // Tren den statiske symboltabellen med eksempeldata
  let compressor = Compressor::train(&sample_li);
  // Serialiser symboltabellen og valider deserialiseringen strengt
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Gjenbruk utdatabufferen til komprimering og dekompresjon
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

## Grensesnittoversikt

### Compressor

- `train`: Tar imot et utvalg av data, utfører flere treningsiterasjoner og bygger en komprimerer
- `compress`: Tømmer utdatabufferen og skriver deretter den komprimerte bytestrømmen for gjenbruk i løkker
- `compress_vec`: Komprimerer og returnerer en nyallokert bytearray
- `decompressor`: Oppretter en uavhengig dekompresor som deler samme symboltabell
- `symbol_count`: Returnerer antall symboler i den gjeldende symboltabellen

### Decompressor

- `to_bytes`: Eksporterer symboltabellen som en deterministisk bytesekvens
- `from_bytes`: Laster symboltabellen etter validering av magisk nummer, versjon, lengde og grenser for nyttelasten
- `decompress`: Tømmer utdatabufferen og utfører deretter uavhengig dekompresjon av én enkelt streng
- `decompress_vec`: Dekomprimerer og returnerer en nyallokert bytearray
- `symbol_count`: Returnerer antall symboler i den gjeldende symboltabellen

### Error

- `InvalidFormat`: Magisk nummer, versjon eller layout av sluttbysene er ugyldig
- `Truncated`: Metadata, nyttelast eller escaping-bytestrøm i tabellen er avkortet
- `InvalidSymbolCode`: Den komprimerte strømmen refererer til en kode utenfor omfanget av den gjeldende symboltabellen
- `InvalidTable`: Den serialiserte symboltabellen oppgir en ugyldig symboleng
