## Évaluation des performances

Voici une synthèse des performances en moyenne géométrique interplateformes sur 6 hôtes testés en conditions réelles (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) ; le classement complet des 16 jeux d'algorithmes et la liste des échecs sont disponibles dans [smhasher3](https://crates.io/crates/smhasher3).

Les détails par palier et les graphiques pour chaque plateforme figurent en fin de document dans la section [Détails des évaluations de performance](#details-evaluations-performance).

![Comparaison de débit en moyenne géométrique interplateformes](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Les bibliothèques de référence incluent [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (version AES `lh_aes` et version purement arithmétique `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` et `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) et la bibliothèque standard `std`.

Débit moyen géométrique inter-machine pour les scénarios de tranches (unité : GiB/s, plus la valeur est élevée, plus c'est rapide) :

| Algorithme    | Tranche courte 4..=128 B | Tranche longue 256 B..=256 KiB | Tranches courtes aléatoires | Moyenne géométrique |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                     6.92 |                          39.40 |                        4.15 |               17.66 |
| gxhash4       |                     6.26 |                          37.50 |                        4.02 |               16.42 |
| foldhash_fast |                     5.31 |                          13.77 |                        3.51 |                8.87 |
| lh_aes        |                     2.30 |                          27.62 |                        1.85 |                8.76 |
| lanehash64    |                     2.94 |                          19.97 |                        2.11 |                8.25 |
| xxh3          |                     4.04 |                          13.93 |                        2.59 |                7.86 |
| ahash         |                     4.20 |                          13.00 |                        3.30 |                7.71 |

Débit moyen géométrique inter-machine pour le type multi-clés de `HashMap` (10 000 clés, dont des URL de 32..=59 B, unité : Mop/s, plus la valeur est élevée, plus c'est rapide) :

| Hacheur          | Lecture/écriture u64 | Lecture/écriture de courtes chaînes | Lecture/écriture d'URL | Moyenne géométrique totale |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                139.0 |                                33.6 |                   24.6 |                       48.6 |
| ihash            |                128.6 |                                33.3 |                   24.9 |                       47.4 |
| foldhash_fast    |                122.4 |                                33.0 |                   23.7 |                       45.7 |
| ahash            |                110.7 |                                30.8 |                   23.6 |                       43.2 |
| foldhash_quality |                111.3 |                                31.3 |                   22.4 |                       42.7 |
| gxhash4          |                105.9 |                                29.8 |                   23.1 |                       41.8 |
| rapidhash        |                106.9 |                                29.6 |                   21.3 |                       40.7 |
| std              |                 61.6 |                                26.3 |                   16.4 |                       29.9 |

Remarques sur la qualité et les scénarios :

- `gxhash4` n'a pas passé les 4 ensembles de tests de `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` et `foldhash_fast` ont omis ou simplifié l'étape finale d'avalanche pour accélérer la lecture/écriture de clés courtes et n'ont pas passé les tests `SMHasher3`. Pour le détail complet des échecs, consultez [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` en 32 / 64 / 128 / 256 bits a validé avec zéro échec l'intégralité des 20 séries de tests ; cf. [Qualité du hachage](#qualite-du-hachage).
