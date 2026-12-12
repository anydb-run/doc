# anydb_fts_core

Wielojęzyczne jądro tokenizacji i zapytań pełnotekstowych, niezależne od konkretnych dialektów SQL i silników przechowywania danych. W warstwie niskopoziomowej wykorzystuje [mcut](https://crates.io/crates/mcut) do tokenizacji tekstu chińskiego i mieszanego oraz [lexf](https://crates.io/crates/lexf) do normalizacji form słów. Jest współdzielone przez `core/expr`, `engine/fts` oraz moduł wyszukiwania pełnotekstowego Valkey.

## Główne możliwości

- Ujednolicony `TsConfig` (obsługuje automatyczną detekcję języka, chiński uproszczony i tradycyjny, a także angielski, francuski, niemiecki, hiszpański, rosyjski, arabski, hebrajski, japoński, koreański i inne)
- Tworzenie i serializacja `TsVector` (z zachowaniem informacji o pozycjach słów w systemie 1-based, co umożliwia wyszukiwanie fraz za pomocą `<->` i `<N>`)
- Analiza i ewaluacja `TsQuery` (dopasowywanie prefiksów, filtrowanie według wag, operatory logiczne i frazowe oraz obliczanie podobieństwa za pomocą `ts_rank`)
