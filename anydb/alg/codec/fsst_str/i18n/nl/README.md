# fsst_str

Een kortestring-compressielibrary gebaseerd op het FSST-statische-symbolentabelalgoritme, met ondersteuning voor onafhankelijke decompressie van afzonderlijke strings en gebruik in omgevingen zonder standaardbibliotheek.

Geschikt voor korte teksten met een hoge herhalingsgraad, zoals URL's, bestandspaden, tenant-sleutels en logvelden.

Maakt gebruik van [fearless_simd](https://crates.io/crates/fearless_simd) om escape-bytes te scannen en volgt voor datablokken zonder escapes een takvrij symbolenkopieerpad.

${ ./bench.md }

## Kenmerken

- Willekeurige decompressie van afzonderlijke korte strings zonder de volledige datablokken te hoeven decomprimeren
- Meerdere iteratieve trainingsrondes voor de statische symbolentabel, waarbij hoogfrequente korte strings worden geselecteerd op basis van het behaalde voordeel
- Deterministische, compacte serialisatie van symbolentabellen en strikte formaatvalidatie; beschadigde invoer levert een fout op zonder een crash te veroorzaken
- De escape-scan maakt gebruik van draagbare, veilige SIMD; standaard is runtime-instructiesetdetectie ingeschakeld, en na het uitschakelen van de standaardfeatures kan de library in omgevingen zonder standaardbibliotheek worden gebruikt
- Geen onveilige code, geen extra runtime-afhankelijkheden

## Gebruiksvoorbeeld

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

  // Train de statische symbolentabel met voorbeelden
  let compressor = Compressor::train(&sample_li);
  // Serialiseer de symbolentabel en valideer de deserialisatie strikt
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Hergebruik de uitvoerbuffer voor compressie en decompressie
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

## Interfacebeschrijving

### Compressor

- `train`: Neemt een slice met voorbeelden, voert meerdere iteratieve trainingsrondes uit en bouwt een compressor
- `compress`: Maakt de uitvoerbuffer leeg en schrijft de gecomprimeerde byteflow, zodat de buffer herhaald kan worden gebruikt
- `compress_vec`: Comprimeert en geeft een nieuw toegewezen byte-array terug
- `decompressor`: Maakt een onafhankelijke decompressor aan die dezelfde symbolentabel deelt
- `symbol_count`: Geeft het aantal symbolen terug dat momenteel in de symbolentabel is opgenomen

### Decompressor

- `to_bytes`: Exporteert de symbolentabel als een deterministische bytevolgorde
- `from_bytes`: Laadt de symbolentabel na validatie van het magische getal, de versie, de lengte en de payloadgrenzen
- `decompress`: Maakt de uitvoerbuffer leeg en voert een onafhankelijke decompressie van één string uit
- `decompress_vec`: Decomprimeert en geeft een nieuw toegewezen byte-array terug
- `symbol_count`: Geeft het aantal symbolen terug dat momenteel in de symbolentabel is opgenomen

### Error

- `InvalidFormat`: Het magische getal, de versie of de indeling van de afsluitende bytes is ongeldig
- `Truncated`: De tabelmetadata, de tabelpayload of de escape-byteflow is afgebroken
- `InvalidSymbolCode`: De gecomprimeerde flow verwijst naar een code die buiten het bereik van de huidige symbolentabel valt
- `InvalidTable`: De geserialiseerde symbolentabel specificeert een ongeldige symbolengrootte
