# anydb_valkey_lua

AnyDB Valkey (Redis) ist kompatibel mit Lua-5.1-Skripten und dem Valkey-9-Function-Laufzeitumfeld. Es treibt Speicherbefehle über eine kollaborative, stack- und registerlose asynchrone virtuelle Maschine an – ohne Thread-Pool und ohne kernübergreifende Blockierung.

## Standardmäßig RESP2; `setresp(3)` aktiviert RESP3

- Gemäß der Upstream-Spezifikation von Valkey wird bei jedem Aufruf von `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` oder `FCALL_RO` die Skriptlaufzeitumgebung unabhängig mit RESP2 initialisiert – die Protokollversion auf Client-Verbindungsebene wird weder geerbt noch beeinträchtigt.
- Innerhalb von Skripten und Functions sind sowohl die globale Schnittstellentabelle `redis` als auch `server` gleichzeitig gemappt. Über `redis.setresp(3)` oder `server.setresp(3)` lässt sich RESP3 explizit aktivieren (alternativ kann jederzeit `setresp(2)` aufgerufen werden, um auf RESP2 zurückzuschalten). Nachfolgende `call`-/`pcall`-Aufrufe sowie deren Rückgabewerte werden dann gemäß der jeweils aktuellen Protokollversion bidirektional typkonvertiert.
- Im RESP3-Modus werden sämtliche speziellen Typen vollständig abgebildet: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` und `{ set = ... }`. Bei der Rückgabe an den Client erfolgt die Kodierung oder Herunterstufung automatisch entsprechend der im Verbindungssitzungshandshake vereinbarten Version.
