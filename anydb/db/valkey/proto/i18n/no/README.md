# anydb_valkey_proto

Kjernepakke for koding og dekoding av AnyDB Valkey(Redis)-trådsprotokollen, som tilbyr strømmebasert nullkopiert analyse av RESP2/RESP3-rammer, metadatastrukturer for 451 kommandoer og responskribenter for flere versjoner.

## Protokollforhandling og standard bakoverkompatibilitet med RESP2

- Nye klientforbindelser og interne skriptanrop bruker enhetlig RESP2 som standardstartprotokoll, og koblingsversjonen skiftes med `HELLO 2` / `HELLO 3` og `RESET`.
- `ScriptReply` og responskoderen inneholder komplette innebyggede nedgraderingsregler for RESP2: Nullverdier, booleske verdier, dobbeltflyttall, kart, samlinger, pusher og ord-for-ord-strenger i RESP3 skrives automatisk i RESP2-sesjoner i henhold til Valkey 9.2-reglene som `$ -1`, `:1 / :0`, bulkstrenger og flate arrays.
- Kommandoer og parameterlast holdes alltid binærsikre (som opprinnelige `&[u8]`-skiver), uten tvungen UTF-8-konvertering eller tegnbeskjæring.
