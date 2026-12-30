# fsst_str

Biblioteca de compressió de cadenes curtes basada en l'algorisme de taula estàtica de símbols FSST, compatible amb la descompressió individual de cadenes i amb entorns sense biblioteca estàndard.

Adequada per a textos curts amb elevada repetició, com ara URL, rutes de fitxers, claus de locataris i camps de registres.

Utilitza [fearless_simd](https://crates.io/crates/fearless_simd) per escanejar bytes d'escapament i, en blocs de dades sense escapament, segueix una ruta de còpia de símbols sense bifurcacions.

${ ./bench.md }

## Característiques

- Descompressió aleatòria de cadenes curtes individuals, sense necessitat de descomprimir tot el bloc de dades
- Entrenament iteratiu en diverses passes de la taula estàtica de símbols, amb selecció de les cadenes curtes freqüents segons el benefici obtingut
- Serialització determinista i compacta de la taula de símbols, amb comprovació estricta del format; les dades d'entrada malmeses generen un error en lloc de provocar un bloqueig
- L'escaneig d'escapament utilitza SIMD portable i segur; per defecte, activa la detecció del conjunt d'instruccions en temps d'execució i, en desactivar les característiques predeterminades, es pot utilitzar en entorns sense biblioteca estàndard
- Zero codi insegur i zero dependències addicionals en temps d'execució

## Exemple d'ús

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

  // Entrena la taula estàtica de símbols a partir de mostres
  let compressor = Compressor::train(&sample_li);
  // Serialitza la taula de símbols i comprova estrictament la deserialització
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reutilitza el búfer de sortida per comprimir i descomprimir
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

## Descripció de les interfícies

### Compressor

- `train`: rep un fragment de mostres, executa diverses passes d'entrenament iteratiu i construeix el compressor
- `compress`: buida el búfer de sortida i hi escriu el flux de bytes comprimits, cosa que permet reutilitzar-lo en bucles
- `compress_vec`: comprimeix i retorna un array de bytes noument reservat
- `decompressor`: genera un descompressor independent que comparteix la mateixa taula de símbols
- `symbol_count`: retorna el nombre de símbols inclosos actualment a la taula

### Decompressor

- `to_bytes`: exporta la taula de símbols com una seqüència determinista de bytes
- `from_bytes`: carrega la taula de símbols després de comprovar el número màgic, la versió, la longitud i els límits de la càrrega útil
- `decompress`: buida el búfer de sortida i executa la descompressió individual d'una cadena
- `decompress_vec`: descomprimeix i retorna un array de bytes noument reservat
- `symbol_count`: retorna el nombre de símbols inclosos actualment a la taula

### Error

- `InvalidFormat`: el número màgic, la versió o la disposició dels bytes finals no és vàlida
- `Truncated`: les metadades de la taula, la càrrega útil de la taula o el flux de bytes d'escapament han estat truncats
- `InvalidSymbolCode`: el flux comprimit fa referència a un codi que queda fora de l'abast de la taula de símbols actual
- `InvalidTable`: la taula de símbols serialitzada declara una longitud de símbol no vàlida
