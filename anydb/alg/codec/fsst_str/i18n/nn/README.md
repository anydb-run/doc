# fsst_str

Eit komprimeringsbibliotek for korte teiknrekkjar basert på FSST-algoritmen med statisk symboltabell. Støttar uavhengig dekoding av einskildte element og bruk i no_std-miljø.

Eigna for kort tekst med høg gjentaking, til dømes URL-ar, filstiar, tenant-nøgler og loggfelt.

Brukar [fearless_simd](https://crates.io/crates/fearless_simd) til å skanne unngangsbyte og følgje ei veg utan greiner for symbolkopiering på datablokker utan unngang.

${ ./bench.md }

## Eigenskapar

- Vilkåra dekoding av einskilde korte teiknrekkjar utan å dekode heile datablokka
- Iterativ trening over fleire rundar av statisk symboltabell, med utval av høgfrekvente korte teiknrekkjar basert på gevinst
- Deterministisk, kompakt serialisering av symboltabell med streng formatvalidering. Korrupte inndata gjev feil i staden for å utløse ein kræsje
- Unngangsskanninga brukar portabel, trygg SIMD. Instruksjett-detektering ved køyring er slått på som standard. Kan brukast i no_std-miljø når standardfunksjonane er slått av
- Ingen utrygg kode, ingen ekstra køyringsavheng

## Brukstil døme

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

  // Trene statisk symboltabell frå utval
  let compressor = Compressor::train(&sample_li);
  // Serialiser symboltabellen og valider deserialisering strengt
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Rebruk utdata-puffen for komprimering og dekoding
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

## Grensesnitt

### Compressor

- `train`: Tek imot eit utval som slice, utfører iterativ trening over fleire rundar og byggjer ein kompressor
- `compress`: Tømmer utdatapuffen og skriv deretter den komprimerte bytesstraumen, nemme for gjentuken bruk
- `compress_vec`: Komprimerer og returnerer eit nyallokert bytesarray
- `decompressor`: Skaper ein uavhengig dekompressor som deler same symboltabell
- `symbol_count`: Returnerer talet på symbol i den noverande symboltabellen

### Decompressor

- `to_bytes`: Eksporterer symboltabellen som ein deterministisk bytesekvens
- `from_bytes`: Lastar inn symboltabellen etter validering av magisk tal, versjon, lengde og lastegrenser
- `decompress`: Tømmer utdatapuffen og utfører deretter uavhengig dekoding av einskildt element
- `decompress_vec`: Dekoder og returnerer eit nyallokert bytesarray
- `symbol_count`: Returnerer talet på symbol i den noverande symboltabellen

### Error

- `InvalidFormat`: Magisk tal, versjon eller bytes-layout i bakkanten er ugyldig
- `Truncated`: Tabellmetadata, tabelllast eller unngangsbytesstraum er kutta av
- `InvalidSymbolCode`: Komprimeringsstraumen refererer til ein kode utanfor rekkjammen til den noverande symboltabellen
- `InvalidTable`: Serialisert symboltabell deklarerte ein ugyldig symbolslengd
