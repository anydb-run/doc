# anydb_usage

Écrire en masse dans TiKV les variations de temps CPU et de stockage des différentes organisations. Les requêtes frontales ne transmettent que les incréments à la file d'attente locale. Les services PostgreSQL et Valkey utilisent `UsageReceiver::into_metered` pour n'écrire que les détails de facturation et l'avancement des validations. Les indicateurs de diagnostic tels que les rôles de connexion, le trafic réseau et le nombre d'opérations de lecture/écriture restent dans les vues mémoire du composant de gestion.

## Agréger le CPU par utilisateur

Cumuler les nanosecondes CPU réelles des threads par organisation, moteur, instance de base de données, heure UTC et identifiant d'utilisateur de la base de données. Fusionner les connexions, rôles et nœuds partageant le même identifiant. Les organisations, moteurs ou instances de base de données différents portant le même identifiant sont traités séparément. Les requêtes sans identifiant d'utilisateur associé sont regroupées dans une colonne distincte. Les requêtes système et les bases de données dédiées à la gestion ne sont pas facturées.

`TiKvUsageStore::cpu_usage` lit, par `UsagePeriod`, un intervalle horaire complet pour une base de données, inclus à la borne de départ et exclu à la borne de fin. Une seule lecture paginée par plage de clés permet d'obtenir les nanosecondes cumulées de tous les utilisateurs ; `None` dans la valeur de retour indique une utilisation non attribuée. Le total de la base entière correspond à la somme de tous les détails, sans stockage ni facturation supplémentaire pour la base entière. La conversion des unités n'est effectuée qu'à la sortie : deux instructions de 500 nanosecondes chacune totalisent 1 microseconde.

`cpu_usage`, `storage_usage` et `database_usage` sont des interfaces de vérification de bas niveau qui utilisent l'intervalle fourni par l'appelant. La publication des factures utilise `confirmed_usage` et vérifie simultanément l'avancement persisté.

## Rapprochement au niveau de la base entière

`TiKvUsageStore::database_usage` lit le CPU et la capacité à partir du même instantané TiKV. Pour le CPU, seules les périodes spécifiées sont lues. Pour la capacité, l'historique des variations de la base est lu par page, par détenteur et par heure, et le solde est reconstitué à partir de la variation nette antérieure à la période de départ. Entre les pages, seuls l'état de calcul du détenteur actuel et les lectures utilisateur déjà agrégées sont conservés.

Par exemple, si 24 octets ont été écrits le mois précédent et qu'aucune opération n'a eu lieu le premier jour du mois courant, l'occupation reste de 24 octets·jours pour toute la journée. La lecture en arrière-plan compense cette période sans nécessiter d'écrire des enregistrements horaires pour les bases inactives. L'historique des variations sert également à restaurer le solde initial et doit être conservé intégralement avant l'introduction des enregistrements de report.

La valeur de retour distingue les `Share` par identifiant d'utilisateur. Le CPU revient à l'exécutant, la capacité au détenteur. Les éléments non attribués sont regroupés dans une colonne distincte. La lecture de l'utilisation n'écrit rien dans TiKV ; plus l'historique des variations est long, plus le nombre de lectures nécessaires au recalcul est élevé.

## Actualisation

- `UsageCollector::flush_in` renvoie le délai avant la prochaine validation. Lorsqu'un émetteur enregistré est inactif, il attend simplement l'heure UTC entière suivante, sans lancer de minuteur distinct pour chaque organisation. Toutes les organisations du même collecteur partagent la même échéance.
- Les détails et l'avancement des écritures de PostgreSQL se trouvent dans `<prefix>_pg`, ceux de Valkey dans `<prefix>_valkey`. Les modifications de chaque espace de clés cible sont triées par clé et soumises par blocs. Lors d'une nouvelle tentative, les blocs déjà validés sont ignorés. L'intervalle de réessai est le plus court entre la période de configuration et 5 secondes, sans attendre de nouvelles requêtes.
- Dans un déploiement mixte, PostgreSQL et Valkey agrègent séparément l'utilisation de tous les cœurs de travail. Les deux services partagent la vue du composant de gestion, mais enregistrent indépendamment leur avancement de validation. La vue de gestion est uniquement destinée à l'observation et ne peut pas être utilisée pour une nouvelle comptabilisation.

Si la file d'attente est pleine, PostgreSQL réessaie avant la prochaine mesure. Si le réessai échoue toujours, les nouvelles instructions sont rejetées pour éviter que l'appelant embarqué n'attende qu'il libère sa propre file d'attente au sein de la même tâche. Valkey conserve l'ancienne attribution lors d'un changement d'identité ou de base de données, et attend qu'un emplacement se libère dans la file d'attente pour livrer les données. Le temps d'attente n'est pas comptabilisé dans le CPU. En cas d'échec de persistance et si les détails CPU en attente atteignent le seuil, le collecteur cesse de lire de nouvelles données depuis la file d'attente et resoumet les blocs précédents. À l'arrêt de PostgreSQL, `finish_input` récupère les données restantes dans la file d'attente avant de soumettre le dernier bloc. Les réessais de blocs ne peuvent traiter que les enregistrements encore récupérables et ne permettent pas de retrouver les données en mémoire non validées avant une sortie anormale du processus.

## N'écrire que les variations de stockage

Chaque processus cumule indépendamment les variations locales de capacité. Par défaut, le CPU est soumis par lots toutes les minutes. L'augmentation ou la diminution nette du stockage est soumise à la borne minute lorsque la variation atteint 128 Mo. Les autres variations attendent l'heure UTC entière suivante. Les bases sans variation ne génèrent aucun enregistrement. Une sortie normale, une actualisation explicite ou une pression sur la capacité peuvent déclencher une soumission anticipée.

## Déduplication multi-nœuds

La déduplication ne s'applique qu'aux réessais d'un même lot. Si deux nœuds consomment chacun 5 millisecondes, le total est de 10 millisecondes, même si les valeurs sont identiques. Si deux nœuds augmentent chacun la capacité de 80 Mo, ces valeurs restent séparées sur leurs machines respectives jusqu'à la soumission à l'heure entière ; aucune requête inter-nœuds n'est lancée pour déterminer si le seuil de 128 Mo est dépassé.

Si deux nœuds augmentent chacun la capacité de 128 Mo, le total attendu est de 256 Mo. TiKV lit en une seule transaction l'avancement des validations et les lignes modifiées, puis effectue une écriture atomique après fusion. Les réessais en cas de timeout réutilisent le numéro de lot d'origine. Les blocs déjà validés sont ignorés, et les blocs conflictuels sont relus. Chaque émetteur doit disposer d'un numéro de nœud distinct, et chaque modification métier ne doit être confiée qu'à un seul émetteur.

- L'estimation locale s'appuie sur la variation nette signalée par la session et l'attribue à l'heure selon le moment de la collecte. PostgreSQL comptabilise temporairement les données des lignes, mais la suppression d'index ne fournit pas la taille complète de la valeur d'origine. Pour Valkey, la couverture de chaînes calcule la variation nette à partir de l'ancienne longueur lue lors de la transaction d'écriture ; lors d'une définition groupée de clés portant le même nom, seule la dernière valeur est prise en compte. La capacité non attribuée est regroupée dans une colonne distincte. Les variations déjà compensées avant leur signalement par la session ne peuvent être restaurées.
- Lorsque chaque modification est connue, transmettre le détenteur, l'heure de validation et les nombres d'octets avant et après la variation via `StorageBatch::record`. Appeler `advance` selon la source confirmée pour la minute, puis appeler `flush` du collecteur. Une seule source est choisie pour l'ensemble des variations d'un même lot.
- `TiKvUsageStore::storage_usage` renvoie la capacité en fin de période et les octets·millisecondes cumulés, à partir de la capacité initiale et des intervalles horaires complets confirmés. La requête ignore les périodes inactives et calcule directement le résultat à partir du solde et de l'intervalle. Si 100 Mo sont ajoutés puis effacés au bout d'une demi-heure, et que les deux modifications ont été signalées, le résultat est de 50 Mo·heures.

## Vérifier si toutes les données ont été signalées

Chaque nœud de chaque moteur réutilise une seule ligne pour l'avancement des validations. Au démarrage du service, `register_writer` est appelé pour enregistrer l'horodatage du processus dans TiKV. Les cœurs de travail ne commencent à recevoir les requêtes métier qu'une fois l'enregistrement terminé. Les numéros de lot incrémentent séparément pour chaque espace de clés cible et ne dépendent pas de l'ordre de traitement des autres moteurs lors d'une relecture. Pendant un déploiement progressif, chaque émetteur en cours d'exécution doit disposer d'un numéro de nœud distinct.

À chaque heure entière, `flush_metered` traite d'abord les données déjà en file d'attente et ne met à jour l'avancement qu'après la soumission de tous les blocs. Même si le nœud n'a aucune utilisation à signaler, seule cette ligne est mise à jour. Le collecteur confirme les données sur la base de l'incrément livré. Le CPU transmis après la clôture comptable est rattaché à l'heure non encore clôturée ; l'estimation de la capacité est enregistrée au moment de la collecte. Les variations non encore livrées ou déjà compensées ne peuvent être restaurées.

`source_progress` renvoie le numéro de nœud et son état. L'heure correspond à la borne finale non incluse dans l'intervalle confirmé.

- `Starting` indique que le numéro de nœud a été enregistré et que les temps de confirmation de chaque nœud du moteur sont en cours de vérification. Aucune utilisation ne peut être écrite à ce stade. En cas d'échec de la vérification, le même numéro de nœud peut être réessayé sans créer de trou dans les données.
- `Active` indique que les écritures sont autorisées. En cas de déconnexion du nœud, l'avancement reste bloqué à la dernière position confirmée.
- `Closed` indique que la soumission de l'arrêt est terminée. S'il reste des écritures en cours, inutile d'attendre les nœuds déjà fermés. Une fois tous les nœuds fermés, lire au plus l'heure entière du dernier point de contrôle confirmé.
- `Gap` indique une prise de relais anormale, un arrêt non vidangé ou une perte de l'enregistrement de capacité. La collecte peut se poursuivre ; un redémarrage n'élimine pas automatiquement la lacune.
- `Unknown` signale la présence d'écritures non déclarées. En l'absence de tout enregistrement ou si la source est inconnue, la confirmation est refusée.

`confirmed_usage` lit, dans la même instantanée TiKV, les usages de tous les nœuds du moteur et d'une base de données donnée. L'heure de confirmation est le minimum entre les nœuds actifs et ceux en défaut de reporting. Les nœuds enregistrés ne font que borner cette heure ; ils ne suffisent pas à eux seuls à prouver un usage nul. Un trou sur un nœud bloque toutes les organisations du même moteur pour la publication des périodes suivantes. Lors du dépannage, vérifier d'abord les identifiants de nœud, les horodatages et les détails bruts ; préserver l'avancement de la soumission et suspendre le règlement des périodes affectées. La réparation des trous et la reconfirmation ne sont pas encore opérationnelles.

Cette révision modifie le format binaire de l'avancement de soumission. Les tests d'intégration du prototype utilisent un espace de clés test vide. La lecture de l'ancien format déclenche une erreur ; il ne faut pas supprimer simplement les lignes d'avancement puis rejouer les anciens lots.

Les données en mémoire non soumises, la collecte redondante d'un même événement par plusieurs nœuds, ainsi que le rejet avec un nouvel identifiant de lot après redémarrage nécessitent tous une calibration amont. Les données estimatives ne font l'objet d'aucun règlement direct.

## Exemple de lecture

`examples/read_cpu.rs` illustre une lecture de confiance en arrière-plan d'un intervalle confirmé. L'exemple ne lit que l'espace de clés existant et ne crée aucune ressource. Les utilisateurs en aval doivent effectuer leurs requêtes via l'interface de facturation en lecture seule autorisée, sans diffuser d'identifiants TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

La sortie liste d'abord les éléments d'avancement des nœuds commençant par `source`, puis chaque ligne suivante indique successivement l'identifiant utilisateur de la base de données et les nanosecondes de CPU. Un identifiant nul signifie non attribué. Les numéros d'heure sont comptés à partir de l'époque Unix ; l'heure de confirmation de l'exemple doit être remplacée par la date limite réelle à laquelle la source a terminé son reporting.
