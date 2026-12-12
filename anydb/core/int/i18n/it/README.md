# anydb_int

Nucleo intero a larghezza fissa condiviso tra tutti i motori anydb.

Copre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Tutte le operazioni includono controlli: overflow, divisione per zero e spostamenti non validi restituiscono ciascuno un errore esplicito.

I nomi dei tipi wrapper sono basati sulla larghezza in bit: `Int16` indica un numero con segno a 16 bit. I tipi SQL `int2`, `int4` e `int8` sono nominati per numero di byte e differiscono dalla convenzione per larghezza in bit di questo modulo; prestare attenzione alla distinzione durante la mappatura tra livelli.

Nessuna dipendenza esterna a runtime; utilizza `#![no_std]`. La formattazione decimale usa un buffer sullo stack, mentre la destinazione dell'output è decisa dal chiamante.

## Utilizzo

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // L'overflow restituisce None; try_* conserva il motivo specifico.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codifica e decodifica binaria utilizzano il formato big-endian a larghezza fissa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Il testo decimale viene prodotto tramite Display, riutilizzando internamente il buffer sullo stack.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfacce

- `ExtInt`: operazioni con controllo, operazioni bitwise, spostamenti e codifica/decodifica testuale e binaria condivise per tutte e dieci le larghezze.
- `checked_*`: in caso di overflow o divisione per zero restituisce `None`, in modo coerente con la libreria standard.
- `try_*`: addizione, sottrazione, moltiplicazione, divisione e resto restituiscono `ExtIntError`, distinguendo tra `OutOfRange` e `DivisionByZero`.
- `parse_text`: analizza il testo decimale e supporta un segno opzionale; i tipi senza segno rifiutano il segno e ignorano gli spazi ASCII iniziali e finali.
- `ExtIntError`: `InvalidInput` (testo non valido), `OutOfRange` (fuori intervallo), `DivisionByZero`, `InvalidShift` e `BufferTooSmall` (buffer di destinazione insufficiente).
- `encode_be` / `decode_be`: codifica e decodifica di byte in formato big-endian a larghezza fissa; una lunghezza non corrispondente restituisce un errore.
- `encode_memcmp` / `decode_memcmp`: codifica big-endian che preserva l'ordine, riutilizzabile per scenari come le chiavi di indice.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversioni tra larghezze diverse; l'overflow restituisce `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipi concreti.
