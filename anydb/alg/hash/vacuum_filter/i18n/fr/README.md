# vacuum_filter

Filtre à vide dynamique, pris en charge des écritures, requêtes et suppressions à forte charge, destiné aux environnements `no_std` et aux scénarios de vectorisation portable.

Basé sur l'adressage Alternate Range et le mappage symétrique par involution de Wang & Zhou (VLDB), il maintient la localité tout en permettant un taux d'utilisation élevé des emplacements. En cas de dépassement de la chaîne d'éviction, toutes les substitutions sont annulées dans l'ordre inverse et `Error::Full` est renvoyé, garantissant qu'aucune clé déjà insérée ne soit perdue.

Propose les largeurs de signature `Vf8` et `Vf16`, toutes deux intégrant un noyau d'appariement de compartiments vectoriels sans aucun code `unsafe` ; en environnement `no_std`, le backend de référence de la plateforme cible est automatiquement utilisé.

${ ./bench.md }

## Utilisation

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Supprime une clé ; les autres clés insérées restent accessibles.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Les requêtes par lot réutilisent les valeurs pré-hachées et emploient un appariement vectoriel entrelacé.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 réduit le taux de faux positifs ; l'interface reste symétrique à celle de Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Interface

`Vf8` et `Vf16` exposent un ensemble de méthodes symétriques :

- `with_capacity(item_n)` : alloue le tableau de compartiments selon la capacité cible, en gérant automatiquement les cas de capacité nulle ou minimale.
- `insert_hash(hash)` / `insert_key(key)` : insère une valeur pré-hachée ou une clé brute ; en cas de dépassement de la limite d'éviction, une annulation complète est effectuée et `Error::Full` est renvoyé.
- `contains_hash(hash)` / `contains_key(key)` : compare en parallèle les emplacements de signature des compartiments principaux et secondaires.
- `contains_batch(hash_li, out)` : effectue des requêtes par lot en fonction du préfixe commun des trames d'entrée et de sortie.
- `delete_hash(hash)` / `delete_key(key)` : supprime une copie correspondante de la signature et renvoie le succès de l'opération.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()` : renvoie l'état courant et l'occupation mémoire des signatures.
- `clear()` : vide tous les emplacements tout en conservant la mémoire déjà allouée.

## Types d'erreur

- `Error::Full` : la limite d'éviction a été atteinte, aucune insertion supplémentaire n'est possible ; toutes les modifications ont été annulées.
- `Error::CapacityOverflow` : le calcul de la capacité dépasse la plage de mémoire adressable.

## Fonctionnalités et dépendances

La fonctionnalité `std` est activée par défaut pour permettre la sélection à l'exécution des instructions vectorielles ; sa désactivation ne laisse que la dépendance à `alloc`.

- [ihash](https://crates.io/crates/ihash) : calcul du hachage des clés brutes.
- [fearless_simd](https://crates.io/crates/fearless_simd) : appariement vectoriel sûr et portable.
