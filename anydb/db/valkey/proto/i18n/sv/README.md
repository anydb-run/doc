# anydb_valkey_proto

Kärnpaket för kodning och avkodning av AnyDB Valkey(Redis) linjeprotokoll, som erbjuder strömbaserad nollkopierad analys av RESP2/RESP3-ramar, 451 kommandos metadatastrukturer samt svarsskrivare i flera versioner.

## Protokollförhandling och bakåtkompatibilitet med RESP2 som standard

- Nya klientanslutningar och interna skriptanrop använder enhetligt RESP2 som standardstartprotokoll, och byter anslutningsversion via `HELLO 2` / `HELLO 3` samt `RESET`.
- `ScriptReply` och svarskodaren har inbyggda fullständiga nedgraderingsregler till RESP2: RESP3:s nullvärden, booleska värden, flyttal med dubbel precision, mappningar, samlingar, push-meddelanden och verbatimsträngar skrivs i en RESP2-session automatiskt enligt Valkey 9.2-reglerna som `$ -1`, `:1 / :0`, bulksträngar respektive platta arrayer.
- Kommandon och parameterbelastningen hålls alltid binärsäkra (ursprungliga `&[u8]`-slices), utan tvångskonvertering till UTF-8 eller teckenbeskärning.
