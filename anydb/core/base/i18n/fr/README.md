# anydb_base

Types fondamentaux partagés entre toutes les couches d'anydb : identifiants d'org et d'objet, bits de privilège, plages de clés, horodatages de version, types numériques PostgreSQL, `Datum` sans copie, micro-lots colonnaires et erreurs unifiées.

Ce module ne dépend que de `anydb_int` et n'effectue aucune opération d'E/S. Les couches supérieures l'utilisent pour décrire l'isolation des org, les limites de l'espace de clés, les types de sérialisation et la sémantique des échecs.

`OwnedDatum`, `SqlDecimal` et les types d'horodatage sont utilisés simultanément par le moteur SQL, l'encodage des lignes de `core/tuple` et le chemin de décodage de `kv/tikv`. Les dépendances relatives aux décimales haute précision et aux horodatages restent donc partagées au niveau du crate et ne sont pas divisées en fonctionnalités par dialecte SQL.

## Utilisation

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // L'org 0 est réservé au catalogue système ; les org métier doivent être non nuls.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalle semi-ouvert [prefix, strinc(prefix)) ; un préfixe composé uniquement de 0xFF s'étend jusqu'à la fin de l'espace de clés.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Les types numériques PostgreSQL prennent en charge NaN ainsi que l'infini positif et négatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Les micro-lots colonnaires stockent des colonnes de largeur fixe et utilisent une bitmap distincte pour enregistrer les valeurs nulles.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identité et privilèges

- `OrgId` : un identifiant d'org de type `u64` ; `SYS` correspond à 0 et est réservé au catalogue système. `check_user` rejette l'org système.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid` : identifiants d'objets de catalogue et d'espace de noms à quatre niveaux (`ScopeId` fournit l'isolation initiale pour les modèles partagés en Mode A ; `ColId` sert également d'identifiant de tag Fory).
- `RoleScope` : l'étendue administrative d'un rôle — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Il s'agit de la définition unique à l'ensemble du dépôt ; `to_u8` / `from_u8` sont fournis pour l'encodage et le décodage des métadonnées.
- `StorageEpoch` : la génération du stockage. `advance` est utilisé pour une troncature en O(1) et pour isoler les tâches obsolètes.
- `PrivFlag` : bits de privilège pour `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` et `MAINTAIN`, avec prise en charge des opérations bit à bit et de la combinaison `ALL`.

### Empilement des couches de stockage

- `StorageTier` : `Hot`, `Hybrid`, `Cold` ; le chemin chaud utilise `Hot` par défaut.
- `TierWritePolicy` : `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy` : superposition et politique d'écriture pour `Copy` ; `HOT_ONLY` est la valeur par défaut sans surcharge ; `is_hot_only` et `allows_write` sont des `const fn` ; `Cold` et `ReadOnly` rejettent tous deux les écritures.

### Plages de clés

- `KeyBound` : trois types de bornes — `Unbounded`, `Included`, `Excluded`.
- `KeyRange` : intervalle semi-ouvert `[begin, end)` ; fournit `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` et `fingerprint`.
- `strinc` : successeur immédiat d'un préfixe ; renvoie `None` pour un préfixe vide ou un préfixe entièrement composé de `0xFF`.

### Version et espace de clés

- `Tso` : Timestamp Oracle monotone sur 64 bits alloué par TiKV PD (46 bits de poids fort de millisecondes physiques + 18 bits de poids faible de compteur logique) ; fournit `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId` : valide l'ID d'espace de clés de cluster sur 24 bits pour l'API v2 de TiKV (borne supérieure `MAX_KEYSPACE_ID = 0x00FF_FFFF`) ; `api_v2_prefix` renvoie 4 octets `[b'x', b2, b1, b0]` ; `api_v2_upper_bound` donne la borne supérieure exclusive, en renvoyant `[b'y']` pour le dernier espace de clés afin de respecter la règle de `end_key` non vide de TiKV.
- `KeyPrefix` : préfixe de clé physique dans une pile intégrée (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`) ; fournit `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` et `range`.
- `RootScope` : portée d'isolation racine au niveau du cluster TiKV, contenant `Default` (`"anydb"`), `Named` (construit via `named` ; validé comme non vide et exempt de `'/'`) et `Id(KeyspaceId)`.

### Nombres et types

- `PgNumeric` : décimaux finis ainsi que `NaN`, `Infinity`, `-Infinity` ; l'ordre suit PostgreSQL ; prend en charge l'analyse, le formatage et l'arrondi à mi-distance de zéro.
- `SqlType` : types intégrés de PostgreSQL 19, types étendus non signés et larges (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ainsi que `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` de MariaDB et Oracle ; `oid` / `from_oid` sont bidirectionnels, et les types étendus transportent également les mappages d'OID de tableaux avant/arrière.
- `OidMap` : OID natif PostgreSQL et plage d'extension fixe `EXT_BASE`.

### Modèle de données

- `Datum<'a>` : emprunte des textes, des chaînes d'octets et des valeurs numériques pour un décodage sans copie ; inclut également `Date` (jours depuis l'époque Unix), `Time` / `TimeTz` (microsecondes), `Interval`, `Vector`, `Oid` et `Jsonb`.
- `OwnedDatum` : possède des textes, des chaînes d'octets et des vecteurs, et peut être ré-emprunté sous forme de `Datum`.
- `PgInterval` : Représentation en trois composantes de l'`interval` de PostgreSQL en mois, jours et microsecondes, où les mois et les jours sont des quantités calendaire plutôt que des durées fixes.
- `RowSlice<'a>` : Une ligne qui intègre 16 valeurs au sein d'un `SmallVec`.
- `BatchChunk` : Un tampon de colonne à largeur fixe, une carte de nulls et un `SelVec` pour la sélection des lignes actives ; `SelVec` prend en charge la sélection de toutes les lignes et le masque de bits.

### Délai d'attente

- `TimeoutKind` : Cinq catégories de délais d'attente — instruction, transaction, inactivité dans une transaction, attente de verrou et inactivité de session. `sqlstate` et `message` correspondent respectivement au SQLSTATE et au texte du message d'origine de PostgreSQL 19 ; `is_fatal` distingue `ERROR` de `FATAL`.
- `TimeoutCeiling` : Un plafond strict imposé au niveau de l'organisation, de la base de données ou du rôle. `strict_multi_org` fournit la valeur par défaut pour l'isolation multi-organisations ; `0` signifie qu'aucune limite n'est appliquée à ce niveau. `validate_child` rejette un paramétrage au niveau enfant plus souple que celui de son parent ; `validate_explicit_set` rejette à la fois les valeurs hors plage et un `0` explicite lorsque le parent est non nul (utilisez `RESET` pour hériter à la place) ; `clamp_to` resserre les paramètres existants au moment de l'exécution pour les aligner sur le plafond du parent.
- `TimeoutCfg` : La valeur de délai d'attente demandée par la session ; `0` signifie qu'aucune demande n'a été effectuée et qu'aucun plafond non nul ne peut être contourné.
- `EffectiveTimeout` : `resolve` sélectionne la plus petite valeur non nulle parmi les quatre niveaux — demande de session, organisation, base de données et rôle ; `lock_ttl_cap_ms` est déterminé uniquement par les trois derniers niveaux, sans plafond global au niveau du processus.
- `resolve_conn_limit` : Sélectionne le plus petit plafond effectif de connexions parmi les niveaux organisation, base de données et rôle ; `0` ou une valeur négative signifie qu'aucune limite n'est appliquée ou qu'il faut hériter à ce niveau. Si aucun des trois niveaux ne définit de limite, la fonction renvoie `0`.
- `TimeoutBudget` : Trois ensembles d'échéances `Instant` pour les instructions, les transactions et les verrous, exposant `effective_deadline`, `remaining_ms`, `remaining_dur` et `expired_kind`. En cas d'égalité, les délais d'attente des verrous ont priorité ; les délais d'attente des transactions sont signalés en premier car ils sont `FATAL`.

### Erreurs et utilitaires

- `Error` : Erreurs classées par catégories. `sqlstate` correspond au SQLSTATE de PostgreSQL, `is_retryable` indique les conflits pouvant être réessayés, et `to_pg_diag` convertit l'erreur en un diagnostic à transmettre sur le réseau.
- `PgDiag` : Mappe les champs `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de l'`ErrorResponse` de PostgreSQL v3 ; fournit `with_detail`, `with_hint`, `with_position`, `with_object` et des constructeurs pour les cas d'erreur courants.
- `pg_err` : 269 constantes SQLSTATE et 3 603 modèles de messages d'erreur générés à partir de PostgreSQL 19 par `tool/pgErrSync.js` ; `lookup_errmsg_sqlstate` associe les messages à partir de fragments littéraux et renvoie le SQLSTATE.
- `Result<T>` : Un alias de résultat qui utilise toujours `Error`.
- `crc32`, `now_us` : Sommes de contrôle des enregistrements et horloge à grain grossier avec une résolution à la microseconde.
