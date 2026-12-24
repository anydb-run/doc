# anydb_tuple

Επίπεδο κωδικοποίησης/αποκωδικοποίησης μεταξύ των τιμών PostgreSQL και της μορφής αποθήκευσης TiKV 9 (μορφή γραμμής v2, Comparable Datum, `VectorFloat32` και σχετικά λογικά κλειδιά).

Ο τοπικός μηχανισμός εκτέλεσης, η αποθήκευση γραμμών TiKV και το Coprocessor DAG μοιράζονται όλα αυτό το επίπεδο, διασφαλίζοντας συμβατότητα σε επίπεδο byte στις εγγραφές και στις αναγνώσεις. Τα κλειδιά είναι πάντοτε σχετικά λογικά· το πρόθεμα `x{keyspace}` εισάγεται ή αφαιρείται αποκλειστικά από το `kv/tikv`.

## Χρήση

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Οι τιμές γραμμών χρησιμοποιούν συμπαγές ωφέλιμο φορτίο v2· για NULL στήλες καταγράφεται μόνο το ID στήλης.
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

  // Ο πυρήνας απόστασης αθροίζει σε f32, σύμφωνα με το TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: αναστροφή bit προσήμου· τα NaN πλωτής ακριβείας κανονικοποιούνται ώστε να ταξινομούνται πάνω από το θετικό άπειρο.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Διασυνδέσεις

### Μορφή γραμμής v2

- `RowColumn`: το ID της στήλης και το συμπαγές ωφέλιμο φορτίο· το `None` δηλώνει NULL.
- `encode_row`: για μικρές γραμμές χρησιμοποιούνται τα `u8`/`u16_le`· όταν το ID της στήλης υπερβαίνει το 255 ή το ωφέλιμο φορτίο ξεπερνά τα 65535 byte, γίνεται αυτόματη μετάβαση στη μορφή μεγάλης γραμμής `u32_le`.
- `encode_row_with_checksum_stream`: γράφει τις κανονικοποιημένες τιμές των στηλών σε ροή CRC32 κατά αύξουσα σειρά ID στηλών, προσθέτει τελικό τμήμα 5 ή 9 byte και δεν εκχωρεί ενδιάμεσο buffer.
- `RowV2`: μετά την ανάλυση, εκτελεί δυαδική αναζήτηση βάσει ID στηλών· οι `get` και `is_null` δεν αποκαθιστούν άλλες στήλες. Η `verify_checksum_stream` επανυπολογίζει το checksum σε ροή και το συγκρίνει με το checksum του τελικού τμήματος.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: παράγουν, αντίστοιχα, συγκρίσιμη κωδικοποίηση κλειδιού και συμπαγή κωδικοποίηση τιμής· η `encode_key_li` μπορεί να κωδικοποιεί διαδοχικά πολλές τιμές.
- Η συγκρίσιμη κωδικοποίηση κλειδιού κανονικοποιεί πρώτα το `-0.0` σε `+0.0`, στη συνέχεια κανονικοποιεί όλα τα `NaN` (συμπεριλαμβανομένων των αρνητικών NaN) σε τυπικό θετικό `NaN` και τέλος αναστρέφει το bit προσήμου· επομένως, το `NaN` είναι μεγαλύτερο από το θετικό άπειρο και ίσο με τον εαυτό του. Η κωδικοποίηση τιμής διατηρεί το πρόσημο του `-0.0` και το αρχικό ωφέλιμο φορτίο NaN, διασφαλίζοντας byte-προς-byte συμβατότητα με το TiKV.
- Το μήκος στο `COMPACT_BYTES` χρησιμοποιεί το προσημασμένο zig-zag μεταβλητού μήκους ακέραιο του TiKV, και όχι το μη προσημασμένο μεταβλητού μήκους ακέραιο.

### Διανύσματα

- `VectorFloat32` / `VectorFloat32Ref`: αποτελείται από διάσταση `u32_le` ακολουθούμενη από διαδοχικές τιμές `f32_le`· το κενό διάνυσμα είναι `[0, 0, 0, 0]`.
- Κατά τη δημιουργία και την αποκωδικοποίηση, απορρίπτονται αυστηρά τα `NaN` και το θετικό/αρνητικό άπειρο.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: σε συμβατότητα με το TiKV, χρησιμοποιούν συσσώρευση με `f32`.
- `l2_norm`: σε συμβατότητα με το pgvector, χρησιμοποιεί συσσώρευση με `f64`.
- `cosine_distance`: επιστρέφει `NaN` για μηδενικό διάνυσμα.

### Λογικά κλειδιά

- `encode_i64` / `decode_i64`: ακέραιος big-endian με αναστροφή του σημαντικότερου bit προσήμου.
- Κλειδί σειράς: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Κλειδί ευρετηρίου: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, κωδικοποιείται ως `tail_len | 125 | 1 | 127 | u16_be(length) | handle`· όταν το μήκος είναι 9 byte ή μικρότερο, το TiKV ενδέχεται να το ερμηνεύσει λανθασμένα ως κωδικοποίηση παλαιάς έκδοσης, επομένως τα υπερβολικά σύντομα handle απορρίπτονται.
- `encode_memcmp` / `decode_memcmp`: συγκρίσιμες συμβολοσειρές μνήμης του TiKV, χωρισμένες σε μπλοκ των 8 byte· τα τμήματα που δεν συμπληρώνουν πλήρες μπλοκ συμπληρώνονται με μηδενικά, ακολουθούμενα από το σημάδι `0xFF - pad_bytes`.
