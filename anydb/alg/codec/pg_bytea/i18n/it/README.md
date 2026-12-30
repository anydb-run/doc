# Codifica e decodifica testuale dei campi binari

Legge il testo esadecimale e il testo con escape di vecchia generazione dei campi binari di PostgreSQL. Per gli input non escapeati, si riutilizza direttamente lo slice originale; per quelli con escape, si riutilizza il buffer del chiamante. Quando si inviano valori del protocollo binario, è possibile passare direttamente i byte originali.

## Utilizzo

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` aggiunge a un buffer esistente del testo esadecimale in minuscolo con prefisso `\x`. `encode` restituisce una nuova stringa. Se non è necessario alcun prefisso, si possono usare `write_hex` o `encode_hex`. Per aggiungere a una stringa esistente numeri senza prefisso, si usa `append_hex`.

`decode` accetta i prefissi `\x` o `\X` e richiede che ogni byte corrisponda a due cifre esadecimali consecutive, senza saltare spazi bianchi. In assenza di prefisso, due backslash rappresentano un singolo backslash; gli escape ottali a tre cifre possono trovarsi solo tra `\000` e `\377`. In caso di errore, il contenuto temporaneo viene svuotato ma ne viene conservata la capacità.

Se è necessario disporre autonomamente del risultato, si usa `decode_owned`. Per elaborare separatamente numeri esadecimali senza prefisso, si usa `decode_hex`. Array e file importati potrebbero aver già elaborato gli escape di livello superiore; il chiamante deve quindi determinare innanzitutto il livello di codifica in cui si trova il campo.

Per produrre testo esadecimale senza prefisso su un file o un terminale, `write_hex_to` effettua la codifica a blocchi nello stack, scrivendo al massimo 512 byte per volta; in caso di errore di scrittura, restituisce immediatamente un errore. Quando l'analisi consente solo escape con una o due cifre esadecimali, si usa `hex_digit` per leggere un singolo carattere, in maiuscolo o minuscolo.
