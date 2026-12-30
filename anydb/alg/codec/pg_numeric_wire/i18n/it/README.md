# Codifica e decodifica binaria per numeri decimali

Conversione tra il formato numerico binario di PostgreSQL e i coefficienti decimali. Si leggono e scrivono solo i contenuti dei campi; il prefisso di lunghezza è gestito dal chiamante. I coefficienti interi comuni vengono raggruppati direttamente sullo stack; durante la decodifica si fa riferimento all'input e la stringa decimale viene costruita solo se il valore supera l'intervallo degli interi.

Questo pacchetto gestisce `NUMERIC`. Date, orari e intervalli sono gestiti da [pg_temporal_wire](../../../pg_temporal_wire) all'interno della stessa area di lavoro. La conversione dei tipi del database e la mappatura degli errori di protocollo rimangono in `db/pg/proto`.

## Utilizzo

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Il coefficiente moltiplicato per dieci elevato alla potenza negativa della scala dà il valore effettivo. `write_i128` accetta una scala non negativa; `write_coefficient` accetta una stringa di interi decimali con un eventuale segno positivo o negativo e supporta anche le scale negative. `Special::write` scrive valori non numerici o più/meno infinito. Le scritture vengono aggiunte al buffer esistente; in caso di parametri non validi, il contenuto originale viene mantenuto.

`Numeric::decode` convalida l'intero blocco di dati e restituisce il coefficiente intero e la scala, il testo decimale esatto o un valore speciale. La scala visualizzata non supera 16383; il peso è un intero breve con segno, mentre il numero di gruppi è un intero breve senza segno. Byte in eccesso, gruppi non validi e cifre non nulle che superano la precisione visualizzata generano un errore.
