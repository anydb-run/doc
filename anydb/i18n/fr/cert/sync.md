# Rechargement à chaud et diffusion multi-cibles

Une fois la délivrance ou le renouvellement d'un certificat achevé, AnyDB distribue automatiquement le certificat aux services internes et aux nœuds d'edge externes, sans nécessiter de copie manuelle de la clé privée ni de redémarrage des processus en production.

## Liaison zéro-redémarrage avec le service de messagerie

Le service de messagerie AnyDB (TLS implicite sur le port `465` et STARTTLS explicite sur le port `587`) lit directement les certificats et clés privées stockés de manière chiffrée dans la table système `anydb.tls_cert_store` :

- Une fois le processus d'automatisation des certificats achevé (délivrance ou renouvellement), le certificat le plus récent est écrit dans `anydb.tls_cert_store`.
- Dès détection d'une mise à jour de version du certificat, le service de messagerie effectue un rechargement à chaud automatique : les connexions en production ne sont pas interrompues et aucun redémarrage de processus n'est nécessaire.
- Pour écrire un certificat manuellement ou via un pipeline externe, il est également possible d'appeler l'interface du port d'administration `POST /api/v1/tls-cert/upsert` (une fonction SQL chiffrée sera fournie par les versions ultérieures, voir [Rôles du plan de contrôle et jetons](../deploy/control.md)).

## Liaison CDN cloud et diffusion TCP

- Liaison CDN : lors de l'ajout ou de la mise à jour d'un certificat, les déclencheurs génèrent des tâches de nouvelle génération pour toutes les liaisons CDN activées, permettant la synchronisation automatique des certificats sur Alibaba Cloud CDN / ESA, Cloudflare SaaS et Tencent EdgeOne, ainsi que le nettoyage quotidien des certificats expirés dans le cloud.
- Diffusion TCP : il est possible de diffuser les certificats vers les points de terminaison externes configurés ; lors de l'activation d'une destination ou de la mise à jour d'un certificat, le déclencheur `anydb.invoke('/cert/push')` réveille automatiquement le processus de diffusion.

## Alertes et dépannage

- Une fois les tentatives de réessai épuisées pour les tâches de délivrance, de diffusion ou de nettoyage quotidien, une entrée est écrite dans `ops.err_log` et le déclencheur `anydb.invoke('/cert/alert')` réveille la fonction d'alerte afin d'envoyer la notification.
- Si la fonction est temporairement indisponible, la tâche de scan planifiée `cert-scan` enregistrée reprendra automatiquement les tâches en attente en tant que filet de sécurité une fois la fonction rétablie.
- Les échecs ou enregistrements de disjoncteur anti-cycle liés à la livraison du déclencheur lui-même peuvent être consultés dans `anydb.trigger_error` conformément à [Appel de fonction par déclencheur](../fn/trigger.md).

## Étapes suivantes

- [Provisionnement et déploiement](./provision.md) : consultez les étapes de déploiement de la table d'état des certificats, des déclencheurs et des tâches planifiées.
- [Provisionnement de la messagerie et vérification de domaine](../mail/provision.md) : activez l'envoi et la réception chiffrés en utilisant le certificat de domaine déjà provisionné automatiquement.
