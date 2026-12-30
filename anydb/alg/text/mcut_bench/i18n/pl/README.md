# mcut_bench

Niezależne narzędzie do benchmarków, które przy użyciu tego samego korpusu i tych samych ustawień optymalizacji kompilatora porównuje wsadowo [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) z popularnymi bibliotekami do tokenizacji w Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) pod kątem przepustowości, zużycia pamięci heap podczas zimnego startu oraz RSS procesu.

Narzędzie służy wyłącznie do lokalnych pomiarów i zbierania danych; nie jest udostępniane.

## Sposób uruchomienia

```bash
# Uruchomienie pomiarów pamięci i przepustowości w izolowanych podprocesach dla wszystkich silników
cargo run --profile bench -p mcut_bench

# Wyświetlanie wyników zbiorczych w formacie JSON dla generowania wykresów SVG i dokumentacji
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Generowanie porównawczych wykresów SVG i zapis do dokumentów oceny w językach chińskim i angielskim
./bench/bench.js --local

# Wyświetlanie wyników segmentacji Precise / Search dla powszechnych zdań testowych w piśmie uproszczonym i tradycyjnym chińskim oraz w językach mieszanych
cargo run --profile bench -p mcut_bench -- --sample
```

## Projekt pomiarów

- Izolacja procesów: domyślny tryb kontrolera głównego uruchamia niezależny podproces `--worker <engine>` dla każdego silnika, aby uniknąć wzajemnego zanieczyszczania pamięci dynamicznej i `Max RSS` przez statyczne cache lub wczytane słowniki wewnętrzne bibliotek.
- Statystyki pamięci: za pomocą niestandardowego `#[global_allocator]` z atomowymi licznikami w czasie rzeczywistym rejestrowane są żywe bajty stosu dynamicznego, szczytowa wartość stosu oraz liczba alokacji; rzeczywisty szczytowy zbór rezydentów (`Max RSS`) pobierany jest przez `libc::getrusage`.
- Zakres scenariuszy: jednoczesne porównanie `mcut-stream` (domyślny duży słownik), `mcut-sm` (mały słownik), `mcut-zh` i popularnych linii bazowych; obsługiwane scenariusze: krótkie zdania w chińskim uproszczonym (`zh_short`), długie teksty w chińskim uproszczonym (`zh_doc`), długie teksty w chińskim tradycyjnym (`zht_doc`), tryb wyszukiwania chińskiego (`zh_search`), długie teksty japońskie (`ja_doc`), długie teksty tajskie (`th_doc`) oraz mieszany długi tekst w siedmiu językach (`mixed_doc`).
- Zakres porównania: `charabia` aktywowany w zakresie możliwym offline — `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (nie obejmuje cech `japanese` i `korean`, które w fazie kompilacji wymagają pobrania dużych słowników z sieci).
