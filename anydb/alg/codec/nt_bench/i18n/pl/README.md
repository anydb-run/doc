# nt_bench

Przy ocenie parserów i bibliotek serializacji sam pomiar czasu nie odzwierciedla presji pamięciowej wynikającej z alokacji w stercie.

`nt_bench` stanowi benchmark porównawczy dla [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) oraz [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Biorąc [`nested-text`](https://docs.rs/nested-text) jako linię bazową, jednocześnie mierzy średni czas wykonania oraz liczbę alokacji w stercie na operację.

Przed zakończeniem benchmarku wykonuje weryfikację krzyżową wyników deserializacji i serializacji (round-trip), zapewniając zgodność semantyczną obu porównywanych implementacji.

## Użycie

```bash
cargo run --profile bench -p nt_bench
```

Przykłady generowane są w pamięci: 200 zagnieżdżonych słowników, każdy zawierający dwa łańcuchy znaków, listę trzech elementów oraz pod-słownik z dwoma kluczami (gdzie `desc` to wartość wieloliniowa z trzech wierszy).

Każdą operację najpierw rozgrzewa się 10 razy, a następnie mierzy w 200 rundach, wypisując średni czas oraz liczbę alokacji na operację.

## Porównanie wydajności

Pomiar na `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operacja                            | Ta implementacja              | [`nested-text`](https://docs.rs/nested-text) | Liczba alokacji |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Walidacja składni                   | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13 849     |
| Parsowanie do drzewa wartości       | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13 849   |
| Deserializacja (wartości posiadane) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2438 vs 17 682  |
| Deserializacja (wartości pożyczone) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17 682   |
| Serializacja                        | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10 415     |

Absolutny czas wykonania zmienia się wraz ze sprzętem i parametrami kompilacji; porównanie wielokrotności ma większą wartość referencyjną.

## Opis

- Linia bazowa wykorzystuje `loads`, `from_str` i `to_string` z `nested-text`, z tą samą konfiguracją optymalizowanego builda co niniejsze repozytorium.
- Liczba alokacji jest śledzona przez wrapper `GlobalAlloc`; zarówno `alloc`, jak i `realloc` są liczone jako jedna operacja.
- Przykłady generowane są w pamięci, bez operacji na dysku, co wyklucza wpływ odczytu i zapisu plików.
- Przed zakończeniem weryfikuje, że wyniki deserializacji obu implementacji są zgodne, wersja pożyczona i posiadana są identyczne pole po polu, a wynik serializacji może zostać sparsowany w trybie round-trip.
