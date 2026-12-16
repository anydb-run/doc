# anydb_fts_core

Wielojęzyczne jądro tokenizacji i wyszukiwania pełnotekstowego, oddzielone od konkretnych dialektów SQL i silników przechowywania. Wewnętrznie wykorzystuje [mcut](https://crates.io/crates/mcut) do tokenizacji tekstu chińskiego oraz mieszanych języków, w połączeniu z [lexf](https://crates.io/crates/lexf) do normalizacji morfologicznej, i jest współdzielone przez `core/expr`, `engine/fts` oraz moduł wyszukiwania pełnotekstowego Valkey.

## Kluczowe możliwości

- Ujednolicony `TsConfig` (obsługuje automatyczne wykrywanie języka, chiński uproszczony i tradycyjny oraz języki, w tym angielski, francuski, niemiecki, hiszpański, rosyjski, arabski, hebrajski, japoński i koreański)
- Tworzenie i serializacja `TsVector` (zachowuje pozycje terminów liczone od 1 w celu obsługi wyszukiwania fraz w oparciu o bliskość za pomocą `<->` i `<N>`)
- Analiza i ewaluacja `TsQuery` (dopasowywanie prefiksów, filtrowanie oparte na wadze, operatory boolowskie i frazowe oraz ocena trafności `ts_rank`)
