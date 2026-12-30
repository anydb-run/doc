# Vue d'ensemble de l'architecture

AnyDB unifie la prise en charge des protocoles, le runtime de fonctions, la base de données relationnelle et le stockage d'objets par code correcteur dans une même base de processus, décomposable en nœuds de rôles à échelle indépendante selon les besoins.

```mermaid
flowchart TD
  subgraph app["Runtime de fonctions et services étendus"]
    direction LR
    WEB["DNS / certificats / e-mail<br>Activation à la demande"]
    WK["Runtime de fonctions<br>workerd intégré"]
    CRON["Tâches planifiées<br>pg_cron / déclencheurs"]
  end

  subgraph db["Couche base de données et interface"]
    direction LR
    PG["Protocole PostgreSQL<br>pgvector / recherche plein texte"]
    KV["Clé-valeur distribué et transactions<br>LSM / cache hybride à deux niveaux"]
    S3["Passerelle objet S3<br>9000"]
  end

  subgraph obj["Couche de stockage d'objets"]
    direction LR
    OBJ[("Stockage d'objets par code correcteur<br>Compression par niveaux / extension à chaud en ligne")]
    CON["Consensus QuePaxa<br>Routage MementoHash"]
  end

  subgraph base["Moteur de base"]
    direction LR
    HIO["Runtime asynchrone hio<br>io_uring / affinité CPU / mise en veille des connexions"]
    DISK["Média de stockage<br>Répertoire local / NVMe brut Linux"]
  end

  WEB --> WK
  CRON -. Réveil .-> WK
  WK ==>|Lecture/écriture SQL| PG
  WK ==>|Lecture/écriture d'objets| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Membres topologiques .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigation de la documentation par couche

- [Couche de stockage d'objets](./storage.md) : compatibilité avec le protocole S3, code correcteur, compression par niveaux, extension à chaud, routage par consensus et écriture directe sur disque brut.
- [Couche de base de données relationnelle](./db.md) : compatibilité avec PostgreSQL, moteur clé-valeur orienté stockage d'objets, cache à deux niveaux, calcul sans état et transactions distribuées.
- [Runtime de fonctions et services étendus](./runtime.md) : runtime de fonctions `workerd` intégré, tâches planifiées distribuées, e-mail, certificats et résolution de domaines.

## Intégration des différentes couches

La stratification ne signifie pas de multiples microservices se relayant. AnyDB intègre toutes les capacités en un ensemble cohérent grâce à deux mécanismes.

- Appel direct intra-processus et basculement transparent inter-nœuds :

  En déploiement mono-serveur, les différentes couches s'invoquent directement au sein du même processus, sans surcoût de sérialisation réseau.

  Une fois déployé sur plusieurs machines, la même interface bascule automatiquement en appel réseau QUIC inter-nœuds (chiffrement désactivé par défaut sur le réseau interne + vérification CRC32C pour réduire la charge, authentification par TLS bidirectionnel sur le réseau public), la logique de haut niveau restant inchangée.

- Suppression à la demande et orchestration des rôles par répertoire :

  Le serveur permet de supprimer des modules à la compilation selon les besoins ; à l'exécution, il suffit de placer le fichier `.nt` correspondant dans le répertoire de configuration pour définir le rôle de la machine.

  Une seule image permet de démarrer un nœud autonome complet ou de le découpler en nœud de stockage pur, nœud de consensus témoin, nœud de fusion en arrière-plan ou passerelle de protocole sans état.

## Gouvernance multi-locataires

Un mécanisme multi-locataires unifié traverse tous les protocoles, permettant à un grand nombre d'organisations de partager en toute sécurité le même cluster.

- Isolation légère : l'espace de données et les droits sont isolés par organisation et par base de données ; les organisations inactives n'occupent pratiquement aucun thread ni mémoire permanente.
- Délais et quotas : quatre niveaux de limites de délai sont pris en charge (organisation, base de données, rôle, session), imposant des quotas de ressources unifiés à PostgreSQL et S3.
- Mesure en temps réel : les volumes de calcul, de lecture/écriture et de stockage sont comptabilisés en continu par organisation, facilitant l'intégration directe avec la facturation et le partage des coûts.

## Étapes suivantes

- [Couche de stockage d'objets](./storage.md) : approfondir la conception de la base de persistance.
- [Couche de base de données relationnelle](./db.md) : approfondir les transactions distribuées et les mécanismes de mise en cache.
- [Runtime de fonctions et services étendus](./runtime.md) : approfondir le runtime de fonctions et les tâches planifiées.
- [Environnement de développement](../deploy/dev.md) : démarrer rapidement une instance mono-nœud en local avec Docker.
