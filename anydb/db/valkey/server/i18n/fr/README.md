# anydb_valkey_server

Serveur sans état multi-cœur d'AnyDB Valkey (Redis) : ordonnancement des requêtes, transactions distribuées `WATCH`/`MULTI`/`EXEC`, bases logiques creuses et illimitées（`u64`）, ACL multi-locataires et bus d'événements de cluster Pub/Sub.

## Stratégies de protocole au niveau de la connexion et du script

- Les ports clients répondent par défaut en RESP2 et prennent en charge la commutation dynamique via `HELLO 2` / `HELLO 3`, avec adaptation synchrone de la liste blanche des commandes en mode abonnement, des réponses bloquantes et des formats de trames push.
- Les chemins de dispatching Lua et Function côté serveur（`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`）initialisent par défaut le pont hôte en RESP2 à chaque appel ; lorsque le script invoque `redis.setresp(3)` / `server.setresp(3)`, la version du protocole de l'hôte est commutée, et la réponse filaire est émise selon la version négociée par la connexion elle-même, permettant ainsi à une connexion RESP2 d'exécuter des fonctions RESP3 et à une connexion RESP3 d'exécuter des fonctions RESP2.
