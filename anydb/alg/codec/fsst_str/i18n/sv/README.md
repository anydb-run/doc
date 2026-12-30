# fsst_str

Komprimeringsbibliotek för korta strängar baserat på FSST-algoritmen med statisk symboltabell, med stöd för oberoende dekomprimering av enskilda strängar och no_std-miljöer.

Lämplig för kort text med hög repetitionsgrad, till exempel URL:er, filsökvägar, tenantnycklar och loggfält.

Använder [fearless_simd](https://crates.io/crates/fearless_simd) för att skanna escape-byte och kör en förgreningsfri symbolkopieringsväg på datablock utan escape-tecken.

${ ./bench.md }

## Funktioner

- Slumpmässig dekomprimering av enskilda korta strängar utan att behöva dekomprimera hela datablocket
- Flera iterativa träningsomgångar för den statiska symboltabellen, med filtrering av vanliga korta strängar baserat på vinst
- Deterministisk och kompakt serialisering av symboltabellen samt strikt formatvalidering; skadad indata returnerar ett fel istället för att orsaka en krasch
- Escape-skanning använder portabel och säker SIMD, med körtidsdetektering av instruktionssätt som standard; kan användas i no_std-miljöer när standardfunktionerna inaktiveras
- Noll osäker kod, noll extra körtidsberoenden

## Användningsexempel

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

  // Träna den statiska symboltabellen från exempel
  let compressor = Compressor::train(&sample_li);
  // Serialisera symboltabellen och strikt validera deserialiseringen
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Återanvänd utdatabufferten för komprimering och dekomprimering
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

## Gränssnittsbeskrivning

### Compressor

- `train`: Tar emot ett exemplar-slice, utför flera iterativa träningsomgångar och bygger en komprimerare
- `compress`: Rensar utdatabufferten och skriver sedan den komprimerade byteströmmen, vilket underlättar återanvändning i loopar
- `compress_vec`: Komprimerar och returnerar en nyallokerad bytfyra
- `decompressor`: Skapar en oberoende dekomprimerare som delar samma symboltabell
- `symbol_count`: Returnerar antalet symboler som för närvarande finns i symboltabellen

### Decompressor

- `to_bytes`: Exporterar symboltabellen som en deterministisk bytesträcka
- `from_bytes`: Laddar symboltabellen efter att ha validerat magiskt nummer, version, längd och nyttolastgränser
- `decompress`: Rensar utdatabufferten och utför sedan oberoende dekomprimering av en enskild sträng
- `decompress_vec`: Dekomprimerar och returnerar en nyallokerad bytfyra
- `symbol_count`: Returnerar antalet symboler som för närvarande finns i symboltabellen

### Error

- `InvalidFormat`: Magiskt nummer, version eller byte-layout i svansen är ogiltig
- `Truncated`: Tabellens metadata, nyttolast eller escape-byteström har trunkerats
- `InvalidSymbolCode`: Den komprimerade strömmen refererar till en kod utanför den aktuella symboltabellens räckvidd
- `InvalidTable`: Den serialiserade symboltabellen anger en ogiltig symbollängd
