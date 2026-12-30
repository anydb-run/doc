# fsst_str

Bibliothèque de compression de courtes chaînes basée sur l'algorithme de table de symboles statique FSST, prenant en charge la décompression individuelle et l'environnement sans bibliothèque standard.

Adaptée aux textes courts à fort taux de répétition, tels que les URL, les chemins de fichiers, les clés de locataire et les champs de journalisation.

S'appuie sur [fearless_simd](https://crates.io/crates/fearless_simd) pour scanner les octets d'échappement et emprunter le chemin de copie de symboles sans branchement sur les blocs de données sans échappement.

${ ./bench.md }

## Fonctionnalités

- Décompression aléatoire de courtes chaînes individuelles, sans nécessiter la décompression de l'ensemble des données
- Entraînement itératif sur plusieurs passes de la table de symboles statique, avec sélection des chaînes courtes fréquentes en fonction du gain
- Sérialisation déterministe et compacte de la table de symboles et validation stricte du format ; les entrées endommagées génèrent une erreur sans provoquer de plantage
- Le scan des échappements utilise du SIMD portable et sécurisé ; la détection du jeu d'instructions à l'exécution est activée par défaut, mais peut être désactivée pour une utilisation sans bibliothèque standard
- Aucun code non sécurisé, aucune dépendance d'exécution supplémentaire

## Exemple d'utilisation

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Entraîner la table de symboles statique à partir d'échantillons
  let compressor = Compressor::train(&sample_li);
  // Sérialiser la table de symboles et valider strictement sa désérialisation
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Réutiliser le tampon de sortie pour la compression et la décompression
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Description des interfaces

### Compressor

- `train` : reçoit un slice d'échantillons, exécute plusieurs passes d'entraînement et construit le compresseur
- `compress` : vide le tampon de sortie avant d'y écrire le flux d'octets compressés, ce qui permet de le réutiliser en boucle
- `compress_vec` : compresse et renvoie un tableau d'octets nouvellement alloué
- `decompressor` : génère un décompresseur indépendant partageant la même table de symboles
- `symbol_count` : renvoie le nombre de symboles actuellement répertoriés dans la table

### Decompressor

- `to_bytes` : exporte la table de symboles sous forme de séquence d'octets déterministe
- `from_bytes` : charge la table de symboles après avoir validé le nombre magique, la version, la longueur et les limites de la charge utile
- `decompress` : vide le tampon de sortie avant d'effectuer une décompression individuelle
- `decompress_vec` : décompresse et renvoie un tableau d'octets nouvellement alloué
- `symbol_count` : renvoie le nombre de symboles actuellement répertoriés dans la table

### Error

- `InvalidFormat` : le nombre magique, la version ou la disposition des octets de fin est invalide
- `Truncated` : les métadonnées de la table, sa charge utile ou le flux d'octets d'échappement ont été tronqués
- `InvalidSymbolCode` : le flux compressé fait référence à un code dépassant la portée de la table de symboles actuelle
- `InvalidTable` : la table de symboles sérialisée déclare des longueurs de symboles illégales
