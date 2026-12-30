# blob_pack

Biblioteca de volumes empaquetados inmutables para almacenamento de obxectos con moitos ficheiros pequenos e rexistros clave-valor, implementada integramente en Rust seguro e compatible con `no_std`. Combina [ptr_mph](https://crates.io/crates/ptr_mph) e [eliasfano](https://crates.io/crates/eliasfano) para construír un índice de peche compacto e garante, mediante unha dobre CRC32C, a integridade das lecturas por rango dunha soa vez sen falsos positivos.

Fusiona miles de ficheiros pequenos segundo límites de alineación para formar volumes empaquetados de só lectura, elimina o elevado custo dos inodos do sistema de ficheiros subxacente e ofrece un planificador sen estado para seleccionar volumes na recuperación de espazo con ampliación de capacidade.

## Características

- Escritura por engadido alineada: `PackBuilder` admite alineacións en potencias de dous, de 64 bytes a 64 KiB, e encapsula por separado o número, a lonxitude e o encabezado de verificación CRC32C
- Índice de peche compacto: reutiliza o hash perfecto mínimo de [ptr_mph](https://crates.io/crates/ptr_mph) e a codificación de desprazamentos monótonos de [eliasfano](https://crates.io/crates/eliasfano), xunto cunha dobre verificación CRC32C slicing-by-8 no `PackTrailer` de 48 bytes
- Lecturas por rango dunha soa vez sen falsos positivos: `PackIndexRef::locate` e a interface vectorizada por lotes `locate_batch` proporcionan en tempo constante os intervalos de lectura por rango candidatos; `decode_needle_record` verifica estritamente o número, a lonxitude e a CRC32C, polo que as claves inexistentes non devolven falsos positivos
- Vista do volume completo sen copia: `PackView` ofrece iteradores para ler por número e realizar verificacións secuenciais
- Planificación determinística da recuperación: `CompactionPicker` selecciona volumes dentro do orzamento de E/S segundo orde ascendente de taxa de supervivencia, descendente de bytes recuperables e ascendente de número de volume
- Implementación sen ningún `unsafe`, compatible con `no_std` e `alloc`

## Exemplo de uso

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Empaqueta obxectos pequenos cunha alineación de 64 bytes.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Consulta a vista completa do volume sen copia en memoria.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simula unha lectura por rango dunha soa vez desde un sistema remoto mediante o bloque de peche e o índice.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Selecciona de maneira determinística os volumes empaquetados destinados á compresión e recuperación.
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

## Descrición das interfaces

- `PackBuilder`: engade obxectos pequenos e xera unha secuencia de bytes inmutable que inclúe o corpo, o índice de peche e o bloque de peche
- `PackTrailer`: codifica e decodifica un bloque de peche fixo de 48 bytes, verificando o número máxico, a versión, os bits
- `PackIndexRef`: vista de copia cero que só presta o bloque final e o índice final; ofrece `locate` e `span_at_phys`
- `PackView` e `PackIter`: vista de copia cero do volume empacado completo e iterador de comprobación secuencial
- `decode_needle_record`: validación do número, da lonxitude e do CRC32C devoltos por unha lectura de rango remoto individual
- `CompactionPicker`, `CompactionPolicy` e `PackStat`: planificador sen estado para a selección de volumes na recollida
- `Error`: enumeración de erros de construción, análise e validación; implementa `Display` e `core::error::Error`
