# blob_pack

Βιβλιοθήκη αμετάβλητων συσκευασμένων τόμων για αποθήκευση αντικειμένων τεράστιου όγκου μικρών αρχείων και καταγραφές τύπου key-value, υλοποιημένη εξ ολοκλήρου με ασφαλές Rust και συμβατή με το `no_std`. Συνδυάζει τα [ptr_mph](https://crates.io/crates/ptr_mph) και τα [eliasfano](https://crates.io/crates/eliasfano) για τη δημιουργία συμπαγών επιμέρους καταλόγων, ενώ διασφαλίζει την ακεραιότητα κάθε ανάγνωσης εύρους και μηδενικά ψευδώς θετικά αποτελέσματα μέσω διπλού ελέγχου CRC32C.

Συνδυάζει δεκάδες χιλιάδων μικρών αρχείων σύμφωνα με τα όρια ευθυγράμμισης σε αναγνώσιμους μόνο συσκευασμένους τόμους, εξαλείφοντας το κόστος αμέτρητων inode στο υποκείμενο σύστημα αρχείων και παρέχοντας έναν καθαρά αναπόλητο προγραμματιστή επιλογής τόμου για ανάκτηση χωρητικότητας μέσω μεγέθυνσης.

## Χαρακτηριστικά

- Ευθυγραμμισμένη προσθήκη εγγραφών: το `PackBuilder` υποστηρίζει ευθυγράμμιση με δυνάμεις του 2 από 64 byte έως 64 KiB, συσκευάζοντας διαδοχικά τον αριθμό, το μήκος και την κεφαλίδα επαλήθευσης CRC32C
- Συμπαγείς επιμέρους κατάλογοι: επαναχρησιμοποιεί το ελάχιστο τέλειο hashing του [ptr_mph](https://crates.io/crates/ptr_mph) και τη μονότονη κωδικοποίηση μετατόπισης του [eliasfano](https://crates.io/crates/eliasfano), σε συνδυασμό με διπλό έλεγχο CRC32C μέσω slicing-by-8 στο `PackTrailer` των 48 byte
- Μηδενικά ψευδώς θετικά σε ανάγνωση εύρους: το `PackIndexRef::locate` και η διανυσματική διεπαφή μαζικής επεξεργασίας `locate_batch` προσδιορίζουν σε σταθερό χρόνο τα υποψήφια εύρη ανάγνωσης, ενώ το `decode_needle_record` επαληθεύει αυστηρά τον αριθμό, το μήκος και το CRC32C, ώστε τα μη υπαρκτά κλειδιά να μην επιστρέφουν ψευδώς θετικά αποτελέσματα
- Προβολή ολόκληρου του τόμου χωρίς αντιγραφή: το `PackView` παρέχει ανάγνωση ανά αριθμό και διαδοχικό επαναλήπτη επαλήθευσης
- Αποφασιστικός προγραμματισμός ανάκτησης: ο `CompactionPicker` επιλέγει τόμους εντός του προϋπολογισμού IO, ταξινομώντας τους κατά αύξουσα επιβίωση, κατά φθίνουσα ανακτήσιμη χωρητικότητα σε byte και κατά αύξοντα αριθμό τόμου
- Υλοποίηση χωρίς `unsafe`, με υποστήριξη `no_std` και `alloc`

## Παράδειγμα χρήσης

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Συσκευασία μικρών αντικειμένων με ευθυγράμμιση 64 byte.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Ερωτήσεις μέσω προβολής ολόκληρου του τόμου χωρίς αντιγραφή στη μνήμη.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Προσομοίωση απομακρυσμένης ανάγνωσης εύρους σε μία πράξη βάσει του τελικού μπλοκ και του καταλόγου.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Αποφασιστική επιλογή συσκευασμένων τόμων για συμπίεση και ανάκτηση.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Περιγραφή διεπαφών

- `PackBuilder`: προσθέτει μικρά αντικείμενα και παράγει μια αμετάβλητη ακολουθία byte που περιλαμβάνει το κύριο περιεχόμενο, τον επιμέρους κατάλογο και το τελικό μπλοκ
- `PackTrailer`: κωδικοποίηση και αποκωδικοποίηση του σταθερού τελικού μπλοκ των 48 byte, επαληθεύοντας το αναγνωριστικό, την έκδοση, τα κρατημένα bits, την ευθυγράμμιση και το CRC32C
- `PackIndexRef`: προβολή χωρίς αντιγραφή που απλώς παραπέμπει στο τελικό μπλοκ και στον επιμέρους κατάλογο, προσφέροντας τα `locate` και `span_at_phys`
- `PackView` και `PackIter`: προβολή χωρίς αντιγραφή του πλήρους συσκευασμένου τόμου και διαδοχικός επαναλήπτης επαλήθευσης
- `decode_needle_record`: επαληθεύει τον αριθμό, το μήκος και το CRC32C μιας εγγραφής που επιστρέφεται από απομακρυσμένη ανάγνωση εύρους
- `CompactionPicker`, `CompactionPolicy` και `PackStat`: αναπόλητος προγραμματιστής επιλογής τόμου για ανάκτηση
- `Error`: απαρίθμηση σφαλμάτων κατά τη δημιουργία, την ανάλυση και την επαλήθευση, με υλοποίηση των `Display` και `core::error::Error`
