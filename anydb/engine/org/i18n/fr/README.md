# Répertoire organisationnel AnyDB

Les organisations sont partagées entre moteurs. Le répertoire système associe les numéros de liaison des sources fiables et des contenus de ces sources aux numéros d'organisation. Des sources différentes peuvent utiliser un même numéro de liaison. Les systèmes métier conservent leurs propres membres, projets et relations de paiement.

## État des organisations

`TiKvOrgStore::set_org_suspended` met uniquement à jour l'enregistrement principal de l'organisation. L'authentification, l'admission des connexions, la liaison des utilisateurs et l'ouverture de bases de données réutilisent `OrgMeta::check_engine` : on vérifie d'abord la disponibilité de l'organisation, puis les autorisations du moteur. Lors de la réactivation d'une organisation, les moteurs et connexions individuellement désactivés sont conservés. Une nouvelle tentative de création ne réinitialise pas l'état.

La désactivation d'une organisation n'écrit qu'un seul enregistrement ; une écriture répétée n'engendre aucune modification. Après réception de l'événement de désactivation, le nœud de travail déconnecte les connexions existantes en fonction du numéro d'organisation et de l'horodatage de la première admission. À la reprise d'une connexion en veille, cet horodatage est conservé. La désactivation et la réactivation sont traitées séparément, même au sein d'un même lot de notifications ; une notification de désactivation tardive ne doit pas déconnecter une connexion réauthifiée après réactivation. Les requêtes ordinaires n'ont pas besoin de reconsulte du répertoire organisationnel à cet effet.

Lorsque la commande de gestion renvoie un résultat, l'état de l'organisation est déjà validé. La déconnexion inter-nœuds dépend toujours de la livraison des notifications. Les stratégies et comptes de lecture de consommation des déploiements indépendants doivent être révoqués séparément.

## Création de bases de données

`TiKvOrgStore::create_db` élimine les doublons en fonction de la source, de l'organisation, de l'espace de noms et du numéro de ticket. Le nom d'affichage est unique par organisation, espace et moteur. Le moteur installe les ressources de manière idempotente via `DbEngine` ; le répertoire système publie en dernier les utilisateurs et connexions dédiés. En cas de coupure, les mêmes paramètres et chaîne de vérification sont réutilisés. Une relecture ne réinitialise pas les mots de passe ni ne restaure les autorisations révoquées.

Le nom de base physique et le nom de connexion par défaut adoptent le format `db_<numéro_de_base>`. Le numéro de base logique de Valkey n'affecte que la plage de clés de la base concernée ; le changement de base logique ne modifie ni l'organisation, ni le numéro de base, ni l'utilisateur facturable. Les requêtes métier ordinaires ne résolvent pas les ressources à partir du nom d'affichage.

## Lier deux connexions au même utilisateur

Le programme de gestion procède d'abord à l'authentification pour confirmer que les deux connexions appartiennent bien à l'organisation en cours. L'exemple ci-dessous associe une connexion Valkey à une connexion PostgreSQL existante, avant l'ouverture de la connexion. Voir `examples/bind_user.rs` pour un exemple complet.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Lors de la transmission de `None`, la connexion non liée obtient un nouvel identifiant utilisateur. Lors de la transmission d'une connexion source, celle-ci doit déjà être liée. Les deux connexions doivent être autorisées à se connecter. Une liaison répétée renvoie l'identifiant initial ; une réaffectation à un autre utilisateur échoue.
- Transmettez le numéro d'organisation et `owner.get()` à la base de gestion. Le numéro de rôle n'est valide qu'au sein du moteur ; un nom ou un numéro identique ne prouve pas qu'il s'agit du même utilisateur. Lorsqu'une connexion antérieure n'est pas liée, seul le groupe par défaut est utilisé.
- `TiKvOrgStore::bind_user` renvoie l'identifiant utilisateur ainsi qu'un horodatage de validation optionnel. En cas d'écriture, il faut invalider le cache des connexions. Les opérations effectuées via `EngineCtx::bind_user` de l'hôte PostgreSQL notifient les caches de connexions enregistrés. Les sessions déjà authentifiées doivent se réauthentifier pour obtenir la nouvelle identité.
- L'identifiant utilisateur est conservé dans TiKV avec l'enregistrement de connexion. À l'heure actuelle, la liaison nécessite un appel à l'interface Rust. Les stratégies et la consommation sont accessibles via `hivk` ou `valkey-cli`.
