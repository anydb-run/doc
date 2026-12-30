# blob_pack

Bibliothèque de volumes packés immuables destinée au stockage d'objets de petits fichiers massifs et aux journaux clé-valeur, implémentation Rust entièrement sûre avec prise en charge de `no_std`. Combine [ptr_mph](https://crates.io/crates/ptr_mph) et [eliasfano](https://crates.io/crates/eliasfano) pour construire un index compact en fin de volume, garantissant l'intégrité des lectures de plage uniques et l'absence de faux positifs via un double CRC32C.

Fusionne des milliers de petits fichiers selon des limites d'alignement en volumes packés en lecture seule, éliminant les frais massifs d'inoeuds du système de fichiers sous-jacent et fournissant un planificateur de sélection de volumes pour la récupération de l'amplification de stockage, entièrement sans état.

## Fonctionnalités

- Écriture par append aligné : `PackBuilder` prend en charge l'alignement en puissances de deux de 64 octets à 64 KiB, encapsulant pour chaque entrée l'en-tête de contrôle contenant le numéro, la longueur et le CRC32C
- Index compact en fin de volume : réutilise le hachage parfait minimal de [ptr_mph](https://crates.io/crates/ptr_mph) et le codage d'offsets monotones de [eliasfano](https://crates.io/crates/eliasfano), associé à une double vérification CRC32C slicing-by-8 de 48 octets sur `PackTrailer`
- Lecture de plage unique sans faux positifs : `PackIndexRef::locate` et l'interface vectorisée par lots `locate_batch` fournissent en temps constant les intervalles candidats de lecture de plage ; `decode_needle_record` vérifie strictement le numéro, la longueur et le CRC32C, garantissant qu'une clé inexistante ne renvoie jamais de faux positif
- Vue du volume complet sans copie : `PackView` offre la lecture par numéro et un itérateur de vérification séquentiel
- Planification de récupération déterministe : `CompactionPicker` sélectionne les volumes dans un budget E/S, triés par taux de survie croissant, octets récupérables décroissant et numéro de volume croissant
- Implémentation sans `unsafe`, compatible `no_std` avec `alloc`

## Démo d'utilisation

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Packe des petits objets alignés sur 64 octets.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Requête en vue du volume complet sans copie en mémoire.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simule une lecture de plage unique distante basée sur le bloc final et l'index.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Sélection déterministe des volumes packés à récupérer et compacter.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Description de l'interface

- `PackBuilder` : append des petits objets et génère une séquence d'octets immuable contenant le corps, l'index en fin de volume et le bloc final
- `PackTrailer` : encodage et décodage du bloc final fixe de 48 octets, vérifiant la valeur magique, la version, les bits réservés, l'alignement et le CRC32C
- `PackIndexRef` : vue sans copie empruntant uniquement le bloc final et l'index en fin de volume, fournissant `locate` et `span_at_phys`
- `PackView` et `PackIter` : vue sans copie du volume packé complet et itérateur de vérification séquentiel
- `decode_needle_record` : vérifie le numéro, la longueur et le CRC32C renvoyés par une lecture de plage distante unitaire
- `CompactionPicker`, `CompactionPolicy` et `PackStat` : planificateur de sélection de volumes pour la récupération, sans état
- `Error` : énumération des erreurs de construction, d'analyse et de vérification, implémentant `Display` et `core::error::Error`
