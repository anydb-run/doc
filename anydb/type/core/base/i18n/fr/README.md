# anydb_base

Types de base partagés entre toutes les couches d'anydb : identifiants d'organisation et d'objet, bits de permission, plages de clés, horodatages de version, types numériques PostgreSQL, `Datum` sans copie, micro-lots colonnaires et gestion unifiée des erreurs.

Ce module ne dépend que de `anydb_int` et n'effectue aucune opération d'E/S. Les modules supérieurs l'utilisent pour décrire l'isolation organisationnelle, les limites de l'espace de clés, les types de transmission réseau et la sémantique d'échec.

`OwnedDatum`, `SqlDecimal` et les types d'horodatage sont utilisés simultanément par le moteur SQL, l'encodage de lignes de `core/tuple` et les chemins de décodage de `kv/tikv`. Par conséquent, les dépendances relatives aux décimaux de haute précision et au temps restent partagées au niveau du crate, sans être divisées en fonctionnalités distinctes selon les dialectes SQL.

## Mesure du CPU par requête

`cpu::CpuMeter` lit l'horloge CPU du thread au début et à la fin de l'exécution des tâches asynchrones. Le temps passé en suspension en attente de réseau ou de verrous n'est pas facturé. La limite de temps CPU par invocation pour le groupe par défaut des services managés est de 1 seconde.

`UsageSlice` est un enregistrement fixe de 128 octets transmis par le cœur de travail au collecteur. `user_id` correspond à l'identifiant stable de l'utilisateur de la base de données lors de l'authentification ; zéro indique qu'aucune attribution n'a été effectuée. `cpu_ns` conserve les nanosecondes CPU du thread, qui sont agrégées par utilisateur avant conversion. Le rôle de connexion et les compteurs de diagnostic exprimés en microsecondes ne participent pas à la facturation

## Exemple d'utilisation

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // L'organisation 0 est réservée au catalogue système ; les organisations métier doivent avoir une valeur non nulle.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalle semi-ouvert [prefix, strinc(prefix)) ; un préfixe composé uniquement de 0xFF peut être étendu jusqu'à la fin de l'espace de clés.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Les types numériques PostgreSQL prennent en charge NaN ainsi que l'infini positif et négatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Le stockage colonnaire par micro-lots stocke des colonnes de largeur fixe et utilise des bitmaps distincts pour enregistrer les valeurs nulles.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identité et autorisations

- `OrgId` : identifiant d'organisation de type `u64` ; `SYS` correspond à 0 et est réservé au catalogue système. `check_user` rejette les organisations système.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid` : identifiants des objets de catalogue et des espaces de noms à quatre niveaux.
- `RoleScope` : périmètre d'administration d'un rôle — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Cette définition est unique dans toute la base de code ; elle fournit les méthodes `to_u8` / `from_u8` pour l'encodage et le décodage des métadonnées.
- `StorageEpoch` : génération de stockage. `advance` permet une troncature en O(1) et isole les tâches expirées.
- `PrivFlag` : bits de privilège correspondant à `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` et `MAINTAIN`, prenant en charge les opérations bit à bit ainsi que la combinaison `ALL`.

### Empilement des couches de stockage

- `StorageTier` : `Hot`, `Hybrid`, `Cold` ; le chemin critique utilise `Hot` par défaut.
- `TierWritePolicy` : `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy` : politique de hiérarchisation et d'écriture de `Copy` ; `HOT_ONLY` est la valeur par défaut sans surcoût ; `is_hot_only` et `allows_write` sont des `const fn` ; `Cold` et `ReadOnly` refusent tous deux les écritures.

### Plages de clés

- `KeyBound` : trois types de bornes — `Unbounded`, `Included`, `Excluded`.
- `KeyRange` : intervalle semi-ouvert `[begin, end)` ; fournit `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` et `fingerprint`.
- `strinc` : successeur immédiat d'un préfixe ; un préfixe vide ou composé uniquement de `0xFF` renvoie `None`.

### Version et espace de clés

- `Tso` : oracle d'horodatage monotone sur 64 bits alloué par le PD de TiKV (46 bits de poids fort pour les millisecondes physiques + 18 bits de poids faible pour le compteur logique) ; fournit `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId` : valide l'ID d'espace de clés de cluster sur 24 bits de l'API v2 de TiKV (borne supérieure `MAX_KEYSPACE_ID = 0x00FF_FFFF`) ; `api_v2_prefix` produit 4 octets `[b'x', b2, b1, b0]` ; `api_v2_upper_bound` renvoie une borne supérieure exclusive, le dernier espace de clés renvoyant `[b'y']` pour respecter la règle de TiKV imposant un `end_key` non vide.
- `KeyPrefix` : préfixe de clé physique stocké en ligne sur la pile (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`) ; fournit `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` et `range`.
- `RootScope` : portée d'isolation racine au niveau du cluster TiKV, comprenant `Default` (`"anydb"`), `Named` (construit via `named` ; vérifie que la valeur est non vide et ne contient pas `'/'`) et `Id(KeyspaceId)`.

### Nombres et types

- `PgNumeric` : décimaux finis ainsi que `NaN`, `Infinity`, `-Infinity` ; l'ordre de tri suit PostgreSQL ; prend en charge l'analyse, le formatage et l'arrondi au plus proche avec départage en s'éloignant de zéro.
- `SqlType` : types intégrés de PostgreSQL 19, types non signés et types étendus élargis (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ainsi que `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` de MariaDB et Oracle ; `oid` / `from_oid` assurent la conversion bidirectionnelle, et les types étendus portent en outre les mappages d'OID de tableaux directs et inverses.
- `OidMap` : OID natifs de PostgreSQL et plage d'extension fixe `EXT_BASE`.

### Modèle de données

- `Datum<'a>` : permet le décodage sans copie en utilisant des textes, des chaînes d'octets et des valeurs numériques ; inclut également `Date` (nombre de jours depuis l'époque Unix), `Time` / `TimeTz` (microsecondes), `Interval`, `Vector`, `Oid` et `Jsonb`.
- `OwnedDatum` : possède des textes, des chaînes d'octets et des vecteurs, et peut être réemprunté sous forme de `Datum`.
- Type `interval` de PostgreSQL représenté par trois composantes — mois, jour et microsecondes — où les mois et les jours sont des quantités temporelles calendaires, et non des valeurs numériques correspondant à des durées fixes.
- Structure de ligne intégrant directement 16 valeurs dans un `SmallVec`.
- Comprend un tampon de colonnes à largeur fixe, un bitmap de valeurs nulles et un `SelVec` pour la sélection des lignes actives ; `SelVec` prend en charge la sélection complète et les masques de bits.

### Délai d'attente

- Cinq catégories de délais d'attente — instruction, transaction, inactivité au sein d'une transaction, attente de verrouillage et inactivité de session. `sqlstate` et `message` correspondent respectivement à SQLSTATE et au texte du message brut de PostgreSQL 19 ; `is_fatal` permet de distinguer `ERROR` de `FATAL`.
- Limite stricte appliquée au niveau de l'organisation, de la base de données ou du rôle. `strict_multi_org` fournit la valeur par défaut pour l'isolation multi-organisations ; `0` indique qu'aucune limite n'est appliquée à ce niveau. `validate_child` rejette les configurations enfant moins restrictives que celles du parent ; `validate_explicit_set` rejette les valeurs hors plage ainsi que la valeur `0` définie explicitement lorsque le parent n'est pas à zéro (utilisez `RESET` pour hériter) ; `clamp_to` resserre en temps réel la configuration existante pour la conformer à la limite du parent.
- Délai d'attente demandé par la session ; `0` indique qu'aucune demande n'a été faite et qu'aucune limite non nulle ne peut être contournée.
- `resolve` sélectionne la plus petite valeur non nulle parmi les quatre niveaux — session, organisation, base de données et rôle ; `lock_ttl_cap_ms` n'est déterminé que par les trois derniers niveaux et ne dispose d'aucune limite globale au niveau du processus.
- `resolve_conn_limit` : sélectionne la plus petite limite valide de nombre de connexions parmi les niveaux organisation, base de données et rôle ; `0` ou une valeur négative indique qu'aucune limite n'est appliquée à ce niveau ou que celle du niveau supérieur doit être héritée. Si aucune limite n'est définie sur les trois niveaux, la fonction renvoie `0`.
- Comprend trois ensembles d'horodatages d'expiration — `Instant` pour les instructions, les transactions et les verrouillages — et fournit `effective_deadline`, `remaining_ms`, `remaining_dur` et `expired_kind`. En cas de simultanéité, le délai d'attente du verrouillage prime ; le délai d'attente de la transaction se déclenche en premier, car son niveau est `FATAL`.

### Erreurs et utilitaires

- Erreur classifiée. `sqlstate` correspond au SQLSTATE de PostgreSQL, `is_retryable` indique si le conflit peut être réessayé, et `to_pg_diag` le convertit en informations de diagnostic destinées à la transmission réseau.
- Mappage des champs `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de la réponse `ErrorResponse` v3 de PostgreSQL ; fournit `with_detail`, `with_hint`, `with_position`, `with_object` ainsi que des constructeurs pour les scénarios d'erreur courants.
- `pg_err` : comprend 269 constantes SQLSTATE et 3 603 modèles de messages d'erreur générés par `tool/pgErrSync.js` à partir de PostgreSQL 19 ; `lookup_errmsg_sqlstate` recherche un SQLSTATE en faisant correspondre des fragments littéraux du message.
- `Result<T>` : alias pour un résultat utilisant systématiquement `Error`.
- `crc32`, `now_us` : enregistrent respectivement une somme de contrôle et une horloge grossière offrant une précision de l'ordre de la microseconde.
