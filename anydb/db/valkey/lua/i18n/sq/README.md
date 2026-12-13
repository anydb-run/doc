# anydb_valkey_lua

AnyDB Valkey(Redis) është i pajtueshëm me skriptet Lua 5.1 dhe me kohën e ekzekutimit Valkey 9 Function; ai drejton komandat e ruajtjes nëpërmjet një makine virtuale asinkrone, bashkëpunuese, pa grumbull/regjistër, me zero grupe fije dhe zero bllokim ndërbërtham.

## Në mënyrë të parazgjedhur RESP2; `setresp(3)` e aktivizon RESP3.

- Në përputhje me specifikimin upstream të Valkey, çdo thirrje e `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` inicializon në mënyrë të pavarur mjedisin e ekzekutimit të skriptit me RESP2, pa trashëguar e pa ndotur versionin e protokollit në nivel lidhjeje klienti.
- Brenda skriptit dhe Function-it janë montuar njëkohësisht tabelat globale të ndërfaqeve `redis` dhe `server`; me `redis.setresp(3)` ose `server.setresp(3)` aktivizohet qartësisht RESP3 (mund të thërrret `setresp(2)` në çdo moment për t'u kthyer), ndërsa `call` / `pcall` dhe vlerat e kthyera më vonë kryejnë konvertim të dyanshëm llojesh sipas versionit më të fundit të protokollit.
- Në modalitetin RESP3 mbështeten të gjitha hartimet e llojeve të veçanta: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` dhe `{ set = ... }`; kur kthehet te klienti, vlera kodohet ose zbritet automatikisht sipas versionit të negociuar nga seanca e lidhjes.
