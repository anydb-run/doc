# anydb_tuple

Επίπεδο κωδικοποίησης/αποκωδικοποίησης μεταξύ τιμών PostgreSQL και μορφής αποθήκευσης TiKV 9: Row Format v2, συγκρίσιμα Datum, `VectorFloat32` και σχετικά λογικά κλειδιά.

Ο τοπικός μηχανισμός εκτέλεσης, η αποθήκευση γραμμών TiKV και το Coprocessor DAG μοιράζονται αυτό το επίπεδο, διασφαλίζοντας πλήρη αναλογία byte προς byte στις εγγραφές και αναγνώσεις. Τα κλειδιά είναι πάντα σχετικά λογικά· το πρόθεμα `x{keyspace}` εισάγεται ή αφαιρείται αποκλειστικά από το `kv/tikv`.

## Χρήση

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Οι τιμές γραμμών χρησιμοποιούν συμπαγές φορτίο v2· για NULL στήλες καταγράφεται μόνο το ID στήλης.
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

  // Ο πυρήνας απόστασης αθροίζει με f32 σύμφωνα με το TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Συγκρίσιμα Datum: αναστροφή bit πρόσημου· τα NaN κινητής υποδιαστολής, μετά την κανονικοποίηση, τοποθετούνται μετά το θετικό άπειρο.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Διασυνδέσεις

### Μορφή γραμμών v2

- `RowColumn`: ID στήλης και συμπαγές φορτίο μιας στήλης· το `None` δηλώνει NULL.
- `encode_row`: για μικρές γραμμές χρησιμοποιεί `u8`/`u16_le`· όταν το ID στήλης υπερβαίνει το 255 ή το φορτίο τα 65535 byte, μεταβαίνει αυτόματα σε μεγάλη γραμμή `u32_le`.
- `encode_row_with_checksum_stream`: γράφει τις κανονικοποιημένες τιμές στηλών κατά αύξουσα σειρά ID σε ροή CRC32, προσθέτει τελικό τμήμα 5 ή 9 byte και δεν διαθέτει ενδιάμεσο buffer καθ' όλη τη διάρκεια.
- `RowV2`: μετά την ανάλυση, διχοτομική αναζήτηση βάσει ID στήλης· τα `get` και `is_null` δεν αποκωδικοποιούν άλλες στήλες· το `verify_checksum_stream` επανυπολογίζει σε ροή και συγκρίνει το τελικό τμήμα.

### Συγκρίσιμα Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: παράγουν αντιστοίχως συγκρίσιμη κωδικοποίηση κλειδιού και συμπαγή κωδικοποίηση τιμής· το `encode_key_li` κωδικοποιεί διαδοχικά πολλαπλές τιμές.
- Η κωδικοποίηση συγκρίσιμων κλειδιών κανονικοποιεί πρώτα το `-0.0` σε `+0.0`, έπειτα κανονικοποιεί όλα τα `NaN` (συμπεριλαμβανομένων των αρνητικών NaN) στο θετικό τυπικό `NaN` και τέλος αντιστρέφει το bit πρόσημου· συνεπώς τα `NaN` είναι μεγαλύτερα από το θετικό άπειρο και ίσα με τον εαυτό τους. Η κωδικοποίηση τιμών διατηρεί το πρόσημο του `-0.0` και το αρχικό φορτίο NaN, εξασφαλίζοντας αναλογία byte προς byte με το TiKV.
- Το μήκος του `COMPACT_BYTES` χρησιμοποιεί το υπογεγραμμένο zig-zag varint του TiKV, όχι το μη υπογεγραμμένο varint.

### Διάνυσμα

- `VectorFloat32` / `VectorFloat32Ref`: διάσταση `u32_le` με συνεχές `f32_le`, κενό διάνυσμα είναι `[0, 0, 0, 0]`.
- Η κατασκευή και η αποκωδικοποίηση απορρίπτουν αυστηρά το `NaN` και το θετικό/αρνητικό άπειρο.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: αθροίσματα `f32` σύμφωνα με το TiKV.
- `l2_norm`: αθροίσματα `f64` σύμφωνα με το pgvector.
- `cosine_distance`: μηδενικό διάνυσμα επιστρέφει `NaN`.

### Λογικό κλειδί

- `encode_i64` / `decode_i64`: big-endian ακέραιος με αναστροφή του ανώτερου bit προσήμου.
- Κλειδί γραμμής: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Κλειδί δείκτη: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || τιμή_στήλης || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(μήκος) | handle`· όταν το μήκος δεν υπερβαίνει τα 9 bytes, το TiKV το αναγνωρίζει λανθασμένα ως παλιά κωδικοποίηση, οπότε απορρίπτονται πολύ σύντομα handle.
- `encode_scope_datum`: το `_scope_id` της Mode A κωδικοποιείται ως `[0x04, u64_be(scope_id)]`· τα `scope_range` / `scope_index_range` δίνουν το ημιανοικτό διάστημα του scope και το άνω φράγμα `u64::MAX` είναι `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: ακολουθία χαρακτήρων TiKV συγκρίσιμη στη μνήμη, ανά 8 bytes σε ομάδες, με συμπλήρωση μηδενικών και σημαία `0xFF - αριθμός_bytes_συμπλήρωσης`.
