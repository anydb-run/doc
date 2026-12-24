# anydb_int

Nucleo di interi a larghezza fissa condiviso dal motore anydb.

Copre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Tutte le operazioni sono controllate: overflow, divisione per zero e shift non validi restituiscono ciascuno un errore distinto.

I nomi dei tipi wrapper sono basati sulla larghezza in bit; `Int16` indica un intero con segno a 16 bit. Nei dialetti SQL, `int2`, `int4` e `int8` sono nominati in base al numero di byte, in modo diverso dalla convenzione basata sulla larghezza in bit di questo modulo: prestare attenzione a questa differenza durante la mappatura tra livelli.

Nessuna dipendenza esterna a runtime; compilato con `#![no_std]`. La formattazione decimale utilizza un buffer sullo stack, mentre il destinatario dell'output è specificato dal chiamante.

## Utilizzo

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Restituisce None in caso di overflow; try_* conserva il motivo specifico dell'errore.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codifica/decodifica binaria utilizza un formato big-endian a larghezza fissa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Il testo decimale viene prodotto tramite Display, riutilizzando internamente un buffer sullo stack.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operazioni aritmetiche controllate, operazioni bit a bit, shift e codifica/decodifica testuale e binaria condivise da tutte e dieci le larghezze.
- `checked_*`: restituisce `None` in caso di overflow o divisione per zero, in linea con il comportamento della libreria standard.
- `try_*`: addizione, sottrazione, moltiplicazione, divisione e resto restituiscono `ExtIntError`, distinguendo tra `OutOfRange` e `DivisionByZero`.
- `parse_text`: analisi decimale con supporto per un segno opzionale; i tipi senza segno rifiutano il segno meno e ignorano gli spazi bianchi ASCII iniziali e finali.
- `ExtIntError`: `InvalidInput` (testo malformato), `OutOfRange` (fuori intervallo), `DivisionByZero` (divisione per zero), `InvalidShift` (shift non valido) e `BufferTooSmall` (buffer di destinazione troppo piccolo).
- `encode_be` / `decode_be`: codifica/decodifica di byte big-endian a larghezza fissa; restituisce un errore in caso di lunghezza non corrispondente.
- `encode_memcmp` / `decode_memcmp`: codifica big-endian che preserva l'ordine, riutilizzabile per chiavi di indicizzazione e scenari analoghi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversioni tra larghezze diverse; restituisce `OutOfRange` in caso di overflow.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipi concreti.
