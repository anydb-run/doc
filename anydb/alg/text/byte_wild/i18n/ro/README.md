# Potrivire cu wildcard pe biți

Potriviște direct orice șir de biți, inclusiv secvențe de zero biți și UTF-8 invalid, fără a necesita decodarea caracterelor. Potrivit pentru filtrarea cheilor, regulile de gazdă și operațiile `LIKE` din SQL. Potrivirea acoperă întregul input și nu alocă memorie pe parcurs.

## Caractere wildcard pe biți

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` face distincție între majuscule și minuscule. `*` potrivește orice lungime, iar `?` potrivește un singur byte. `[a-z]` și `[z-a]` reprezintă același interval, iar un `^` de la început inversează setul. Backslash-ul escapează următorul byte; o paranteză pătrată stângă neînchisă se tratează ca un caracter literal.

## LIKE din SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % potrivește orice număr de caractere, iar _ potrivește un singur caracter, nu un singur byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Se aplică conversia de caz doar literelor alfabetului latin.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' transformă semnul procent care urmează imediat într-un caracter literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Modelul nu poate să se termine cu un caracter de escape.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: face distincție între majuscule și minuscule, folosește implicit backslash-ul pentru escape.
- `like_match_ci`: nu face distincție de caz pentru literele alfabetului latin, folosește implicit backslash-ul pentru escape.
- `like_match_with`: permite personalizarea caracterului de escape; transmiteți `None` pentru a dezactiva escape-ul și folosiți `Fold::Ascii` pentru conversia de caz a literelor alfabetului latin.

`_` numără pe baza codurilor Unicode; un caracter chinezesc sau un emoji ocupă fiecare câte un `_`. Verificarea escape-ului precede potrivirea cu wildcard, astfel încât `ESCAPE '%'` poate potrivi un semn procent literal. Pentru o conversie completă de caz conform Unicode, convertiți mai întâi ambele capete în minuscule, apoi folosiți `like_match`.

## Compromisuri

`LIKE` păstrează doar ultima poziție de backtracking pentru `%`; backtracking-ul avansează doar spre dreapta. Când modelul este fix, timpul de execuție crește liniar cu lungimea textului, iar în cel mai rău caz nu depășește lungimea textului înmulțită cu lungimea modelului. Prefixul literal se compară printr-o singură operație de slice, iar secvențele literale consecutive de după `%` (care fac distincție de caz) sunt localizate printr-o singură căutare de caractere.

Caracterele wildcard pe biți înregistrează, de asemenea, doar poziția ultimului wildcard de lungime variabilă, dar backtracking-ul poate duce la comparări repetate ale sufixului modelului; modelele lungi și inputurile repetitive pot crește timpul de execuție.

Ambele metode sunt orientate către modele scurte și texte scurte. Dacă același model trebuie aplicat în mod repetat pe un text foarte lung, ar trebui utilizat un index invers sau o expresie regulată precompilată.
