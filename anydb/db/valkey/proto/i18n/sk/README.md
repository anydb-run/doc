# anydb_valkey_proto

Jadro balíka na kódovanie a dekódovanie lineárneho protokolu AnyDB Valkey (Redis); poskytuje streamové vyhodnocovanie rámikov RESP2/RESP3 s nulovou kópiou, štruktúry metadát 451 príkazov a zapisovače odpovedí pre viaceré verzie.

## Dohoda o protokole a predvolená kompatibilita s RESP2

- Nové pripojenia klientov a interné volania skriptov jednotlivo používajú RESP2 ako predvolený počiatočný protokol a verziu spojenia prepínajú pomocou príkazov `HELLO 2` / `HELLO 3` a `RESET`.
- `ScriptReply` a kodér odpovedí majú zabudované úplné pravidlá pre návrat k RESP2: prázdna hodnota, logická hodnota, plávajúce číslo s dvojitou presnosťou, matica, množina, push a doslovný reťazec v RESP3 sa v relácii RESP2 automaticky podľa pravidiel Valkey 9.2 zapisujú ako `$ -1`, `:1 / :0`, objemový reťazec a ploché pole.
- Príkazy aj náklad parametrov sa bez výnimky uchovávajú ako binárne bezpečné (pôvodné rezy `&[u8]`), bez núteného prevodu na UTF-8 ani orezávania znakov.
