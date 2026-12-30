# fsst_str

Βιβλιοθήκη συμπίεσης σύντομων συμβολοσειρών βασισμένη στον αλγόριθμο στατικού πίνακα συμβόλων FSST, με υποστήριξη ανεξάρτητης αποσυμπίεσης μεμονωμένων εγγραφών και περιβάλλοντος χωρίς τυπική βιβλιοθήκη.

Κατάλληλη για σύντομα κείμενα υψηλής επαναληψιμότητας, όπως URL, διαδρομές αρχείων, κλειδιά tenants και πεδία καταγραφών.

Χρησιμοποιεί το [fearless_simd](https://crates.io/crates/fearless_simd) για την ανίχνευση byte escape, ακολουθώντας διαδρομή αντιγραφής συμβόλων χωρίς διακλαδώσεις σε μπλοκ δεδομένων χωρίς byte escape.

${ ./bench.md }

## Χαρακτηριστικά

- Ανεξάρτητη αποσυμπίεση μεμονωμένης σύντομης συμβολοσειράς, χωρίς αποσυμπίεση ολόκληρου του μπλοκ δεδομένων
- Πολλαπλοί κύκλοι επαναληπτικής εκπαίδευσης του στατικού πίνακα συμβόλων, με επιλογή συχνών σύντομων συμβολοσειρών βάσει οφέλους
- Ντετερμινιστική συμπαγής σειριοποίηση του πίνακα συμβόλων με αυστηρό έλεγχο μορφής· κατεστραμμένη είσοδος επιστρέφει σφάλμα χωρίς κατάρρευση
- Η ανίχνευση byte escape χρησιμοποιεί φορητό και ασφαλές SIMD· η ανίχνευση συνόλου εντολών κατά την εκτέλεση είναι ενεργοποιημένη από προεπιλογή. Απενεργοποιώντας τα προεπιλεγμένα χαρακτηριστικά, η βιβλιοθήκη μπορεί να χρησιμοποιηθεί σε περιβάλλον χωρίς τυπική βιβλιοθήκη
- Κανένας ανασφαλής κώδικας, κανένα πρόσθετο εξάρτημα εκτέλεσης

## Παράδειγμα χρήσης

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Εκπαίδευση του στατικού πίνακα συμβόλων από δείγματα
  let compressor = Compressor::train(&sample_li);
  // Σειριοποίηση του πίνακα συμβόλων και αυστηρός έλεγχος της αποσειριοποίησης
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Επαναχρησιμοποίηση του buffer εξόδου για συμπίεση και αποσυμπίεση
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Περιγραφή διεπαφών

### Compressor

- `train`：Δέχεται slice δειγμάτων, εκτελεί πολλαπλούς κύκλους επαναληπτικής εκπαίδευσης και κατασκευάζει τον συμπιεστή
- `compress`：Εκκαθαρίζει το buffer εξόδου και εγγράφει τη συμπιεσμένη ροή byte, διευκολύνοντας την επαναχρησιμοποίηση σε κύκλους
- `compress_vec`：Συμπιέζει και επιστρέφει νέο κατανεμημένο πίνακα byte
- `decompressor`：Δημιουργεί ανεξάρτητο αποσυμπιεστή που μοιράζεται τον ίδιο πίνακα συμβόλων
- `symbol_count`：Επιστρέφει τον αριθμό συμβόλων του τρέχοντος πίνακα συμβόλων

### Decompressor

- `to_bytes`：Εξαγάγει τον πίνακα συμβόλων ως ντετερμινιστική ακολουθία byte
- `from_bytes`：Μετά από έλεγχο μαγικού αριθμού, έκδοσης, μήκους και ορίων φορτίου, φορτώνει τον πίνακα συμβόλων
- `decompress`：Εκκαθαρίζει το buffer εξόδου και εκτελεί ανεξάρτητη αποσυμπίεση μεμονωμένης εγγραφής
- `decompress_vec`：Αποσυμπιέζει και επιστρέφει νέο κατανεμημένο πίνακα byte
- `symbol_count`：Επιστρέφει τον αριθμό συμβόλων του τρέχοντος πίνακα συμβόλων

### Error

- `InvalidFormat`：Μη έγκυρος μαγικός αριθμός, έκδοση ή διάταξη byte στο τέλος
- `Truncated`：Μεταδεδομένα πίνακα, φορτίο πίνακα ή ροή byte escape έχουν υποστεί περικοπή
- `InvalidSymbolCode`：Η συμπιεσμένη ροή παραπέμπει σε κωδικό εκτός του εύρους του τρέχοντος πίνακα συμβόλων
- `InvalidTable`：Ο σειριοποιημένος πίνακας συμβόλων δηλώνει μη έγκυρο μήκος συμβόλου
