# ordkey

Bibliothèque d'encodage de clés sous forme de tuples, garantissant une bijection préservant l'ordre, destinée aux moteurs de stockage, aux couches d'indexation et aux métadonnées d'objets. Compatible avec `no_std` et un Rust entièrement sûr, elle accélère le balayage de zéros et l'inversion de bits grâce à [fearless_simd](https://crates.io/crates/fearless_simd).

Satisfait l'injectivité, l'absence de préfixe et un isomorphisme strictement préservant l'ordre. Toute concaténation de tuples peut être décodée de manière unique et réversible, sans délimiteurs heuristiques ni suppositions liées à la troncature.

## Fonctionnalités

- Mappage total d'ordre pour les nombres de largeur fixe : couvre les entiers non signés, les entiers signés avec inversion du bit de signe, les flottants IEEE-754 ordonnés et les booléens. Propose également des variantes strictement décroissantes par inversion de bits
- Encodage variable sans échappement de zéro : en ordre croissant, `0x00` est échappé en `0x00 0xFF` et la séquence se termine par `0x00 0x00`. Les entrées ne contenant pas de zéro n'entraînent qu'un surcoût de 2 octets ; en ordre décroissant, il s'agit du complément de bit exact
- Bornes supérieures exactes des préfixes : `prefix_end` et `bytes_prefix_bounds` calculent la plus petite borne supérieure mutuellement exclusive. Une entrée entièrement composée de `0xFF` renvoie explicitement `None`, évitant tout dépassement silencieux
- Décodage strictement conforme : `KeyCursor` et le décodeur d'octets rejettent la troncature, les échappements invalides, les booléens non conformes et les octets résiduels en fin de flux
- Implémentation sans aucun `unsafe`, compatible avec les environnements `no_std` complétés par `alloc`

## Démo d'utilisation

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Encodage d'un tuple de version d'objet composé : (étiquette de domaine, numéro de compartiment, clé de l'objet, horodatage décroissant).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Calcul de l'intervalle de préfixe semi-ouvert exact, permettant un balayage par sauts avec fusion des délimiteurs.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Description des interfaces

- `KeyEncoder` : encodeur de tuples chaîné, prenant en charge les variantes croissantes et décroissantes pour les types de base, ainsi que l'écriture de chaînes d'octets terminées ou de préfixes non terminés
- `KeySink` : abstraction pour la sortie de l'encodeur ; l'implémentation par défaut utilise `Vec<u8>`
- `KeyCursor` : décodeur séquentiel sans copie, dont la méthode `finish` vérifie strictement l'absence d'octets résiduels
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc` : fonctions indépendantes d'encodage et de décodage pour des champs d'octets
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds` : fonctions de calcul des bornes supérieures semi-ouvertes exactes des préfixes, d'incrémentation sur place, du successeur direct et des intervalles
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr` : fonctions d'encodage et de décodage pour des tableaux statiques, sans allocation
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy` : fonctions utilitaires de balayage vectorisé d'octets et d'inversion de bits
- `Error` : énumération des erreurs d'encodage et de décodage, implémentant `Display` et `core::error::Error`
