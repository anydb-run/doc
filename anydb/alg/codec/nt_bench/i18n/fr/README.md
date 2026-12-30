# nt_bench

Lorsqu'on évalue des parseurs et des bibliothèques de sérialisation, mesurer uniquement le temps d'exécution ne reflète pas la pression mémoire induite par les allocations sur le tas。

`nt_bench` fournit une référence de comparaison pour [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) et [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

En prenant [`nested-text`](https://docs.rs/nested-text) comme référence, on mesure simultanément le temps d'exécution moyen et le nombre d'allocations sur le tas par opération。

Avant la fin du benchmark, valider par recoupement les résultats de l'aller-retour désérialisation-sérialisation, afin de garantir que les deux parties comparées sont sémantiquement identiques。

## Utilisation

```bash
cargo run --profile bench -p nt_bench
```

Les échantillons sont générés en mémoire : 200 dictionnaires imbriqués, chaque entrée contenant deux chaînes, une liste de trois éléments et un sous-dictionnaire à deux clés (dont `desc` est une valeur multiligne sur trois lignes)。

Chaque opération est d'abord préchauffée 10 fois, puis chronométrée sur 200 itérations, avec affichage du temps moyen et du nombre d'allocations par opération。

## Comparaison des performances

Mesuré sur `aarch64`, avec `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`)：

| Opération                      | Implémentation actuelle       | [`nested-text`](https://docs.rs/nested-text) | Nombre d'allocations |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validation syntaxique          | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13 849          |
| Analyse en arbre de valeurs    | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13 849        |
| Désérialisation (propriétaire) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2 438 vs 17 682      |
| Désérialisation (empruntée)    | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17 682        |
| Sérialisation                  | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10 415          |

Les temps d'exécution absolus varient selon le matériel et les paramètres de compilation ; les comparaisons relatives en facteurs sont plus significatives。

## Description

- La référence utilise `loads`, `from_str` et `to_string` de `nested-text`, dans la même configuration de compilation optimisée que ce dépôt。
- Le nombre d'allocations est mesuré au moyen d'un wrapper `GlobalAlloc`, `alloc` et `realloc` étant chacun comptés une fois。
- Les échantillons sont générés en mémoire, sans lecture ni écriture sur disque, afin d'écarter les interférences liées aux fichiers。
- Avant la fin, vérifier que les résultats de désérialisation des deux implémentations concordent, que les versions empruntée et possédée sont identiques champ par champ, et que la sortie sérialisée peut être reparsée en aller-retour。
