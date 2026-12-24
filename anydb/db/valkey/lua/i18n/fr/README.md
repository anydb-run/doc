# anydb_valkey_lua

AnyDB Valkey (Redis) est compatible avec les scripts Lua 5.1 et le runtime de fonctions Valkey 9. Il pilote les commandes de stockage via une machine virtuelle asynchrone coopérative, sans pile et basée sur les registres, avec zéro pool de threads et zéro blocage inter-cœurs.

## Par défaut RESP2, et `setresp(3)` active RESP3.

- Conforme aux spécifications en amont de Valkey, chaque appel à `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` ou `FCALL_RO` initialise de manière indépendante l'environnement d'exécution du script en RESP2, sans hériter ni polluer la version de protocole au niveau de la connexion client.
- À l'intérieur des scripts et des Fonctions, les tables d'interfaces globales `redis` et `server` sont montées simultanément. On peut activer explicitement RESP3 via `redis.setresp(3)` ou `server.setresp(3)` (il est également possible d'appeler `setresp(2)` à tout moment pour revenir en arrière) ; les appels `call` / `pcall` ultérieurs et les valeurs de retour effectuent alors une conversion bidirectionnelle des types selon la dernière version de protocole.
- En mode RESP3, le mappage complet des types spéciaux est pris en charge : `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` et `{ set = ... }` ; lors du retour au client, le codage ou la rétrogradation s'effectue automatiquement en fonction de la version négociée par la session de connexion.
