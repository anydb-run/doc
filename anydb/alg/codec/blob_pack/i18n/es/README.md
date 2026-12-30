# blob_pack

Biblioteca de volúmenes de paquetes inmutables orientada al almacenamiento masivo de objetos de archivos pequeños y a registros clave-valor. Implementación en Rust completamente segura con soporte para `no_std`. Combina [ptr_mph](https://crates.io/crates/ptr_mph) y [eliasfano](https://crates.io/crates/eliasfano) para construir un índice de cola compacto y garantiza la integridad y cero falsos positivos en una única lectura de rango mediante doble CRC32C.

Combina decenas de miles de archivos pequeños en volúmenes de paquetes de solo lectura según límites de alineación, elimina la sobrecarga masiva de inodes del sistema de archivos subyacente y ofrece un planificador sin estado para la selección de volúmenes de compactación por amplificación espacial.

## Características

- Escritura por inserción alineada: `PackBuilder` admite alineaciones en potencias de 2 desde 64 bytes hasta 64 KiB, encapsulando por registro un número de identificación, una longitud y una cabecera de verificación CRC32C
- Índice de cola compacto: reutiliza el hash mínimo perfecto de [ptr_mph](https://crates.io/crates/ptr_mph) y la codificación de desplazamientos monótonos de [eliasfano](https://crates.io/crates/eliasfano), combinado con la doble verificación CRC32C slicing-by-8 del `PackTrailer` de 48 bytes
- Lectura de rango única sin falsos positivos: `PackIndexRef::locate` y la interfaz vectorizada por lotes `locate_batch` devuelven en tiempo constante los intervalos candidatos de lectura de rango; `decode_needle_record` verifica estrictamente el número de identificación, la longitud y el CRC32C, y las claves inexistentes no producen falsos positivos
- Vista de volumen completo sin copia: `PackView` ofrece lectura por número de identificación e iterador de verificación secuencial
- Planificación de recuperación determinista: `CompactionPicker` selecciona volúmenes por tasa de supervivencia ascendente, bytes recuperables descendentes y número de volumen ascendente dentro del presupuesto de E/S
- Implementación sin `unsafe`, con soporte para `no_std` más `alloc`

## Demonstración de uso

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Empaquetar objetos pequeños con alineación de 64 bytes.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Consulta de vista de volumen completo en memoria sin copia.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simular una única lectura de rango remota basada en el bloque de cola y el índice.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Selección determinista de volúmenes de paquetes pendientes de compactación y recuperación.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Descripción de la interfaz

- `PackBuilder`: inserta objetos pequeños y genera una secuencia de bytes inmutable que contiene el cuerpo, el índice de cola y el bloque de cola
- `PackTrailer`: codificación y decodificación del bloque de cola fijo de 48 bytes; verifica el número mágico, la versión, los bits reservados, la alineación y el CRC32C
- `PackIndexRef`: vista sin copia que solo presta el bloque de cola y el índice de cola; ofrece `locate` y `span_at_phys`
- `PackView` y `PackIter`: vista sin copia del volumen de paquetes completo e iterador de verificación secuencial
- `decode_needle_record`: verifica el número de secuencia, la longitud y el CRC32C devueltos por una lectura de rango remoto individual
- `CompactionPicker`, `CompactionPolicy` y `PackStat`: planificador sin estado para la selección de volúmenes de recuperación
- `Error`: construcción, análisis y validación de enumeraciones de errores; implementa `Display` y `core::error::Error`
