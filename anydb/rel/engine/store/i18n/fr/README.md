# anydb_store

Stockage des lignes et routage des transactions pour anydb.

Les données de ligne sont encodées selon le TiKV Row Format v2 et accompagnées d'une vérification CRC32 ; `values` contient la charge utile v2 sans étiquettes (les entiers sont encodés en little-endian avec la largeur minimale, les flottants utilisent un encodage comparable de 8 octets, les textes et les vecteurs sont conservés sous forme d'octets bruts), en adéquation avec `write_v2_as_datum` de TiKV. L'octet de vérification est calculé selon les spécifications `i64_le`, `u64_le` et `u32_le(len) || raw` de `encode_for_checksum`. La vérification est recalculée directement sur le slice de la charge utile brute ; la projection de certaines colonnes ne décode ni ne copie les colonnes non demandées. Lors de la lecture, la projection s'effectue selon le masque de colonnes ; les colonnes manquantes prennent automatiquement `ColumnMeta::default_val`, de sorte que `ADD COLUMN DEFAULT <constante>` ne nécessite pas de réécrire les lignes existantes.

En mode A, chaque clé de lecture/écriture des tables partagées porte un `_scope_id` ; les intervalles de balayage sont limités à `[0x04 || scope, 0x04 || (scope + 1))`, empêchant toute lecture croisée entre organisations.

La couche transactionnelle pilote de manière unifiée les trois modes pessimiste, optimiste et par pipeline : le verrouillage ponctuel sur une seule clé utilise `WakeUpModeForceLock`, tandis que le verrouillage par lots sur plusieurs clés utilise `WakeUpModeNormal` ; `FOR SHARE` / `FOR KEY SHARE` sont mappés au verrou partagé TiKV 9, et `FOR UPDATE` / `FOR NO KEY UPDATE` au verrou exclusif, les deux prenant en charge `NOWAIT` et `SKIP LOCKED`.

`READ COMMITTED` active par défaut `RcCheckTs` : les conflits font l'objet de nouvelles tentatives bornées dans le cadre de `TimeoutBudget` ; lors du balayage paginé, le balayage entier est relancé à la mise à jour de l'horodatage, afin d'éviter qu'une même instruction ne voie des instantanés différents d'une page à l'autre.

`SAVEPOINT` enregistre, selon la profondeur, les écritures, les `NOTIFY` et la force de verrouillage de chaque clé dans la couche superposée locale ; le retour en arrière d'une sous-transaction ne libère que les verrous de ligne ajoutés par cette couche. Lorsque cette couche met à niveau un verrou partagé externe en verrou exclusif, le retour en arrière le redescend à un verrou partagé, sans modifier le verrou externe. Les verrous à libérer sont dédupliqués à l'aide d'un ensemble haché, et le coût du retour en arrière est proportionnel au nombre de verrous de cette couche.

`SERIALIZABLE` effectue des vérifications de ligne via `Mutation::Lock` sur les clés lues ponctuellement et via la version `SYS_SSI_EPOCH` au niveau de la table ; lors de la validation, il rejette les déviations d'écriture concurrentes et renvoie `40001`. Le verrouillage de l'ensemble de lecture et l'écriture préalable de la ligne d'époque incluent tous deux `DoConstraintCheck`, afin d'éviter que TiKV 9 ne saute la vérification des conflits de version. Lors d'un appel direct à `SqlTxn::scan*`, l'époque est enregistrée selon le préfixe de l'intervalle : comme les clés primaires sans signe ou avec un handle commun ne sont pas distinguables en octets du scope du mode A, les époques sans scope et avec scope candidat sont enregistrées simultanément, afin d'éviter que le balayage du mode B n'omette les lectures fantômes au niveau de la table. L'époque d'une même table ou d'un même scope n'est lue qu'une seule fois.

## Utilisation

L'exemple suivant active la fonctionnalité `mock` pour piloter directement un cluster simulé en interne :

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Les écritures restent dans la couche superposée locale et ne sont envoyées à TiKV qu'au moment de la validation.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfaces

### Stockage des lignes

- `TableStore::new` : lie la description de la table et la colonne de clé primaire, et valide le numéro de table physique ainsi que le scope du mode A.
- `TableStore::row_key`, `row_range` : clés et intervalles de lignes avec scope.
- `TableStore::get`, `batch_get`, `scan` : lecture selon un masque de colonnes, les colonnes manquantes étant comblées par les valeurs par défaut du catalogue ; `batch_get` consulte d'abord la couche superposée transactionnelle, puis regroupe les autres clés en une seule lecture par lots instantanée, utilisée par `BatchPointGet` et `IndexLookUp` pour le retour à la table.
- `TableStore::scan_index` : balayage de l'index secondaire ; en mode `SERIALIZABLE`, la version du prédicat au niveau de la table est également enregistrée. Les intervalles de clés convertissent les extrémités `Included` / `Excluded` en bornes de balayage semi-ouvertes.
- `TableStore::put_row`, `insert`, `update`, `delete` : écriture et maintenance de l'index secondaire ; `put_row` ne maintient pas l'index ; en cas de refus d'écriture dû à `tier_policy`, `Error::ReadOnlyTier` (`25006`) est renvoyé. `insert` ajoute `Assertion::NotExist` à la clé primaire et aux clés d'index uniques non dégradées par `NULL` ; les insertions en double sont rejetées lors de l'écriture préalable. La suppression et la mise à jour réutilisent la longueur de la ligne brute déjà lue ; la suppression ne décode que les colonnes nécessaires à la clé et au prédicat ; pour la suppression d'un index couvrant, seule la clé est construite via `IndexSpec::key_of`, de sorte que les colonnes `INCLUDE` n'ont pas besoin d'être incluses dans la projection de suppression.
- `TableStore::prepare_backfill` : génère des spécifications d'index réutilisables pour la création d'index en ligne, que le DDL peut réutiliser ligne par ligne lors du remplissage.
- `encode_row`, `decode_row` : encodage et décodage du format Row v2 ; la charge utile est débarrassée de ses étiquettes, et `decode_row` recalcule le CRC32 de la charge utile brute selon les spécifications TiKV.

### Transactions

- `SqlTxn::begin_mock`, `begin_tikv` : créent une transaction ; `SqlTxnCfg` spécifie le niveau d'isolation, le mode de concurrence, `txn_source` et le budget de délai d'attente. `begin_mock` n'est compilé que si la fonctionnalité `mock` est activée ; les builds de production n'intègrent pas par défaut le cluster simulé en interne.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete` : pour les lectures ponctuelles, la couche superposée est d'abord consultée, puis l'instantané TiKV ; `batch_get` n'envoie à une lecture instantanée par lots que les clés non trouvées dans la couche superposée ; le balayage lit par pages et fusionne les écritures locales, la suppression locale ne pouvant pas réduire le résultat en dessous de `limit` ; les balayages de plage effectués après un vidange par pipeline ne sont pas pris en charge.
- `SqlTxn::lock_key_li`, `get_for_update` : verrouillage selon `LockStrength` et `LockWait` ; `NoWait` renvoie `55P03`, `SkipLocked` saute les clés en conflit.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify` : tamponnement des écritures et notifications des sous-transactions ; la profondeur de base n'enregistre pas les journaux d'annulation des couches superposées ; `RELEASE` et `ROLLBACK TO` retirent simplement les données des journaux de sous-transaction et les intègrent à la couche parente, sans cloner chaque clé.
- `SqlTxn::flush_chunk` : le vidage en pipeline n'est activé qu'en l'absence de verrou pessimiste et de point de sauvegarde ; après le vidage, `ROLLBACK TO SAVEPOINT` est refusé.
- `SqlTxn::commit`, `rollback` : une vérification SSI est effectuée avant la validation ; le retour en arrière libère immédiatement l'ensemble des verrous. Dans TiKV réel, l'ensemble de lectures ponctuelles `RcCheckTs` sur `start_ts` détecte d'un coup les validations concurrentes, sans demander d'horodatage supplémentaire à PD ; l'émulateur interroge la table de versions locale.
- `SqlTxn::attach_schema_validator` : attache la preuve de bail local du nœud ; si le bail est valide et que les versions concordent, la validation saute la lecture du répertoire ; en cas d'expiration ou de divergence de version, retour à la vérification faisant autorité de la barrière de répertoire.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf` : enregistre `UsageDelta` (octets de lignes, octets d'index, nombre de lignes écrites) selon la profondeur du point de sauvegarde ; `RELEASE` fusionne, `ROLLBACK TO` rejette, et seuls les éléments de `COMMIT` sont pliés dans `TxnOutcome.usage`.

### États et erreurs

- `IsolationLevel` : `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag` : `Idle`, `Active`, `Failed` ; après un échec, seul le retour en arrière est autorisé, code d'erreur `25P02`.
- `Error::sqlstate` : `40001` échec de sérialisation, `55P03` verrou indisponible, `57014` délai d'exécution dépassé, `25P04` délai de transaction dépassé, `25P03` délai d'inactivité en transaction dépassé, `25006` couche en lecture seule, `0A000` non pris en charge ; les erreurs de répertoire et d'index encapsulées conservent leur propre SQLSTATE, cohérent avec `to_pg_diag().sqlstate`.
