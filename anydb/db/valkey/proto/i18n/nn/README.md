# anydb_valkey_proto

Kjernepakke for koding og dekoding av AnyDB Valkey(Redis)-linjeprotokollen, med strøymd nullkopiering for parsing av RESP2/RESP3-rammar, metadatastrukturar for 451 kommandoar og skrivarar for fleire versjonar av svar.

## Protokollforhandling og standardkompatibilitet med RESP2

- Både nye klienttilkoplingar og interne skriptkall bruker samla RESP2 som standardstartprotokoll, og versjonen på tilkoplinga blir bytt med `HELLO 2` / `HELLO 3` og `RESET`.
- `ScriptReply` og svarkodaren har innebygde, fullstendige nedgraderingsreglar til RESP2: RESP3 sine tomme verdiar, bool-verdiar, dobbeltflyttal, kart, samlingar, pushar og leksikalske strengar blir automatisk skrivne som `$ -1`, `:1 / :0`, bulkstrengar og flate arrayar i RESP2-sesjonar, i samsvar med Valkey 9.2-reglane.
- Kommandoar og parameterlast blir alltid halde binærtrygge (som opphavlege `&[u8]`-slicingar), utan tvungen konvertering til UTF-8 eller bortskjering av teikn.
