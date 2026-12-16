# anydb_tuple

Το επίπεδο κωδικοποίησης/αποκωδικοποίησης μεταξύ των τιμών του PostgreSQL και της μορφής αποθήκευσης TiKV 9: Μορφή Γραμμής v2, συγκρίσιμα Datum, `VectorFloat32` και σχετικά λογικά κλειδιά.

Ο τοπικός μηχανισμός εκτέλεσης, η αποθήκευση γραμμών TiKV και ο Coprocessor DAG μοιράζονται όλα αυτό το επίπεδο, εγγυώμενοι συμφωνία byte προς byte μεταξύ εγγραφών και αναγνώσεων. Τα κλειδιά είναι πάντα σχετικά λογικά κλειδιά· το προθήκη `x{keyspace}` εισάγεται ή αφαιρείται μόνο από το `kv/tikv`.

## Χρήση

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Οι τιμές γραμμών χρησιμοποιούν συμπαγείς φορτίο v2· οι κενές στήλες καταγράφουν μόνο το αναγνωριστικό στήλης.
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

  // Οι πυρήνες απόστασης συσσωρεύονται σε f32, όπως στο TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Συγκρίσιμο Datum: το bit προσήμου αντιστρέφεται· το NaN των πλωτών αριθμών κανονικοποιείται ώστε να κατατάσσεται πάνω από το θετικό άπειρο.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Διασυνδέσεις

### Μορφή γραμμής v2

- `RowColumn`: το αναγνωριστικό μιας στήλης και το συμπαγές φορτίο· το `None` δηλώνει NULL.
- `encode_row`: οι μικρές γραμμές χρησιμοποιούν `u8`/`u16_le`· όταν το αναγνωριστικό στήλης υπερβαίνει το 255 ή το φορτίο υπερβαίνει τα 65535 byte, μεταβαίνει αυτόματα σε `u32_le` για μεγάλες γραμμές.
- `encode_row_with_checksum_stream`: γράφει κανονικοποιημένες τιμές στηλών σε αύξουσα σειρά αναγνωριστικών στηλών σε ένα ροϊκό CRC32, προσθέτει ένα τελικό τμήμα 5 ή 9 byte και δεν διαθέτει ενδιάμεσο buffer καθ’ όλη τη διαδικασία.
- `RowV2`: μετά την ανάλυση, εκτελεί δυαδική αναζήτηση ανά αναγνωριστικό στήλης· τα `get` και `is_null` δεν αποσυμπιέζουν άλλες στήλες. Το `verify_checksum_stream` επανυπολογίζει το checksum με ροϊκό τρόπο και το συγκρίνει με το τελικό τμήμα.

### Συγκρίσιμο Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: παράγουν αντίστοιχα κωδικοποίηση συγκρίσιμου κλειδιού και συμπαγούς τιμής· το `encode_key_li` κωδικοποιεί διαδοχικά πολλαπλές τιμές.
- Η κωδικοποίηση συγκρίσιμων κλειδιών πρώτα κανονικοποιεί το `-0.0` σε `+0.0`, έπειτα κανονικοποιεί όλα τα `NaN` (συμπεριλαμβανομένου του αρνητικού NaN) στο κανονικό θετικό `NaN` και, τέλος, αντιστρέφει το bit προσήμου· έτσι, το `NaN` συγκρίνεται ως μεγαλύτερο από το θετικό άπειρο και ίσο με τον εαυτό του. Η κωδικοποίηση τιμών διατηρεί το πρόσημο του `-0.0` και το αρχικό φορτίο του NaN, εξασφαλίζοντας συμφωνία byte προς byte με το TiKV.
- Το μήκος στους `COMPACT_BYTES` χρησιμοποιεί το προσημασμένο zig-zag varint του TiKV, όχι ένα μη προσημασμένο varint.

### Διανύσματα

- `VectorFloat32` / `VectorFloat32Ref`: διάσταση `u32_le` ακολουθούμενη από συνεχείς τιμές `f32_le`· ένα άδειο διάνυσμα είναι `[0, 0, 0, 0]`.
- Η κατασκευή και η αποκωδικοποίηση απορρίπτουν αυστηρά τα `NaN` και το θετικό/αρνητικό άπειρο.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: συσσωρεύονται σε `f32`, όπως στο TiKV.
- `l2_norm`: συσσωρεύεται σε `f64`, όπως στο pgvector.
- `cosine_distance`: επιστρέφει `NaN` για μηδενικά διανύσματα.

### Λογικά κλειδιά

- `encode_i64` / `decode_i64`: ακέραιοι big-endian με αναστραμμένο το σημαντικότερο bit προσήμου.
- Κλειδί σειράς: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Κλειδί δείκτη: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, κωδικοποιημένο ως `tail_len | 125 | 1 | 127 | u16_be(length) | handle`· όταν το μήκος είναι 9 byte ή λιγότερο, το TiKV ενδέχεται να το διαβάσει εσφαλμένα ως παλιά κωδικοποίηση, επομένως τα υπερβολικά σύντομα handle απορρίπτονται.
- `encode_scope_datum`: στη Λειτουργία A, το `_scope_id` κωδικοποιείται ως `[0x04, u64_be(scope_id)]`· τα `scope_range` / `scope_index_range` παρέχουν το ημιανοικτό διάστημα για εκείνο το εύρος, με ανώτατο όριο `u64::MAX` κωδικοποιημένο ως `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: συγκρίσιμες συμβολοσειρές εντός μνήμης του TiKV, ομαδοποιημένες σε μπλοκ των 8 byte, συμπληρωμένες με μηδενικά και ακολουθούμενες από έναν δείκτη `0xFF - pad_bytes`.
