# anydb_valkey_proto

AnyDB Valkey(Redis)-lynprotokol-kodeer/ontkodeer-kernpakket wat stroomende nul-kopie RESP2/RESP3-raamontleding, 451 bevel-metadatastrukture en 'n meerweergawe-responsskrywer verskaf.

## Protokolonderhandeling en standaard RESP2-kompatibiliteit

- Nuwe kliënteverbindings en interne skriptoeproepe gebruik RESP2 as die standaard beginprotokol en skakel die verbindingsweergawe via `HELLO 2` / `HELLO 3` en `RESET`.
- `ScriptReply` en die responsskooder bevat ingeboude, volledige RESP2-afdaalreëls: RESP3 se leë waardes, boolese waardes, dubbelpresisie-float-waardes, mappinge, versamelings, stootmeldings en letterlikte stringe word in RESP2-sessies outomaties volgens Valkey 9.2 reëls geskryf as `$ -1`, `:1 / :0`, massastrings en plat rye.
- Bevels en parameterbelaste word altyd binêrveilig gehou (ruwe `&[u8]`-snitte), sonder UTF-8-dwingskakeling of karakterafsnyping.
