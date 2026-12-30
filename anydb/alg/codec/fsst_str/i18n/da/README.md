# fsst_str

Komprimeringsbibliotek til korte strenge baseret på FSST-algoritmen til statiske symboltabeller. Understøtter uafhængig dekomprimering af enkelte strenger og miljøer uden standardbibliotek.

Velegnet til kort tekst med høj gentagelsesgrad, f.eks. URL'er, filstier, tenantnøgler og logfelter.

Bruger [fearless_simd](https://crates.io/crates/fearless_simd) til at scanne efter escapede bytes og kører en forgreningsfri kopieringssti for symboler i datablokke uden escaping.

${ ./bench.md }

## Egenskaber

- Tilfældig dekomprimering af enkelte korte strenger uden at skulle dekomprimere hele datablokken
- Statisk symboltabel trænet gennem flere iterationer, med filtrering af hyppige korte strenger baseret på udbytte
- Deterministisk og kompakt serialisering af symboltabellen samt streng formatvalidering. Beskadigede inddata returnerer en fejl i stedet for at udløse et sammenbrud
- Escaping-scanningen bruger portabel og sikker SIMD. Som standard aktiveres detektering af instruktionssæt under kørsel. Med standardfunktioner deaktiveret kan biblioteket bruges i miljøer uden standardbibliotek
- Ingen usikker kode, ingen yderligere kørselsafhængigheder

## Brugsdemonstration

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

  // Træn den statiske symboltabel ud fra eksempler
  let compressor = Compressor::train(&sample_li);
  // Serialiser symboltabellen og valider deserialiseringen strengt
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Genbrug outputbufferen til komprimering og dekomprimering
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

## Grænsefladebeskrivelse

### Compressor

- `train`: Modtager et udsnit af eksempler, udfører flere træningsiterationer og bygger en kompressor
- `compress`: Tømmer outputbufferen og skriver derefter det komprimerede byteflow for gentaget genbrug
- `compress_vec`: Komprimerer og returnerer et nyallokeret bytearray
- `decompressor`: Opretter en uafhængig dekompressor, der deler den samme symboltabel
- `symbol_count`: Returnerer antallet af symboler i den aktuelle symboltabel

### Decompressor

- `to_bytes`: Eksporterer symboltabellen som en deterministisk byte-rækkefølge
- `from_bytes`: Indlæser symboltabellen efter validering af magisk nummer, version, længde og payload-grænser
- `decompress`: Tømmer outputbufferen og udfører derefter uafhængig dekomprimering af en enkelt streng
- `decompress_vec`: Dekomprimerer og returnerer et nyallokeret bytearray
- `symbol_count`: Returnerer antallet af symboler i den aktuelle symboltabel

### Error

- `InvalidFormat`: Magisk nummer, version eller layout af afsluttende bytes er ugyldigt
- `Truncated`: Tabelmetadata, tabelpayload eller escaping-bytestrøm er beskåret
- `InvalidSymbolCode`: Det komprimerede flow refererer til en kodning uden for den aktuelle symboltabels omfang
- `InvalidTable`: Den serialiserede symboltabel angiver en ugyldig symlængde
