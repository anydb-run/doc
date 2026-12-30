# myers_dist

Bibliotecă pentru distanța de editare paralelă pe biți a lui Myers și distanța Levenshtein ponderată în bandă a lui Ukkonen, care suportă `no_std`, cu separare integrată a prefixelor și sufixelor comune bazată pe [fearless_simd](https://crates.io/crates/fearless_simd).

În scenariile cu cost unitar se utilizează calea paralelă pe biți a lui Myers; în scenariile cu ponderi personalizate nenegative și trunchiere prin prag se utilizează programarea dinamică asimetrică în bandă a lui Ukkonen, semantica fiind compatibilă cu `levenshtein` și `levenshtein_less_equal` din PostgreSQL.

## Evaluarea performanței

Mediul de evaluare este Apple M2 Max, cu testare reală folosind fișierul de configurare `bench` (optimizare la legare completă); amprentele de verificare ale tuturor căilor sunt identice.

- Lungime ASCII 16: Myers 63,12 ns, programare dinamică scalară 250,68 ns (accelerare de 3,97 ori)
- Lungime ASCII 64: Myers 277,41 ns, programare dinamică scalară 3581,13 ns (accelerare de 12,91 ori)
- Lungime ASCII 128: Myers 857,79 ns, programare dinamică scalară 18604,90 ns (accelerare de 21,69 ori)
- Lungime ASCII 255: Myers 2176,60 ns, programare dinamică scalară 69448,55 ns (accelerare de 31,91 ori)
- Lungime Unicode 16: segment de caractere 80,02 ns, șir de caractere 122,71 ns, programare dinamică scalară 337,07 ns (accelerare de 4,21 ori)
- Lungime Unicode 64: segment de caractere 369,12 ns, șir de caractere 650,58 ns, programare dinamică scalară 4393,22 ns (accelerare de 11,90 ori)
- Lungime Unicode 128: segment de caractere 1620,96 ns, șir de caractere 1163,87 ns, programare dinamică scalară 18795,30 ns (accelerare de 11,60 ori)
- Lungime Unicode 255: segment de caractere 3309,11 ns, șir de caractere 4949,59 ns, programare dinamică scalară 72872,69 ns (accelerare de 22,02 ori)
- Prefix comun de 256 de octeți (neconcordanță la poziția 240): cale vectorială 6,69 ns, cale scalară 95,93 ns (accelerare de 14,33 ori)

## Caracteristici

- Prefixele și sufixele comune sunt mai întâi separate prin SIMD; șirurile UTF-8 converg la limitele de caractere, reducând lungimea calculului principal
- Pentru cost unitar se utilizează algoritmul paralel pe biți al lui Myers: pentru intrări scurte se folosește calea pe un singur cuvânt, pentru intrări medii se folosesc blocuri multi-cuvânt pe stivă, iar pentru intrări foarte lungi se revine la alocare pe heap dacă `alloc` este activat
- Suportă ponderi arbitrare nenegative pentru inserare, ștergere și substituție, precum și trunchiere prin prag; limitează lățimea de bandă în funcție de deplasarea reală pe diagonală și gestionează corect costul zero și ponderile asimetrice
- Implementare Rust pur sigură, fără `unsafe`; chiar și cu `alloc` dezactivat, poate rula fără alocări atâta timp cât capacitatea stivei este suficientă

## Exemplu de utilizare

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distanța de editare pe octeți cu cost unitar (Myers paralel pe biți).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Lungimea prefixului și sufixului comun SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distanța de editare Unicode pentru șiruri UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distanța Levenshtein ponderată, compatibilă cu semantica PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Ponderile negative sunt respinse.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Descrierea interfețelor

- `Cost`: structură pentru ponderile operațiilor nenegative, care conține câmpurile `ins`, `del`, `sub` și `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enumerare de erori care acoperă `NegativeCost`, `InputTooLong`, `Overflow` și implementează `Display` și `core::error::Error`
- `edit_bytes`: distanța de editare pe segmente de octeți cu cost unitar (necesită activarea funcționalității `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: distanțe de editare cu cost unitar care pot returna erori, suportând apeluri `no_std` fără alocări
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: distanțe de editare ponderate exacte pentru ponderi nenegative arbitrare
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: distanțe de editare ponderate cu trunchiere prin prag, returnând `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: calculează lungimile celui mai lung prefix și sufix comun de octeți pe baza instrucțiunilor vectoriale
