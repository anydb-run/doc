# anydb_valkey_server

AnyDB Valkey(Redis) – bezstanowy, wielordzeniowy serwer obsługujący szeregowanie żądań, rozproszone transakcje `WATCH`/`MULTI`/`EXEC`, rzadkie, nieskończone bazy logiczne (`u64`), wielonajemcze ACL oraz magistralę zdarzeń klastra Pub/Sub.

## Zasady protokołu na poziomie połączenia i skryptu

- Porty klientów domyślnie obsługują ruch zewnętrzny w formacie RESP2, z dynamicznym przełączaniem między `HELLO 2` a `HELLO 3` oraz synchronicznym dostosowywaniem białej listy poleceń trybu subskrypcji, odpowiedzi blokujących i formatu ramek push.
- Ścieżki dyspozycji skryptów Lua i funkcji po stronie serwera (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) domyślnie przy każdym wywołaniu uruchamiają mostek hosta w formacie RESP2; gdy skrypt wywoła `redis.setresp(3)` / `server.setresp(3)`, przełączana jest wersja protokołu hosta, a ostateczna odpowiedź protokołu sieciowego jest zapisywana zgodnie z wersją uzgodnioną dla danego połączenia – pełna obsługa wykonywania funkcji RESP3 przez połączenia RESP2 oraz funkcji RESP2 przez połączenia RESP3.
