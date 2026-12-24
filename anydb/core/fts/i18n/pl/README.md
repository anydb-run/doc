# anydb_fts_core

Wielojęzyczne jądro tokenizacji i wyszukiwania pełnotekstowego, niezależne od konkretnego dialektu SQL i silnika przechowywania danych. W warstwie niższej wykorzystuje [mcut](https://crates.io/crates/mcut) do tokenizacji tekstu w języku chińskim oraz tekstów mieszanych, a w połączeniu z [lexf](https://crates.io/crates/lexf) realizuje normalizację form wyrazów; jest udostępniane modułom `core/expr`, `engine/fts` oraz modułowi wyszukiwania pełnotekstowego Valkey.

## Główne funkcje

- Ujednolicony `TsConfig` (obsługuje automatyczną detekcję języka, chiński uproszczony i tradycyjny oraz angielski, francuski, niemiecki, hiszpański, rosyjski, arabski, hebrajski, japoński i koreański)
- Budowanie i serializacja `TsVector` (z zachowaniem informacji o pozycjach wyrazów liczonych od 1, co umożliwia wyszukiwanie fraz oparte na sąsiedztwie `<->` i `<N>`)
- Analiza i ewaluacja `TsQuery` (dopasowywanie prefiksów, filtrowanie na podstawie wag, operatory boolowskie i operatory fraz oraz ocenianie trafności `ts_rank`)
