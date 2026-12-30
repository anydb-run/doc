# phonetic_code

Βιβλιοθήκη κλασικών αλγορίθμων φωνητικής κωδικοποίησης χωρίς εξωτερικές εξαρτήσεις και με `no_std`, πλήρως ευθυγραμμισμένη ως προς τους κανόνες και τη σειρά εξόδου με το `contrib/fuzzystrmatch` του PostgreSQL, περιλαμβάνοντας Soundex, μονό Metaphone, Double Metaphone και τον εξαψήφιο φωνητικό κωδικό Daitch-Mokotoff.

- [Χαρακτηριστικά](#χαρακτηριστικά)
- [Παράδειγμα χρήσης](#παράδειγμα-χρήσης)
- [Περιγραφή διεπαφών](#περιγραφή-διεπαφών)

## Χαρακτηριστικά

- Καμία εξωτερική εξάρτηση, κανένας κώδικας `unsafe`· απαιτούνται μόνο τα `core` και `alloc`
- Το `soundex` επιστρέφει κωδικοποίηση τεσσάρων byte· όταν δεν υπάρχουν γράμματα ASCII, επιστρέφει τέσσερα byte μηδενικά, με συμπεριφορά ίδια με του PostgreSQL
- Το `soundex_difference` μετρά τον αριθμό των θέσεων όπου δύο κωδικοποιήσεις Soundex ταυτίζονται κατά bit (`0..=4`)
- Το `metaphone` επαληθεύει αυστηρά το όριο των 255 byte για το μήκος εισόδου και εξόδου και επιστρέφει σφάλμα μέσω του `PhoneticErr`
- Το `double_metaphone` αποκωδικοποιεί τα `Ç`/`ç` και `Ñ`/`ñ` ως χαρακτήρες UTF-8 και εξαλείφει συγκρούσεις μη λατινικών πρώτων byte, επιστρέφοντας έναν κύριο κωδικό τεσσάρων byte και προαιρετικά έναν διαφορετικό εναλλακτικό κωδικό
- Το `daitch_mokotoff` δημιουργεί φέτες βάσει των κανόνων ομαδοποίησης πρώτων byte και εξάγει όλους τους εξαψήφιους φωνητικούς κωδικούς σύμφωνα με τη σειρά διέλευσης δέντρου του PostgreSQL

## Παράδειγμα χρήσης

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Υπολογισμός της κωδικοποίησης Soundex τεσσάρων byte και της ομοιότητας κατά bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Υπολογισμός του μονού Metaphone και επαλήθευση του ορίου των 255 byte και του περιορισμού μη μηδενικής εξόδου.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Υπολογισμός του κύριου κωδικού Double Metaphone, του προαιρετικού εναλλακτικού κωδικού και του αποτελέσματος κανονικοποίησης UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("γεια"), (String::new(), None));

  // Εξαγωγή των εξαψήφιων φωνητικών κωδικών Daitch-Mokotoff σύμφωνα με τη σειρά του PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Περιγραφή διεπαφών

- `soundex(input: &str) -> [u8; 4]`: Δημιουργεί κωδικοποίηση Soundex τεσσάρων byte (επιστρέφει `[0; 4]` όταν δεν υπάρχουν γράμματα ASCII)
- `soundex_difference(left: &str, right: &str) -> u8`: Υπολογίζει τον αριθμό των θέσεων όπου δύο κωδικοποιήσεις Soundex ταυτίζονται (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: Δημιουργεί το μονό Metaphone, περιορίζοντας την είσοδο και την έξοδο σε το πολύ 255 byte
- `double_metaphone(input: &str) -> (String, Option<String>)`: Δημιουργεί έναν κύριο κωδικό τεσσάρων byte και προαιρετικά έναν διαφορετικό εναλλακτικό κωδικό
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: Δημιουργεί όλους τους εξαψήφιους φωνητικούς κωδικούς Daitch-Mokotoff σύμφωνα με τη σειρά του PostgreSQL
- `PhoneticErr`: Απαρίθμηση σφαλμάτων που περιλαμβάνει τα `InputTooLong`, `OutputTooLong` και `ZeroOutputLen` και υλοποιεί τα `Display` και `core::error::Error`
