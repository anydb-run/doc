# anydb_valkey_server

Zustandsloser Multi-Core-Server von AnyDB Valkey (Redis) für Anfragescheduling, verteilte `WATCH`/`MULTI`/`EXEC`-Transaktionen, sparsame unendliche logische Datenbanken (`u64`), Multi-Tenant-ACLs sowie einen Pub/Sub-Cluster-Eventbus.

## Protokollrichtlinien auf Verbindungs- und Skriptebeben

- Der Client-Port bietet standardmäßig über RESP2 Dienste an und unterstützt den dynamischen Wechsel via `HELLO 2` / `HELLO 3` mit synchroner Anpassung der Befehls-Whitelist im Abonnementmodus, blockierender Antworten und des Push-Frame-Formats.
- Die Lua- und Function-Scheduling-Pfade des Servers (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) starten standardmäßig für jeden Aufruf eine Host-Brücke mit RESP2. Ruft ein Skript `redis.setresp(3)` / `server.setresp(3)` auf, wird die Host-Protokollversion entsprechend umgeschaltet; die finale Protokollantwort wird gemäß der von der Verbindung selbst ausgehandelten Version ausgegeben – damit wird vollständig unterstützt, dass eine RESP2-Verbindung RESP3-Funktionen und eine RESP3-Verbindung RESP2-Funktionen ausführt.
