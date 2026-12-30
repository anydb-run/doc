# Runtime de fonctions et services d'extension

Sur la fondation du stockage d'objets et de la base de données relationnelle, AnyDB intègre dans le même processus un runtime de fonctions serverless, un planificateur de tâches distribuées ainsi que les infrastructures de communication et de domaine couramment utilisées par les backends de sites web.

## Couche de runtime de fonctions serverless

Intègre le moteur open source de Cloudflare, [workerd](https://github.com/cloudflare/workerd), en tant que runtime de fonctions serverless, prenant en charge l'exécution directe de code JavaScript et WebAssembly, afin que les agents et les développeurs puissent déployer la logique métier directement à proximité des données.

- Accès direct, dans le même processus, à la base de données, au stockage d'objets et au courriel :

  Les fonctions s'exécutent au sein du même système de services qu'AnyDB et accèdent directement, grâce aux liaisons intégrées, à la base de données de l'organisation (lecture seule ou lecture/écriture), aux buckets de stockage d'objets et à la capacité d'envoi de courriels.

  Le code métier n'a plus besoin d'assembler des chaînes de connexion externes et une série de clés d'API tierces, ce qui élimine également la latence supplémentaire liée au passage par une passerelle d'accès externe.

  Fournit par ailleurs la gestion des clés de chiffrement, les requêtes `fetch` standard et le contrôle des stratégies réseau sortantes.

- Publication atomique et déclenchement d'événements transactionnels :

  Les paquets de code sont publiés et basculés de manière atomique via un manifeste de versions, et les configurations de tâches planifiées associées sont synchronisées automatiquement lors du déploiement.

  Mécanisme intégré de déclenchement d'événements basé sur la boîte d'envoi des transactions de la base de données : lors de l'écriture d'une opération métier, l'événement de déclenchement est enregistré dans la même transaction, garantissant une cohérence stricte entre la validation des données et le déclenchement de la fonction ; en cas d'échec de livraison, une reprise automatique avec recul exponentiel est effectuée.

- Isolation multi-locataires et garde-fous de ressources :

  Exécuté dans un bac à sable isolé V8, avec un nombre d'instances concurrentes contrôlé par noyau, des limites de mémoire par instance (64 Mo par défaut) et de délai d'expiration par exécution (30 s par défaut), afin d'empêcher un script défaillant de saturer le nœud.

## Couche de tâches planifiées

Couche d'orchestration unifiée construite sur une base de paires clé-valeur distribuées : un seul moteur couvre à la fois les tâches périodiques de la base de données et les réveils planifiés des fonctions serverless, sans nécessiter le déploiement d'un système d'orchestration externe.

- Compatibilité `pg_cron` et orchestration inter-services :

  Compatibilité native de `pg_cron` 1.6 au sein de la base de données, permettant de gérer les tâches périodiques et les tâches ponctuelles via du SQL standard, avec consultation de l'historique d'exécution.

  Le même moteur d'orchestration peut également déclencher à intervalle fixe des fonctions serverless ou des flux d'événements, adapté au nettoyage périodique des données, à la génération planifiée de rapports consolidés et au réveil planifié des agents intelligents.

- Anti-doublon distribué et auto-récupération en cas de panne :

  L'état d'orchestration est persisté dans des shards de paires clé-valeur distribuées, combinant un barrage d'époque par shard et une location de tâche (30 s par défaut) pour la réclamation d'exécution.

  Chaque tâche arrivée à échéance est réclamée une seule fois, au même instant, par le nœud maître légitime ; si le nœud d'exécution tombe en panne en cours de route, la location expire et un autre nœud prend automatiquement le relais, sans omission ni exécution en double.

- Réveil par événement et contrôle de la concurrence :

  La boucle d'orchestration s'endort et se réveille précisément selon l'heure d'échéance la plus proche, réagissant immédiatement à l'écriture de nouvelles tâches ou à un basculement de shard, évitant ainsi une consommation CPU due au polling vide à haute fréquence ; le nombre maximal de concurrences par machine est également limité afin de prévenir un afflux de déclenchements qui saturerait les services en aval.

## E-mails, certificats et résolution de noms de domaine

Conçu pour le scénario de « mise en ligne d'un site complet en une commande », l'activation à la demande permet de compléter l'infrastructure réseau et de communication courante côté backend, en partageant le même système de stockage et de permissions multi-locataires :

- Service de messagerie : activation à la demande de la réception et de l'envoi de messages, avec possibilité d'interagir avec des fonctions serverless pour le traitement des e-mails.
- Automatisation de la demande de certificats : validation, stockage et distribution centralisés des certificats TLS de domaines, simplifiant l'exploitation HTTPS multi-domaines.
- Résolution de noms de domaine en mode autoritaire : service intégré de résolution autoritaire UDP/TCP, permettant, en combinaison avec la base de données et le stockage d'objets, un hébergement complet de site en un seul endroit.

## Prochaines étapes

- [Vue d'ensemble de l'architecture](./overview.md) : rappel de la structure en couches, de la gouvernance multi-locataires et des mécanismes d'intégration entre les couches.
- [Environnement de développement](../deploy/dev.md) : démarrage rapide d'un nœud unique via Docker.
- [Référence des fichiers de configuration](../deploy/config.md) : consulter la documentation de configuration de `worker.nt`, `cron.nt`, `mail.nt` et `dns.nt`.
- [Mise en service et déploiement du runtime de fonctions](../fn/provision.md) : publier des fonctions, configurer les expressions de planification et gérer les clés.
- [Résolution de noms de domaine](../dns/provision.md) : zones autoritatives, enregistrements et enregistrements synthétiques dynamiques.
- [Automatisation des certificats](../cert/provision.md) : délivrance et renouvellement automatiques, chargement à chaud sans redémarrage.
- [Service de messagerie](../mail/provision.md) : activation du service de messagerie, vérification de domaine et configuration des comptes de routage.
