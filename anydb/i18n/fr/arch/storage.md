# Couche de stockage d'objets

La couche de stockage d'objets constitue le socle de persistance de l'ensemble du système. Elle adopte une architecture à nœuds pairs, établit le consensus sans dépendre de services externes, stocke les données par codage par excision et compression transparente hiérarchisée, et prend en charge l'extension en ligne à chaud sans interruption de service.

## Compatibilité avec le protocole S3

- Interface standard, prête à l'emploi :

  Compatibilité native avec le protocole S3 côté client, avec prise en charge de l'authentification par signature, du téléchargement par segments, du contrôle de version, du chiffrement côté serveur, des politiques d'accès, de la configuration CORS et de l'expiration automatique par durée de vie.

  Les clients et outils S3 existants, dans tous les langages, se connectent sans aucune modification.

- Optimisation unifiée des objets de petite et grande taille :

  Les petits objets sont automatiquement regroupés et packagés avant écriture, afin d'éviter qu'une multitude de fichiers minuscules ne fasse déborder l'index ; les grands objets utilisent une lecture/écriture en flux, sans charger le fichier entier en mémoire.

  Les métadonnées des buckets et des objets réutilisent la couche clé-valeur distribuée ; les blocs de données effectives sont écrits directement sur la couche de stockage d'objets.

## Stockage par codage par excision

- Configuration flexible selon la taille du cluster :

  Le codage par excision découpe une donnée en `K` blocs de données, calcule `M` blocs de parité, pour un total de `K+M` fragments répartis sur des nœuds ou des disques différents.

  Qu'il s'agisse de blocs de données ou de blocs de parité, tant que le nombre de fragments corrompus simultanément n'excède pas `M`, les `K` fragments restants suffisent à reconstituer intégralement la donnée d'origine.

  Par exemple, `2+1` donne 3 fragments : si l'un quelconque est perdu, les 2 restants permettent la récupération ; `4+2` donne 6 fragments : même si 2 quelconques sont perdus simultanément, la récupération reste complète.

  Sur un poste unique, l'écriture directe par défaut (`1+0`) n'implique aucune redondance supplémentaire.

  Plus le cluster compte de nœuds, plus les blocs de parité peuvent être répartis sur davantage de blocs de données, ce qui réduit le coût de stockage effectif par unité.

  Un petit cluster de 3 nœuds peut utiliser `2+1`, n'exigeant que 1,5 fois l'espace et économisant 50 % de disques par rapport à la triple réplication ; à partir de 6 disques, `4+2` est recommandé, tolérant la panne simultanée de deux disques pour un surcoût spatial identique de 1,5 ; pour un grand cluster de 10 disques ou plus, `8+2` ou `16+4` ne requiert que 1,25 fois l'espace, soit plus de 58 % d'économie de disques par rapport à la triple réplication.

- Contournement des disques lents et lecture concurrente :

  Le système suit en temps réel l'état de santé de chaque disque et contourne automatiquement les disques lents ou défectueux.

  À la lecture, plusieurs disques sont sollicités en parallèle : dès que `K` fragments sont réunis, les données complètes sont immédiatement reconstituées, sans que le retard d'un disque lent ne freine la réponse globale.

- Auto-réparation en arrière-plan et cession automatique de bande passante :

  En arrière-plan, une inspection périodique détecte et répare les fragments de données corrompus ou manquants.

  Lorsqu'une forte charge de lecture/écriture en ligne est détectée, les tâches de réparation ralentissent automatiquement pour laisser passer le trafic, sans empiéter sur la bande passante applicative.

## Compression transparente hiérarchisée

- Compression par niveau de température (chaud/froid) :

  La couche inférieure intègre `mzstd` (Zstandard) et LZ4, tous deux implémentés en Rust pur.

  Les données chaudes passent par une compression ultra-rapide pour préserver la latence ; les données tièdes et froides utilisent `mzstd` à fort taux de compression avec dictionnaire partagé ; pour les données courantes telles que les enregistrements de bases de données, JSON, journaux et fichiers texte, on peut généralement encore économiser 50 % à 75 % d'espace.

- Ignoration automatique des données incompressibles :

  Les formats déjà compressés (JPEG, PNG, WebP, MP4, GZIP, etc.) et les données chiffrées à haute entropie sont détectés automatiquement : si la compression est inefficace, les données sont écrites telles quelles, sans gaspillage de CPU ; lorsque le gain de compression est négligeable, l'original est conservé.

- Réduction des coûts combinée :

  Le couplage du codage par excision et de la compression transparente ramène, pour les données textuelles et structurées courantes, l'occupation disque à un quart ou un huitième du volume d'un schéma traditionnel de triple réplication non compressée.

## Extension en ligne à chaud et mise hors service propre

- Montée en ligne de nouveaux pools (ex. : de `2+1` à `8+2`) :

  Le rapport `K+M` des pools existants est figé sur disque ; l'extension ne nécessite ni de reformater les anciens disques ni de recalculer les données.

  Après un passage à l'échelle du cluster, il suffit de constituer un nouveau pool avec les nouvelles machines en utilisant un ratio plus large et plus économe (ex. : `8+2`) ; après une pré-vérification garantissant que tous les nouveaux nœuds sont en ligne, que le nombre de disques correspond et qu'il n'y a pas de conflit d'adresses, la mise en service est atomique et s'effectue sans interruption.

  Chaque nœud surveille en continu, en arrière-plan, les évolutions de la topologie du cluster : l'ajout ou le retrait d'un nœud, ou le changement d'adresse, déclenche un rafraîchissement à chaud des connexions, sans redémarrage du service.

- Répartition du trafic de nouvelles écritures par pondération :

  Chaque pool peut avoir sa propre pondération d'écriture. Une fois le nouveau pool en ligne, en augmentant sa pondération, les nouvelles données s'écoulent automatiquement vers le pool plus économe ; les anciennes données restent dans le pool d'origine et restent lisibles normalement.

- Évacuation à vitesse limitée et retrait sécurisé des pools anciens :

  Pour retirer un ancien pool `2+1` ou mettre les vieilles machines à la retraite, on met la pondération du pool ancien à 0, le faisant entrer en état d'évacuation.

  En arrière-plan, les données anciennes sont migrées vers le nouveau pool à vitesse limitée, avec reprise par point de contrôle et vérification d'intégrité du contenu ; l'index est basculé avant suppression des anciennes données. En cas d'écritures concurrentes, le système se déporte automatiquement ; une fois l'évacuation terminée, le pool ancien peut être mis à la retraite en toute sécurité ou les vieilles machines réallouées.

## Protocole de consensus et routage cohérent

- Consensus à témoins QuePaxa :

  Basé sur le module interne [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), le système gère les membres du cluster, l'appartenance des fragments et le basculement actif/secondaire, sans dépendre d'un cluster de métadonnées séparé.

  En conditions normales, un seul aller-retour réseau suffit pour confirmer l'engagement ; en cas de perturbation réseau ou de défaillance d'un nœud, le système bascule et converge automatiquement, évitant la scission (split-brain).

- Routage cohérent MementoHash :

  Basé sur [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), les fragments sont répartis uniformément sur les nœuds, sans avoir à maintenir un anneau de nœuds virtuels lourd.

  L'ajout ou le retrait d'un nœud ne migre que la petite partie de données concernée, évitant qu'une extension ne déclenche un transfert massif sur l'ensemble du réseau.

## Écriture directe sur répertoire local et disque nu Linux

En développement et pour les déploiements légers, lecture/écriture directe sur un répertoire local, prête à l'emploi.

Sur un cluster de production Linux, le système peut prendre en charge des disques nus directement, contournant le système de fichiers pour réduire la surcharge.

## Étapes suivantes

- [Couche de base de données relationnelle](./db.md) : découvrir le moteur clé-valeur distribué construit sur le stockage d'objets, la cache à deux niveaux et l'implémentation compatible PostgreSQL.
- [Mise en service et déploiement du stockage d'objets](../storage/provision.md) : configurer les pools de stockage et les clés d'accès.
- [Lecture/écriture et intégration des clients](../storage/usage.md) : lire et écrire des objets via AWS CLI et les SDK.
- [Extension en ligne et exploitation](../storage/ops.md) : pré-vérification, montage de pools, répartition par pondération et évacuation des pools anciens.
- [Référence des fichiers de configuration](../deploy/config.md) : consulter les descriptions complètes des paramètres de `obj.nt` et `s3.nt`.
