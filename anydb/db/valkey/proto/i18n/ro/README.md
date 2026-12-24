# anydb_valkey_proto

Pachetul central de codificare/decodificare a protocolului pe cablu AnyDB Valkey (Redis), care oferă analiză în flux a cadrelor RESP2/RESP3 fără copiere, 451 de structuri de metadate pentru comenzi și un scriitor de răspunsuri multi-versiune.

## Negocierea protocolului și compatibilitatea implicită cu RESP2

- Noile conexiuni de client și apelurile interne de script folosesc în mod unificat RESP2 ca protocol implicit de pornire, comutând versiunea conexiunii prin `HELLO 2` / `HELLO 3` și `RESET`.
- `ScriptReply` și codificatorul de răspunsuri includ reguli complete de retrogradare la RESP2: valorile nule, booleenele, numerele în virgulă mobilă de precizie dublă, mapările, mulțimile, notificările de push și șirurile verbatim din RESP3 sunt convertite automat într-o sesiune RESP2 în `$ -1`, `:1 / :0`, șiruri în masă și tablouri plate, conform regulilor Valkey 9.2.
- Comenzile și încărcăturile parametrilor rămân întotdeauna sigure din punct de vedere binar (felii brute de tip `&[u8]`), fără conversie forțată la UTF-8 sau trunchiere de caractere.
