# Numărare deduplicată în flux

`sampled_ndv` primește hash-uri de 64 de biți distribuite uniform și păstrează eșantioane până la limita de capacitate. Este potrivit pentru statistici pe fragmente privind vizitatorii, cheile de index sau tipurile de evenimente.

## Utilizare

Cele două fragmente au o parte din chei identice. După fuziune, fiecare hash este numărat o singură dată.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Precizie și fuziune

Până la depășirea inițială a capacității, rezultatul este egal cu numărul de hash-uri distincte. Coliziunile de hash fuzionează chei diferite. După depășirea limitei, cerința privind zerourile consecutive din biții de ordin inferior este crescută treptat, iar cardinalitatea este estimată înmulțind numărul de elemente păstrate cu inversul ratei de eșantionare. Când capacitatea este foarte mică, eșantionul poate fi gol, iar rezultatul poate fi zero. Nu introduceți direct numere secvențiale crescătoare.

Fragmentele partajează aceeași capacitate, codificare a cheilor, algoritm de hash și sămânță. `merge` aplică condiții de eșantionare mai stricte, apoi deduplică. Fuziunea repetată a aceluiași eșantion nu produce numărare duplicată.

Folosiți `mask()` și `sample()` pentru a salva starea; ordinea de iterare nu este fixă. `Sketch::restore` respinge măști necontinue de biți inferiori, hash-uri duplicate, hash-uri care nu îndeplinesc condițiile de eșantionare și instantanee care depășesc capacitatea. Apelantul este responsabil pentru înregistrarea algoritmului, a seminței și a capacității.
