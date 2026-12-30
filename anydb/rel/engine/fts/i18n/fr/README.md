# anydb_fts

Les trois capacités secondaires d'anydb : recherche plein texte, sécurité au niveau des lignes et notifications d'événements du cluster.

Les trois sous-systèmes sont indépendants les uns des autres et conçus selon un modèle de propriété mono-cœur : sessions, cache de planification et descripteurs de stockage ne sont pas partagés entre threads ; entre cœurs, les messages ne transitent qu'au travers de `hio_mesh`.

## Recherche plein texte

`TsVector` conserve les termes triés par ordre lexicographique, ainsi que leurs positions et poids ; `TsQuery` prend en charge `&`, `|`, `!` et les phrases positionnelles `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

La configuration anglaise supprime les mots vides, mais le comptage des positions se poursuit ; l'espacement des phrases traversant des mots vides est donc identique à celui de PostgreSQL. Le fractionnement ne réalise qu'une conversion en minuscules ASCII ; les caractères multi-octets sont conservés tels quels.

L'index inversé ne place pas une liste d'occurrences entière dans une seule clé. Toutes les lignes partagent le préfixe `t{phys}_i{idx}{scope}` ; `ShardedGin::with_prefix` permet aux moteurs non SQL d'opter pour le préfixe logique `v{org}{db}V{ver}` :

- `\x00 || terme || \x01 || fragment u48` : fragment compressé, valeur de type `roaring::RoaringBitmap`, au plus `2^16` décalages de documents par fragment.
- `\x02 || doc_id` : ligne compacte de document vers descripteur ; `\x03 || type || descripteur` : descripteur vers identifiant de document.
- `\x04 || terme || \x01 || doc_id` : incrément `+1` / `-1` écrit en ligne.
- `\x06 || doc_id` : `tsvector` complet, lu uniquement lors de la vérification exacte d'une phrase ou d'un tri.
- `\x07 || doc_id` : ligne de statistiques BM25, codant la longueur du document et la fréquence de chaque terme ; le tri n'a pas à recharger le vecteur complet.

Les identifiants de documents sont alloués par la séquence `GinDoc` d'`anydb_autoid` ; un redémarrage, une suppression ou une compression ne les réinitialise jamais.

L'évaluation booléenne compile d'abord la requête en un programme postfixé, puis l'exécute itérativement, sans créer de future empaqueté pour chaque nœud. `Not` parcourt les lignes de documents par complément en flux, sans matérialiser au préalable l'ensemble des documents ; les termes négatifs de `And` sont directement soustraits des résultats de l'opérande précédente. La négation de phrases et la négation pondérée nécessitent une vérification exacte selon la position ou le poids ; les candidats complets sont donc conservés et affinés lors du rattrapage par table. Ce rattrapage lit les vecteurs et descripteurs par pages de `SCAN_PAGE` ; les requêtes larges ne résident donc pas simultanément tous les vecteurs.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

En production, `TiKvGinStore` lie `GinStore` à l'`SqlTxn` courant ; chaque méthode de lecture/écriture vérifie et applique d'abord le `TimeoutBudget` de l'appelant, un budget expirant renvoyant `Error::Timeout` avant l'émission de requêtes groupées. Les autres implémentations de `GinStore` servent à l'intégration embarquée et aux tests.

## Sécurité au niveau des lignes

`RlsPolicy` correspond à une ligne de `pg_policy`. `RlsPlanner::compile` compile une `RlsRequest` en `using`, `check`, barrière de sécurité et clé de cache de planification.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Les règles de combinaison suivent la logique de PostgreSQL : les politiques `PERMISSIVE` sont d'abord combinées par `OR`, les politiques `RESTRICTIVE` ensuite par `AND`, et les deux groupes entre eux par `AND`. En l'absence de toute politique PERMISSIVE applicable, l'accès est refusé par défaut. Un `role_li` vide signifie `PUBLIC`.

`WITH CHECK` couvre `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` et `COPY FROM`. Si une instruction UPDATE n'inclut pas de `WITH CHECK`, on retombe sur `USING`. Un échec de vérification renvoie `Error::RlsViolation` avec SQLSTATE `42501` ; le rapport d'erreur identifie la première politique ayant réellement contribué à une expression `WITH CHECK`, et non une politique n'intervenant que dans `USING` ou réservée à `SELECT`.

La barrière `LEAKPROOF` décompose le prédicat de la politique en deux parties :

- `barrier.pushdown` ne contient que des expressions leakproof, pouvant être poussées en sécurité vers le stockage ou l'index ;
- `barrier.local` contient les expressions restantes, qui doivent être évaluées au-dessus de la barrière.

Une condition non leakproof fournie par l'utilisateur n'est jamais exécutée avant le prédicat de la politique ; `1 / (secret - 10)` ne voit donc pas les lignes masquées par la politique. `AND` est décomposé terme à terme ; dès qu'une branche d'un `OR` n'est pas leakproof, l'ensemble de l'`OR` reste local.


La clé de cache de planification `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` inclut le rôle effectif résolu après analyse du contexte de sécurité de la vue, ainsi que le scope du mode A figé dans le prédicat. Une vue `SECURITY DEFINER` fait correspondre les politiques au rôle propriétaire et porte explicitement, via `SecurityMode::definer`, les indicateurs `bypass_rls`/`is_owner` du propriétaire ; un appelant disposant de `BYPASSRLS` ou de l'identité du propriétaire de la table ne peut donc pas élever les privilèges de cette fonction. `SECURITY INVOKER` utilise les indicateurs propres à l'appelant.

Une instruction `INSERT ... ON CONFLICT DO UPDATE` ou `MERGE` peut emprunter plusieurs branches. `RlsPlan::branch_check_li` et `branch_using_li` conservent des prédicats indépendants pour chaque action ; `enforce_branch` et `visible_branch` ne vérifient que les branches effectivement exécutées, tandis qu'`enforce` préserve l'`AND` conservateur de toutes les branches.

`FilterPlan::barrier` indique si une barrière est encore nécessaire après fusion du prédicat de la politique et de la condition utilisateur ; même si la politique est entièrement leakproof, ce drapeau reste vrai si la condition utilisateur ne l'est pas.

## Notifications du cluster

`NotifyBuffer` met en attente les `NOTIFY` dans la transaction :

- charge utile limitée à 8000 octets, nom de canal limité à 63 octets ;
- dédoublonnement de `(canal, charge)` au sein d'une même transaction ;
- `SAVEPOINT` enregistre la profondeur ; `RELEASE` fusionne les notifications internes avec la couche parente ; `ROLLBACK TO` ne supprime que les notifications internes ;
- Seul le `COMMIT` émis par le côté appelant déclenche l'écriture, par `commit_buffer`, de la notification de vie dans le `MutationOverlay` de la même transaction.

Les clés de `SYS_NOTIFY_LOG` sont :

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Tous les balayages et le GC démarrent avec le préfixe `(org_id, database_id)` ; aucune visibilité inter-organisations n'existe. Les buckets temporels sont découpés toutes les 60 s sur base de millisecondes physiques TSO ; le GC ne supprime que des buckets entiers et ne touche jamais le bucket courant.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` reçoit au moment de sa construction le `now_tso` de démarrage et s'abonne à partir de ce timestamp, sans rejouer l'historique antérieur. Chaque appel à `poll` rebalayage depuis ce niveau et déduplique selon la clé persistée : les clés sont triées par `start_ts`, mais les transactions deviennent visibles dans l'ordre de commit ; utiliser l'ordre des clés comme niveau ferait définitivement sauter les transactions longues tardives. L'ensemble de déduplication est le prix de cette correction ; `advance_since_ts` pousse le niveau jusqu'à la borne de commit sûre pour le GC et purge toutes les clés en dessous, gardant l'ensemble borné sur les abonnements de longue durée.

`poll` insère les frames `'A'` dans la file de la session cible, puis réveille le Worker Core correspondant via le `CoreWakeGate` de `WakeMatrix` ; un core en exécution n'émet pas d'appel système, seul le flanc de sommeil déclenche un réveil effectif. `drain_core_frame_li` remet l'ensemble des frames en attente d'un core à l'Infra Core, qui les transmet par le mesh ; la `SessionNotifyQueue` est finalement détenue par le Worker Core lui-même, qui appelle `ready_for_query` pour la libérer.

Les frames de chaque session ne sont émises qu'à la frontière `ReadyForQuery('I')`. Les frontières `T` ou `E` continuent de mettre en cache, si bien qu'une notification n'intercalera jamais au milieu d'un bloc multi-lignes de `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Contraintes d'utilisation

- Un index et un ensemble d'abonnements à un canal sont détenus par un seul core ; les écrivains ne partagent pas la mémoire, la livraison inter-cores passe par `hio_mesh`.
- Les positions dans un document utilisent `u16` ; un document seul peut représenter 16 383 positions de tokens.
- La tokenisation ne normalise que la casse ASCII ; le tokeniseur ne fait pas de troncature (stemming), la configuration `english` ne filtre que les mots-vide.
- Les opérandes d'une phrase positionnelle doivent être des tokens ou des chaînes de phrases ; une sous-expression booléenne impliquée dans `<->` ne peut fournir d'intervalle de positions.
- `NotifyHub` s'abonne au niveau du Hub et compte sur la déduplication par clé pour garantir que les transactions tardives ne sont pas perdues ; le journal persistant n'est pas lui-même une file ordonnée par commit.
- `drain_core_frame_li` est le point de relais inter-cores : les frames quittent le mapping du Hub et parcourent le mesh pour atteindre le Worker propriétaire de la session.
- Le GC opère par buckets temporels entiers ; le bucket courant n'est jamais purgé prématurément.

## Tests

`engine/fts/tests/` couvre :

- Intersection de tokens fréquents inter-shards et fusion compressée. Les tests assignent les numéros de documents à partir de juste avant la frontière de shard et vérifient la fusion automatique, le purge manuel des deltas ainsi que l'équivalence des ensembles de résultats avant et après fusion ;
- Phrases `<->` et distance `<N>`, tombes et reconstruction ;
- Combinaisons RLS lâche/strict, refus par défaut, code `42501` de `WITH CHECK`, validation des branches ON CONFLICT/`MERGE`, barrière `LEAKPROOF`, portée du mode A et clés de cache de plan ;
- Déduplication des notifications, rollback de `SAVEPOINT`, écriture du journal au commit/rollback, isolation inter-organisations et inter-bases, non-rejeu de l'historique au démarrage, transactions tardives, relais de frames inter-cores, réveil des cores endormis, frontière de frames `ReadyForQuery('I')`.
