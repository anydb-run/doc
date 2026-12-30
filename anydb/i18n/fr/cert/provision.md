# Activation et déploiement

Le module d'automatisation des certificats d'AnyDB repose sur un « tableau d'état de base de données + déclencheurs SQL + balayage périodique + runtime de fonctions » pour automatiser l'émission et le renouvellement des certificats de bout en bout, et écrit les certificats dans `anydb.tls_cert_store` pour un rechargement à chaud sans redémarrage du service de messagerie et de la base de données.

La source du module se trouve dans `proto/cert/` ; l'ensemble de l'état du flux est persisté dans les tables de base de données, sans dépendre de la mémoire pour conserver l'état des tâches, et le processus est restauré automatiquement après un redémarrage.

## Composants et dépendances

- `pg_cron` : après activation de `cron.nt`, une tâche planifiée réveille périodiquement le balayage complet (`worker:///cert/scan`).
- Runtime de fonctions : activez `worker.nt`, déploiez les fonctions d'automatisation des certificats et liez la base de données.
- Interface DNS de domaine : prise en charge de la lecture, de l'écriture et du nettoyage automatiques des enregistrements `TXT` de vérification `DNS-01` ACME via les API DNS cloud d'Alibaba Cloud, Huawei Cloud et Tencent Cloud.

## Étapes de déploiement

1. Importez les scripts d'initialisation situés dans `proto/cert/sql/` (création des tables, fonctions d'état, déclencheurs et tâches de balayage planifiées) dans la base de données cible.
   - Les déclencheurs réveillent les fonctions via `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` ; voir [Appel de fonctions par déclencheurs](../fn/trigger.md).
   - Le script de tâche planifiée `50_cron.sql` enregistre une tâche de balayage toutes les minutes :

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Déployez les fonctions d'automatisation des certificats (`proto/cert/package/worker/`), assurez-vous que le chemin utilisé par `anydb.invoke` pointe vers la même entrée de fonction, et configurez les clés de fonction conformément à [Activation et déploiement](../fn/provision.md) (les identifiants DNS cloud et la clé du compte ACME sont stockés par chiffrement par enveloppe, non inclus dans le paquet de code).
3. Inscrivez dans les tables d'état `cert.*` les domaines nécessitant une gestion automatisée des certificats ainsi que les comptes DNS correspondants.

`proto/cert/deploy.js` encapsule le flux de chargement SQL et de déploiement de fonction décrit ci-dessus, et peut servir directement de point d'entrée pour le déploiement automatisé.

## Machine à états d'émission et de nettoyage

- Émission de certificats : création d'une commande, attente de l'activation du défi DNS, interrogation périodique de la commande ACME, soumission du CSR et enregistrement du certificat ; en cas d'échec, régression exponentielle, puis, après épuisement des tentatives, écriture dans `ops.err_log` et déclenchement de la fonction d'alerte.
- Nettoyage des défis DNS : les enregistrements de vérification arrivés à échéance entrent automatiquement dans la file de nettoyage ; avant toute modification du DNS, l'appartenance de l'enregistrement est vérifiée afin d'éviter la suppression accidentelle d'enregistrements `TXT` non gérés par ce système.

## Étapes suivantes

- [Rechargement à chaud et diffusion multi-cibles](./sync.md) : découvrez comment les certificats sont rechargés à chaud dans le service de messagerie et poussés vers un CDN cloud ou une cible TCP.
- [Activation du courrier et vérification du domaine](../mail/provision.md) : réutilisez les certificats TLS émis automatiquement dans le service de messagerie.
