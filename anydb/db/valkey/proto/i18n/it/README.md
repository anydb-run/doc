# anydb_valkey_proto

Pacchetto core di codifica/decodifica del protocollo lineare AnyDB Valkey (Redis), che offre analisi in streaming a copia zero dei frame RESP2/RESP3, strutture metadato per 451 comandi e writer di risposta multi-versione.

## Negoziazione del protocollo e compatibilità predefinita con RESP2

- Le nuove connessioni client e le chiamate di script interne utilizzano uniformemente RESP2 come protocollo di avvio predefinito, passando alla versione di connessione tramite `HELLO 2` / `HELLO 3` e `RESET`.
- `ScriptReply` e il codificatore di risposte integrano complete regole di downgrade a RESP2: i valori null, i booleani, i numeri a virgola mobile a doppia precisione, le mappe, i set, i push e le stringhe verbatim di RESP3 vengono automaticamente scritti in una sessione RESP2 come `$ -1`, `:1 / :0`, stringhe bulk e array piatti secondo le regole di Valkey 9.2.
- I comandi e i payload dei parametri mantengono sempre la sicurezza binaria (slice `&[u8]` grezze), senza conversioni forzate in UTF-8 né troncamento dei caratteri.
