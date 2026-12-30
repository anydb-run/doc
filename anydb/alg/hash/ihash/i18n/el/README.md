# ihash

Δια-πλατφόρμα βιβλιοθήκη hash μη κρυπτογραφικού χαρακτήρα, βασισμένη στη συνάρτηση στροφής του AES, με υποστήριξη εκτεταμένης εξόδου και προσπελάσιμης ροής κρυπτογράφησης.

Σε πραγματικές μετρήσεις σε 6 μηχανές `x86_64` και `aarch64`, η απόδοση (throughput) για φέτες πλήρους μήκους κατετάγη πρώτη ανάμεσα στους 16 αλγορίθμους που δοκιμάστηκαν, το `HashMap` κατετάγη πρώτο ανάμεσα στους αλγορίθμους που πέρασαν τους ποιοτικούς ελέγχους, και τα 32 / 64 / 128 / 256 bit πέρασαν όλα χωρίς καμία αποτυχία και τις 20 σουίτες στατιστικών ποιοτικών ελέγχων του [smhasher3](https://crates.io/crates/smhasher3) (για μη κρυπτογραφική χρήση· δεν παρέχεται κρυπτογραφική εγγύηση ανθεκτικότητας σε συγκρούσεις).

Οι γενικοί μη κρυπτογραφικοί κατακερματισμοί αντιμετωπίζουν συχνά δύο τύπους μηχανικών συμβιβασμών:

- Υλοποιήσεις που στοχεύουν αποκλειστικά στο βάθος hash table δεν εγγυώνται συνεπή αποτελέσματα δια-αρχιτεκτονικά.
- Υλοποιήσεις αποκλειστικά για καταστάσεις εντολών υλικού, που δεν μεταφράζονται σε WebAssembly ή περιβάλλον χωρίς επεκτάσεις AES.

`ihash` παρέχει συνόψεις με συνεπές πρόθεμα 32 / 64 / 128 / 256 bit, ροή κλειδιού (key stream) μεταβλητού μήκους και κατάσταση πίνακα κατακερματισμού 8 byte.

Οι εξόδους είναι bit-ίδιες μεταξύ `x86_64`, `x86`, `aarch64`, του ενσωματωμένου υποστηρικτικού μηχανισμού T-table με scalar υπολογισμούς ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) και του καθαρά λογισμικού διανυσματικού υπολογισμού για CPU ([fearless_simd](https://docs.rs/fearless_simd)), υποστηρίζοντας το `#![no_std]` και εξαγωγή μέσω C ABI.

${ ./bench/overview.md }

## Χρήση

Ο πλήρης παραδειγματικός κώδικας βρίσκεται στο [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), εντολή εκτέλεσης:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Προεπιλεγμένο API χωρίς seed (ντετερμινιστικό & bit-ακριβές σε x86_64, aarch64 και καθαρό CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Κατακερματισμός επεκτάσιμης εξόδου (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Κρυπταλγόριθμος ροής με δυνατότητα προσπέλασης (προεπιλεγμένο κλειδί χωρίς seed ή keystream με seed).
  let mut buf_li = *b"γρήγορη μη κρυπτογραφική κρυπτογράφηση ροής";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("ροή  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Κατακερματιστής με κατάσταση και HashMap / HashSet τυπικού στυλ.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("κατακερματιστής  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "χάρτης/σύνολο = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Προαιρετική εφεδρική λύση SIMD καθαρού CPU (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Ρύθμιση μεταγλώττισης

Συνιστάται η ενεργοποίηση των χαρακτηριστικών hardware AES και βασικών SIMD στο `.cargo/config.toml` στη ρίζα του project ή χώρου εργασίας:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Γιατί χρειάζεται η ενεργοποίηση;

- Το Rust μεταγράφει από προεπιλογή μόνο με τη βασική γραμμή εντολών· χωρίς `+aes`, το hardware AES διαδίδεται μέσω πίνακα δείκτες συναρτήσεων (function pointer table) σε runtime, και ο μεταγλωττιστής δεν μπορεί να το inline στο probing loop του `HashMap` ούτε στα call sites σύντομων κλειδιών `<= 128 B`.
- Με ενεργοποίηση, τα `0..=128 B` inline-άρονται άμεσα ως native AES instructions δια-κρίωματος (cross-crate)· με `std` ενεργό, το `x86_64` για `> 128 B` εντάσσει αυτόματα σε runtime σε `AVX + AES`, `AVX2 + VAES` ή `AVX-512F + VAES`.
- Διάδοση υλικού: Intel Westmere (2010), AMD Bulldozer (2011) και μεταγενέστερα `x86_64`, καθώς και mainstream επεξεργαστές `aarch64` για διακομιστές, desktop και φορητές συσκευές διαθέτουν εγγενώς υλικό AES.
- Περιβάλλον χωρίς hardware AES: αφήνοντας εκτός `rustflags` χρησιμοποιείται αυτόματα το ενσωματωμένο scalar T-table fallback· `RISC-V` και `WebAssembly` δεν απαιτούν επιπλέον ρύθμιση· για SIMD καθαρού CPU, ενεργοποιήστε το feature `cpu` και καλέστε `ihash::cpu`.

## Διεπαφή

### Προεπιδιασμοσμένο interface χωρίς seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, υλοποιεί `std::io::Read` όταν είναι ενεργό το `std`
- `IHasher`: `new()`, `finish_u128()`, υλοποιεί `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (κάθε thread έχει τυχαιοποιημένο ανεξάρτητο seed υπό `std`, fallback seed `0` υπό `no_std`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (με την ενεργοποίηση του `std`, παρέχονται βάσει `hashbrown`, υποστηρίζοντας `new()` και `with_capacity(cap)`)

### Module ρητού σπόρου

Με σταθερό seed `u64`, καλέστε τις αντίστοιχες συναρτήσεις υπό `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (παράγονται από `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (οι δύο τελευταίες απαιτούν `std`)

### Εφεδρικό καθαρού λογισμικού και διεπαφή C

- `ihash::cpu` (απαιτεί feature `cpu`): αντικατοπτρίζει όλες τις συναρτήσεις του root module, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (απαιτεί `std`, κοινοποιεί `HashMapExt` / `HashSetExt` του root module) και το submodule `cpu::seed`, παρέχοντας entry points `*_with_level`, `with_level` και `from_root_with_level` με καθορισμένο `fearless_simd::Level` για ελεύθερες συναρτήσεις, `Stream`, `IHasher`, `IBuildHasher` και seeded collection constructors.
- `ihash::c` (απαιτεί το feature `c`): εξάγει σύμβολα C ABI συνεπή με το αρχείο κεφαλίδας [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` και τις αντίστοιχες εισόδους `*_seed`). Είναι δυνατόν να εκτελεστεί `cargo rustc -p ihash --release --features c --crate-type staticlib` για δημιουργία στατικής βιβλιοθήκης.

## Διακόπτες χαρακτηριστικών

- `std` (ενεργό από προεπιλογή): ενεργοποιεί `HashMap` / `HashSet`, runtime instruction set dispatch, `std::io::Read` και τυχαιοποιημένα seeds κατάληψης per thread. Με απενεργοποίηση, λειτουργεί σε περιβάλλον `#![no_std]`.
- `cpu`: Ενεργοποιεί την εφεδρική υλοποίηση καθαρού λογισμικού AES + SIMD του `ihash::cpu`.
- `c`: Εξάγει σταθερά C ABI σύμβολα του `ihash::c`.

## Επεκτεινόμενη έξοδος και διευθυνσιοδοτούμενη ροή

### Συνοχή προέκτασης και τυχαία τοποθέτηση

Η παραδοσιακή κατάληψη επιστρέφει μόνο ακέραιο σταθερού μήκους· για περισσότερα ψευδοτυχαία bytes συνήθως απαιτείται salt και ξανα-υπολογισμός. Το `ihash` επεκτείνει την έξοδο σε byte stream οποιουδήποτε μήκους:

- Συνοχή προέκτασης bit-by-bit: `hash32`, `hash64`, `hash128`, `hash256` είναι bit-by-bit ίσα με τα πρώτα 4, 8, 16, 32 bytes της εξόδου `hash_xof` και `Stream` αντίστοιχα· digests πολλαπλού bit-width για το ίδιο input αποκόπτονται σε μία passata, χωρίς ξανα-υπολογισμό.
- Ορισμένου χρόνου τοποθέτηση: `Stream::seek(pos)` υπολογίζει απευθείας με βάση τον αριθμό block το keystream για οποιοδήποτε byte offset ή in-place αποκρυπτογράφηση XOR, χωρίς διαδοχική παραγωγή προηγούμενων bytes.

### Περίπτωσης χρήσης

- Πολλαπλά παράγωγα από ένα digest: μία passata υπολογισμού `hash256` ή ανάγνωσης `hash_xof`, αποκοπώντας πολλαπλά sets indexes για Bloom filter, tables βαρών ή initialization vectors.
- Sharded streaming obfuscation και ταυτόχρονη ανάγνωση: πολλαπλά threads κρατούν το ίδιο 256-bit root node, `seek` στα αντίστοιχα offsets και παράλληλα εκτελούν `xor_keystream`.
- Δeterministic load testing και corpus generation: streaming παραγωγή GB-scale επαναπαραγώγιμου ψευδοτυχαίου payload μέσω `Stream`, χωρίς προ-αποστολή πλήρους memory block.

`Stream` σχεδιασμένο για υψηλής ταχύτητας μη κρυπτογραφική streaming obfuscation· για κρυπτογραφική απορρήτωση και εγγυήσεις αντοχής σε επιθέσεις, χρησιμοποιήστε τυπικά κρυπτογραφικά suites.

## Σύγκριση επιλογής

Κατά την επιλογή, εκτός από τη ρυθμαπόδοση, πρέπει επίσης να αξιολογηθούν το πλάτος bit εξόδου, η συνέπεια μεταξύ πλατφορμών και το μέγεθος της δομής.

### Πλάτος εξόδου και επέκταση ροής

| Αλγόριθμος | Μήκος εξόδου        | Επέκταση εξόδου   | Τυχαία τοποθέτηση ροής εξόδου |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256 | Υποστηρίζεται     | Υποστηρίζεται                 |
| gxhash     | 32 / 64 / 128       | Δεν υποστηρίζεται | Δεν υποστηρίζεται             |
| lanehash   | 64 / 128            | Δεν υποστηρίζεται | Δεν υποστηρίζεται             |
| xxh3       | 64 / 128            | Δεν υποστηρίζεται | Δεν υποστηρίζεται             |
| foldhash   | 64                  | Δεν υποστηρίζεται | Δεν υποστηρίζεται             |
| ahash      | 64                  | Δεν υποστηρίζεται | Δεν υποστηρίζεται             |
| fxhash     | 32 / 64             | Δεν υποστηρίζεται | Δεν υποστηρίζεται             |

32 / 64 bits κατάλληλα για in-memory hash tables και sharded modular arithmetic· για persisted content-addressing, content chunking deduplication ή object caching σε κλίση δισεκατομμυρίων, προτείνεται 128 / 256 bits.

Το `ihash` αποκόπτει στροφές high half-region μέσω compile-time const generics, με μηδενικό επιπλέον overhead σε short digest calls.

### Συνέπεια μεταξύ πλατφορμών και περιβάλλον εκτέλεσης

| Αλγόριθμος | Συμφωνία σε πλατφόρμες                      | Χωρίς εναλλακτικό υλικού AES | `#![no_std]`  |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Υλικό / Λογισμικό / Σκαλαρ                  | Υποστηρίζεται                | Υποστηρίζεται |
| gxhash     | Συμφωνία μεταξύ υλικού ίδιας κύριας έκδοσης | Αποτυχία μεταγλώττισης       | Υποστηρίζεται |
| lanehash   | Συμφωνία σε πλατφόρμες                      | Υποστηρίζεται                | Υποστηρίζεται |
| xxh3       | Συμφωνία σε πλατφόρμες                      | Υποστηρίζεται                | Υποστηρίζεται |
| foldhash   | Δεν εγγυάται                                | Υποστηρίζεται                | Υποστηρίζεται |
| ahash      | Δεν εγγυάται                                | Υποστηρίζεται                | Υποστηρίζεται |
| fxhash     | Δεν εγγυάται                                | Υποστηρίζεται                | Υποστηρίζεται |

`foldhash`, `ahash` και `fxhash` στοχεύουν σε single-process in-memory hash tables, χωρίς εγγύηση δια-αρχιτεκτονικής digest equality· για validation persist indexes και cross-platform cache sharding απαιτείται bit-by-bit μετα-συνολική συνοχή.

### Μέγεθος κατάστασης και κόστος πίνακα κατακερματισμού

Ακολουθούν τα μεγέθη struct για τους streaming hashers και την κατάσταση seed πίνακα κάθε βιβλιοθήκης σε στόχο 64 bit (μονάδα: byte· στο `ahash` η streaming κατάσταση είναι 32 byte με software fallback και 48 byte όταν είναι ενεργό το hardware AES σε `x86_64`· στο `xxh3` με προσαρμοσμένο seed/key ο constructor και η streaming κατάσταση αυξάνονται σε 216 και 576 byte αντίστοιχα):

| Αλγόριθμος | Κατάσταση ροής | Κατάσταση σπόρου πίνακα |
| -------- | -------: | ---------: |
| ihash      |              8 |                       8 |
| gxhash     |             16 |                      16 |
| lanehash   |             48 |                      24 |
| xxh3       |            384 |                       0 |
| foldhash   |             48 |                       8 |
| ahash      |             32 |                      32 |
| fxhash     |              8 |                       0 |
| std        |             72 |                      16 |

`IBuildHasher` και `IHasher` καταλαμβάνουν έκαστο μόνο 8 bytes· χαμηλότερη metadata memory footprint σε mass small tables, και η hot path διατηρείται σε ένα 64-bit general-purpose register.

${ ./bench/quality.md }

## Αρχές σχεδίασης

Το `ihash` συνδυάζει τη single-instruction AES round diffusion του [gxhash](https://docs.rs/gxhash), τις multi-lane parallel stripes του [lanehash](https://crates.io/crates/lanehash) και τη single-register state folding του [foldhash](https://docs.rs/foldhash), εξασφαλίζοντας τουλάχιστον μία passata AES state transformation ανά 16 bytes εισόδου.

Σε compile time, ένας σταθερός master seed παράγει μέσω `SplitMix64` όλους τους round constants και 16 initial lane keys, packaged σε 64-byte aligned read-only constant table `TBL`· για τη no-seed fast path, το `TBL` pre-expands `sv0 = F(fin_li[6])` και pre-XORs keys `lane_sv0_li[i] = lane_li[i] ^ sv0`, αποφεύγοντας seed expansion ανά invocation.

Στον παρακάτω κείμενο, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` συμβολίζει πλήρη unkeyed AES round, `FL(x) = ShiftRows(SubBytes(x))` συμβολίζει final round AES χωρίς column mixing, `+` συμβολίζει wrapping vector addition δύο 64-bit lanes `u64x2::wrapping_add`, και four-lane broadcast length key σημειώνεται `lk = [len32; 4]` (για `> 2048 B`, τα upper 32 bits fold ως `(len as u32) ^ ((len >> 32) as u32)`).

### Φυσική απορρόφηση

| Κατηγορία μήκους | Παράλληλες διαδρομές | Δομή απορρόφησης & μείξης                                                                                                                                                                                                                                                                                                                                                              |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                    1 | φορτίο ολόκληρου μπλοκ `16 B`, διπλάσια 8B αρχής & τέλους `8..=15 B`, διπλάσια 4B αρχής & τέλους `4..=7 B`, δειγματοληψία `[0, len >> 1, len - 1]` για `1..=3 B`, μηδενικός διανυσματικός για `0 B`· με σπόρο πρώτα ανάπτυγμα `sv = F([seed, seed] ^ c)`, υπολογισμός `u = F(F(b ^ sv) ^ lk)`, στη συνέχεια προσ-τροφοδοτική έξοδος `lo = F(u) + u`                                    |
| `17..=32 B`      |                    2 | δύο παράλληλες διαδρομές απορροφούν 16B αρχής & τέλους, παράγοντας `a = F(b0 ^ k0)` και `c = F(b1 ^ k1)`· η διαδρομή 0 εισάγει πρώτα `lk`, μετά από έναν γύρο `F` ενώνεται με τη διαδρομή 1: `u = F(F(a ^ lk) ^ c)`, προσ-τροφοδοτική έξοδος `lo = F(u) + u`                                                                                                                           |
| `33..=64 B`      |                    4 | τέσσερις παράλληλες διαδρομές απορροφούν 32B αρχής & τέλους (`[ptr, ptr+16, end-32, end-16]`), παράγοντας `l_i = F(b_i ^ key_i)`, εισέρχονται σε ασύμμετρο τερματιστή 4 διαδρομών                                                                                                                                                                                                      |
| `65..=128 B`     |                    4 | πρώτος γύρος: 4 διαδρομές απορροφούν τα πρώτα 64B `head[0..4]`· δεύτερος γύρος: η διαδρομή `i` χρησιμοποιεί συμμετρικό σλάκ `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) ως είσοδο για έναν γύρο `F`, μηδενικά επιπλέον γύροι AES για εξάλειψη σποραδικών κλειδιών & διαφορικής εξόντωσης επικαλυπτόμενων ωραρίων                                                                   |
| `129..=512 B`    |                    4 | `129..=192 B` ταχεία διαδρομή 3 ζωνών· τα υπόλοιπα απορροφούνται σε ζώνες 64B με εναλλασσόμενη κανονική σειρά & ανταλλαγή ημι-πλατών `i ^ 2`, η τελική ζώνε επεξεργάζεται `end - 128` & `end - 64` πριν από τη σύγκλιση                                                                                                                                                                |
| `513..=2048 B`   |                    8 | βήμα 128B, εναλλασσόμενη απορρόφηση ημι-ομάδων 64B, η τελική ζώνε εκτελεί ανταλλαγή 32B σλάκ `i ^ 2` στο `end - 128`, σύγκλιση σε 4 διαδρομές μέσω `p_i = F(A_i) ^ A_{i+4}` (`A_i` = κατάσταση μετά την απορρόφηση κάθε διαδρομής)                                                                                                                                                     |
| `> 2048 B`       |                   16 | απορρόφηση σε ζώνες 256B με εναλλαγή δια-ομάδων (ανταλλαγή ημι-ομάδων `lo`/`hi`) & κανονικής σειράς, ανάγνωση πάντα σε αύξουσα σειρά διεύθυνσης· `x86` / `x86_64` για `> 32 KiB` προ-φόρτωση μνήμης ταμείου L1 768..1152 B πριν· τελική ζώνε `end - 256` μετά από ανταλλαγή ομάδας & διπλό αναδίπλωση (`m_i = F(A_i) ^ A_{i+8}`, στη συνέχεια `p_i = F(m_i) ^ m_{i+4}`) σε 4 διαδρομές |

### Asymmetric finalization και high-bit derivation

Τα 4-lane states `[l0, l1, l2, l3]` εισέρχονται σε asymmetric finalizer, εξάλειψη isomorphic column linear cancellation και truncation distinguishers:

1. Lane 0: final round χωρίς column mixing + XOR με lane 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`: μία `aese` εξοικονομεί `aesmc`, `x86`: μία `aesenclast`).
2. Lane 1: ένα round `F`, 64-bit vector addition με lane 3, μετά byte-level interleave upper/lower halves: `q1 = zip_u8(F(l1) + l3)`, σπάσιμο column alignment & XOR cancellation.
3. Merge των δύο κλάδων & arithmetic Davies-Meyer feedforward για τα κάτω 128 bits: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Το upper 256-bit half `hi` ενεργοποιείται on-demand μέσω compile-time const generic `const HI: bool` (zero-overhead compile-time trimming για `hash32` / `hash64` / `hash128`), παράγεται από `lo`, mixed state `mix` (4-lane finalization takes `q1`, `0..=16 B` takes `sv`, `17..=32 B` takes lane 1 output `c`), length key `lk` και finalization constants μέσω 3 serial AES rounds: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Εκτεταμένη έξοδος και stream cipher

`hash_xof` και `Stream` χρησιμοποιούν τα 32 bytes της εξόδου `hash256` ως root node `root`:

- Offset `0..32`: άμεσο copy ή XOR της αντίστοιχης `root` slice, εξασφαλίζοντας bit-by-bit prefix consistency με `hash32` / `hash64` / `hash128` / `hash256`.
- Από το 32ο byte και μετά, ανά μπλοκ των 16 byte εκτελούνται 3 γύροι απλοποιημένου AES-CTR: ο αριθμός μπλοκ `blk = (pos - 32) / 16` κατασκευάζει τον μετρητή `(blk, blk.wrapping_mul(M_CTR))`, ενώ από το `root` και τη σταθερά ροής παράγονται 3 σύνολα κλειδιών γύρου `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`· μετά από 2 γύρους `F` και 1 γύρο `FL`, το τελικό XOR με το `rk0` παράγει την έξοδο.
- Η διαδρομή υλικού υπολογίζει παράλληλα με 8 δρόμους των 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 δρόμους των 128 bit (32-bit `x86`) ή 4 δρόμους ευρέων διανυσμάτων (`VAES256` 8 μπλοκ τη φορά, `VAES512` 16 μπλοκ τη φορά) και υποστηρίζει άμεσα άλματα σε αυθαίρετες μετατοπίσεις.

### Hardware adaptation και software fallback

- Δίγλωσση AES fusion: σε compile time, `AesMode` διακρίνει `PreXor` (`aarch64` native `aese + aesmc` macro fusion & scalar T-table) από `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR fusion order, χωρίς επιπλέον XOR instructions στο hot loop.
- Static inlining & runtime dispatch: υπό `std`, on-demand dispatch σε `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ή scalar T-table· `x86` / `x86_64` με compile-time `+aes,+sse2`: `0..=128 B` άμεση inlining, `> 128 B` runtime probing αυτόματη upgrade σε wider backend.
- Καθαρά λογισμικός διανυσματικός υπολογισμός ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): για `<= 128 B`, χρησιμοποιείται T-table scalar 4×1 KiB με ευθυγράμμιση 64 byte ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs))· για `129..=2048 B`, εφαρμόζεται ταινιοειδής διαχωρισμός σε 4 / 8 διαδρομές· για `> 2048 B`, κάθε παρτίδα 32 ομάδων διπλών ταινιών προωθεί επιτόπου 16 διαδρομές καταστάσεων μέσω κυκλικής περιστροφής 4 ομάδων τμημάτων κατάστασης 64 B, εξαλείφοντας την υπερχείλιση καταχωρητών· για ροή `>= 64 B`, χρησιμοποιούνται 4 παράλληλα μπλοκ και 3 γύροι SIMD CTR· κατανομή χωρίς όρους προγραμματισμού κατά πλατφόρμα μέσω [fearless_simd](https://docs.rs/fearless_simd): τα back-end αναζήτησης πίνακα ευρέος byte (NEON `TBL4`, AVX-512, WASM) χρησιμοποιούν πλήρη S-box, ενώ τα AVX2 / SSE4.2 εφαρμόζουν πυραμιδική αναζήτηση πίνακα σύνθετου πεδίου `GF((2^4)^2)`. Σε περίπτωση απουσίας υλικής αναδιάταξης byte, γίνεται αυτόματη επαναφορά στην scalar T-table, με bit-ίσα αποτελέσματα.

### Hash table state και seed isolation

`IHasher` συμπιέζει streaming state σε ένα 8-byte `u64`: fixed-length integers & `0..=64 B` slice writes μέσω 64×64→128-bit folding multiplication fast path, `> 64 B` slice writes fallback στην κύρια AES 64-bit path (128-bit output `finish_u128` κάνει επιπλέον folding multiplication για τα upper 64 bits).

Όταν ενεργοποιείται το `std`, το `IBuildHasher::default()` εκτελεί βήμα χρυσής αναλογίας χωρίς αποκλεισμούς από τη θέση σπόρου που αρχικοποιείται από το thread-local `RandomState` και διπλώνει ώστε να προκύπτει ξεχωριστό σπόρο ανά πίνακα, διατηρώντας ταυτόχρονα όγκο κατάστασης 8 byte και αντιμετωπίζοντας πλημμύρες hash διακλειδιών/διαπινάκων (συγκριτικές δοκιμές στο [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
