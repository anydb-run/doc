# anydb_tuple

Kodēšanas/dekodēšanas slānis starp PostgreSQL vērtībām un TiKV 9 glabāšanas formātu: Rindu formāts v2, salīdzināms datums, `VectorFloat32` un relatīvās loģiskās atslēgas.

Lokālais izpildes dzinējs, TiKV rindu glabātuve un Coprocessor DAG kopīgi izmanto šo slāni, garantējot baitu pa baitam konsistenci starp rakstīšanu un lasīšanu. Atslēgas vienmēr ir relatīvas loģiskās atslēgas; prefiksu `x{keyspace}` ievieto vai noņem tikai `kv/tikv`.

## Izmantošana

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rindu vērtības izmanto kompaktus v2 ielādējumus; NULL kolonnas reģistrē tikai kolonnas ID.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // Attāluma kodoli tiek summēti kā f32, tāpat kā TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Salīdzināms datums: zīmes bits tiek invertēts; peldošās komata skaitļu NaN tiek normalizēts tā, lai tas sakārtotos virs pozitīvās bezgalības.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Saskarnes

### Rindas formāts v2

- `RowColumn`: kolonnas ID un kompakts saturs; `None` apzīmē NULL.
- `encode_row`: mazas rindas izmanto `u8`/`u16_le`; kad kolonnas ID pārsniedz 255 vai saturs pārsniedz 65535 baitus, tas automātiski pārslēdzas uz lielas rindas `u32_le`.
- `encode_row_with_checksum_stream`: ieraksta normalizētas kolonnu vērtības augošā kolonnas-ID secībā plūsmas CRC32, pievieno 5 vai 9 baitu pēdējo daļu un visā procesā neizveido starpuzglabāšanas buferi.
- `RowV2`: pēc parsēšanas veic bināro meklēšanu pēc kolonnas ID; `get` un `is_null` neizveido deserializāciju citām kolonnām. `verify_checksum_stream` atkārtoti aprēķina kontrolsummu plūsmas veidā un salīdzina to ar pēdējo daļu.

### Salīdzināms datums

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ģenerē salīdzināmu atslēgu kodējumu un kompaktu vērtību kodējumu attiecīgi; `encode_key_li` kodē vairākas vērtības secīgi.
- Salīdzināmo atslēgu kodēšana vispirms normalizē `-0.0` uz `+0.0`, pēc tam normalizē visus `NaN` (ieskaitot negatīvo NaN) uz kanonisko pozitīvo `NaN` un visbeidzot apgriež zīmes bitu; tādējādi `NaN` tiek salīdzināts kā lielāks par pozitīvo bezgalību un vienāds pats ar sevi. Vērtību kodēšana saglabā `-0.0` zīmi un sākotnējo NaN lietderīgo slodzi, nodrošinot baitu pa baitam saskanību ar TiKV.
- Garums `COMPACT_BYTES` izmanto TiKV parakstīto zig-zag varint, nevis neparakstītu varint.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimensija, kam seko nepārtrauktas `f32_le` vērtības; tukšs vektors ir `[0, 0, 0, 0]`.
- Konstruēšana un dekodēšana stingri noraida `NaN` un pozitīvo/negatīvo bezgalību.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: kumulācija tipā `f32`, tāpat kā TiKV.
- `l2_norm`: kumulācija tipā `f64`, tāpat kā pgvector.
- `cosine_distance`: nulles vektoriem atgriež `NaN`.

### Loģiskās atslēgas

- `encode_i64` / `decode_i64`: lielo galu veseli skaitļi, kuru vecākais zīmes bits ir apgriezts.
- Rindas atslēga: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksa atslēga: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodēts kā `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ja garums ir 9 baiti vai mazāk, TiKV to var nepareizi nolasīt kā iepriekšējo kodējumu, tāpēc pārāk īsi rokturi tiek noraidīti.
- `encode_scope_datum`: A režīmā `_scope_id` tiek kodēts kā `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` dod šī apgabala pusatvērto intervālu, kura augšējā robeža `u64::MAX` tiek kodēta kā `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV atmiņā salīdzināmas virknes, kas grupētas 8 baitu blokos, papildinātas ar nullēm un kurām seko `0xFF - pad_bytes` marķieris.
