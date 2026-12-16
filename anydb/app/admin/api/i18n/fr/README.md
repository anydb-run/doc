# Interface de gestion des organisations AnyDB

Connectez-vous aux bases de données de gestion et de facturation via [hivk](https://docs.rs/hivk/). La plateforme configure les groupes de calcul ; les administrateurs d'organisation affectent les utilisateurs de bases de données à des groupes, et les programmes financiers ne lisent que l'utilisation de leur propre organisation.

Pour la configuration de la connexion, utilisez directement `hivk::Conf`. `io_uring` est activé par défaut sous Linux. Pour permettre à l'application de choisir le backend, désactivez la fonctionnalité par défaut de cette bibliothèque et activez le backend [hio](https://docs.rs/hio/) requis dans l'application.

Le numéro d'organisation ici provient de la source AnyDB actuelle. Les sites en aval du fournisseur de logiciels peuvent affecter de manière indépendante des numéros d'organisation locaux ; le backend doit croiser les deux contre le reçu d'activation. Les utilisateurs du site peuvent rejoindre plusieurs organisations ; les projets appartiennent à des organisations, et les bases de données appartiennent à des projets. Les membres du projet interrogent les projets autorisés via base0 et ne détiennent pas d'identifiants au niveau organisationnel.

## Consulter l'utilisation de chaque base de données de cette organisation

Lecture par mois calendaire UTC. L'exemple ci-dessous fournit un mot de passe en lecture seule via une variable d'environnement et répertorie les bases de données enregistrées de l'organisation 42 pour décembre 2026.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` démarre du curseur 0 et renvoie le prochain curseur ainsi que la page de données courante. Les champs sont l'identifiant du moteur et de la base de données, par ex. `pg:1` et `valkey:1`. Les champs peuvent être dupliqués lors de l'itération ; dédupliquez par champ et n'additionnez jamais directement les résultats paginés pour la facturation.
- Utilisez `let query = scope.query("pg", 1);` pour spécifier le moteur et le numéro de base de données. Appelez `org.usage(query).await?` pour interroger une base de données unique. Définissez `Scope.user` sur `Some(7)` pour consulter les détails publiés de l'utilisateur 7. Si la base de données n'est pas enregistrée, `None` est retourné ; si elle est enregistrée mais en attente de synchronisation, le `Database.usage` retourné est `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` effectue une requête de point par lot ; un itérateur produisant des requêtes peut également être transmis. Le lecteur répartit les requêtes par groupes de `BATCH`. Les résultats sont renvoyés dans l'ordre d'entrée, en préservant les doublons et les emplacements vides pour les bases de données non enregistrées.
- `as_of_ms` est l'heure de coupure des données, `cpu_ns` est le total de nanosecondes de calcul pour le mois en cours, `storage_byte` est le volume d'octets logiques actuels et `storage_byte_sec` est le total de secondes-octets pour le mois en cours. Le stockage s'accumule en fonction de l'utilisation réelle au fil du temps ; la capacité actuelle n'est destinée qu'à l'affichage. Le CPU n'accepte que le temps d'exécution ; ne pas considérer la latence bout en bout incluant l'attente réseau comme du CPU.

## La plateforme publie des instantanés

L'arrière-plan se connecte à `usage::Publisher` avec un compte dédié restreint aux clés `usage:*` de la base de données de facturation. Les commandes requises sont `HGET`, `HSET`, `HSETNX`, `EVAL` et `EVALSHA`. Les privilèges de configuration du compte sont accordés séparément au programme d'exploitation.

`publisher.publish(42, scope.query("pg", 1), &row).await?` accepte une valeur cumulée pour une seule base de données. `Database { name, usage: None }` enregistre uniquement une base de données manquante sans écraser l'utilisation existante. Ensuite, transmettre `Some(Usage { ... })` pour publier la valeur mesurée.

Pour le même champ, seul un horodatage as-of plus récent est accepté ; les instantanés périmés et les nouvelles tentatives avec un contenu identique renvoient `false`, et les conflits de contenu au même horodatage déclenchent une erreur. La publication est rejetée lorsque le CPU cumulé ou les secondes-octets diminuent, ou lorsqu'un instantané existant ne peut pas être décodé. La capacité actuelle peut diminuer avec la suppression. La vue d'ensemble et le détail utilisateur sont deux perspectives de requête et ne sont pas doublement facturés.

L'arrière-plan valide les entiers en Rust et utilise Lua pour comparer et remplacer atomiquement le contenu brut, empêchant toute perte de précision avec de grands entiers. Ce processus s'exécute uniquement dans l'arrière-plan. Les relations client et la tarification sont gérées par le service du site dans [base0](https://atomgit.com/net3/base0) ; les requêtes métier n'accèdent pas à la base de données de facturation.

## Les services lisent les limites de temps par groupe

La plateforme configure un compte en lecture seule dédié via `Admin::set_policy_password`. Les services utilisent `PolicyReader::local` pour se connecter via un socle local ; d'autres programmes peuvent transmettre la configuration de connexion à `PolicyReader::connect`.

`cpu_ms(Some((42, 7)))` utilise un script unique en lecture seule pour calculer l'intersection des autorisations de l'organisation 42 et des sélections de l'utilisateur 7, et renvoie la plus grande valeur en millisecondes CPU parmi elles. Lorsque l'intersection est vide ou que `cpu_ms(None)` est appelé, le palier gratuit est utilisé. Une configuration manquante, des limites de temps invalides et des échecs de connexion génèrent tous des erreurs. Ce compte ne peut ni modifier les groupements ni lire les données d'utilisation.

## Groupes administrateurs

- Utilisez `Admin::connect` pour vous connecter à la base de données d'administration. `init` remplit les groupes initiaux ; `set_group` ajuste le budget en millisecondes par requête. `grant_group` et `revoke_group` activent ou suspendent les groupes attribuables à une organisation.
- `set_org_password` configure le compte de groupe sur la base de données d'administration ; `set_reader_password` configure le compte en lecture seule sur la base de données de facturation. Transmettez respectivement un `hivk::Conf` et un mot de passe non vide à chaque connexion. Les connexions distantes doivent configurer `Conf::tls`. Les déploiements utilisant des fichiers de contrôle d'accès doivent conserver les privilèges après toute modification de compte.
- `Org::connect` se connecte à la base de données d'administration. `group_li` liste les groupes attribuables ; `add_user_group` et `remove_user_group` modifient la sélection. `user_group_li` renvoie l'intersection entre la sélection et les autorisations accordées. `user_cpu_ms` prend la valeur maximale parmi les groupes actifs, en revenant au groupe gratuit lorsqu'aucun n'est actif. N'interrogez qu'à la connexion ou lors du rafraîchissement de la politique.
- Les appelants doivent d'abord valider les identifiants de l'organisation, de l'utilisateur et de la base de données. Les comptes administrateurs ne doivent jamais être exposés aux utilisateurs se connectant normalement, et les clients en aval ne doivent pas détenir le mot de passe en lecture seule à l'échelle de l'organisation du fournisseur.
