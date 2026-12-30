# tier_codec

Libreria di codifica/decodifica con compressione a livelli per motori di storage single-core. In base alle caratteristiche di input e allo strato di storage, seleziona tra salvataggio senza modifiche, compressione LZ4 o Zstd.

## Caratteristiche principali

- `LocalTierCodec` può essere utilizzato solo nel thread in cui è stato creato. `with_local_tier_codec` crea un codificatore/decodificatore allineato sullo heap al primo prestito, lo riutilizza per i prestiti successivi nello stesso thread e lo rilascia all'uscita del thread. I prestiti annidati restituiscono `CodecBusy`. La decodifica dei frame grezzi non richiede l'inizializzazione del codificatore/decodificatore.
- Magic number e screening rapido dell'alta entropia: identifica automaticamente i magic number di formati già compressi come JPEG, PNG, WebP, MP4, HEIC, GZIP e ZSTD, bypassandoli direttamente; per i blocchi di input di grandi dimensioni, utilizza FearlessSIMD per campionare la distribuzione statistica e supporta la propagazione di inherited_high_entropy per evitare ricognizioni duplicate.
- Benefici e protezioni: se il tasso di compressione è inferiore a circa il 3,125% o l'input è troppo piccolo, si ritorna automaticamente a Raw; vengono rigorosamente verificati i limiti di decompressione e la finestra di decodifica per prevenire le bomb di decompressione.

## Esempio d'uso

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
