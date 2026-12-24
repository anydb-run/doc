# anydb_valkey_proto

AnyDB Valkey(Redis) – Kernpaket zur Kodierung und Dekodierung des Zeilenprotokolls; bietet streambasierte Zero-Copy-Frame-Parser für RESP2/RESP3, eine Metadatenstruktur für 451 Befehle sowie einen Multi-Version-Response-Writer.

## Protokollverhandlung und Standardkompatibilität mit RESP2

- Neue Client-Verbindungen und interne Skriptaufrufe verwenden einheitlich RESP2 als standardmäßiges Startprotokoll und wechseln die Verbindungsversion über `HELLO 2` / `HELLO 3` sowie `RESET`.
- `ScriptReply` und der Response-Encoder enthalten vollständige integrierte RESP2-Abwärtskompatibilitätsregeln: Leere Werte, boolesche Werte, Gleitkommazahlen mit doppelter Genauigkeit, Maps, Sets, Pushes und atomare Zeichenketten aus RESP3 werden in einer RESP2-Sitzung automatisch gemäß den Valkey-9.2-Regeln als `$ -1`, `:1 / :0` bzw. als Bulk-Strings und flache Arrays ausgegeben.
- Befehle und Parameter-Payloads bleiben ausnahmslos binärsicher (als rohe `&[u8]`-Slices) und werden weder zwangsweise in UTF-8 konvertiert noch zeichenweise gekürzt.
