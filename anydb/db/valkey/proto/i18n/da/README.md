# anydb_valkey_proto

Kernetpakke til kodning og afkodning af AnyDB Valkey(Redis) wire-protokol, der tilbyder strømbaseret nul-kopi-RESP2/RESP3-frameanalyse, 451 kommandometadatastrukturer samt skribenter til svar i flere versioner.

## Protokollforhandling og standardkompatibilitet med RESP2

- Nye klientforbindelser og interne scriptkald bruger begge RESP2 som standardstartprotokol, og skifter forbindelsesversion via `HELLO 2` / `HELLO 3` samt `RESET`.
- `ScriptReply` og svarkoderen indeholder indbyggede, komplette regler for nedgradering til RESP2: RESP3-værdierne null, boolean, dobbeltpræcisionsflydetal, mapping, samling, push og atomstreng konverteres automatisk i en RESP2-session til `$ -1`, `:1 / :0`, bulkstreng og flade arrayer ifølge Valkey 9.2-reglerne.
- Kommandoer og parameterpayloader bevares altid binært sikre (som oprindelige `&[u8]`-slices) uden tvungen konvertering til UTF-8 eller beskæring af tegn.
