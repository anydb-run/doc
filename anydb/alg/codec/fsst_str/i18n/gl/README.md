# fsst_str

Biblioteca de compresión de cadenas curtas baseada no algoritmo da táboa de símbolos estática FSST, con soporte para a descompresión individual de cada entrada e para entornos sen biblioteca estándar.

Adequada para textos curtos de alta repetición, como URL, rutas de ficheiro, chaves de inquilino e campos de rexistro.

Emprega [fearless_simd](https://crates.io/crates/fearless_simd) para escanear bytes de escape e percorre un camiño de copia de símbolos sen ramificación nos bloques de datos sen escape.

${ ./bench.md }

## Características

- Descompresión aleatoria de cadenas curtas individuais, sen necesidade de descomprimir todo o bloque de datos
- Entrenamento iterativo en múltiples rodas da táboa de símbolos estática, cun filtrado de cadenas curtas de alta frecuencia segundo o beneficio
- Serialización compacta e determinista da táboa de símbolos con validación estrita do formato; as entradas corruptas devolven un erro en vez de provocar un fallo
- A exploración de escape usa SIMD portable e segura, cunha detección en tempo de execución do conxunto de instrucións activada por defecto; despois de desactivar as características predeterminadas, pódese usar en entornos sen biblioteca estándar
- Zero código non seguro, cero dependencias adicionais en tempo de execución

## Demostración de uso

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

  // Entrena a táboa de símbolos estática a partir de mostras
  let compressor = Compressor::train(&sample_li);
  // Serializa a táboa de símbolos e valida estritamente a deserialización
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reutiliza o búfer de saída para executar a compresión e a descompresión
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

## Descrición da interface

### Compressor

- `train`: recibe unha fenda de mostras, executa o entrenamento iterativo en múltiples rodas e constrúe o compresor
- `compress`: borra o búfer de saída antes de escribir o fluxo de bytes comprimido, para facilitar a reutilización en bucle
- `compress_vec`: comprime e devolve un novo conxunto de bytes asignado dinamicamente
- `decompressor`: xera un descompresor independente que comparte a mesma táboa de símbolos
- `symbol_count`: devolve o número de símbolos recollidos na táboa de símbolos actual

### Decompressor

- `to_bytes`: exporta a táboa de símbolos como unha secuencia de bytes determinista
- `from_bytes`: carga a táboa de símbolos despois de validar o número mágico, a versión, a lonxitude e os límites da carga útil
- `decompress`: borra o búfer de saída antes de executar a descompresión individual
- `decompress_vec`: descomprime e devolve un novo conxunto de bytes asignado dinamicamente
- `symbol_count`: devolve o número de símbolos recollidos na táboa de símbolos actual

### Error

- `InvalidFormat`: o número mágico, a versión ou a disposición dos bytes finais non é válido
- `Truncated`: os metadatos da táboa, a carga útil da táboa ou o fluxo de bytes de escape foron truncados
- `InvalidSymbolCode`: o fluxo comprimido referencia un código fóra do alcance da táboa de símbolos actual
- `InvalidTable`: a táboa de símbolos serializada declara unha lonxitude de símbolo non válida
