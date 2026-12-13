# anydb_valkey_proto

Paquet central de codage/décodage du protocole de niveau fil AnyDB Valkey (Redis), offrant l'analyse en flux et sans copie des trames RESP2/RESP3, des structures de métadonnées pour 451 commandes ainsi qu'un écrivain de réponses multi-version.

## Négociation du protocole et compatibilité par défaut avec RESP2

- Les nouvelles connexions client et les appels de scripts internes utilisent uniformément RESP2 comme protocole de départ par défaut et basculent la version de la connexion via `HELLO 2` / `HELLO 3` et `RESET`.
- `ScriptReply` et l'encodeur de réponses intègrent des règles complètes de rétrogradation vers RESP2 : les valeurs nulles, booléennes, flottants double précision, mappings, ensembles, messages de poussée et chaînes verbatim de RESP3 sont automatiquement écrits dans une session RESP2 selon les règles Valkey 9.2 sous la forme `$ -1`, `:1 / :0`, chaînes en lot et tableaux aplatis.
- Les commandes et les charges utiles des paramètres sont systématiquement conservées en toute sécurité binaire (tranches brutes `&[u8]`), sans transformation forcée en UTF-8 ni troncature de caractères.
