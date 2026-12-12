# anydb_pg_repl

Réplication logique bidirectionnelle entre PostgreSQL 19 standard et TiKV.

En sortie, le CDC de TiKV est converti en `pgoutput` v1–v4 ; une base esclave PostgreSQL 19 non modifiée peut directement exécuter `CREATE SUBSCRIPTION` sur `anydb`.

En entrée, le flux consomme la base principale standard, conserve les colonnes TOAST inchangées et marque chaque écriture afin d'éviter que le CDC sortant ne renvoie les écritures vers la base principale.

## Sortie

`LsnTsoCodec` associe un horodatage de validation TiKV à trois emplacements PostgreSQL :

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Cette correspondance établit un ordre total sur les 59 bits de poids faible du TSO. Au démarrage, `assert_commit_ts` rejette les horodatages dépassant la fenêtre autorisée.

`PrimaryKeepalive.wal_end` ne dépasse pas `(min_unflushed_commit_ts - 1) << 1` ; les battements de cœur ne valident pas les transactions qui n'ont pas encore été livrées à la base esclave.

`ReplHandlerSpi` traite `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` et `START_REPLICATION ... LOGICAL`. Le `systemid` est calculé comme `hash64(pd_cluster_id, keyspace_id)` et n'expose pas l'identifiant du PD.

Les options `streaming`, `two_phase` et `messages` de `START_REPLICATION` sont transmises telles quelles à `StreamSetup` et au flux de publication. `streaming` exige une `proto_version` d'au moins 2, tandis que `two_phase` exige au moins 3 et que le slot ait été créé avec `two_phase` activé ; sinon, une erreur de protocole est renvoyée.

L'état du slot est écrit dans `SYS_REPL_SLOT`, avec une époque de bail strictement croissante. L'acquisition, la confirmation et la libération s'effectuent toutes par des écritures compare-and-put sur les lignes déjà lues ; deux workers ne peuvent pas remporter simultanément la même époque. L'ancien worker reçoit `LeaseFenced` et ne remplace pas les emplacements déjà confirmés. Chaque `StandbyStatusUpdate` appelle `SetGCBarrier` du PD avec `confirmed_commit_ts - 1` pour installer une barrière de GC, identifiée par le préfixe de keyspace `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` conserve au niveau du cluster les enregistrements `SNAPSHOT 'export' | 'use' | 'nothing'`. N'importe quel worker `tablesync` du cluster peut lire le même `snapshot_ts`. Lors de l'exportation du snapshot, un point de sécurité du service PD est également enregistré pour éviter que les données ne soient réclaimées par la GC avant la fin du `COPY` initial.

## Trames

`ResolvedHeap` fusionne le flux de données et les événements `SYS_META_OBJ` / `SYS_DDL_JOB` en une séquence unique ordonnée par `(commit_ts, start_ts)`.

- En mode A, un `TRUNCATE` émet `Truncate ('T')` à son propre horodatage de validation, inclut les bits d'options `CASCADE` et `RESTART IDENTITY` de l'instruction, enregistre les anciens portées désactivées et masque les clés de suppression différée portant `old_scope_id`.
- Les types étendus (`i8..u128`, `vector`) sont précédés d'un `Type ('Y')` avant la première `Relation ('R')` qui y fait référence.
- `Relation` définit uniquement le bit de clé primaire `0x01` ; les contraintes `NOT NULL` et les valeurs par défaut sont fournies par le répertoire de la base esclave.
- Pour une valeur manquante en froid, `OldValue` est recherchée à `commit_ts - 1` ; si elle demeure absente, une erreur est levée. Une mise à jour n'est jamais traitée comme une insertion.
- Les enregistrements d'annulation v4 incluent 24 octets pour `abort_lsn` / `abort_time`.
- Les transactions sont produites ligne par ligne ; la file d'envoi est vidée entre chaque ligne, et un seul flux ne met en mémoire tampon que 64 MiB au maximum (`ReplConfig::max_buffer_len`).

## Entrée

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` accepte `disable`, `allow`, `prefer`, `require`, `verify-ca` et `verify-full`.

`PgReplSubscriber` exécute successivement `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, le `COPY` initial, puis `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indique le dernier emplacement de validation persisté ; l'appelant peut le sauvegarder et le transmettre à `resume_from` après une reconnexion.

`InboundState` applique les messages reçus à `InboundSink`. `Origin` enregistre le dernier emplacement source amont et le consomme ; `Message` est consommé sans modifier l'état ; `BeginPrepare` ouvre une transaction en deux phases, puis `Prepare` la transmet à `InboundSink::prepare`. Lorsqu'une colonne `'u'` est rencontrée, la ligne TiKV actuelle est d'abord lue avant que sa valeur d'origine ne soit réécrite ; aucune valeur `NULL` n'est jamais insérée.

Lorsque le hook de persistance reçoit simultanément `session_replication_role = replica`, le moteur marque chaque transaction avec `REPL_INBOUND_SOURCE = 1`, ce qui, combiné à la `filter_loop` sortante, établit une boucle bidirectionnelle sans rétroaction.

## Frontières du backend

`ReplBackend` constitue le seul contrat de stockage. La couche de déploiement l'implémente à l'aide du client keyspace, du cache de répertoire et du client PD ; `pg/repl` se situe sous `pg/server` et ne dépend que de `pg/spi`.

`PgReplService` implémente `ReplHandlerSpi`. La connexion reste détenue par le serveur, qui route de manière mixte les instructions SQL et de réplication conformément aux exigences du `tablesync` de PostgreSQL 19.

## Limites

- Refus des commandes de copie physique (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Les `DELETE` sur les tables `REPLICA IDENTITY NOTHING` sont refusés : `pgoutput` ne peut pas fournir les tuples de clé.
- `prefer` tente TLS d'abord et ne bascule sur le texte clair que si le serveur refuse la mise à niveau ; `allow` tente le texte clair d'abord et réessaie en TLS si le serveur le refuse. Les échecs d'authentification ne déclenchent pas de nouvelle tentative.
- Le moteur est découplé du backend ; les tests de bout en bout de l'adaptateur TiKV avec le conteneur PostgreSQL 19 relèvent de la couche de déploiement et d'intégration.
