# anydb_int

Nucleo di interi a larghezza fissa condiviso dal motore anydb.

Include `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Tutte le operazioni sono controllate: overflow, divisione per zero e spostamenti non validi restituiscono ciascuno un errore distinto.

I nomi dei tipi wrapper seguono la larghezza in bit; `Int16` è un intero con segno a 16 bit. Nei dialetti SQL, `int2`, `int4` e `int8` sono denominati in base al numero di byte, il che differisce dalla convenzione di denominazione basata sulla larghezza in bit di questo modulo: tenere presente questa distinzione durante la mappatura tra i livelli.

Nessuna dipendenza esterna a runtime; compilato con `#![no_std]`. La formattazione decimale utilizza un buffer sullo stack, con la destinazione dell'output scelta dal chiamante.

## Utilizzo

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // L'overflow restituisce None; try_* preserva la causa specifica.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codifica/decodifica binaria utilizza il formato big-endian a larghezza fissa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Il testo decimale viene emesso tramite Display, riutilizzando un buffer sullo stack.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operazioni aritmetiche controllate, operazioni bit a bit, spostamenti e codifica/decodifica testuale/binaria condivise tra tutte e dieci le larghezze.
- `checked_*`: restituisce `None` in caso di overflow o divisione per zero, in coerenza con la libreria standard.
- `try_*`: addizione, sottrazione, moltiplicazione, divisione e resto restituiscono `ExtIntError`, distinguendo `OutOfRange` da `DivisionByZero`.
- `parse_text`: analisi del testo decimale con segno opzionale; i tipi senza segno rifiutano il segno meno, mentre gli spazi bianchi ASCII iniziali e finali vengono ignorati.
- `ExtIntError`: `InvalidInput` (testo malformato), `OutOfRange` (fuori intervallo), `DivisionByZero`, `InvalidShift` e `BufferTooSmall` (buffer di destinazione troppo piccolo).
- `encode_be` / `decode_be`: codifica/decodifica di byte big-endian a larghezza fissa; una discrepanza di lunghezza restituisce un errore.
- `encode_memcmp` / `decode_memcmp`: codifica big-endian che preserva l'ordine, riutilizzabile per chiavi di indice e casi d'uso analoghi.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversioni tra larghezze diverse; i valori fuori intervallo restituiscono `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipi concreti.
