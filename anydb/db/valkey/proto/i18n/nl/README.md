# anydb_valkey_proto

Kernelpakket voor codering en decodering van het Valkey(Redis)-lijnprotocol in AnyDB, met streamende zero-copy frameparsing voor RESP2/RESP3, een metadatastructuur voor 451 commando's en een respons-schrijver voor meerdere versies.

## Protocolonderhandeling en standaard-RESP2-compatibiliteit

- Nieuwe clientverbindingen en interne scriptaanroepen gebruiken standaard RESP2 als startprotocol; de versie van de verbinding wordt omgeschakeld via `HELLO 2` / `HELLO 3` en `RESET`.
- `ScriptReply` en de responsencoder bevatten volledige ingebouwde RESP2-downgraderegels: nullwaarden, booleaanse waarden, dubbel-precision floating-pointwaarden, mappen, verzamelingen, pushberichten en bulkstrings uit RESP3 worden in een RESP2-sessie automatisch volgens de Valkey 9.2-regels geschreven als `$ -1`, `:1 / :0`, bulkstrings en platte arrays.
- Commando's en de payload van parameters blijven uitsluitend binary-safe (als oorspronkelijke `&[u8]`-slices), zonder gedwongen UTF-8-conversie of karakterafkapping.
