<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Cliquez pour essayer AnyDB, base de données distribuée" />
    </picture>
  </a>
</p>

# AnyDB

À l'ère de l'intelligence artificielle, les principaux utilisateurs des bases de données passent progressivement des humains aux agents intelligents.

Un dialogue, une tâche, une génération d'application : les bases de données sont créées à tout moment et en tout lieu, et continuent de croître.

Ce nouveau modèle de bases de données infinies vient directement contrecarrer l'architecture des bases de données traditionnelles :

- Des micro-bases de données massives que le système ne peut plus absorber :

  Les bases de données traditionnelles allouent des processus, de la mémoire partagée et des pools de connexions par instance, ce qui entraîne une consommation importante de mémoire même à l'état vide.

  Face à des micro-bases de données infinies, créées à tout moment et restant longtemps en veille, ni le matériel ni les factures ne peuvent suivre.

- Complexité opérationnelle élevée :

  Avec la baisse continue des coûts de développement, « créer un site web en une seule phrase » est devenu monnaie courante.

  La configuration de l'environnement et des clés pour les agents intelligents devient un nouveau coût opérationnel.

  Bases de données, stockage d'objets, noms de domaine, certificats, messagerie, tâches planifiées, et ainsi de suite.

  Les multiples services fonctionnent chacun de leur côté, ce qui rend leur maintenance coûteuse.

- Extensibilité limitée :

  Les solutions telles que [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), basées sur SQLite et le stockage d'objets, sont légères au démarrage, mais la capacité maximale d'une base ne dépasse pas 10 GB, et les écritures sont limitées par un traitement sériel en point unique.

  Dès qu'une application créée à la volée connaît une forte hausse de trafic et une augmentation massive des données, elle atteint rapidement les plafonds architecturaux de capacité et de débit.

Une nouvelle ère exige une nouvelle architecture.

AnyDB a été conçu pour cela, développé à partir de zéro en Rust.

## Architecture technique

AnyDB = stockage d'objets + base de données + environnement d'exécution de fonctions sans serveur + tâches planifiées + serveur de messagerie + demande automatisée de certificats + résolution de noms de domaine + …

### Couche de stockage d'objets

La couche de stockage d'objets constitue la base de persistance de l'ensemble du système. Elle repose sur une conception en nœuds pairs, capable d'établir un consensus sans dépendre de services externes. Les données sont stockées grâce à des codes d'effacement et à une compression transparente hiérarchisée, tout en prenant en charge l'extension à chaud en ligne sans interruption de service.

#### Compatibilité avec le protocole S3

- Interface standard prête à l'emploi :

  La solution est nativement compatible avec le protocole S3, prenant en charge l'authentification par signature, le téléversement par morceaux, le contrôle des versions, le chiffrement côté serveur, les politiques d'accès, la configuration CORS et la suppression automatique des données expirées selon leur cycle de vie.

  Les clients et outils S3 existants pour les différents langages peuvent y être connectés directement, sans modification.

- Optimisation unifiée des objets de petite et grande taille :

  Les petits objets sont automatiquement regroupés et fusionnés avant l'écriture, afin d'éviter que le nombre massif de petits fichiers ne surcharge l'index. Les grands objets sont lus et écrits en flux continu, sans charger l'intégralité du fichier en mémoire.

  Les métadonnées des conteneurs et des objets sont mutualisées avec la couche de stockage clé-valeur distribuée, tandis que les blocs de données réels sont directement placés dans la couche de stockage d'objets.

#### Stockage par codes d'effacement

- Configuration flexible selon la taille du cluster :

  Les codes d'effacement divisent une donnée en `K` blocs de données, puis calculent `M` blocs de vérification, soit un total de `K+M` fragments stockés sur différents nœuds ou disques.

  Qu'il s'agisse de blocs de données ou de blocs de vérification endommagés, tant que le nombre simultané de blocs perdus ne dépasse pas `M`, les données d'origine peuvent être entièrement reconstruites à partir de n'importe quels `K` blocs restants.

  Par exemple, avec `2+1` soit 3 fragments au total, la perte d'un fragment quelconque permet de tout restaurer grâce aux deux autres ; avec `4+2` soit 6 fragments, la perte simultanée de deux fragments quelconques peut également être entièrement compensée.

  Par défaut, l'écriture se fait localement (`1+0`), sans redondance supplémentaire.

  Plus le nombre de nœuds du cluster est élevé, plus les blocs de vérification peuvent être répartis sur un plus grand nombre de blocs de données, réduisant ainsi le coût par unité de stockage utile.

  Un petit cluster de 3 nœuds peut être configuré en `2+1`, ne nécessitant que 1,5 fois l'espace, soit 50 % de disque en moins que trois réplicas ; avec 6 disques ou plus, une configuration `4+2` permet de tolérer simultanément la panne de deux disques pour le même espace de 1,5 fois ; pour les grands clusters de 10 disques ou plus, les configurations `8+2` ou `16+4` ne nécessitent que 1,25 fois l'espace, soit plus de 58 % de disque économisé par rapport à trois réplicas.

- Saut des disques lents et lecture parallèle :

  Le système surveille en temps réel l'état de santé de chaque disque et saute automatiquement les disques lents ou défectueux.

  Lors de la lecture, les données sont récupérées en parallèle depuis plusieurs disques. Dès que `K` fragments sont réunis, les données complètes sont reconstituées, sans que la réponse globale ne soit ralentie par un seul disque lent.

- Auto-réparation en arrière-plan et priorité aux opérations en cours :

  Des vérifications périodiques en arrière-plan permettent de réparer les fragments de données endommagés ou manquants.

  Lorsque le système détecte une forte activité de lecture-écriture, les tâches d'auto-réparation ralentissent automatiquement pour ne pas monopoliser la bande passante métier.

#### Compression transparente hiérarchisée

- Compression différenciée selon la température des données :

  La couche inférieure intègre `mzstd` (Zstandard) et LZ4, entièrement implémentés en Rust.

  Les données chaudes bénéficient d'une compression rapide afin de préserver la latence, tandis que les données tièdes et froides utilisent `mzstd` avec un taux de compression élevé et la possibilité de partager des dictionnaires. Pour les données courantes telles que les enregistrements de base de données, le JSON, les journaux et les textes, cela permet généralement d'économiser encore 50 % à 75 % d'espace.

- Saut automatique des données non compressibles :

  Les formats déjà compressés tels que JPEG, PNG, WebP, MP4 et GZIP, ainsi que les données chiffrées à haute entropie, sont automatiquement identifiés et stockés tels quels sur le disque, sans gaspillage de CPU. Lorsque le gain de compression est négligeable, la version originale est également conservée.

- Réduction cumulative des coûts :

  En combinant les codes d'effacement et la compression transparente, l'espace disque occupé par les textes courants et les données structurées peut généralement être réduit à un quart, voire un huitième, de celui des solutions traditionnelles à trois réplicas non compressés.

#### Extension à chaud en ligne et mise hors service progressive

- Mise à niveau en ligne des pools (par exemple, passage de `2+1` à `8+2`) :

  Les données déjà stockées dans les pools existants restent verrouillées sur disque selon leur configuration `K+M` ; l'extension ne nécessite ni de supprimer les anciens disques ni de recalculer les données.

  Après l'agrandissement du cluster, il suffit de configurer les nouvelles machines dans un nouveau pool selon un ratio plus économe en espace (par exemple `8+2`). Une fois que le système a vérifié que tous les nouveaux nœuds sont en ligne, que le nombre de disques correspond et qu'il n'y a pas de conflit d'adresses, le nouveau pool peut être mis en ligne atomiquement, sans interruption de service.

  Chaque nœud surveille en arrière-plan les changements de topologie du cluster et met automatiquement à jour les connexions en cas d'ajout, de suppression ou de modification d'adresse de nœud, sans nécessiter de redémarrage du service.

- Acheminement des nouvelles données selon des poids configurables :

  Chaque pool peut se voir attribuer un poids d'écriture indépendant. Après la mise en ligne d'un nouveau pool, il suffit d'en augmenter le poids pour que les nouvelles données y soient automatiquement acheminées, tandis que les anciennes données restent dans le pool d'origine et continuent d'être lues normalement.

- Vidage à débit limité et retrait sécurisé des anciens pools :

  Pour mettre hors service un ancien pool `2+1` ou remplacer d'anciennes machines, il suffit de définir le poids de l'ancien pool à 0 pour le passer en mode de vidage.

  Le système déplace alors les anciennes données vers le nouveau pool à un débit limité, en prenant en charge la reprise après interruption et la vérification du contenu. Une fois l'index basculé, les anciennes données sont supprimées. Les écritures concurrentes sont automatiquement évitées, permettant ensuite de retirer en toute sécurité l'ancien pool ou de réutiliser les anciennes machines.

#### Protocole de consensus et routage cohérent

- Consensus par témoins QuePaxa :

  Le système utilise [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), développé en interne, pour gérer les membres du cluster, l'appartenance des fragments et le basculement entre les rôles primaire et secondaire, sans dépendre d'un cluster de métadonnées distinct.

  En conditions normales, un aller-retour réseau suffit pour confirmer une soumission ; en cas de fluctuations réseau ou de panne de nœud, le système bascule et converge automatiquement pour éviter les scissions.

- Routage cohérent avec MementoHash :

  Basé sur [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), ce système répartit uniformément les fragments entre les nœuds, sans nécessiter de maintenir un anneau de nœuds virtuels lourd.

  Lors de l'ajout ou du retrait de nœuds, seule la petite partie de données concernée est migrée, évitant ainsi un déplacement massif de données sur l'ensemble du réseau lors d'une extension.

#### Répertoire local et écriture directe sur disque nu Linux

Pour le développement et les déploiements légers, le système lit et écrit directement dans un répertoire local, sans configuration préalable.

Un cluster de production Linux peut prendre en charge directement des disques nus, en contournant le système de fichiers pour réduire les surcoûts supplémentaires.

### Couche de base de données relationnelle

Au-dessus de la couche de stockage objet, construire une base de données relationnelle distribuée, nativement compatible PostgreSQL, alliant légèreté en mono-nœud et capacité de mise à l'échelle horizontale.

#### Compatibilité PostgreSQL

- Compatibilité native du protocole et de l'écosystème :

  Compatible directement avec le protocole filaire PostgreSQL, il est possible de se connecter sans couture via `psql` et les pilotes existants de tous les langages, sans réécrire le code applicatif.

  Prise en charge des transactions complètes, de l'optimisation des requêtes, de la modification de schéma en ligne et de la réplication logique ; en plus de fonctionner comme serveur principal autonome, il peut également s'abonner à un flux de réplication logique PostgreSQL existant pour la sauvegarde, la répartition en lecture seule ou la migration progressive.

- Extensions intégrées prêtes à l'emploi :

  Nous avons réécrit en Rust les extensions PostgreSQL courantes suivantes, intégrées directement dans le moteur, sans installation de bibliothèques dynamiques externes ; il suffit d'exécuter `CREATE EXTENSION` pour les activer :

  - [pgvector](https://github.com/pgvector/pgvector) : stockage vectoriel et recherche par similarité, utilisé pour la mémoire des agents et la recherche sémantique.
  - [pg_cron](https://github.com/citusdata/pg_cron) : tâches planifiées intégrées à la base de données, exécution périodique de requêtes SQL via la syntaxe Cron standard.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) : correspondance floue et recherche par similarité de texte basée sur les trigrammes.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html) : fonctions courantes de hachage, de chiffrement et de résumés cryptographiques.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html) : génération d'identifiants UUID au format standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html) : type de chaîne insensible à la casse, couramment utilisé pour les adresses e-mail et les noms d'utilisateur.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html) : suppression des diacritiques des caractères multilingues pour faciliter la recherche unifiée.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html) : calcul de la distance d'édition et de la similarité phonétique entre chaînes de caractères.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html) : stockage d'ensembles légers de paires clé-valeur dans une seule colonne.

  En outre, le moteur prend nativement en charge la recherche full-text en chinois et multilingue, et fournit en parallèle une couche de compatibilité pour extensions C natives, permettant le chargement à la demande d'extensions PostgreSQL externes.

#### Moteur clé-valeur construit sur stockage objet

- Moteur distribué orienté stockage objet (inspiré de [SlateDB](https://github.com/slatedb/slatedb)) :

  Les bases de données traditionnelles écrivent directement les tables et les index sous forme d'ensembles de fichiers locaux, limitées par la capacité d'une machine unique et le nombre de descripteurs de fichiers.

  AnyDB s'inspire de l'approche de [SlateDB](https://github.com/slatedb/slatedb) pour construire un moteur LSM distribué directement au-dessus de la couche de stockage objet : les écritures passent d'abord par le journal de pré-écriture, puis les données écrites sur disque forment des fichiers de données ordonnés immuables et des listes de versions, le tout étant déposé dans la couche de stockage objet.

  Par rapport à une base de données distribuée à trois réplicas classique (données stockées en trois copies, chaque copie effectuant ses propres fusions redondantes), le fait d'écrire directement dans la couche de stockage objet permet d'hériter naturellement des avantages du codage correcteur d'erreurs et de la compression transparente, réduisant la consommation de disque de plus de moitié et éliminant les écritures et le gaspillage de calcul liés aux fusions redondantes multi-réplicas.

  La fusion des fichiers de données et le ramassage des orphelins en arrière-plan n'ont besoin d'être exécutés qu'une seule fois ; ils peuvent être délégués à un processus indépendant `anydb-compactd` déployé sur des machines à faible coût pour s'exécuter de manière asynchrone, sans empiéter sur le CPU et la bande passante disque des requêtes en ligne.

- Fusion du stockage objet et du moteur de base de données, éliminant les surcoûts d'appels distants :

  Les solutions courantes de type « base de données + stockage objet cloud » passent par des appels HTTPS vers un service S3 externe à chaque écriture de journal ou accès aux données froides, impliquant la résolution de nom de domaine, la négociation TLS, l'authentification par signature et le routage par passerelle. Une requête unique nécessite généralement de 10 à 50 ms, avec une latence de queue souvent supérieure à 50-150 ms, et un volume d'écritures élevé engendre des facturations d'API non négligeables.

  AnyDB intègre le stockage objet et le moteur de base de données dans un système unifié, contournant complètement la chaîne de passerelles S3 externes :

  Sur un nœud autonome ou un nœud à co-localisation stockage et calcul, le moteur de base de données invoque directement la couche de stockage objet dans le même processus, avec un coût de sérialisation réseau nul, en accédant directement au NVMe local pour la lecture et l'écriture, avec une latence aller-retour de l'ordre de 0,1 à 0,5 ms.

  Dans un cluster multi-nœuds, même pour les lectures et écritures inter-machines, la communication entre nœuds utilise des connexions longues binaires légères basées sur QUIC (sur le réseau interne, transmission directe sans chiffrement avec contrôle CRC32C par défaut ; sur Internet public, authentification mutuelle TLS chiffrée activée à la demande), avec une latence aller-retour sur le LAN typiquement de 0,5 à 2 ms.

  Estimation globale : par rapport à une architecture avec stockage objet cloud externe, AnyDB réduit typiquement la latence d'un facteur 10 à 50 sur les deux chemins critiques — la synchronisation du journal des transactions et la récupération des données froides (de plusieurs dizaines de ms à moins d'un ms ou 1-2 ms) — tout en supprimant entièrement les frais par requête du stockage objet externe.

  Dans les benchmarks YCSB réels sur 8 cœurs, la latence médiane des requêtes SQL point bout en bout est d'environ 0,13 ms, la latence médiane en charge mixte lecture/écriture d'environ 0,86 ms, avec une réponse globale comparable à celle d'une base de données locale.

#### Cache hybride à deux niveaux et lecture froide à la demande

- Cache hybride à deux niveaux mémoire + disque local (inspiré de [foyer](https://github.com/foyer-rs/foyer)) :

  Pour concilier le faible coût et la capacité illimitée du stockage objet avec la faible latence d'une base de données locale, le moteur s'inspire de [foyer](https://github.com/foyer-rs/foyer) pour implémenter un cache hybride à deux niveaux sans verrouillage, par cœur.

  Le premier niveau utilise un cache `S3-FIFO` en mémoire, le second un cache disque régional NVMe local ; un filtre de fréquence ne permet que les blocs de données chauds accédés de façon répétée d'être écrits sur disque, évitant qu'un scan ponctuel de grande table n'efface le cache chaud.

  Les requêtes concurrentes de récupération pour le même bloc de données sont fusionnées et dédupliquées automatiquement, prévenant les percées de cache causées par l'invalidation de données chaudes.

- Lecture froide à la demande à fine granularité :

  En cas de non-correspondance en cache lors d'une requête froide, il n'est pas nécessaire de télécharger l'intégralité du fichier de données.

  Les requêtes ponctuelles effectuent des récupérations par plages précises au niveau de blocs de 16 Ko par défaut (ajustable de 4 à 64 Ko) ; lors de la première lecture de la partie finale d'un fichier froid, les index et filtres sont ramenés en une seule passe de 64 Ko.

  Le balayage de plage fusionne automatiquement les blocs adjacents en lectures consécutives d'au plus 1 Mo, conciliant ainsi la latence des démarrages à froid et le débit séquentiel.

#### Calcul sans état et garantie de persistance

- La couche de calcul est sans état, permettant une mise à l'échelle à tout moment sans contrainte en cas de panne :

  La passerelle SQL, chargée de la gestion des connexions et de l'exécution des requêtes, est entièrement sans état ; elle ne conserve localement aucune donnée persistante et ses nœuds peuvent être ajoutés ou retirés en continu en fonction du trafic.

  Les nœuds de calcul clé-valeur assurant la lecture et l'écriture des fragments ne reposent pas non plus sur le disque local pour stocker les données faisant autorité : les tampons d'écriture en mémoire et les caches à deux niveaux ne sont que des couches d'accélération pouvant être abandonnées à tout moment ; un nœud ne sert un fragment que par le biais d'un droit exclusif assorti d'un bail.

  Quelle que soit la cause — coupure de courant accidentelle, terminaison forcée ou mise hors ligne d'un nœud de calcul — aucune intervention manuelle ni copie du disque local n'est nécessaire.

  Une fois le bail de l'ancien nœud expiré (15 secondes par défaut, configurable selon les besoins) ou celui-ci arrêté volontairement pour la passation de charge, les autres nœuds du cluster prennent automatiquement le relais sur le fragment : ils incrémente d'abord de manière atomique le numéro d'ère au niveau du stockage d'objets afin d'établir une barrière et de rejeter directement les écritures en retard qui pourraient subsister de l'ancien nœud, prévenant ainsi toute scission ; ils lisent ensuite le dernier manifeste depuis le stockage d'objets et rejouent les journaux non encore vidés sur disque, ce qui permet de rétablir le service en un temps très court.

- Garantie de persistance (zéro perte pour les transactions validées) :

  Toute validation de transaction sur la base de données relationnelle — qu'elle concerne un seul fragment ou plusieurs — suit impérativement le chemin de validation synchrone en groupe : les journaux pré-écriture de plusieurs transactions concurrentes sont regroupés par lots, et le succès de la validation n'est renvoyé au client qu'une fois les données persistées dans le stockage d'objets et la confirmation reçue.

  Dans un cluster multi-nœuds, les journaux sont redondément écrits sur plusieurs machines en couche basse ; dès que le client reçoit une confirmation de succès du `COMMIT`, les données validées ne seront jamais perdues, même si le nœud de calcul subit une coupure de courant la milliseconde suivante (zéro perte de données) ; les transactions non validées, quant à elles, sont automatiquement annulées après la reprise.

  Le moteur clé-valeur sous-jacent conserve également un mode optionnel d'écriture asynchrone par lots, destiné aux scénarios de type cache tolérant une fenêtre de perte de données très courte et recherchant un débit maximal ; les transactions SQL standard, elles, garantissent par défaut une écriture synchrone stricte.

#### Implémentation des transactions distribuées

- Horodatage décentralisé et instantanés multi-versions :

  AnyDB ne dépend pas d'un serveur d'horodatage centralisé indépendant, ce qui supprime le goulot d'étranglement monolithique et les allers-retours supplémentaires nécessaires pour récupérer un horodatage entre nœuds.

  Chaque nœud utilise une horloge logique hybride (HLC) pour générer des horodatages de version globalement strictement croissants ; toutes les données sont conservées en plusieurs versions au couple (clé, horodatage). Les requêtes de lecture accèdent directement à la version de l'instantané souhaité, sans blocage mutuel entre lectures et écritures.

- Tampon d'écriture local et points de sauvegarde légers :

  Les modifications effectuées au cours de l'exécution d'une transaction sont d'abord mises en cache dans une couche de recouvrement locale, sans altérer le stockage sous-jacent avant la validation.

  Les `SAVEPOINT` imbriqués et les annulations partielles ne révoquent que les clés modifiées par la sous-transaction elle-même ; le surcoût est proportionnel au volume de modifications de la sous-transaction, ce qui convient aux logiques métier complexes et à la gestion des exceptions.

- Chemin rapide sans coordination pour un seul fragment :

  La grande majorité des transactions portant sur une seule base de données ou un seul fragment n'ont pas besoin d'activer le mécanisme complexe de validation en deux phases.

  Si, au moment de la validation, toutes les modifications concernent le même fragment, le moteur vérifie en série les conflits d'écriture et les préconditions à l'intérieur de ce fragment ; un seul écrit de journal via la validation synchrone en groupe rend l'opération atomique, sans enregistrement d'état transactionnel supplémentaire ni surcoût de coordination inter-nœuds.

- Validation en deux phases sur demande pour plusieurs fragments :

  Lorsqu'une transaction modifie simultanément plusieurs fragments, elle passe automatiquement à une validation en deux phases dont la clé primaire sert d'unique point de validation atomique :

  Première phase (préparation) : des verrous d'intention persistants (enregistrant la position de la clé primaire et le délai d'expiration) ainsi que des enregistrements provisoires sont écrits en parallèle dans tous les fragments participants et vidés sur disque de manière synchrone ; si l'un d'entre eux détecte un conflit, l'opération est immédiatement interrompue et les verrous d'intention sont nettoyés.

  Deuxième phase (validation atomique de la clé primaire) : l'état validé et l'horodatage de validation sont écrits dans le fragment hébergeant la clé primaire, puis vidés sur disque de manière synchrone. Dès que cette étape aboutit, l'ensemble de la transaction distribuée est considéré comme appliqué de façon atomique ; même si le nœud de coordination tombe en panne à ce moment, les requêtes ultérieures qui rencontreront des verrous d'intention résiduels interrogeront automatiquement l'état de la clé primaire pour either poursuivre la validation ou nettoyer les verrous expirés.

  Troisième phase (application depuis les fragments secondaires) : les verrous d'intention des autres fragments participants sont simultanément convertis en versions de données définitives et les enregistrements de verrouillage sont nettoyés.

- Niveaux d'isolation complets et verrouillage pessimiste des lignes :

  Prise en charge native des niveaux d'isolation standards de PostgreSQL : `READ COMMITTED` (par défaut, chaque instruction lit l'instantané le plus récent des données validées), `REPEATABLE READ` (isolation par instantané au niveau de la transaction) et `SERIALIZABLE` distribué (à la validation, vérification de l'ensemble des lectures et de l'ère des prédicats pour prévenir les déviations d'écriture).

  Prise en charge également des verrous pessimistes `SELECT ... FOR UPDATE` et `FOR SHARE` ; les mises à jour de lignes à forte concurrence sont directement mises en file d'attente pour acquisition du verrou, évitant ainsi les cycles inutiles de réessais optimistes.

#### Bases de données et tables illimitées

Dans PostgreSQL natif, chaque création de base de données ou de table impose l'ouverture d'un nouveau répertoire dans le système de fichiers, la génération de plusieurs fichiers physiques et la copie des catalogues système, consommant plusieurs méga-octets de disque ainsi qu'une part non négligeable de mémoire résidente et de descripteurs de fichiers ; au-delà de dizaines de milliers d'objets, les nœuds finissent par saturer.

Dans AnyDB, chaque organisation, base de données et table n'est qu'un préfixe numéroté léger au sein d'un espace de clés unifié et ordonné ; toutes les données de lignes, les index et les catalogues système sont stockés selon un encodage clé-valeur unifié.

La création de bases de données et de tables ne génère aucun fichier physique, ne consigne aucun processus dédié ni pool de mémoire fixe : la création d'une organisation ou d'une base de données vide n'ajoute qu'environ 1 Ko de métadonnées sur disque ; celle d'une table vide n'en ajoute que quelques centaines d'octets de métadonnées de schéma.

Les métadonnées et les blocs de données sont chargés à la demande en temps d'exécution et évincés automatiquement dès qu'ils restent inactifs. Même si des millions de bases de données et de tables créées par des agents intelligents restent dormantes dans le cluster, la consommation mémoire est quasi nulle en l'absence de requêtes et la réponse est immédiate dès qu'une requête arrive ; en cas de pic d'activité, le même mécanisme de fragmentation sous-jacent assure automatiquement la mise à l'échelle horizontale.

#### Perspectives à long terme

À terme, la prise en charge des protocoles Valkey, MariaDB et Oracle sera étendue sur la même base.

Il ne s'agit pas simplement d'empiler plusieurs bases de données dans un même processus, mais du résultat d'une architecture sous-jacente volontairement découplée :

- Découplage entre protocoles et exécution du stockage :

  Le stockage d'objets, le moteur clé-valeur pour transactions distribuées, les index, la recherche plein texte, ainsi que les planificateurs et exécuteurs de requêtes SQL génériques sont tous découplés des protocoles réseau spécifiques à chaque base de données.

  Pour intégrer un nouveau protocole de base de données, il suffit d'implémenter l'adaptation correspondante au protocole réseau et au dialecte syntaxique, en réutilisant directement le noyau de stockage et d'exécution éprouvé.

- Isolation unifiée multi-locataires et de l'espace de clés :

  Dès la conception, l'écoute réseau, l'isolation des organisations, la vérification des autorisations et la mesure en temps réel de la consommation sont abstraits par type de moteur ; chaque protocole stocke ses données sous un préfixe d'espace de clés distinct, sans interférence mutuelle.

  Même à l'avenir, avec plusieurs protocoles de base de données activés simultanément, il suffira de maintenir un unique cluster de stockage et un système d'exploitation unifié, sans avoir à déployer ni à sauvegarder chaque base de données séparément.

### Couche d'exécution de fonctions sans serveur

Intégration du moteur open source de Cloudflare [workerd](https://github.com/cloudflare/workerd) comme environnement d'exécution de fonctions sans serveur, permettant de faire tourner directement du code JavaScript et WebAssembly et de déployer la logique métier des agents intelligents et des développeurs à proximité immédiate des données.

- Connexion directe au sein du même processus à la base de données, au stockage d'objets et au service de messagerie :

  Les fonctions s'exécutent au sein du même écosystème de services qu'AnyDB et, via des liaisons intégrées, peuvent accéder directement à la base de données de leur organisation (en lecture seule ou en lecture-écriture), aux conteneurs de stockage d'objets ainsi qu'aux capacités d'envoi de courriels.

  Le code métier n'a plus besoin d'assembler de chaînes de connexion externes ni d'accumuler de clés d'interface tierces, ce qui élimine également la latence supplémentaire liée au passage par des passerelles réseau publiques.

  La solution fournit également la gestion des clés de chiffrement, les requêtes `fetch` standard ainsi que le contrôle des politiques réseau sortantes.

- Publication atomique et déclenchement d'événements transactionnels :

  Les paquets de code sont publiés et basculés de manière atomique via un manifeste de versions ; lors du déploiement, les configurations des tâches planifiées associées sont automatiquement synchronisées.

  Un mécanisme intégré de déclenchement d'événements reposant sur une boîte d'envoi transactionnelle de la base de données permet d'enregistrer un événement déclencheur au sein de la même transaction que l'écriture métier, garantissant une cohérence stricte entre la validation des données et le déclenchement de la fonction ; en cas d'échec de livraison, des réessais automatiques avec recul exponentiel sont effectués.

- Isolation multi-locataires et garde-fous de ressources :

  S'exécute dans un bac à sable V8 isolé, avec contrôle du nombre d'instances concurrentes par cœur et limitation de la mémoire par instance (64 Mo par défaut) et du délai maximal par exécution (30 s par défaut), afin de prévenir tout script défaillant qui ferait planter le nœud.

### Couche des tâches planifiées

Couche d'ordonnancement unifiée construite sur une base clé-valeur distribuée ; un seul moteur couvre à la fois les tâches périodiques de la base de données et le réveil planifié des fonctions sans serveur, sans nécessiter le déploiement séparé d'un système d'ordonnancement externe.

- Compatibilité avec `pg_cron` et l'ordonnancement inter-services :

  Compatibilité native avec `pg_cron` 1.6 au sein de la base de données ; les tâches périodiques et les tâches planifiées ponctuelles se gèrent en SQL standard, avec consultation de l'historique d'exécution.

  Le même moteur d'ordonnancement peut également déclencher selon un planning des fonctions sans serveur ou des flux d'événements ; il convient au nettoyage périodique des données, à la génération régulière de rapports et au réveil programmé d'agents intelligents.

- Prévention de la double exécution et autoréparation distribuées :

  L'état d'ordonnancement est persisté dans des fragments de la base clé-valeur distribuée ; l'attribution de l'exécution s'appuie sur des barrières d'époque par fragment et des baux de tâche (30 s par défaut).

  Chaque tâche arrivée à échéance n'est attribuée qu'une seule fois, à un instant donné, par le nœud maître légitime ; si le nœud d'exécution tombe en panne, le bail expire et un autre nœud reprend automatiquement, sans omission ni redondance.

- Réveil piloté par événements et contrôle de la concurrence :

  La boucle d'ordonnancement s'endort et se réveille avec précision selon l'échéance la plus proche ; elle réagit instantanément à l'écriture d'une nouvelle tâche ou au basculement de fragment, évitant le gaspillage CPU dû à un sondage vide à haute fréquence. Le nombre maximal de concurrences par machine est également limité pour empêcher un pic de déclenchements centralisés de submerger les services aval.

### Courriels, certificats et résolution de noms de domaine

Conçu pour le scénario « mettre en ligne un site web complet en une commande », ce module s'active à la demande et complète les infrastructures réseau et de communication courantes à l'arrière-plan d'un site web, en partageant le même stockage et le même système d'autorisations multi-locataires :

- Service de courriels : activation à la demande de la réception et de l'envoi de courriels, avec prise en charge de leur traitement en interaction avec des fonctions sans serveur.
- Demande automatisée de certificats : vérification, stockage et distribution centralisés des certificats TLS de domaine, simplifiant la maintenance du HTTPS multi-domaines.
- Résolution DNS faisant autorité : service intégré de résolution DNS UDP/TCP faisant autorité, permettant d'héberger un site en une seule étape avec la base de données et le stockage d'objets.

### Couche de gouvernance multi-locataires

Un mécanisme multi-locataires unifié traverse tous les protocoles, permettant à un grand nombre d'organisations de partager en toute sécurité le même cluster.

- Isolation légère :

  L'espace de données et les autorisations sont isolés par organisation et par base de données ; les organisations inactives n'occupent quasiment aucun thread ni mémoire résidente.

- Délais d'attente et quotas :

  Prise en charge de délais d'attente à quatre niveaux — organisation, base de données, rôle et session — et d'une gestion unifiée des quotas de ressources pour PostgreSQL et S3.

- Mesure en temps réel :

  Suivi continu, par organisation, de la consommation de calcul, de lecture/écriture et de stockage, facilitant l'intégration directe avec la facturation et la répartition des coûts.

### Intégration des différentes couches

La stratification ne signifie pas l'envoi répété de requêtes entre plusieurs microservices. AnyDB intègre toutes les capacités en un ensemble cohérent grâce à deux mécanismes.

- Connexion directe au sein du même processus et basculement transparent entre nœuds :

  En déploiement sur une seule machine, les différentes couches s'appellent directement au sein du même processus, sans surcoût lié à la sérialisation réseau.

  Une fois répartis sur plusieurs machines, les mêmes interfaces basculent automatiquement sur des appels réseau QUIC entre nœuds (sans chiffrement par défaut en interne + CRC32C pour réduire la surcharge sur le réseau local ; authentification et chiffrement TLS mutuel sur les réseaux publics). La logique de plus haut niveau reste inchangée.

- Découpage à la demande et orchestration des rôles par répertoire :

  Le serveur prend en charge le découpage à la demande des modules à la compilation ; au moment de l'exécution, il suffit de placer le fichier `.nt` correspondant dans le répertoire de configuration pour définir le rôle de la machine.

  La même image permet de démarrer un nœud unique polyvalent ou d'être déployée sous forme de nœud de stockage uniquement, de nœud témoin de consensus, de nœud de fusion en arrière-plan ou de passerelle de protocole sans état.

## Avantages architecturaux

### Micro-bases à haute densité et très faible surcoût en veille

- Bruit de fond extrêmement bas par cœur :

  La couche inférieure repose sur un temps d'exécution monothread par cœur développé en interne [hio](https://atomgit.com/anydb/hio) ; la mémoire résidente par cœur est inférieure à 64 Ko et l'ordonnancement intra-cœur est sans verrou.

  Dans une comparaison menée sur 11 machines physiques multiplateformes et 103 scénarios de référence, les performances sont supérieures en moyenne de ×1,4 par rapport aux principaux temps d'exécution asynchrones Rust.

- Un très grand nombre de connexions inactives n'occupent quasiment aucune mémoire :

  Sur Linux, 20 000 connexions TCP inactives n'occupent que 311,2 KiB de mémoire heap, soit 15 octets par connexion (voir [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Les sessions inactives depuis longtemps sont automatiquement mises en veille après dessiccation, et la mémoire physique inutilisée est restituée au système d'exploitation.

- Les micro-bases inactives n'ont aucun processus résident :

  Les organisations et les bases de données sont isolées de manière légère au sein d'un même espace de clés ; aucune base inactive ne se voit attribuer de processus indépendant ni de pool de mémoire fixe, ce qui permet à une seule machine d'héberger un très grand nombre de bases en veille.

### Réduction significative des coûts de stockage

- Codes d'effacement combinés à une compression transparente :

  Les codes d'effacement permettent déjà d'économiser de 50 % à plus de 58 % d'espace disque par rapport à la réplication classique à trois copies ; la compression transparente à deux niveaux `mzstd` et LZ4 réduit ensuite l'espace disque réellement occupé par les données structurées et textuelles à un quart ou un huitième de celui des trois copies non compressées.

- Fin des factures liées à un stockage d'objets externe :

  Les données sont stockées directement sur les disques internes, ce qui élimine les frais de requête et de transfert sortant d'un service de stockage d'objets cloud externe.

### Dépassement de la limite d'une base unique et mise à l'échelle horizontale progressive

- Démarrage extrêmement léger, sans migration en cas de pic de volume :

  Contrairement aux solutions limitées à une base unique de 10 Go et à un point d'écriture unique, AnyDB repose nativement sur un stockage distribué par fragments.

  Les micro-bases créées à la volée s'étendent automatiquement sur plusieurs fragments et nœuds lorsque le trafic explose, sans nécessiter d'arrêt pour partitionnement ni de migration entre moteurs.

- Découplage entre la fusion en arrière-plan et les requêtes en ligne :

  La fusion et la récupération des données gourmandes en disque peuvent être déportées sur des machines indépendantes et peu coûteuses, garantissant une latence stable pour les requêtes même en cas de forte concurrence.

### Une seule base couvre toute la pile et réduit les coûts d'exploitation

- Fin de l'assemblage de multiples services externes :

  Une seule image héberge de manière unifiée la base de données (avec recherche vectorielle et plein texte), le stockage d'objets S3, ainsi que la résolution de noms de domaine, la demande automatisée de certificats, les courriels, les tâches planifiées et le temps d'exécution des fonctions sans serveur, activables à la demande.

  Plus besoin de configurer à plusieurs reprises des clés d'authentification entre une douzaine de services cloud externes ; l'autorisation, les quotas et la suppression en un clic peuvent être gérés de manière centralisée pour chaque organisation.

- Protection native et mesure à l'usage :

  Le contrôle des délais d'attente à quatre niveaux, les quotas de ressources et la mesure en temps réel de la consommation couvrent l'ensemble des protocoles ; ils permettent à la fois de bloquer les tâches incontrôlables et de facturer directement en fonction de la consommation réelle.

## Tutoriel de développement sur une seule machine

L'image officielle est publiée sur [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`). Elle propose les architectures Linux AMD64 et ARM64 et est construite à partir de `distroless` non privilégiée.

L'image intègre le serveur `anydbd`, le client `anydb` et une configuration par défaut en nœud unique. Le démarrage active automatiquement le stockage d'objets, PostgreSQL, la passerelle S3 ainsi que les interfaces de gestion et de surveillance.

### Démarrage en une seule commande

Téléchargez l'image et démarrez une instance mono-nœud avec un volume persistant, en remplaçant le mot de passe par le vôtre :

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Les ports locaux exposés par défaut sont les suivants :

- `127.0.0.1:5432` : point d'entrée du protocole PostgreSQL. Le nom d'utilisateur et le nom de la base par défaut sont tous deux `anydb`.
- `127.0.0.1:9000` : point d'entrée du stockage d'objets S3. La vérification des signatures SigV4 est activée par défaut.
- `127.0.0.1:9187` : point d'entrée de gestion opérationnelle, offrant les points de terminaison `/livez` pour la détection de disponibilité, `/healthz` pour le contrôle de préparation et `/metrics` pour les métriques de surveillance.

Si vous souhaitez monter directement les données dans un répertoire de la machine hôte, il est recommandé de passer le même `--user` que l'utilisateur actuel, afin d'éviter un manque de droits d'écriture dans le conteneur non privilégié (UID par défaut `65532`) :

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Vérification de l'état de santé du nœud

Vérifiez que les nœuds sont prêts et consultez la sortie des métriques :

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Vous pouvez également exécuter directement les commandes de diagnostic intégrées à l'image pour tester la pile de protocoles PostgreSQL :

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Connexion à la base de données et vérification de la persistance

L'image inclut le client `anydb` intégré, qui permet de créer des tables et d'effectuer des requêtes directement, même si `psql` n'est pas installé sur l'hôte :

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Si `psql` ou un pilote PostgreSQL pour un langage quelconque est installé localement, connectez-vous directement de la manière standard :

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Redémarrez le conteneur et vérifiez que les données ont bien été persistées dans le stockage de segments d'objets sous-jacent :

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Découverte de la gestion multi-organisations et de la passerelle S3

Créez une organisation à l'aide du client intégré et affichez la liste des organisations :

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Vérifiez le port de la passerelle S3 sur le même nœud. Un accès anonyme au chemin racine renverra `403 AccessDenied` conformément à la spécification S3, ce qui indique que la chaîne d'authentification est opérationnelle :

```sh
curl -i http://127.0.0.1:9000/
```

Une fois les clés d'accès émises pour l'organisation, vous pouvez orienter l'endpoint de tout SDK ou outil en ligne de commande compatible S3 vers `http://127.0.0.1:9000` afin de lire et écrire des objets au sein de la même instance.

### Orchestration de l'environnement de développement local avec Compose

Pour un développement local à long terme, il est recommandé d'utiliser `compose.yaml` pour gérer les mots de passe, les volumes de données et les vérifications d'intégrité :

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Démarrez et attendez que la vérification d'intégrité réussisse :

```sh
docker compose up -d --wait
docker compose ps
```

Si vous souhaitez une orchestration en un clic incluant une console web sans mot de passe (pgAdmin 4, DbGate, etc.) ou un environnement de référence PostgreSQL natif, vous pouvez utiliser directement le [dépôt de déploiement de conteneurs](https://github.com/anydb-run/docker) indépendant (miroir régional : [AtomGit](https://atomgit.com/anydb/docker)) :

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutoriel de déploiement en cluster

Passer d'une installation mono-nœud à un cluster ne nécessite ni de changer d'image ni d'introduire des composants de coordination externes.

Il suffit de préparer un répertoire de configuration [NestedText](https://nestedtext.org/) pour chaque hôte et de le monter sur `/etc/anydb` pour déployer un cluster haute disponibilité à trois nœuds, ou de le subdiviser ultérieurement en architecture séparant le stockage et le calcul.

### Planification des ports et du réseau

Outre les ports exposés à l'extérieur (`5432`, `9000`, `9187`), la communication QUIC entre nœuds occupera trois ports UDP consécutifs à compter de `peer_listen` (par défaut de `9200` à `9202`).

Avant le déploiement, assurez-vous d'autoriser ce groupe de ports UDP dans le pare-feu du réseau interne du cluster.

### Scénario 1 : cluster symétrique haute disponibilité à trois nœuds

Supposons que les trois hôtes internes soient respectivement `10.0.0.1` (nœud 1), `10.0.0.2` (nœud 2) et `10.0.0.3` (nœud 3). Ils forment ensemble un consensus à trois copies avec témoins et un pool d'objets à code d'effacement `2+1`, tolérant la panne d'un nœud sans perte de données ni interruption de service.

Sur le nœud 1, créez le répertoire de configuration `./conf` et y inscrivez les quatre fichiers suivants :

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Sur les nœuds 2 et 3, utilisez le même répertoire et modifiez uniquement `node_id` et `peer_listen` dans `node.nt` pour les passer respectivement à `2` / `10.0.0.2:9200` et `3` / `10.0.0.3:9200`.

Sur chaque hôte, montez les répertoires de configuration et de données locaux, puis démarrez les conteneurs en mode réseau de l'hôte :

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Une fois les trois nœuds démarrés, vérifiez leur état de préparation ainsi que les membres du consensus à témoins :

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

À ce stade, toute écriture sur le port `5432` ou `9000` d'un nœud quelconque sera automatiquement persistée entre les nœuds via le routage par shards et la couche objet ; côté applicatif, il suffit de placer un équilibreur de charge de couche 4 classique en amont pour offrir une entrée unifiée.

### Scénario 2 : séparation du stockage et du calcul par rôles

Lorsque le débit métier continue de croître, il est possible de déployer séparément le stockage avec état et les entrées de calcul sans état, afin de mettre à l'échelle indépendamment chaque couche.

- Passerelle de protocole sans état indépendante (par exemple, nœud 4 `10.0.0.4`) :

  Dans `node.nt`, désactivez le stockage local et le consensus, en ne conservant que la liste de routage vers le cluster backend, et placez uniquement `pg.nt` ou `s3.nt` dans le répertoire de configuration.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nœud de compactage asynchrone indépendant :

  Sur une machine à faible coût, configurez `compact.nt` et exécutez `anydbd --roles compact` ou le démon indépendant `anydb-compactd`.

  Déplacez la fusion LSM et la récupération d'espace hors des nœuds de requête en ligne.

- Renforcement par TLS mutuel entre centres de données :

  Lorsque les nœuds communiquent via le réseau public, il est impératif de configurer dans la section `tls` de `node.nt` les champs complets `peer_ca_cert`, `peer_cert` et `peer_key` afin d'activer l'authentification mutuelle et le chiffrement QUIC entre nœuds.

- Écriture directe sur NVMe brut sous Linux :

  Sur les nœuds de stockage de production, vous pouvez déclarer le chemin d'un périphérique à blocs brut dans `nvme_li` de `obj.nt`.

  Lors de la première initialisation d'un disque brut vierge, vous devez approuver explicitement l'identité du périphérique via `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` afin d'éviter toute écriture accidentelle sur le disque système.

### Référence rapide des paramètres de configuration

Champs couramment utilisés dans `node.nt` :

- `node_id` : identifiant unique du nœud au sein du cluster.
- `worker_core_cnt` : nombre de cœurs de travail. Le système lie une boucle d'événements indépendante à chaque cœur de travail et réserve en outre des cœurs d'infrastructure pour traiter la récupération en arrière-plan et les flux de modification.
- `pin_cpu_li` : liste optionnelle de cœurs CPU à lier (par ex. `1,2,3,4`), utilisée en environnement de production pour l'isolation inter-cœurs.
- `keyspace_prefix` : préfixe logique partagé par tous les moteurs pour l'espace de clés.
- `data_dir` : chemin de persistance locale pour les segments d'objets et les métadonnées de répertoire.
- `admin_listen` : adresse d'écoute pour les vérifications d'intégrité, les métriques de surveillance et les interfaces de gestion.
- `peer_listen` : adresse d'écoute du canal interne QUIC entre nœuds.
- `consensus` : identifiant du cluster `cluster_id`, membres du consensus `consensus_peer_li`, adresses des nœuds sources `seed_li`, liste des témoins `witness_li` et nombre initial de shards `shard_count`.
- `tls` : configuration de la sécurité des transmissions entre clients et nœuds, comprenant `mode` (`disabled`, `allow`, `require`), `cert`, `key`, ainsi que `peer_ca_cert`, `peer_cert` et `peer_key` pour l'authentification mutuelle entre nœuds.
- Fichiers de rôles optionnels : dans le même répertoire, vous pouvez ajouter ou supprimer selon les besoins `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` et `mail.nt`.

## Compilation à partir des sources

Si vous souhaitez réduire la taille du binaire selon les rôles ou contribuer au développement du noyau, vous pouvez initialiser et compiler depuis le répertoire racine du dépôt principal :

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Exemples de compilation indépendante combinant les rôles :

```sh
# Compilation uniquement de la couche de stockage (objets, clé-valeur, consensus et compactage)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Compilation uniquement de la passerelle PostgreSQL et S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Vérification de l'espace de travail monorépo, exécution des tests par module et instructions de build hors ligne, voir [Build et test monorépo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Dépôts associés et lectures complémentaires

- [Image officielle Docker Hub](https://hub.docker.com/r/anydb/anydb) : images préconstruites pour les architectures Linux AMD64 et ARM64.
- [Orchestration de conteneurs et environnement de développement en un clic](https://github.com/anydb-run/docker) : orchestration de développement sur machine unique et à deux bases de données, environnement de référence PostgreSQL natif et console web.
- [Suite de tests de compatibilité](https://atomgit.com/anydb/compat) : validation de compatibilité de bout en bout pour des pilotes réels et des applications open source.
- [Espace de travail d'évaluation des performances](https://atomgit.com/anydb/bench) : tests de référence YCSB, TPC-H et charges mixtes sur stockage objet.
