# anydb_valkey_proto

Rdzeniowy pakiet kodowania i dekodowania protokołu liniowego AnyDB Valkey(Redis), dostarczający strumieniowe, bezkopiujące parsowanie ramek RESP2/RESP3, struktury metadanych dla 451 poleceń oraz pisarki odpowiedzi obsługujące wiele wersji.

## Uzgadnianie protokołu i domyślna kompatybilność z RESP2

- Nowe połączenia z klientem oraz wewnętrzne wywołania skryptów domyślnie rozpoczynają się od protokołu RESP2, a wersję połączenia przełącza się za pomocą `HELLO 2` / `HELLO 3` oraz `RESET`.
- `ScriptReply` oraz koder odpowiedzi mają wbudowane kompletne reguły degradacji do RESP2: wartości puste, wartości logiczne, liczby podwójnej precyzji, mapy, zbiory, komunikaty push oraz ciągi znaków dosłowne w sesji RESP2 są automatycznie zapisywane zgodnie z regułami Valkey 9.2 jako `$ -1`, `:1 / :0`, ciągi znaków bulk oraz płaskie tablice.
- Polecenia i ładunki parametrów zawsze pozostają bezpieczne binarnie (jako oryginalne wycinki `&[u8]`), bez przymusowej konwersji na UTF-8 ani obcinania znaków.
