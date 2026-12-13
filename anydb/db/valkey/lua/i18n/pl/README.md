# anydb_valkey_lua

AnyDB Valkey (Redis) jest kompatybilny ze skryptami Lua 5.1 oraz środowiskiem wykonawczym Valkey 9 Function; opiera się na kooperatywnej, asynchronicznej maszynie wirtualnej bez stosu/rejestrów, napędzającej polecenia operacji magazynowych – bez pooli wątków i bez blokowania międzyrdzeniowego.

## Domyślnie włączony jest RESP2, a `setresp(3)` włącza RESP3

- Zgodnie ze specyfikacją upstream Valkey każde wywołanie `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` lub `FCALL_RO` niezależnie inicjalizuje środowisko wykonawcze skryptu w protokole RESP2, nie dziedzicząc ani nie modyfikując wersji protokołu na poziomie połączenia z klientem.
- Wewnątrz skryptu i Function jednocześnie dostępne są globalne tablice interfejsów `redis` oraz `server`; za pomocą `redis.setresp(3)` lub `server.setresp(3)` można jawnie włączyć RESP3 (w dowolnym momencie można wywołać `setresp(2)`, aby powrócić do poprzedniej wersji), a kolejne wywołania `call` / `pcall` oraz ich wartości zwracane podlegają dwukierunkowej konwersji typów zgodnie z aktualnie używaną wersją protokołu.
- W trybie RESP3 obsługiwane są pełne mapowania wszystkich typów specjalnych: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` oraz `{ set = ... }`; przed zwróceniem wyników klientowi są one automatycznie kodowane lub tłumaczone w dół zgodnie z wersją protokołu uzgodnioną w sesji połączenia.
