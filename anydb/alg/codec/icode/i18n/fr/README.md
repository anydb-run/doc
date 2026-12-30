# icode

Bibliothèque de sérialisation binaire par colonnes pour Rust et JavaScript.

Le côté Rust n'exige pas de dépendance à `serde` ; la sérialisation et la désérialisation sont dérivées via `icode::Encode` et `icode::Decode`. Le côté JavaScript, fourni par [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), assure la sérialisation, la désérialisation et la génération statique de code, avec un format de fil compatible avec le côté Rust.

Le format produit est déterministe en petit boutiste ; des machines d'architectures et d'ordres d'octets différents produisent un flux d'octets identique.

Dans le même format de trame, après avoir ajouté à la fin d'une structure des champs avec des valeurs par défaut, les anciennes et nouvelles structures peuvent se lire mutuellement. Rust permet d'emprunter les chaînes de l'entrée via `&str`.

Lors de la mise à niveau depuis un ancien format de trame, lisez d'abord les données existantes avec l'ancien décodeur, puis réencodez-les avec le nouvel encodeur. Mettez à jour simultanément les côtés Rust et JavaScript. Lorsque les anciens et nouveaux formats coexistent, utilisez un identifiant de version externe pour choisir le décodeur ; il est impossible de déterminer le format uniquement à partir du dernier octet.

## Évaluation des performances

${ ./bench.md }

## Utilisation

### Rust

Le code complet et exécutable est disponible dans [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Pour les types n'implémentant pas Default, l'initialisation en cas de données manquantes s'effectue via `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Conservez l'ordre et les types des champs existants ; ajoutez uniquement les nouveaux champs en fin de structure.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// L'attribut `#[icode(default)]` au niveau du conteneur applique par défaut `Default::default()` aux champs non spécifiés individuellement.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Sérialisation et désérialisation de base des structures et énumérations, via la dérivation de `icode::Encode` et `icode::Decode`
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Réutilisation du Buffer pour réduire les allocations sur le tas entre les appels
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Désérialisation par emprunt sans copie des champs `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Évolution bidirectionnellement compatible des champs en fin de structure (y compris les structures imbriquées)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Description des interfaces et des traits dérivés :

- `encode` / `decode` : points d'entrée pour la sérialisation et la désérialisation en une seule passe.
- `Buffer` : réutilise le tampon de colonnes interne et l'état de l'encodeur entre les appels, évitant les allocations mémoire répétées.
- `Encode` / `Decode<'a>` / `DecodeOwned` : traits de sérialisation et de désérialisation générables par les macros de dérivation. Lorsque la fonctionnalité `derive` par défaut est désactivée, seules les interfaces de base et les implémentations manuelles sont compilées.
- `#[derive(icode::Encode, icode::Decode)]` : prend en charge les structures nommées, les structures tuple, les structures unitaires et les énumérations, ainsi que les paramètres de durée de vie pour l'emprunt.

### JavaScript

Le côté JavaScript fournit la sérialisation et la désérialisation via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode). Un exemple complet est disponible dans [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Utilisation directe des combinateurs pour l'encodage et le décodage par colonnes
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. Évolution bidirectionnellement compatible des champs en fin de structure
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Énumérations sous forme de tableaux creux (les trous représentent les variantes sans charge utile)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Génération, à partir de descriptions numériques, de modules JS de sérialisation et de désérialisation importés à la demande
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

Description des modules JavaScript :

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js` : la sérialisation et la désérialisation sont séparées en combinateurs indépendants. Les structures, les tuples et les charges utiles des énumérations sont tous mappés en tableaux positionnels, permettant l'optimisation par élagage à la demande via le packager.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js` : génèrent des modules JS statiques de sérialisation et de désérialisation à partir de descriptions de types numériques, et les produisent en lot via l'outil en ligne de commande `icode2js`.
- La liste complète des types, les codes d'erreur et les instructions de génération de code sont disponibles dans la [documentation d'icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Évolution et compatibilité des structures

Les champs d'une structure sont appariés par position. En conservant l'ordre, le type et le mode d'encodage des champs déjà encodés, il suffit d'ajouter à la fin des champs avec des valeurs par défaut pour permettre la lecture inter-version. Cette règle s'applique également aux structures imbriquées et aux structures contenues dans des collections.

- Lorsqu'une nouvelle structure lit des données anciennes, elle ne remplit que les colonnes manquantes en queue avec les valeurs par défaut. Si une colonne déclarée comme existante est tronquée, une erreur est renvoyée.
- Lorsqu'une ancienne structure lit des données nouvelles, elle ignore les colonnes inconnues en queue ; lors du réencodage, ces colonnes sont perdues. Si les champs d'extension doivent être conservés, ils doivent être réécrits par un programme connaissant la structure complète.
- L'inversion de l'ordre de champs de même type peut modifier silencieusement leur signification. Les tuples ordinaires et les charges d'énumération n'ont pas de délimitation de structure propre ; en cas d'extension, il est possible de les envelopper dans une structure. Pour une énumération multi-variantes, si l'on ajoute à la fin une variante contenant une structure et que le nombre de nouvelles variantes est nul, les anciennes et nouvelles versions peuvent se lire mutuellement dans les deux sens ; cependant, étendre une énumération mono-variante en énumération multi-variantes modifie la disposition de la colonne d'étiquette et n'est pas couvert par cette règle.
- Conservez l'unicité des clés de la collection. Si, après lecture, des clés différentes fusionnent en une même valeur, `BTreeMap` et `BTreeSet` renvoient `Error::DuplicateKey`.

Description des attributs de configuration :

- `#[icode(default)]` (champ) : indique un champ nouvellement ajouté en fin de structure. En cas d'absence, `Default::default()` est appelé. Les champs non ignorés situés après cet attribut doivent également être marqués avec `default` ou `skip`.
- `#[icode(default)]` (structure) : active uniformément `Default::default()` pour tous les champs de la structure qui ne sont ni configurés individuellement ni ignorés. Les types des champs doivent implémenter `Default`.
- `#[icode(default = expression)]` : spécifie une expression d'initialisation pour les champs manquants, applicable aux types ne mettant pas en œuvre `Default` ou nécessitant une valeur par défaut non nulle. Dans l'expression, `Self` fait référence à la structure ou à l'énumération d'origine ; `return` ne renvoie que la valeur initiale de ce champ.
- `#[icode(skip)]` : ignore l'encodage et le décodage de ce champ. Lors du décodage, il est rempli par `Default::default()`, ou par une valeur initiale spécifiée via `#[icode(skip, default = expression)]`.
- `#[icode(crate = chemin)]` : spécifie le chemin d'expansion des macros lorsque `icode` est réexporté via un crate enveloppe.

Lorsqu'un champ imbriqué entier est absent, l'objet est construit selon les règles d'initialisation du champ externe. Prenons l'exemple de `EndpointV2` : lors de la lecture d'un ancien point de terminaison existant, l'absence de `port` donne `8080`. Si le point de terminaison entier est absent et que le champ externe utilise `#[icode(default)]`, `EndpointV2::default()` dérivé fixera le port à `0`.

## Format de trame

Chaque valeur racine est encodée en une trame contenant successivement les données des colonnes, les métadonnées des structures triées par ordre préfixe, puis la longueur totale des métadonnées écrite en ordre inverse des octets. Les entiers de métadonnées et le nombre d'anomalies dans les colonnes packées utilisent tous deux le format LEB128 sans signe le plus court.

Lorsqu'il n'y a pas de nœud de structure, un `0` est tout de même écrit à la fin de la trame. Par exemple, `()` est encodé `[0]` et `7u8` est encodé `[7, 0]`. Même si une nouvelle variante d'énumération introduit pour la première fois une structure, tant que cette trame ne l'utilise pas, la disposition de la trame des variantes précédentes reste inchangée.

Un groupe de colonnes de structure ne génère un nœud que si le nombre d'éléments est supérieur à zéro ; les collections vides, `Option::None` et les variantes d'énumération à compteur nul ne produisent ni charge utile ni nœud. Le nœud commence par un en-tête compact `(nombre_de_champs << 2) | (charge_utilisée << 1) | descendants_présents`, puis n'écrit des longueurs non nulles pour la charge utile et les métadonnées des descendants que si les indicateurs correspondants sont à 1. Le nombre de champs exclut `skip` mais inclut les champs de zéro octet ; la longueur des descendants n'inclut pas le nœud courant.

Soit `w` le nombre de champs écrits, `r` le nombre de champs lus, et `p` la longueur du préfixe obligatoire.

- Si `w < p`, le décodage est refusé.
- Sinon, lisez les `min(w, r)` premières colonnes. Cette règle s'applique indépendamment à chaque nœud imbriqué.
- Si `w <= r`, la charge utile et les métadonnées des descendants de ce nœud doivent être entièrement consommées ; les `r - w` champs restants reçoivent les valeurs par défaut.
- Si `w > r`, ignorez la partie finale inconnue selon les délimitations des nœuds, sans analyser le contenu interne des colonnes inconnues.

Cette règle peut être vérifiée en fonction de la hauteur de l'arbre. Pour les nœuds feuilles, le nombre de champs détermine le préfixe commun ; même si une colonne occupe zéro octet, on peut déterminer son existence. Après avoir lu l'en-tête d'un sous-nœud, le nœud parent découpe d'abord le sous-arbre selon les deux longueurs, puis décode récursivement dans cette tranche. Ainsi, quel que soit le nombre de colonnes finales que le sous-nœud complète ou ignore, le nœud parent lit la colonne frère suivante à partir de la fin du sous-arbre. Chaque nœud visité est lu une seule fois, et le temps passé à ignorer un sous-arbre inconnu est indépendant de sa taille.

Cette garantie exige que la trame d'entrée soit valide et que les deux parties se soient accordées sur un préfixe commun. La trame ne transporte ni noms de champs ni types ; il est donc impossible de détecter automatiquement un réordonnancement de champs de même largeur, ni de valider la sémantique interne des colonnes finales inconnues.

## Vérification des colonnes

- Pour chaque incrément d'une colonne packée par bits, il faut que `base + delta <= 255` ; les bits non utilisés du dernier octet doivent être nuls. Le décodeur peut d'abord prouver, grâce à la largeur de bit, que la colonne entière ne débordera pas, sinon il procède à une vérification élément par élément.
- `PFOR` utilise une fenêtre circulaire. Soit `d = (value - base) mod 256`. Si `d < 15`, le demi-octet doit être écrit directement comme `d`. Les autres valeurs sont écrites avec la marque `15`, et l'octet d'origine est stocké dans la table d'échappement selon l'ordre des marques. Marques et entrées de la table doivent être en correspondance biunivoque.
- Les colonnes de longueur stockent la longueur dans une colonne auxiliaire, marquée par `255`. Vérifiez d'abord que chaque valeur auxiliaire est au moins égale à `255`, puis vérifiez la limite supérieure de la longueur totale.
- Pour le dictionnaire de chaînes, vérifiez d'abord l'encodage UTF-8 de chaque entrée, puis détectez les doublons. Les entrées candidates ayant le même hachage sont comparées octet par octet. Les nouveaux numéros commencent à `0` et augmentent selon l'ordre de première apparition ; les numéros déjà vus peuvent être réutilisés. Lors du décodage, vérifiez ligne par ligne d'abord le numéro, puis cumulez le nombre d'octets de la ligne et vérifiez la limite, enfin assurez-vous que toutes les entrées ont été utilisées.
- L'encodeur peut choisir un mode de compression en fonction de l'échantillonnage. Le décodeur ne juge de la validité qu'en se basant sur les données complètes ou sur des bornes prouvables.

## Limites de décodage

`decode` et `Buffer::decode` limitent par défaut le développement des longueurs selon les colonnes, avec une valeur par défaut de `DEFAULT_LIMIT` (`2^24`). Pour les collections, le calcul se base sur le nombre total d'éléments de toutes les lignes de la même colonne ; pour les tableaux de taille fixe, sur le nombre d'éléments après développement ; pour les chaînes, sur le nombre total d'octets UTF-8 après développement. Le taux de compression n'affecte pas les limites.

`decode_with_limit(raw, max_len)` et `Buffer::decode_with_limit(raw, max_len)` n'ajustent que l'appel courant. Sur les plateformes 64 bits, on peut spécifier `0..=2^30-1` ; sur les plateformes 32 bits, la limite maximale est `2^27-1`. Toute valeur hors de cette plage renvoie `Error::Len`. L'encodage n'applique pas la limite de décodage par défaut. Pour traiter de grands volumes de données, il faut définir une limite suffisante côté lecture ou encoder par lots. La limite ne contraint que les colonnes réellement décodées dans la trame. Les valeurs par défaut des champs manquants sont construites par le code local ; l'appelant doit contrôler séparément leur coût et la consommation mémoire totale du résultat.

## Conception principale

- Petit boutiste déterministe : tous les entiers et flottants sont encodés selon un ordre petit boutiste et une largeur de bits fixes. Le flux d'octets produit est indépendant de l'ordre d'octets et de la largeur des pointeurs de la plateforme.
- Stockage par colonnes et séparation en plans d'octets : les champs portant le même nom sont regroupés de manière contiguë. Les entiers (après soustraction de la référence du frame) et les flottants sont divisés en plans d'octets significatifs, améliorant la corrélation locale pour `zlib` et `zstd`.
- Encodage adaptatif des colonnes : selon la distribution des valeurs, les plans d'octets choisissent entre des constantes, un encodage par largeur de bits, des correctifs d'anomalies PFOR ou le canal brut. Les colonnes de chaînes basculent entre une constante, un dictionnaire par tranches ou le canal de tranches brutes selon la cardinalité.
- Isolation des primitives vectorielles : les implémentations vectorielles dépendant de l'architecture sont regroupées dans un trait de noyau interne unifié. Les architectures petit boutiste sont orientées vers les chemins SIMD, tandis que les autres architectures et les longueurs résiduelles reviennent à une implémentation scalaire.
- Vérification de complétude du décodage : vérifiez selon des règles déterministes la fin de la trame

## Détails de l'évaluation des performances

${ ./bench/detail.md }
