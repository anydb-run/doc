# fsst_str

'n Kort-tekens-kompressietekening gebaseer op die FSST-staties simbooltabel-algoritm, wat onafhanklike ontcompressie van 'n enkele tekenreeks en 'n omgewing sonder standaardbiblioteek ondersteun.

Geskik vir hoogs herhalende kort teks soos URL's, lêerpaaie, tenant-sleutels en logvelders.

Maak gebruik van [fearless_simd](https://crates.io/crates/fearless_simd) om ontsonkingsbytes te skandeer en 'n takvrye simboolkopierrympad op datablokke sonder ontsonkings te volg.

${ ./bench.md }

## Kenmerke

- Willekeurige ontcompressie van 'n enkele kort tekenreeks, sonder om die volledige datablok te ontcomprimeer
- Meerdere ronde iteratiewe opleiding van die staties simbooltabel, met seleksie van hoëfrekwensie kort tekenreekse volgens voordeel
- Deterministiese kompakte simbooltabel-serialisering en streng formaatvalidasie; beskade invoer gee 'n fout terug sonder om 'n neerslaan te veroorsaak
- Ontsonkingsskandering gebruik oordraagbare veilige SIMD; loopdata-instruktieset-ontdekking is by verstek ingeskakel, en met verstekte kenmerke afgekap kan dit in 'n omgewing sonder standaardbiblioteek gebruik word
- Nul onveilige kode, nul addisionele loopdata-afhanklikhede

## Gebruiksdemonstrasie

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

  // Oplei 'n staties simbooltabel uit voorbeelde
  let compressor = Compressor::train(&sample_li);
  // Serialiseer die simbooltabel en valideer deseriasering streng
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Hergebruik die uitbuffer vir kompressie en ontcompressie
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

## Koppelvlakbeskrywing

### Compressor

- `train`: Ontvang 'n voorsniw van voorbeelde, voer meerdere ronde iteratiewe opleiding uit en bou 'n kompressor
- `compress`: Maak die uitbuffer skoon en skryf dan die gekomprimeerde byte-stroom, vir maklike sikliese hergebruik
- `compress_vec`: Kompres en keer 'n nuut toegekende byte-array terug
- `decompressor`: Genereer 'n onafhanklike ontcompressor wat dieselfde simbooltabel deel
- `symbol_count`: Gee die aantal simbole in die huidige simbooltabel terug

### Decompressor

- `to_bytes`: Eksporteer die simbooltabel as 'n deterministiese byte-reeks
- `from_bytes`: Laai die simbooltabel in nadat die magiese getal, weergawe, lengte en lasvracht-grense geverifieer is
- `decompress`: Maak die uitbuffer skoon en voer dan 'n onafhanklike ontcompressie van 'n enkele item uit
- `decompress_vec`: Ontcomprimeer en keer 'n nuut toegekende byte-array terug
- `symbol_count`: Gee die aantal simbole in die huidige simbooltabel terug

### Error

- `InvalidFormat`: Die magiese getal, weergawe of agterste-bytes-uitleg is ongeldig
- `Truncated`: Tabel-metadata, tabel-lasvracht of ontsonkingsbyte-stroom is afgekap
- `InvalidSymbolCode`: Die gekomprimeerde stroom verwys na 'n kodering buite die reikwydte van die huidige simbooltabel
- `InvalidTable`: Die geserialiseerde simbooltabel verklaar 'n ongeldige simboollengte
