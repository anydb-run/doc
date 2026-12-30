# anydb_tuple

PostgreSQL vērtību un TiKV 9 glabāšanas formāta (rindu formāts v2, Comparable Datum, `VectorFloat32` un relatīvie loģiskie atslēgi) kodēšanas/atkodēšanas slānis.

Gan lokālais izpildes dzinējs, gan TiKV rindu glabātuve, gan Coprocessor DAG kopīgi izmanto šo slāni, nodrošinot bailu līmeņa konsekvenci gan rakstīšanai, gan lasīšanai. Atslēgas vienmēr ir relatīvas loģiskās atslēgas; prefiksu `x{keyspace}` ievieto vai noņem tikai `kv/tikv`.

## Lietošana

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Rindu vērtībās tiek izmantota kompaktā v2 noderīgās slodzes daļa; NULL kolonnās tiek reģistrēts tikai kolonnas ID.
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

  // Attāluma kodols tiek summēts ar f32, saskaņā ar TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: zīmes bits tiek invertēts; peldošā komata NaN vērtības tiek normalizētas tā, lai secībā tās atrastos virs pozitīvās bezgalības.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Saskarnes

### Rindas formāts v2

- `RowColumn`: kolonnas ID un kompakta noderīgās slodzes daļa; `None` apzīmē NULL.
- `encode_row`: mazām rindām tiek izmantoti `u8`/`u16_le`; ja kolonnas ID pārsniedz 255 vai noderīgās slodzes apjoms pārsniedz 65535 baitus, automātiski tiek pārslēgts uz lielo rindu formātu `u32_le`.
- `encode_row_with_checksum_stream`: normalizētās kolonnu vērtības augošā kolonnas ID secībā tiek rakstītas straumes CRC32, pievienojot 5 vai 9 baitu beigu daļu, un visa procesa laikā netiek piešķirts starpbufers.
- `RowV2`: pēc parsēšanas kolonnas ID tiek meklētas ar bināro meklēšanu; `get` un `is_null` nedešifrē citas kolonnas. `verify_checksum_stream` straumes režīmā no jauna aprēķina kontrolsummu un salīdzina to ar beigās pievienoto kontrolsummu.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: attiecīgi ģenerē salīdzināmu atslēgas kodējumu un kompaktu vērtības kodējumu; `encode_key_li` ļauj secīgi kodēt vairākas vērtības.
- Salīdzināmā atslēgas kodējumā vispirms `-0.0` tiek normalizēts uz `+0.0`, pēc tam visi `NaN` (arī negatīvie `NaN`) tiek normalizēti uz kanonisko pozitīvo `NaN`, un visbeidzot tiek invertēts zīmes bits; tādēļ `NaN` ir lielāks par pozitīvo bezgalību un vienāds pats ar sevi. Vērtības kodējumā saglabājas `-0.0` zīme un sākotnējais NaN noderīgās slodzes saturs, nodrošinot bailu līmeņa konsekvenci ar TiKV.
- `COMPACT_BYTES` izmantotais garums ir TiKV parakstītais zig-zag mainīgā garuma vesels skaitlis, nevis neparakstīts mainīgā garuma vesels skaitlis.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: sastāv no `u32_le` dimensijas, kam seko secīgas `f32_le` vērtības; tukšs vektors ir `[0, 0, 0, 0]`.
- Konstruēšanas un atkodēšanas laikā `NaN`, kā arī pozitīvā un negatīvā bezgalība tiek stingri noraidīti.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: saskaņā ar TiKV tiek summēti ar `f32`.
- `l2_norm`: saskaņā ar pgvector tiek summēts ar `f64`.
- `cosine_distance`: nulles vektoram atgriež `NaN`.

### Loģiskās atslēgas

- `encode_i64` / `decode_i64`: lielā gala veseli skaitļi, kuru vadošais zīmes bits tiek invertēts.
- Rindas atslēga: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksa atslēga: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kas tiek kodēts kā `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ja garums ir 9 vai mazāk baitu, TiKV to var kļūdaini nolasīt kā vecāka versija kodējumu, tādēļ pārāk īsi rokturi tiek noraidīti.
- `encode_memcmp` / `decode_memcmp`: TiKV atmiņā salīdzināmas virknes tiek sadalītas 8 baitu blokos, nepilnīgie bloki tiek papildināti ar nullēm, un pēc tam tiek pievienots marķieris `0xFF - pad_bytes`.
