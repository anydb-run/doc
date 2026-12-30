# Codificarea/decodificarea text a câmpurilor binare

Citește textul hexazecimal și textul cu escape-uri vechi pentru câmpurile binare PostgreSQL. Pentru intrările obișnuite, se împrumută direct slice-ul original; pentru intrările cu escape-uri, se reutilizează buffer-ul apelantului. La trimiterea valorilor din protocolul binar, se pot transmite direct octeții originali.

## Utilizare

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` adaugă la un buffer existent text hexazecimal cu litere mici, cu prefixul `\x`. `encode` returnează un șir nou. Când nu este necesar prefixul, se pot folosi `write_hex` sau `encode_hex`. Pentru a adăuga la un șir existent numere fără prefix, se folosește `append_hex`.

`decode` acceptă prefixele `\x` sau `\X`, cerând ca fiecare octet să fie reprezentat de două cifre hexazecimale consecutive, fără a sări peste spații. Fără prefix, doi backslash-uri reprezintă un singur backslash, iar escape-urile octale de trei cifre trebuie să fie între `\000` și `\377`. În caz de eroare, conținutul temporar este golit, dar capacitatea este păstrată.

Folosiți `decode_owned` când trebuie să dețineți independent rezultatul. Pentru a procesa separat numerele hexazecimale fără prefix, folosiți `decode_hex`. Array-urile și fișierele importate pot avea deja procesate escape-urile externe; apelantul trebuie mai întâi să determine stratul de codificare în care se află câmpul.

Pentru a scrie text hexazecimal fără prefix într-un fișier sau terminal, `write_hex_to` codifică în loturi pe stivă, scriind cel mult 512 octeți deodată; în caz de eroare la scriere, returnează imediat. Pentru parsarea care permite doar escape-uri cu una sau două cifre hexazecimale, folosiți `hex_digit` pentru a citi un singur caracter, acceptând atât majuscule cât și minuscule.
