# burr_map

Implementació de Bumped Ribbon Retrieval (BuRR) per a mapatges estàtics de clau-valor només lectura, amb emmagatzematge de valors d'amplada de bits arbitrària (1 a 64 bits), cost d'espai proper al límit inferior teòric de la informació, vistes de còpia zero sense requisits d'alineació i consultes de producte escalar vectoritzat en GF(2) per bandes basades en `fearless_simd`.

${ ./bench.md }

## Característiques

- Implementació purament `no_std` + `alloc`, sense codi `unsafe`
- Utilitza un sistema lineal multinivell per bandes amb llindar d'abocament per galledes (bump threshold); els elements finals cauen en una zona ordenada de retrocés precís, garantint l'èxit de la construcció del conjunt de claus úniques
- Els valors escrits es trunquen automàticament segons la màscara de l'amplada de bits; en consultar una clau no inclosa, es retorna qualsevol valor de la mateixa amplada de bits
- Format de serialització estricte amb número de versió; en decodificar es comproven completament el número màgic, la versió, l'amplada de bits, la disposició, els bits de farciment i la redundància final, i s'admet l'emprèstit de còpia zero de qualsevol fragment de bytes amb alineació arbitrària
- Per a amplades de bits habitualment alineades amb bytes (8, 16, 32 i 64 bits) ofereix productes escalars SIMD sense bifurcacions i consultes en lots entrelaçades de quatre vies, i en entorns `no_std` retrocedeix a un nivell vectorial de referència en temps de compilació

## Exemple d'ús

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Construeix un mapatge estàtic només lectura amb una amplada de valor de 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Després de la serialització, s'emprèn directament la vista de còpia zero per fer consultes
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Descripció de la interfície

### BurrMap

- `from_pairs`: construeix el mapatge a partir de parelles `(hash, val)` prehassejades i rebutja hash duplicats i amplades de bits fora de rang
- `from_key_vals`: construeix el mapatge després de hassejar les claus de bytes amb `ihash::hash64`
- `get_hash` / `get_key`: consulta d'una sola clau
- `get_batch`: consulta per lots de hash; escriu el prefix comú dels fragments d'entrada i de sortida
- `len` / `is_empty` / `bits`: retorna el nombre de claus, si és buit i l'amplada de bits dels valors
- `bytes` / `overhead_ratio`: retorna el nombre total de bytes serialitzats i la proporció d'espai addicional respecte del límit inferior ideal
- `to_bytes` / `from_bytes`: codifica i deserialitza un format binari amb comprovacions estrictes
- `as_ref`: emprèstit com a vista de còpia zero `BurrMapRef`

### BurrMapRef

- `from_bytes`: comprova i emprèstit un fragment de bytes sense cap allocació en el munt, sense requisits d'alineació
- `get_hash` / `get_key` / `get_batch`: interfícies de consulta idèntiques a les de `BurrMap`
- `len` / `is_empty` / `bits`: retorna el nombre de claus, si és buit i l'amplada de bits dels valors

### Error

- `DuplicateKey`: l'entrada conté hash de claus duplicats
- `InvalidBits`: l'amplada de bits del valor no es troba dins del rang `1..=64`
- `InvalidFormat`: el número màgic, la versió, els indicadors reservats, els bits de farciment o els bytes finals són invàlids
- `Truncated`: el búfer d'entrada s'acaba abans d'hora
- `InvalidLayout`: es viola alguna restricció del capçal, dels paràmetres de les capes o de la zona de retrocés

## Dependències relacionades

- [ihash](https://crates.io/crates/ihash): hash determinista, ràpid i no criptogràfic de 64 bits
- [fearless_simd](https://crates.io/crates/fearless_simd): abstracció SIMD multiplataforma sense cap `unsafe`
