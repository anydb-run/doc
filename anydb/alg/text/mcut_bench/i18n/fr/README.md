# mcut_bench

Outil d'évaluation de référence indépendant, comparant de manière transversale, sur un même corpus et avec les mêmes paramètres d'optimisation de compilation, le débit, la mémoire heap au démarrage à froid et l'utilisation RSS du processus de [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) par rapport aux principales bibliothèques de segmentation de texte Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)).

Cet outil est réservé à l'évaluation locale et à la collecte de données ; il n'est pas destiné à une diffusion publique.

## Méthode d'exécution

```bash
# Lancer l'évaluation mémoire et débit en sous-processus indépendants pour l'ensemble des moteurs
cargo run --profile bench -p mcut_bench

# Exporter les résultats de collecte au format JSON pour alimenter les générateurs de graphiques SVG et de documentation
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Générer les graphiques SVG comparatifs et les intégrer aux documents d'évaluation en chinois et en anglais
./bench/bench.js --local

# Imprimer les résultats de tokenisation Precise / Search pour des phrases de test courantes en chinois simplifié, traditionnel et mixtes
cargo run --profile bench -p mcut_bench -- --sample
```

## Conception du benchmark

- Isolation des processus : le mode maître par défaut dérive un sous-processus `--worker <engine>` indépendant pour chaque moteur, afin d'éviter que les caches statiques internes ou les dictionnaires déjà chargés des différentes bibliothèques ne se contaminent mutuellement au niveau de la mémoire de pile et du `Max RSS`.
- Mesure de la mémoire : un comptage atomique via un `#[global_allocator]` personnalisé enregistre en temps réel les octets vivants sur la pile, le pic de pile et le nombre d'allocations ; le jeu de résident maximal réel du système (`Max RSS`) est collecté par `libc::getrusage`.
- Couverture des scénarios : comparaison simultanée de `mcut-stream` (gros dictionnaire par défaut), `mcut-sm` (petit dictionnaire), `mcut-zh` et des lignes de référence grand public, couvrant phrases courtes en chinois simplifié (`zh_short`), documents longs en chinois simplifié (`zh_doc`), documents longs en chinois traditionnel (`zht_doc`), mode recherche en chinois (`zh_search`), documents longs en japonais (`ja_doc`), documents longs en thaï (`th_doc`) et documents longs mixtes de sept langues (`mixed_doc`).
- Périmètre de comparaison : `charabia` active, dans la limite des fonctionnalités disponibles hors ligne, `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (sans les fonctionnalités `japanese` et `korean`, qui nécessitent un téléchargement en ligne de grands dictionnaires à la compilation).
