# Estimació de freqüència per flux

`freq_sketch` estima el nombre d'aparicions de claus de bytes amb un espai fix. No cal desar les claus originals; admet escriure les repeticions en una sola passada i fusionar diferents fragments amb la mateixa configuració.

## Ús

Exemple per comptar quantes vegades apareix el mateix producte en dos fragments.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Elecció de paràmetres

- `Sketch<W, D>` consta de D files, cadascuna amb W comptadors sense signe, i ocupa 4 × W × D bytes d'espai de comptatge. L'amplada de les files ha de ser una potència de dos superior a u, i el nombre de files ha de ser positiu. La suma dels índexs de totes les files no pot excedir els 64 bits, i les dimensions es comproven en temps de compilació.
- `add` i `estimate` només calculen un hash per clau. Cada fila selecciona ranures mitjançant segments de bits que no es superposen, i la consulta pren el comptador mínim de totes les files. Les col·lisions de hash poden fer que el resultat sigui massa alt. Amb un nombre fix de files, augmentar-ne l'amplada sol reduir les col·lisions.
- `add_hash` i `estimate_hash` reutilitzen un hash uniforme preexistent. Els identificadors consecutius no es poden utilitzar directament com a hash. Tots els fragments, consultes i actualitzacions han d'utilitzar la mateixa codificació, l'algoritme de hash i la mateixa llavor.
- `merge` acumula per ranures, de manera que els pesos de la mateixa clau en diferents fragments es sumen. Les fusions repetides compten els valors diverses vegades. Quan una ranura arriba a `u32::MAX`, deixa d'incrementar-se, de manera que les freqüències superiors a aquest valor poden quedar subestimades. `total` acumula independentment el pes total i, quan arriba a `u64::MAX`, deixa d'incrementar-se.

Les actualitzacions i les consultes accedeixen a D ranures cadascuna, mentre que la fusió recorre tota la taula de comptadors.

## Desa i restauració

`write` afegeix al búfer de bytes el pes total, l'amplada dels comptadors i el nombre de grups. Cada vuit ranures s'indiquen amb un byte que assenyala les posicions diferents de zero; només s'escriuen els valors no zero i, segons el valor màxim, tota la taula s'codifica en format little-endian amb un a quatre bytes.

`read` llegeix una instantània completa i n'comprova la longitud i el pes de cada fila. Un cop els comptadors saturen, la suma de les files pot ser inferior al pes total. El cridador és responsable de registrar els límits de les instantànies i de mantenir coherents el nombre i l'amplada de les files, la codificació de les claus i l'algoritme de hash. Després de restaurar-la, es poden continuar fent actualitzacions i fusions.
