# Couche de base de données relationnelle

Au-dessus de la couche de stockage d'objets, nous construisons une base de données relationnelle distribuée nativement compatible avec PostgreSQL, alliant légèreté en mode autonome et capacité de mise à l'échelle horizontale.

## Compatibilité avec PostgreSQL

- Compatibilité native des protocoles et de l'écosystème :

  Compatible directement avec le protocole de ligne de PostgreSQL, elle permet de se connecter sans modification du code métier via `psql` et les pilotes existants pour divers langages.

  Prend en charge les transactions complètes, l'optimisation des requêtes, la modification de schéma en ligne et la réplication logique ; en plus de fonctionner comme base de données principale autonome, elle peut s'abonner à un flux de réplication logique PostgreSQL existant pour la sauvegarde, le partage de charge en lecture seule ou une migration progressive.

- Plugins intégrés prêts à l'emploi :

  Nous avons réécrit en Rust les plugins PostgreSQL courants suivants, intégrés directement dans le moteur sans nécessiter d'installation de bibliothèques dynamiques externes ; il suffit d'exécuter `CREATE EXTENSION` pour les activer :

  - [pgvector](https://github.com/pgvector/pgvector) : stockage de vecteurs et recherche de similarité, utilisé pour la mémoire des agents intelligents et la recherche sémantique.
  - [pg_cron](https://github.com/citusdata/pg_cron) : tâches planifiées intégrées à la base de données, exécutant périodiquement des requêtes SQL selon une syntaxe Cron standard.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) : correspondance floue de texte et recherche de similarité basées sur les trigrammes.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html) : fonctions courantes de chiffrement et de déchiffrement, telles que le hachage, le chiffrement et les résumés cryptographiques.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html) : génération d'identifiants uniques globaux (UUID) sous plusieurs formats standards.
  - [citext](https://www.postgresql.org/docs/current/citext.html) : type de chaîne de caractères insensible à la casse, souvent utilisé pour les adresses e-mail et les noms d'utilisateurs.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html) : suppression des diacritiques des caractères multilingues pour faciliter la recherche unifiée.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html) : calcul de la distance d'édition et de la similarité phonétique entre chaînes.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html) : stockage d'ensembles légers de paires clé-valeur dans une seule colonne.

  De plus, le moteur prend nativement en charge la recherche full-text en chinois et dans plusieurs langues, tout en offrant une couche de compatibilité pour les extensions C natives, permettant de charger des plugins PostgreSQL externes selon les besoins.

## Moteur clé-valeur construit sur le stockage d'objets

- Moteur distribué orienté stockage d'objets (référence : [SlateDB](https://github.com/slatedb/slatedb)) :

  Les bases de données traditionnelles écrivent directement les tables et les index sous forme d'un ensemble de fichiers locaux, ce qui les limite par la capacité d'une seule machine et le nombre de descripteurs de fichiers.

  AnyDB s'inspire de l'approche de [SlateDB](https://github.com/slatedb/slatedb) en construisant directement un moteur LSM distribué sur la couche de stockage d'objets : les écritures sont d'abord consignées dans un journal de pré-écriture, puis, après vidage sur disque, les données forment des fichiers de données immuables ordonnés et des listes de versions, le tout étant stocké dans la couche de stockage d'objets.

  Comparé aux bases de données distribuées traditionnelles à trois réplicas (données stockées en trois copies, chacune effectuant sa propre fusion redondante), le déploiement direct sur la couche de stockage d'objets hérite naturellement des avantages du code correcteur d'effacement et de la compression transparente, réduisant l'occupation du disque de plus de moitié et éliminant le gaspillage d'écritures et de puissance de calcul dû à la fusion redondante multi-réplicas.

  La fusion des fichiers de données et la récupération d'espace en arrière-plan ne nécessitent qu'une seule exécution et peuvent être déléguées à un processus indépendant `anydb-compactd` déployé sur des machines bon marché pour s'exécuter de manière asynchrone, sans monopoliser le CPU ni la bande passante disque des requêtes en ligne.

- Fusion du stockage d'objets et du moteur de base de données pour éliminer les coûts d'appel distant :

  Les solutions courantes sur le marché combinant « base de données + stockage d'objets cloud » doivent, à chaque écriture de journal ou récupération de données froides, effectuer un appel HTTPS vers un service S3 externe, passant par la résolution DNS, la poignée de main cryptographique, l'authentification par signature et le relais de passerelle ; une seule requête prend généralement entre 10 et 50 millisecondes, avec des latences extrêmes pouvant atteindre 50 à 150 millisecondes ou plus, et les écritures fréquentes génèrent également des coûts d'appel d'interface considérables.

  AnyDB intègre le stockage d'objets et le moteur de base de données dans un seul système, contournant complètement la chaîne de la passerelle S3 externe :

  Sur une machine unique ou un nœud mixte calcul-stockage, le moteur de base de données appelle directement la couche de stockage d'objets au sein du même processus, sans surcoût de sérialisation réseau, et effectue des lectures/écritures locales NVMe directes, avec un aller-retour de l'ordre de 0,1 à 0,5 milliseconde.

  Dans un cluster multi-nœuds, même pour les lectures/écritures inter-machines, les nœuds communiquent directement via des connexions binaires QUIC légères et persistantes (par défaut, transmission directe non chiffrée en réseau interne avec vérification CRC32C ; chiffrement et authentification TLS bidirectionnels activés selon les besoins sur le réseau public), avec un aller-retour généralement compris entre 0,5 et 2 millisecondes en réseau local.

  En estimation globale, par rapport à une architecture avec stockage d'objets cloud externe, AnyDB réduit généralement la latence de 10 à 50 fois sur les deux chemins principaux que sont la synchronisation et l'écriture des journaux de transaction ainsi que la récupération des requêtes froides (passant de dizaines de millisecondes à des sous-millisecondes ou 1 à 2 millisecondes), tout en éliminant complètement les frais de requête à l'unité du stockage d'objets externe.

  Lors de tests de référence YCSB sur une machine 8 cœurs, la latence médiane des requêtes ponctuelles SQL de bout en bout est d'environ 0,13 milliseconde, et celle des charges de travail mixtes lecture-écriture est d'environ 0,86 milliseconde, les temps de réponse globaux se rapprochant de ceux d'une base de données locale.

## Cache hybride à deux niveaux et lecture à froid à la demande

- Cache hybride à deux niveaux combinant mémoire et disque local (référence : [foyer](https://github.com/foyer-rs/foyer)) :

  Pour allier le faible coût et la capacité illimitée du stockage d'objets à la faible latence d'une base de données locale, le moteur a implémenté, en s'inspirant de [foyer](https://github.com/foyer-rs/foyer), un cache hybride à deux niveaux sans verrou par cœur.

  Le premier niveau utilise un cache `S3-FIFO` en mémoire, le second niveau un cache sur disque NVMe local ; un filtre de fréquence permet de n'écrire sur le disque que les blocs de données chauds accédés de manière répétée, évitant ainsi qu'un balayage ponctuel de grandes tables ne vide le cache chaud.

  Les requêtes concurrentes de récupération pour un même bloc de données sont également automatiquement fusionnées et dédupliquées, empêchant un effondrement du cache déclenché par la perte de validité de données chaudes.

- Lecture à froid fine et à la demande :

  Lorsqu'une requête froide ne trouve pas de données dans le cache, il n'est pas nécessaire de télécharger l'intégralité du fichier de données.

  Pour les requêtes ponctuelles, les données sont récupérées avec précision par blocs de 16 Ko par défaut (taille ajustable de 4 Ko à 64 Ko) ; lors de la première lecture de la fin d'un fichier froid, l'index et le filtre sont récupérés en une seule opération de 64 Ko.

  Pour les balayages de plage, les blocs adjacents sont automatiquement fusionnés en lectures continues d'au plus 1 Mo, conciliant ainsi la latence de démarrage à froid et le débit séquentiel.

## Calcul sans état et garantie de persistance

- La couche de calcul est sans état, permettant une mise à l'échelle à la hausse ou à la baisse à tout moment, sans crainte de panne :

  La passerelle SQL, chargée de la gestion des connexions et de l'exécution des requêtes, est entièrement sans état, ne stocke aucune donnée persistante en local et permet d'ajuster le nombre de nœuds à la demande en fonction du trafic.

  Les nœuds de calcul clé-valeur, qui assurent les lectures et écritures sur les fragments, ne dépendent pas non plus de disques locaux pour conserver les données faisant autorité : les tampons d'écriture en mémoire et les caches à deux niveaux ne sont que des couches d'accélération abandonnables à tout moment. Les nœuds ne gèrent les fragments que par le biais d'un droit d'exclusivité assorti d'un bail.

  En cas de coupure de courant accidentelle, de terminaison forcée ou de mise hors ligne volontaire d'un nœud de calcul, aucune intervention manuelle ni copie du disque local n'est nécessaire.

  Une fois le bail de l'ancien nœud expiré (15 secondes par défaut, configurable) ou après une transition planifiée, les autres nœuds du cluster reprennent automatiquement le fragment : ils incrémentent d'abord le numéro d'ère de manière atomique dans la couche de stockage d'objets pour ériger une barrière et rejeter directement les écritures différées potentiellement laissées par l'ancien nœud, prévenant ainsi toute scission ; ils lisent ensuite la dernière liste depuis le stockage d'objets et rejouent les journaux non encore vidés sur disque pour rétablir rapidement le service.

- Garantie de persistance (zéro perte des transactions validées) :

  Toutes les validations de transactions de la base de données relationnelle — qu'elles concernent un seul fragment ou plusieurs — passent impérativement par le chemin de la validation de groupe synchrone : les journaux pré-écriture de plusieurs transactions concurrentes sont regroupés en lots, et le succès de la validation n'est renvoyé au client qu'après persistance dans la couche de stockage d'objets et réception de la confirmation.

  Dans un cluster multi-nœuds, les journaux sont persistés de manière redondante sur plusieurs machines au niveau inférieur ; dès que le client reçoit un succès `COMMIT`, même si le nœud de calcul subit une coupure de courant la milliseconde suivante, les données déjà validées ne seront jamais perdues (zéro perte de données), tandis que les transactions non validées seront automatiquement annulées lors de la reprise après incident.

  Le moteur clé-valeur sous-jacent conserve également un mode optionnel de vidage asynchrone par lots, destiné aux scénarios de type cache tolérant une perte de données sur une fenêtre très courte et recherchant un débit maximal ; les transactions SQL standard garantissent par défaut un vidage synchrone strict.

## Implémentation des transactions distribuées

- Horodatage décentralisé et instantanés multi-version :

  AnyDB ne dépend pas d'un serveur d'horodatage centralisé indépendant, ce qui élimine le goulot d'étranglement lié à un point unique et les allers-retours supplémentaires entre nœuds pour obtenir un horodatage.

  Chaque nœud utilise une horloge logique hybride (HLC) pour générer des horodatages de version globaux et strictement croissants. Toutes les données sont conservées en plusieurs versions, indexées par la paire clé + horodatage ; les requêtes de lecture accèdent directement à la version de l'instantané correspondant, sans que les lectures et les écritures ne se bloquent mutuellement.

- Tampon d'écriture local et points de sauvegarde légers :

  Les modifications effectuées pendant l'exécution d'une transaction sont d'abord mises en cache dans une couche de recouvrement locale, sans altérer le stockage sous-jacent avant la validation.

  Les `SAVEPOINT` imbriqués et les annulations partielles ne révoquent que les clés modifiées par la sous-transaction elle-même ; le surcoût est proportionnel à l'ampleur des modifications de la sous-transaction, ce qui convient aux logiques métier complexes et à la gestion des exceptions.

- Chemin rapide sans coordination pour un fragment unique :

  La grande majorité des transactions portant sur une seule base ou un seul fragment n'ont pas besoin d'engager une validation en deux phases complexe.

  Lors de la validation, si toutes les modifications concernent le même fragment, le moteur vérifie séquentiellement les conflits d'écriture et les préconditions au sein du fragment, puis les rend atomiquement effectives par un seul écrit de journal en validation de groupe synchrone, sans enregistrement d'état de transaction supplémentaire ni surcoût de coordination inter-nœuds.

- Validation en deux phases sur demande pour les fragments multiples :

  Lorsqu'une transaction modifie simultanément plusieurs fragments, elle passe automatiquement à une validation en deux phases utilisant la clé primaire comme point de validation atomique unique :

  Première phase (préparation) : des verrous d'intention persistants (enregistrant la position de la clé primaire et son délai d'expiration) ainsi que des enregistrements provisoires sont écrits simultanément dans tous les fragments participants et vidés de manière synchrone sur disque ; si l'un des fragments détecte un conflit, il interrompt immédiatement l'opération et nettoie les verrous d'intention.

  Deuxième phase (validation atomique de la clé primaire) : l'état validé et l'horodatage de la validation sont écrits dans le fragment où réside la clé primaire et vidés de manière synchrone sur disque. Une fois cette étape réussie, l'ensemble de la transaction distribuée est considéré comme atomiquement effectif ; même si le nœud de coordination tombe en panne à ce moment, les requêtes ultérieures qui détecteront des verrous d'intention résiduels interrogeront automatiquement l'état de la clé primaire pour poursuivre la validation ou nettoyer les verrous expirés.

  Troisième phase (effectivité dans les fragments secondaires) : les verrous d'intention des autres fragments participants sont simultanément convertis en versions de données officielles et les enregistrements de verrouillage sont nettoyés.

- Niveaux d'isolation complets et verrouillage pessimiste de lignes :

  Prise en charge native des niveaux d'isolation standard de PostgreSQL : `READ COMMITTED` (par défaut, chaque instruction lit le dernier instantané validé), `REPEATABLE READ` (isolation par instantané au niveau de la transaction) et `SERIALIZABLE` distribué (vérification du jeu de lecture et de l'ère du prédicat lors de la validation pour prévenir les déviations d'écriture).

  Prise en charge également des verrous pessimistes de lignes via `SELECT ... FOR UPDATE` et `FOR SHARE` ; les mises à jour de lignes chaudes soumises à une forte contention sont directement mises en file d'attente pour l'acquisition du verrou, évitant ainsi les cycles de réessai optimistes stériles.

## Bases de données et tables illimitées

Dans PostgreSQL natif, la création de chaque base ou table nécessite l'ouverture de nouveaux répertoires dans le système de fichiers, de plusieurs fichiers physiques et la duplication des catalogues système, ce qui consomme plusieurs méga-octets de disque ainsi qu'une mémoire résidente et des descripteurs de fichiers non négligeables ; des dizaines de milliers de créations peuvent ainsi faire basculer un nœud.

Dans AnyDB, chaque organisation, base de données et table n'est qu'un préfixe numéroté léger au sein d'un espace de clés unifié et ordonné ; toutes les données de lignes, les index et les catalogues système sont stockés selon un encodage clé-valeur unifié.

La création de bases et de tables ne génère aucun fichier physique, n'alloue ni processus dédié ni pool de mémoire fixe : créer une organisation ou une base vide n'ajoute qu'environ 1 Ko de métadonnées sur le disque ; créer une table vide n'ajoute que quelques centaines d'octets de métadonnées de structure.

Les métadonnées et les blocs de données sont chargés à la demande et automatiquement évacués lorsqu'ils ne sont plus utilisés. Même si des millions de bases et de tables créées par des agents intelligents restent longtemps inactives dans le cluster, la consommation mémoire est quasi nulle en l'absence de requêtes ; la réponse est immédiate dès qu'une requête arrive, et en cas de pic d'activité, le même mécanisme de fragmentation sous-jacent assure automatiquement une mise à l'échelle horizontale.

## Planification à long terme

La prise en charge des protocoles Valkey, MariaDB et Oracle sera ultérieurement étendue sur la même base.

Il ne s'agit pas simplement d'intégrer plusieurs bases de données dans un même processus, mais du résultat d'une conception découplée au niveau fondamental :

- Découplage entre protocoles et exécution du stockage :

  Le stockage d'objets, le moteur clé-valeur pour transactions distribuées, les index, la recherche plein texte, ainsi que les planificateurs et exécuteurs de requêtes SQL génériques sont tous découplés des protocoles réseau spécifiques des bases de données.

  Pour intégrer un nouveau protocole de base de données, il suffit d'implémenter l'adaptation du protocole réseau et du dialecte syntaxique correspondant, tout en réutilisant directement le noyau de stockage et d'exécution éprouvé.

- Isolation unifiée multi-locataires et de l'espace de clés :

  L'écoute réseau, l'isolation des organisations, la vérification des autorisations et la mesure de la consommation en temps réel ont été abstraits dès la conception en fonction du type de moteur ; les différents protocoles stockent leurs données sous des préfixes d'espace de clés distincts, sans interférence mutuelle.

  Lors de l'activation future de plusieurs protocoles de base de données, il suffira de maintenir un unique cluster de stockage et un système de gestion opérationnelle, sans avoir à déployer et sauvegarder séparément chaque base de données.

## Prochaines étapes

- [Environnement d'exécution des fonctions et services d'extension](./runtime.md) : découvrez les fonctions sans serveur au sein du même processus, les tâches planifiées et l'infrastructure backend de site web.
- [Activation de PostgreSQL et autorisations](../pg/provision.md) : créez des organisations, des bases de données, des rôles et activez les extensions intégrées.
- [Connexion et utilisation quotidienne](../pg/usage.md) : utilisez `psql`, les pilotes de langage, la recherche vectorielle, les tâches planifiées et la consultation des factures.
- [Cluster en production](../deploy/cluster.md) : déployez un cluster haute disponibilité à trois nœuds ou un cluster à séparation du calcul et du stockage.
