# Comptatge de desduplicació en flux

`sampled_ndv` rep hashes uniformes de 64 bits i conserva mostres fins a assolir el límit de capacitat. És adequat per comptar visitants, claus d'índex o tipus d'esdeveniments per fragments.

## Ús

Dos fragments comparteixen unes quantes claus idèntiques. Després de fusionar-los, cada hash es compta només una vegada.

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

## Precisió i fusió

Fins que no se supera per primera vegada la capacitat, el resultat equival al nombre de hashes diferents. Les col·lisions de hash fusionen claus diferents. Un cop superat el límit, s'incrementa progressivament el requisit de zeros consecutius en els bits menys significatius i s'estima la cardinalitat multiplicant la quantitat conservada pel recíproc de la taxa de mostreig. Quan la capacitat és molt petita, la mostra pot quedar buida i el resultat també pot ser zero. No introduïu directament identificadors creixents.

Els fragments comparteixen la mateixa capacitat, codificació de claus, algoritme de hash i llavor. `merge` aplica condicions de mostreig més estrictes abans de desduplicar. La fusió repetida de la mateixa mostra no genera recomptes duplicats.

Utilitzeu `mask()` i `sample()` per desar l'estat; l'ordre d'iteració no està fixat. `Sketch::restore` rebutja màscares de bits menors no consecutives, hashes duplicats, hashes que no compleixen les condicions de mostreig i instantànies que superen la capacitat. El cridador és responsable de registrar l'algoritme, la llavor i la capacitat.
