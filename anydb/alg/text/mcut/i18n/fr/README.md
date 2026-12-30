# mcut

Bibliothèque de segmentation sans copie, à faible mémoire et haut débit, prenant en charge les mélanges multilingues (chinois simplifié, chinois traditionnel, japonais, thaï, etc.), destinée à la recherche plein texte, au positionnement des surlignages et aux scénarios à ressources limitées.

Les néologismes et les expressions sociales contemporaines peuvent être segmentés naturellement sans règles manuelles (par ex. `quelle est la douve de l'entreprise` → `entreprise / de / douve / est / quoi`, `chaîne d'approvisionnement des véhicules à énergie nouvelle, microservices à haut rapport qualité-prix, blockchain décentralisée et machines de lithographie pour semi-conducteurs` → `véhicules à énergie nouvelle / chaîne d'approvisionnement / haut rapport qualité-prix / microservices / décentralisation / blockchain / et / semi-conducteurs / machines de lithographie`, `cette génération d'internautes dit que Jiahao a beaucoup de décontraction, les travailleurs font face à une équipe amateur, flânent sur Xiaohongshu pour voir les amis de Cui discuter d'agents intelligents et de Doubao, ainsi que de l'action de l'Oiseau bleu` → `ce / génération / internautes / tous / disent / Jiahao / très / a / décontraction / travailleurs / face / équipe amateur / flânent / Xiaohongshu / voir / amis de Cui / discuter / agents intelligents / et / Doubao / ainsi que / Oiseau bleu / action`). Pour les termes spécialisés inter-scripts tels que `C++`, `Rust语言` et `GPT-4o模型`, il est possible de verrouiller le mot entier directement via un dictionnaire utilisateur `.mdict` préconstruit.

Expose uniquement une interface unifiée de reconnaissance automatique multilingue : l'instance globale prête à l'emploi `MCUT` et le configurable `Cutter::builder()` implémentent tous deux le trait `Cut` à répartition statique sans coût. Le crate de logique centrale `mcut` est totalement découplé des paquets de modèles optionnels répartis par langue (grand vocabulaire intégré par défaut, ou petit vocabulaire au choix, ou suppression totale avec montage externe) ; tous les modèles sont mappés à la demande par pagination via des tranches en lecture seule `&'static [u8]`, sans allocation sur tas au démarrage à froid, l'inférence utilise un chemin rapide sur pile réservé aux caractères han + une détermination de frontières vectorisée `fearless_simd`, `cut_each` en régime stable sans allocation sur tas, et l'ensemble de la bibliothèque est sous `#![forbid(unsafe_code)]`.

## Évaluation des performances

${ ./bench.md }

## Utilisation et modes de segmentation

L'exemple ci-dessous suit la même logique que [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) :

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. L'instance globale MCUT prête à l'emploi illustre les modes précis, complet et recherche
  let text = "Pont sur le Yangtsé à Nankin";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Reconnaissance automatique des langues mélangées, du chinois traditionnel et des identifiants anglais/numériques/numéros de version
  let mixed = "Tests unitaires avec le code Qdrant, Rust 1.85 prend en charge UTF-8 et GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Moteur de recherche mixte en chinois traditionnel, japonais et Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Sortie en flux sans allocation sur tas, tout en conservant les décalages d'octets des espaces et de la ponctuation
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, monde 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Surcouche de dictionnaire utilisateur par zéro copie de .mdict préconstruit (prenant en charge des termes spécialisés inter-scripts tels que Rust / GPT-4o, etc.)
  let owned = OwnedUserDict::from_word_li(["langage Rust", "modèle GPT-4o"]).expect("dictionnaire utilisateur valide");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("J'aime utiliser Rust语言 pour appeler GPT-4o模型", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Intégrer une nouvelle langue via `LangCut`, tout en conservant le routage multilingue intégré pour les textes mélangés
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nankin!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Afficher les statistiques du modèle vide sans copie
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modes de segmentation

- `CutMode::Precise` : effectue une segmentation optimale en une seule passe selon les scores de frontières ponctuels, en tenant compte de la protection des groupes syllabiques TCC thaïs et des frontières dures du dictionnaire utilisateur.
- `CutMode::Search` : sur la base des mots précis, ajoute aux mots de plus de 2 caractères les sous-mots de 2/3 caractères trouvés dans le dictionnaire ; pour les longs mots inconnus sans sous-mot trouvé dans le dictionnaire, il divise les frontières faibles selon un seuil négatif puis émet le mot d'origine, afin d'améliorer le rappel de l'index inversé des moteurs de recherche.
- `CutMode::Full` : énumère toutes les correspondances de préfixes du dictionnaire (y compris le dictionnaire utilisateur inter-scripts), adapté à l'analyse des correspondances de dictionnaire ; les caractères han sans correspondance dans le dictionnaire retombent sur des caractères isolés, le japonais sur des segments de script fins, et le thaï sur des groupes TCC.

Les familles de langues non séparées par des espaces (coréen, anglais, russe, arabe, grec, hébreu, devanagari, etc.) conservent automatiquement, en mode précis et recherche, les apostrophes, traits d'union, traits de soulignement et connexions de séparateurs de milliers/décimales à l'intérieur des mots (par ex. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), et les nombres sont uniformément marqués comme `TokenKind::Number`.

### Décomposition hiérarchique du vocabulaire et ajustement des fonctionnalités

Les poids des modèles sont répartis selon « langue × taille » en 6 crates de données `#![no_std]` sans dépendances, tirés à la demande via un contrôle strict par `dep:` ; lors d'une future mise à niveau du seul crate d'algorithme, il ne sera pas nécessaire de retélécharger les données de dictionnaire. Lorsque les fonctionnalités grand/petit vocabulaire d'une même langue sont activées simultanément (par ex. `--all-features` ou un mélange de dépendances multiples), l'additivité privilégie le grand vocabulaire et l'élimination de code mort du linker supprime le petit vocabulaire :

| Fonctionnalité / paquet de vocabulaire | Vocabulaire / taille des emplacements | Taille brute | Téléchargement compressé (`gz`) | `word_F1` conservé pour l'évaluation |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, par défaut） | 158 000 mots / 328 032 slots | 4.15 MiB | 2.12 MiB | simplifié `0.9804`（limite `0.9930`）· traditionnel `0.9591` |
| `mcut_ja`（`ja`, par défaut） | 60 000 mots / 161 960 slots | 2.09 MiB | 1.03 MiB | japonais `0.9843`（limite `0.9943`） |
| `mcut_th`（`th`, par défaut） | 35 000 mots / 158 360 slots | 1.99 MiB | 1.00 MiB | thaï `0.9214`（limite `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48 000 mots / 101 360 slots | 1.35 MiB | 0.68 MiB | simplifié `0.9162`（limite `0.9695`）· traditionnel `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25 000 mots / 60 328 slots | 0.82 MiB | 0.39 MiB | japonais `0.9816`（limite `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24 000 mots / 108 576 slots | 1.37 MiB | 0.68 MiB | thaï `0.9015`

- Fonctionnalités par défaut : `default = ["global", "lg"]` (active le `MCUT` global et les lexiques étendus `zh`/`ja`/`th`, total trois langues : `8.23 MiB` brut / `4.15 MiB` téléchargement `gz`).
- Construction légère pour l'edge : `default-features = false, features = ["global", "sm"]` (petits vocabulaires des trois langues, soit au total `3,54 MiB` brut / `1,76 MiB` en téléchargement `gz`).
- Réduction et combinaison par langue : prise en charge de l'activation seule de `zh`, ou de combinaisons telles que `["global", "zh", "ja-sm"]`.
- Zéro intégration externe : `default-features = false` n'intègre complètement ni modèle ni `MCUT`, et s'utilise avec `Model::from_slice` / `UserDict::from_slice` pour mapper directement sans copie des tranches `mmap` à l'exécution ; lorsqu'on remplace une langue via `Cutter::builder().with_model(model)`, la page `.rodata` intégrée correspondante n'est pas du tout accédée.

## Résultats de segmentation sur des phrases chinoises courantes

Voici les sorties mesurées de `MCUT` avec `mcut_bench -- --sample` sur des phrases chinoises ambiguës courantes, des phrases en chinois traditionnel et des phrases multilingues mélangées :

| Original | Mode Precise | Mode Search |
|---|---|---|
| Pont sur le Yangtsé à Nankin | Nankin / pont sur le Yangtsé | Nankin / Nankin / Yangtsé / grand pont / pont sur le Yangtsé |
| Les mariés et ceux qui ne sont pas encore mariés | mariés / de / et / pas encore / mariés / de | mariés / de / et / pas encore / mariés / de |
| Étudier l'origine de la vie | étudier / vie / de / origine | étudier / vie / de / origine |
| Les balles de ping-pong sont vendues aux enchères | balle de ping-pong / vente aux enchères / terminé | ping / balle de ping-pong / vente aux enchères / terminé |
| Un jour de pluie, on retient les invités ; le ciel retient les gens, mais les gens ne restent-ils pas ? | jour de pluie / retenir / invité / ciel / retenir les gens / ne pas retenir | pluie / jour de pluie / jour de pluie / retenir / invité / ciel / retenir les gens / ne pas retenir |
| La cadre du département de l'industrie et des technologies de l'information doit, chaque mois, en passant par les services subordonnés, expliquer de vive voix le travail d'installation de composants techniques tels que les commutateurs à 24 ports | industrie / information / demoiselle / cadre / chaque mois / passer par / subordonné / service / tous / doit / de vive voix / expliquer / 24 / ports / commutateur / etc. / technique / composants / de / installation / travail | industrie / information / demoiselle / cadre / chaque mois / passer par / subordonné / service / tous / doit / de vive voix / expliquer / 24 / ports / échange / commutateur / etc. / technique / technique / composants / de / installation / travail |
| La Banque populaire de Chine annonce une baisse du taux de réserves obligatoires | Banque populaire de Chine / annonce / baisse / dépôt / réserves / taux | Chine / citoyens / peuple / banque / Chinois / Banque populaire de Chine / annonce / baisse / dépôt / préparation / réserves / taux |
| Rust 1.85 prend en charge UTF-8, GPT-4o et v1.20.3 pour la recherche plein texte à hautes performances | Rust / 1.85 / prend en charge / UTF-8 / GPT-4o / et / v1.20.3 / hautes performances / plein texte / recherche | Rust / 1.85 / prend en charge / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / et / v1.20.3 / v1 / 20 / 3 / performance / hautes performances / plein texte / recherche |
| Je développe un moteur de recherche avec C++ et le langage Rust | je / utilise / C / et / Rust / langage / développer / moteur de recherche | je / utilise / C / et / Rust / langage / développer / recherche / index / moteur / moteur de recherche |
| Aujourd'hui, aller au pont sur le Yangtsé à Nankin. Demain, je ferai un test à Tokyo. | aujourd'hui / aller / Nankin / pont sur le Yangtsé / demain / (thème) / Tokyo / (lieu) / test / faire / (poli) | aujourd'hui / aller / Nankin / Nankin / Yangtsé / grand pont / pont sur le Yangtsé / demain / (thème) / Tokyo / (lieu) / tes / sto / test / faire / (poli) |
| Moteur de recherche en chinois traditionnel et système de base de données d'intelligence artificielle | traditionnel / chinois / recherche / moteur / et / intelligence artificielle / base de données / système | traditionnel / chinois / recherche / moteur / et / artificiel / intelligence / intelligence artificielle / données / base de données / système |
| Le gouvernement de la ville de Taipei promeut la grande vitesse ferroviaire et les technologies de traitement du langage naturel | Taipei / gouvernement / promeut / grande vitesse ferroviaire / et / langage naturel / traitement / technologie | Taipei / Taipei / gouvernement / promeut / grande vitesse / ferroviaire / grande vitesse ferroviaire / et / naturel / langage / langage naturel / traitement / technologie |
| Moteur de recherche mixte : chinois traditionnel, test en japonais et Rust 1.85 | traditionnel / chinois / et / Japon / langue / test / et / Rust / 1.85 / mixte / recherche / moteur | traditionnel / chinois / et / Japon / langue / テス / スト / test / et / Rust / 1.85 / mixte / recherche / moteur |

Les nouveaux mots et les termes tendances sur les réseaux sociaux contemporains sont également segmentés naturellement, sans aucune règle manuelle (ex. `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Pour les termes spécialisés inter-alphabets tels que `C++`, `Rust语言`, `GPT-4o模型`, un lexique utilisateur `.mdict` préconstruit permet de verrouiller le mot entier directement (voir l'étape 4 de la section précédente).

## Algorithme et conception

- Classification linéaire ponctuelle vectorisée par blocs (PLC) : s'inspirant de [Vaporetto](https://arxiv.org/abs/2406.17185), qui modélise la segmentation comme une notation linéaire sur chaque espace inter-caractère, elle élimine complètement le treillis de Viterbi et les tableaux dynamiques en pile. Le chemin régulier utilise un tampon de pile continu à 128 emplacements fixes et la troncature de préfixe par lots de [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` pour la détermination des limites ; les courtes séquences d'idiogrammes chinois en BMP pur rejoignent un chemin rapide de pile minimal, en décodant par pas de 3 octets, en appliquant au préalable le biais de type `HAN4` et, sous l'hypothèse mathématiquement prouvée d'absence de débordement `i16`, en accumulant par une instruction unitaire `wrapping_add`, avec une mémoire de travail supplémentaire en $O(1)$. Le mode `Search` réutilise les résultats de correspondance du dictionnaire de 2/3 caractères enregistrés dans les masques de bits `u64`/`u128` de la phase de notation, évitant une nouvelle consultation pour les mots longs.
- Arbre préfixe fusionné SWAR SwissTable à 8 emplacements (`FusedTrie`) : les pondérations de caractères simples, les pondérations 2/3-grammes et la correspondance préfixe de dictionnaire à double niveau sont fusionnées dans une même structure statique en zéro copie, avec validation par tranches sur des groupes d'emplacements fixes lors du chargement, afin d'éviter le coût de segmentation et de division sur le chemin critique. Les caractères chinois BMP de la zone chaude sont cartographiés en une étape par un tableau à accès direct vers un ID de caractère compact de 14 bits ; le tableau de pondérations de caractères simples de 4 octets est résident en cache L1 ; les emplacements de transition de profondeur ≥ 2 utilisent une comparaison parallèle de libellés SWAR de 7 bits sans retenue en `u64` par groupes de 8 emplacements ; environ 95 % des requêtes manquées s'arrêtent après le chargement de l'octet de contrôle de caractère simple, sans accéder au tableau d'emplacements principal ; les nœuds internes comportent en outre un filtre de Bloom de 20 bits pour les nœuds enfants et un champ de 2 bits pour la hiérarchie forte/faible du dictionnaire, associé à un préchargement logiciel anticipé de 4 caractères pour masquer la latence mémoire.
- Balayage SIMD des frontières de phrases et routage inter-scripts : les documents sans kana sont directement dispensés de la segmentation par phrase grâce à une détermination rapide de segments entiers `u8x16` de `fearless_simd`, et la ponctuation CJK ainsi que les symboles pleine largeur évitent la recherche lente dans les tables Unicode via un chemin rapide par intervalles ; les documents contenant des kana combinent les kana et 515 caractères han mutuellement exclusifs entre chinois et japonais (recherche par bitmap `[u64; 328]` à `O(1)` en compilation) pour déterminer automatiquement le routage de segmentation en chinois, en japonais ou en segments mélangés au sein d'une phrase.
- Abstraction de trait unifiée à coût nul : `Cut` unifie les entrées `MCUT`, `Cutter` et `PlcSegmenter`, `LangCut` et `LangPack` étendent de nouvelles langues via la chaîne générique à la compilation `LangChain<L, E>` (ou une tranche/`Vec`), et le marqueur de taille nulle `NoLang::IS_EMPTY` élimine les branches superflues à la compilation.
- Formats binaires `.mcut` et `.mdict` : `.mcut` (en-tête de fichier de 80 octets contenant 30 octets de poids de dictionnaire à deux niveaux + table de types + `FusedTrie`) et `.mdict` (en-tête de fichier de 32 octets + marqueurs de scripts mélangés + FST acyclique minimal de Daciuk) comportent tous un nombre magique, une validation des limites au chargement et une somme de contrôle `ihash::hash32` ; une fois la validation passée, ils peuvent être référencés sans copie.

## Entraînement hors ligne et dictionnaires préconstruits

Les lexiques préconstruits continuent d'itérer en continu et leurs corpus sont mis à jour bien plus rapidement que les lexiques statiques traditionnels : en plus des corpus de base `Ultra-FineWeb-zh`, `FineWeb-2` et Universal Dependencies, les termes tendances en temps réel issus du réseau social [Bluesky](https://bsky.network/) sont intégrés, permettant une segmentation précise dès l'installation de nouveaux termes contemporains tels que `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥`.

Les corpus complets, les robots d'exploration et les outils d'entraînement sont hébergés indépendamment dans [mcut_train](https://atomgit.com/i18n-site/mcut_train) :

- Collecte de corpus sociaux basée sur PageRank (`mcut_train crawl`) : construction d'un graphe multilingue de relations de suivi à partir de flux en direct et de graines thématiques, filtrage des comptes actifs via un Personalized PageRank sensible au thème (par défaut `min_follower = 10`, sans plafond pour le chinois simplifié et traditionnel — collecte intégrale), élimination des comptes à faible publication et des faux abonnés, puis stockage par répertoire de langue `data/{zh,zh-TW,ja,th}` avec un fichier [NestedText](https://nestedtext.org/) (`.nt`) par personne ; avant écriture, dédoublonnage automatique des posts originaux par auteur (SimHash) et prise en charge de la mise à jour incrémentale par point de contrôle `last_rkey`.
- Déduplication par hachage sémantique (`mcut_train dedup`) : utilise Charikar SimHash sur 64 bits et LSH à 5 segments (distance de Hamming inférieure ou égale à 4 pour juger la similarité) pour dédupliquer entre publications et segmenter en phrases indépendantes, tout en produisant un flux de corpus avec identifiant d'auteur afin de mesurer la distribution entre auteurs.
- Extraction non supervisée de néologismes à double flux (`mcut_train mine`) : fusionne des corpus web multi-shards et des flux de corpus sociaux multi-auteurs, combine l'information mutuelle Min-Split (PMI), l'entropie des branches gauche et droite ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), le nombre de types adjacents ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) et la correction par absorption de sous-chaînes C-value pour découvrir des néologismes, puis filtre les fragments et le bruit via `filter/*.txt` et un audit par liste de mots manuelle.
- Frontières de parties du discours AutoPhrase + auto-distillation EM par MDL au niveau des mots (`mcut_train em-segment`) : s'inspirant d'[AutoPhrase](https://arxiv.org/abs/1702.04457) et d'Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), n'intègre au vocabulaire que les néologismes à forte cohésion ayant passé le test des frontières de parties du discours et du gain de compression MDL au niveau des mots, exécute 3 tours de re-segmentation EM Viterbi, puis fusionne via OpenCC (`s2twp`/`s2hk`) avec de véritables néologismes sociaux en chinois traditionnel pour générer un vocabulaire cœur/étendu à deux niveaux.
- SVM linéaire L1-L2 et élagage par influence (`mcut_train train`) : résout par descente de coordonnées un SVM linéaire à régularisation L1 et perte L2, sélectionne les n-grammes à fort rendement selon l'influence pondérée par la fréquence $\sum |w| \cdot \sqrt{f}$, puis les quantifie et les empaquette au format `.mcut`.

Lorsqu'il est nécessaire de récupérer régulièrement les derniers corpus sociaux et de réentraîner pour mettre à jour les dictionnaires, exécuter les étapes suivantes :

```bash
# 1. Cloner le dépôt indépendant des corpus et de l'entraînement
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Récupérer de manière incrémentale les derniers corpus Bluesky dans data/{zh,zh-TW,ja,th} via PageRank
./script/crawl.sh

# 3. Déduplication par hachage sémantique, extraction de néologismes à double flux, re-segmentation EM et réentraînement des 6 modèles dans mcut_dict
./script/train_all.sh

# 4. Auditer le nouveau vocabulaire OOV et comparer la segmentation entre ancien et nouveau modèle (ajouter les mots bruités à filter/zh.txt puis relancer)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compiler le dictionnaire textuel en dictionnaire binaire .mdict sans copie, ou afficher les statistiques du modèle/dictionnaire
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Détails de l'évaluation des performances

${ ./bench/detail.md }
