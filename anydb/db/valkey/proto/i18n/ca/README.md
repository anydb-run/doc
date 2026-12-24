# anydb_valkey_proto

Paquet central de codificació i descodificació del protocol de línia d'AnyDB Valkey (Redis), que ofereix anàlisi de trames RESP2/RESP3 en flux i sense còpies, una estructura de metadades de 451 comandes i escriptors de resposta per a múltiples versions.

## Negociació del protocol i compatibilitat predeterminada amb RESP2

- Tant les noves connexions de client com les crides internes a scripts utilitzen RESP2 com a protocol inicial predeterminat, i canvien la versió de la connexió mitjançant `HELLO 2` / `HELLO 3` i `RESET`.
- `ScriptReply` i el codificador de respostes incorporen regles completes de retrocompatibilitat amb RESP2: els valors nuls, els booleans, els nombres de coma flotant de doble precisió, els mapes, els conjunts, les notificacions i les cadenes literals de RESP3 s'escriuen automàticament en una sessió RESP2 com `$ -1`, `:1 / :0`, cadenes en massa i arrays plans, seguint les regles de Valkey 9.2.
- Tant les comandes com les càrregues útils dels paràmetres es mantenen sempre segures per a dades binàries (amb talls `&[u8]` originals), sense conversió forçada a UTF-8 ni retallat de caràcters.
