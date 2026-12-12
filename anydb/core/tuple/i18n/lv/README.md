# anydb_tuple

PostgreSQL vērtību un TiKV 9 glabāšanas formāta kodēšanas un dekodēšanas slānis: Rindu formāts v2, salīdzināmi Datum, `VectorFloat32` un relatīvie loģiskie atslēgi.

Vietējais izpildes dzinējs, TiKV rindu glabātuve un Coprocessor DAG kopīgi izmanto šo slāni, garantējot, ka rakstīšana un lasīšana atbilst bitu precizitātei. Atslēgas vienmēr ir relatīvie loģiskie atslēgi, un prefiksu `x{keyspace}` ievieto vai noņem tikai `kv/tikv`.

## Lietošana

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rindu vērtībās tiek izmantots kompakts v2 ielāds, NULL kolonnās tiek reģistrēts tikai kolonnas ID.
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

  // Attāluma kodols tiek summēts ar f32, kā to dara TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Salīdzināms Datum: zīmes bits tiek invertēts, peldošā komata NaN vērtības pēc normalizēšanas tiek izvietotas virs pozitīvās bezgalības.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfeiss

### Rindu formāts v2

- `RowColumn`: kolonnas ID un kompakts ielāds; `None` apzīmē NULL.
- `encode_row`: mazām rindām tiek izmantoti `u8`/`u16_le`; ja kolonnas ID pārsniedz 255 vai ielāds pārsniedz 65535 baitus, tiek automātiski pārslēgts uz lielo rindu formātu `u32_le`.
- `encode_row_with_checksum_stream`: normalizētās kolonnu vērtības augošā kolonnas ID secībā tiek pierakstītas straumes CRC32 aprēķināšanā; beigās tiek pievienots 5 vai 9 baitu noslēguma bloks, un starpā netiek piešķirts neviens buferis.
- `RowV2`: pēc parsēšanas kolonnas ID tiek meklētas ar bināro meklēšanu; `get` un `is_null` nedekodē citas kolonnas. `verify_checksum_stream` straumē pārrēķina un salīdzina kontrolsummu.

### Salīdzināmi Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: attiecīgi ģenerē salīdzināmu atslēgas kodējumu un kompakto vērtības kodējumu; `encode_key_li` secīgi kodē vairākas vērtības.
- Salīdzināmā atslēgas kodēšanas laikā `-0.0` vispirms tiek normalizēts uz `+0.0`, pēc tam visi `NaN` (ieskaitot negatīvos NaN) tiek normalizēti uz pozitīvo standarta `NaN`, un beigās tiek invertēts zīmes bits. Tādējādi `NaN` ir lielāks par pozitī
- `COMPACT_BYTES` garumam tiek izmantots TiKV ar zīmēm zig-zag varint, nevis bez zīmēm varint.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimensija un nepārtraukti `f32_le`; tukšs vektors ir `[0, 0, 0, 0]`.
- Konstrukcija un dekodēšana stingri noraida `NaN` un pozitīvo vai negatīvo bezgalību.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: saskaņā ar TiKV tiek uzkrāti ar `f32`.
- `l2_norm`: saskaņā ar pgvector tiek uzkrāts ar `f64`.
- `cosine_distance`: nulles vektoram atgriež `NaN`.

### Loģiskās atslēgas

- `encode_i64` / `decode_i64`: big-endian vesels skaitlis ar apgrieztu augstāko zīmju bitu.
- Rindas atslēga: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksa atslēga: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolonnas vērtība || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(garums) | handle`; ja garums nepārsniedz 9 baitus, TiKV to kļūdaini interpretē kā veco kodējumu, tāpēc pārāk īss handle tiek noraidīts.
- `encode_scope_datum`: Mode A `_scope_id` tiek kodēts kā `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` norāda šī apgabala pusotverto intervālu, `u64::MAX` augšējā robeža ir `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV atmiņā salīdzināmas virknes, pa 8 baitu grupām, aizpildītas ar nullēm, ar marķieri `0xFF - aizpildīto baitu skaits`.
