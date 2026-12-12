# anydb_base

Types de base partagés entre toutes les couches d'anydb : identifiants de locataire et d'objet, bits d'autorisation, intervalles de clés, horodatages de version, types numériques PostgreSQL, `Datum` sans copie, micro-lots colonnaires et gestion unifiée des erreurs.

Il ne dépend que de `anydb_int` et n'effectue aucune opération d'E/S. Les couches supérieures l'utilisent pour décrire l'isolation des locataires, les limites de l'espace de clés, les types en ligne et la sémantique d'échec.

`OwnedDatum`, `SqlDecimal` et les types d'horodatage sont utilisés simultanément par le moteur SQL, l'encodage de lignes de `core/tuple` et le chemin de décodage de `kv/tikv`. Par conséquent, la précision décimale élevée et les dépendances temporelles restent partagées au niveau du crate, sans séparation des fonctionnalités selon le dialecte SQL.

## Utilisation

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Le locataire n°0 est réservé aux catalogues système ; les locataires métier doivent avoir un identifiant non nul.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Intervalle semi-ouvert [prefix, strinc(prefix)) ; le préfixe entièrement composé de 0xFF s'étend jusqu'à la fin de l'espace de clés.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Le type numérique PostgreSQL prend en charge NaN, l'infini positif et l'infini négatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Les micro-lots colonnaires conservent des colonnes de largeur fixe et utilisent un bitmap distinct pour enregistrer les valeurs nulles.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaces

### Identifiants et autorisations

- `TenantId` : identifiant de locataire de type `u64` ; `SYS` vaut 0 et est réservé aux catalogues système ; `check_user` refuse les locataires système.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid` : identifiants des objets de catalogue et des espaces de noms à quatre niveaux (`ScopeId` sert à isoler les modèles partagés en Mode A, et `ColId` est également utilisé comme ID de tag Fory).
- `RoleScope` : étendue administrative du rôle, avec `ClusterSuperuser`, `TenantAdmin` et `DatabaseScoped` ; définition unique pour l'ensemble du dépôt ; `to_u8` / `from_u8` servent au codage et au décodage des métadonnées.
- `StorageEpoch` : génération de stockage ; `advance` permet de tronquer et d'isoler les anciennes tâches en O(1).
- `PrivFlag` : bits d'autorisation `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` et `MAINTAIN`, avec prise en charge des opérations bit à bit et de la combinaison `ALL`.

### Couches de stockage

- `StorageTier` : `Hot`, `Hybrid` et `Cold` ; le chemin chaud utilise `Hot` par défaut.
- `TierWritePolicy` : `ReadWrite`, `AppendOnly` et `ReadOnly`.
- `TierPolicy` : stratégie de copie et d'écriture par couche ; `HOT_ONLY` est la valeur par défaut sans surcoût, tandis que `is_hot_only` et `allows_write` sont des `const fn` ; `Cold` et `ReadOnly` rejettent tous deux les écritures.

### Intervalles de clés

- `KeyBound` : trois types d'extrémités : `Unbounded`, `Included` et `Excluded`.
- `KeyRange` : intervalle semi-ouvert `[begin, end)` ; fournit `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` et `fingerprint`.
- `strinc` : successeur immédiat d'un préfixe ; renvoie `None` pour un préfixe vide ou entièrement composé de `0xFF`.

### Versions et espace de clés

- `Tso` : Oracle d'horodatage monotone sur 64 bits attribué par le PD de TiKV (46 bits supérieurs pour les millisecondes physiques + 18 bits inférieurs pour le compteur logique) ; fournit `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId` : vérifie l'ID d'espace de clés de 24 bits de l'API TiKV v2 (limite supérieure `MAX_KEYSPACE_ID = 0x00FF_FFFF`) ; `api_v2_prefix` renvoie 4 octets `[b'x', b2, b1, b0]` ; `api_v2_upper_bound` fournit la borne supérieure exclusive, et les espaces de clés finaux renvoient `[b'y']` pour correspondre à la règle de TiKV exigeant un `end_key` non vide.
- `KeyPrefix` : préfixe de clé physique stocké dans une pile imbriquée (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`) ; fournit `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` et `range`.
- `RootScope` : domaine d'isolation racine au niveau du cluster TiKV, comprenant `Default` (`"anydb"`), `Named` (construit à partir de `named` et validé pour être non vide et ne contenir aucun `'/'`) et `Id(KeyspaceId)`.

### Nombres et types

- `PgNumeric` : décimal fini avec prise en charge de `NaN`, `Infinity` et `-Infinity` ; l'ordre de tri suit PostgreSQL ; prend en charge l'analyse, le formatage et l'arrondi semi-lointain à zéro.
- `SqlType` : types intégrés de PostgreSQL 19, types étendus non signés et à grande largeur (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ainsi que `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` et `clob` de MariaDB et Oracle ; `oid` / `from_oid` assurent une correspondance bidirectionnelle, et les types étendus fournissent également les correspondances directes et inverses des OID de tableau.
- `OidMap` : OID natifs PostgreSQL et intervalle d'extension fixe `EXT_BASE`.

### Modèle de données

- `Datum<'a>` : emprunte des chaînes de caractères, des séquences d'octets et des valeurs numériques pour un décodage sans copie ; inclut également `Date` (nombre de jours depuis l'époque Unix), `Time` / `TimeTz` (microsecondes), `Interval`, `Vector`, `Oid` et `Jsonb`.
- `OwnedDatum` : possède des chaînes de caractères, des séquences d'octets et des vecteurs, et peut les réemprunter sous forme de `Datum`.
- `PgInterval` : représentation en trois parties (mois, jours et microsecondes) de l'`interval` de PostgreSQL ; les mois et les jours sont des quantités calendaires, non des durées fixes.
- `RowSlice<'a>` : une ligne intégrant 16 valeurs en mémoire dans un `SmallVec`.
- `BatchChunk` : tampon pour colonnes à largeur fixe, bitmap des valeurs nulles et sélection des lignes actives via `SelVec` ; `SelVec` prend en charge la sélection complète et les masques de bits.

### Délai d'attente

- `TimeoutKind` : cinq types de délais d'attente (instruction, transaction, inactivité au sein d'une transaction, attente de verrou, inactivité de session) ; `sqlstate` et `message` correspondent respectivement au SQLSTATE et au message original de PostgreSQL 19, et `is_fatal` distingue `ERROR` de `FATAL`.
- `TimeoutCeiling` : plafond strict imposé à un niveau quelconque (locataire, base de données ou rôle) ; `strict_multi_tenant` fournit la valeur par défaut pour l'isolation multi-locataires ; `0` indique qu'aucune limite n'est fixée à ce niveau. `validate_child` rejette les configurations d'un sous-niveau moins restrictives que le niveau parent ; `validate_explicit_set` rejette, lorsque le niveau parent n'est pas nul, à la fois les valeurs hors limites et les `0` explicites (utiliser plutôt `RESET` pour hériter) ; `clamp_to` resserre à l'exécution les configurations existantes conformément au niveau parent.
- `TimeoutCfg` : valeur de délai d'attente demandée par la session ; `0` signifie qu'aucune demande n'est formulée et ne permet de contourner aucune limite non nulle.
- `EffectiveTimeout` : `resolve` retient la plus petite valeur non nulle parmi la demande de la session et les quatre niveaux (locataire, base de données, rôle) ; `lock_ttl_cap_ms` est déterminé uniquement par les trois derniers niveaux, sans plafond global au niveau du processus.
- `resolve_conn_limit` : retient la plus petite limite effective de connexions parmi les trois niveaux (locataire, base de données, rôle) ; `0` et les nombres négatifs indiquent qu'aucune limite n'est fixée ou que l'héritage s'applique ; si aucun des trois niveaux ne définit de limite, `0` est renvoyé.
- `TimeoutBudget` : trois ensembles d'échéances `Instant` pour les instructions, les transactions et les verrous, fournissant `effective_deadline`, `remaining_ms`, `remaining_dur` et `expired_kind` ; en cas d'égalité, les verrous ont la priorité, et le dépassement du délai de transaction est signalé en premier en raison de `FATAL`.

### Erreurs et outils

- `Error` : erreurs classées, avec `sqlstate` mappant le SQLSTATE de PostgreSQL, `is_retryable` signalant les conflits pouvant être réessayés et `to_pg_diag` convertissant en diagnostic de communication.
- `PgDiag` : mappe les champs `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de la réponse `ErrorResponse` v3 de PostgreSQL, et fournit `with_detail`, `with_hint`, `with_position`, `with_object` ainsi que des constructeurs pour les erreurs fréquentes.
- `pg_err` : 269 constantes SQLSTATE et 3603 modèles de messages d'erreur générés depuis PostgreSQL 19 par `tool/pgErrSync.js` ; `lookup_errmsg_sqlstate` fait correspondre un fragment littéral du message et renvoie le SQLSTATE.
- `Result<T>` : alias de résultat utilisant systématiquement `Error`.
- `crc32`, `now_us` : vérification d'intégrité des enregistrements et horloge grossière à la granularité de la microseconde.
