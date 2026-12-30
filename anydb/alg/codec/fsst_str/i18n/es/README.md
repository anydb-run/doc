# fsst_str

Biblioteca de compresión de cadenas cortas basada en el algoritmo de tabla de símbolos estática FSST, compatible con la descompresión individual de cadenas y entornos sin biblioteca estándar.

Adecuada para textos cortos con alta repetición, como URL, rutas de archivos, claves de inquilino y campos de registro.

Utiliza [fearless_simd](https://crates.io/crates/fearless_simd) para escanear bytes de escape y, en bloques de datos sin escape, sigue la ruta de copia de símbolos sin bifurcaciones.

${ ./bench.md }

## Características

- Descompresión aleatoria de cadenas cortas individuales, sin necesidad de descomprimir el bloque completo de datos
- Entrenamiento iterativo en varias rondas de la tabla de símbolos estática, seleccionando cadenas cortas frecuentes según su beneficio
- Serialización determinista y compacta de la tabla de símbolos, con validación estricta del formato; las entradas dañadas devuelven un error en lugar de provocar un fallo
- El escaneo de escape emplea SIMD seguro y portátil; por defecto, activa la detección del conjunto de instrucciones en tiempo de ejecución y, al desactivar las características predeterminadas, puede usarse en entornos sin biblioteca estándar
- Cero código inseguro, cero dependencias adicionales en tiempo de ejecución

## Ejemplo de uso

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

  // Entrenar la tabla de símbolos estática a partir de muestras
  let compressor = Compressor::train(&sample_li);
  // Serializar la tabla de símbolos y validar estrictamente su deserialización
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reutilizar el búfer de salida para realizar la compresión y la descompresión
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

## Descripción de la interfaz

### Compressor

- `train`: recibe un fragmento de muestras, ejecuta un entrenamiento iterativo en varias rondas y construye el compresor
- `compress`: vacía el búfer de salida y escribe el flujo de bytes comprimidos, lo que permite su reutilización en bucle
- `compress_vec`: comprime y devuelve un nuevo arreglo de bytes asignado
- `decompressor`: genera un descompresor independiente que comparte la misma tabla de símbolos
- `symbol_count`: devuelve el número de símbolos incluidos actualmente en la tabla de símbolos

### Decompressor

- `to_bytes`: exporta la tabla de símbolos como una secuencia de bytes determinista
- `from_bytes`: carga la tabla de símbolos tras validar el número mágico, la versión, la longitud y los límites de la carga útil
- `decompress`: vacía el búfer de salida y realiza la descompresión individual de una cadena
- `decompress_vec`: descomprime y devuelve un nuevo arreglo de bytes asignado
- `symbol_count`: devuelve el número de símbolos incluidos actualmente en la tabla de símbolos

### Error

- `InvalidFormat`: el número mágico, la versión o la disposición de los bytes finales no son válidos
- `Truncated`: los metadatos de la tabla, la carga útil de la tabla o el flujo de bytes de escape han sido truncados
- `InvalidSymbolCode`: el flujo comprimido hace referencia a un código que excede el alcance de la tabla de símbolos actual
- `InvalidTable`: la tabla de símbolos serializada declara una longitud de símbolo no válida
