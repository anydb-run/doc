# anydb_valkey_server

AnyDB Valkey(Redis) është një server pa gjendje me shumë bërthama, i cili mban shpërndarjen e kërkesave, transaksione të shpërndara `WATCH`/`MULTI`/`EXEC`, biblioteka logjike të rralla dhe të pafundme (`u64`), ACL për shumë qira dhe magjistratë eventesh për klasterin Pub/Sub.

## Strategjitë e protokollit në nivel lidhjeje dhe skripti

- Porti i klientit ofron shërbim jashtë në RESP2 si parazgjedhje, mbështet ndërrimin dinamik `HELLO 2` / `HELLO 3` dhe përshtatet njëkohësisht me listën e bardhë të komandave në mënyrën e abonimit, përgjigjet bllokuese dhe formatin e kuadreve të shtyrjes.
- Rrugët e programimit të Lua dhe Function në server (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) nisin çdo herë si parazgjedhje një urë HOST në RESP2; kur skripti thërret `redis.setresp(3)` / `server.setresp(3)`, versioni i protokollit HOST ndërrohet, ndërsa në fund përgjigjja e protokollit në linjë shkruhet sipas versionit të negociuar nga lidhja vetë. Mbështet plotësisht ekzekutimin e funksioneve RESP3 nga lidhje RESP2 dhe ekzekutimin e funksioneve RESP2 nga lidhje RESP3.
