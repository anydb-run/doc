# xor_filter

Statyczny filtr Binary Fuse do warstwy filtrowania partycji SST w LSM.

Przy zapisie klucze są hashowane do `u64`, co służy do budowy tablicy; przy odczycie odpowiedź brzmi tylko „zdecydowanie nie istnieje" albo „może istnieć" — brak fałszywie ujemnych wyników. Odcisk 8-bitowy przy 1 mln kluczy to ok. 9 bitów/klucz, błąd fałszywie dodatni ok. 0,4%, trzy odczyty pamięci na zapytanie.

Bez zależności od `std`, wyłącznie `alloc`. Filtr nie jest samoopisujący: deskryptor, liczba kluczy i tablica odcisków to cała zawartość. Magia, nagłówek, porządek bajtów i suma kontrolną obsługuje zewnętrzny slot strony SST. Strona odczytu może bezpośrednio korzystać z odcisków w bloku bufora, bez dekodowania całego filtru.

## Wydajność

1 mln kluczy, 100 tys. zapytań, Apple M2 Max, kompilacja release. Tabela prędkości pokazuje przepustowość w mln operacji/s — im wyższa, tym lepiej; tabela pamięci — im niższa, tym lepiej. Ścieżka prehashing przyjmuje `u64` już wyliczone przez wyższą warstwę; ścieżka ihash key wykonuje hashowanie od surowego klucza.

<!-- BENCH:BEGIN -->

![Porównanie wydajności](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementacja | Budowa M kluczy/s | Trafienia M zapytań/s | Pudła M zapytań/s |
| --- | ---: | ---: | ---: |
| xor_filter (wstępne haszowanie) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (widok pamięci podręcznej) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementacja | bitów/klucz | Błąd fałszywie dodatni | Pamięć |
| --- | ---: | ---: | ---: |
| xor_filter (wstępne haszowanie) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Porównanie przyspieszenia wektorowego na różnych platformach

Testy przeprowadzono na Apple M2 Max za pomocą `cargo +nightly bench -p xor_filter --bench simd` (262144 klucze, 100 000 zapytań; wyniki wszystkich ścieżek wektorowych i skalarnych są całkowicie zgodne):

- `FastLocalBloom` – trafienie: skalarne 197,35 M zapytań/s, wektorowe 368,69 M zapytań/s, wsadowe 405,07 M zapytań/s
- `FastLocalBloom` – nietrafienie: skalarne 72,76 M zapytań/s, wektorowe 379,43 M zapytań/s, wsadowe 429,46 M zapytań/s
- `Ribbon` – 7 bitów, trafienie: skalarne 22,09 M zapytań/s, wektorowe 93,79 M zapytań/s, wsadowe 110,89 M zapytań/s
- `Ribbon` – 7 bitów, nietrafienie: skalarne 22,57 M zapytań/s, wektorowe 93,92 M zapytań/s, wsadowe 112,53 M zapytań/s
- `Ribbon` – 8 bitów, trafienie: skalarne 26,56 M zapytań/s, wektorowe 175,78 M zapytań/s, wsadowe 247,82 M zapytań/s
- `Ribbon` – 8 bitów, nietrafienie: skalarne 26,70 M zapytań/s, wektorowe 175,50 M zapytań/s, wsadowe 253,93 M zapytań/s
- `Bf8` – detekcja wsadowa: trafienie 1046,87 M zapytań/s, nietrafienie 982,24 M zapytań/s

„Prehashing" oznacza, że wejściem jest już `u64` z `ihash::hash64`, a filtr wykonuje tylko jedną rotację bitów wg seed, bez pełnego hashowania. Porównując z `xorf` i `xorfilter-rs`, patrz na ten wiersz — wszystkie trzy mierzą wyłącznie sam filtr. „ihash key" uwzględnia koszt hashowania każdego klucza i odpowiada end-to-end od surowych bajtów klucza do filtru.

Ścieżka zapytania: stałe 3 odczyty odcisków, 3 operacje XOR, jedno porównanie — bez rozgałęzień. Zapytania hurtowe 4-drożne przeplatają 12 odczytów; dla małych partycji w L1 jest to ok. 10% szybciej niż sekwencyjnie.

Przy budowaniu tablica odcisków jest zerowana, niezajęte sloty pozostają 0, co oszczędza jedno przejście po całej tablicy. Nieudana budowa ponawiana maks. 1000 razy; za każdym razem resetuje się tylko tablicę liczników, znaczniki zajętości slotów i tablicę odcisków, bez ponownej alokacji.

Przy budowie partycji: 4K kluczy → ok. 11 bitów/klucz, 32K → ok. 9,75 bitów/klucz, 64K → ok. 9,5 bitów/klucz, 1M → ok. 9,0 bitów/klucz; przepustowość zapytań od 4K do 64K pozostaje w zasadzie stała. Przy ciągłym przechowywaniu warto wybrać 64K kluczy; przy slotach 4 KiB — 32K kluczy, okno sondowania 3 KiB obejmuje maks. 2 sloty, 64K zawsze obejmuje 2 sloty.

Porównanie dotyczy [xorf 0.13](https://crates.io/crates/xorf) i [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 i `xorfilter-rs` używają tej samej nazwy biblioteki; `fusefilter` 0.1.0 nie kompiluje się na obecnym nightly, więc oba nie weszły do automatycznych benchmarków.

`./bench.sh` uruchamia Criterion, odczytuje `target/criterion`, generuje SVG i podmienia tabelę oraz obrazek powyżej. W przypadku nieudanego uploadu pozostawia plik lokalny `i18n/zh/bench.svg`.

## Użycie

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Ten sam klucz przy zapisie i zapytaniu musi używać tej samej funkcji hashowej. Interfejs klucza jest sztywno przypisany do `ihash::hash64`. Jeśli wyższa warstwa już wyliczyła ten hash, użyj interfejsu prehashing, by uniknąć drugiego hashowania.

## Interfejs

### Budowanie

- `Bf8::from_keys(&keys)`: przyjmuje surowe klucze, wewnętrznie hashuje przez `ihash::hash64`, sortuje i deduplikuje.
- `Bf8::try_from_hashes(&hash_li)`: przyjmuje hashe w dowolnej kolejności, wewnętrznie sortuje i deduplikuje; przeznaczone na sytuację, gdy wyższa warstwa już wyliczyła hashe.
- `Bf8::from_sorted_hashes(&hashes)`: wymaga ścisłego rosnącego porządku, oszczędza sortowanie i kopiowanie; pasuje do fazy budowy SST, gdzie hashe są już posortowane.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: odtwarza owned filtr z deskryptora i odcisków należących do wywołującego. Wywołujący musi wcześniej zweryfikować crc32 i długość zewnętrznej warstwy.
- `Scratch::with_capacity(key_n)` rezerwuje współdzielony bufor tymczasowy. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` współdzielą ten sam bufor, unikając powtarzalnej alokacji tablic peeling na każdą partycję. Bufor nie jest serializowany; czyste tablice budowania zajmują ok. 26 B/klucz, z buforem hash ok. 34 B/klucz.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (lub `with_key_count_and_bits`): konstruktor bloowego filtra Blooma z wyrównaniem do 64 bajtów, przeznaczony do budowy w jednym przejściu strumienia; wywołanie `push_hash` bezpośrednio ustawia bity bez buforowania pełnej tablicy haszującej, a `finish()` zwraca `None` przy pustym wejściu. Do wstępnego oszacowania liczby bajtów do alokacji można użyć `byte_len_for_keys`.

### Zapytania

- `contains(hash)`: zapytanie o już hashowane `u64`, bez ponownego hashowania.
- `contains_key(key)`: zapytanie o surowy klucz, wewnętrznie hashowane przez `ihash::hash64`.
- `contains_keys(keys, out)`: hurtowe zapytanie surowych kluczy, każdy klucz hashowany raz, 4-drożne przeplatanie.
- `contains_batch(hashes, out)`: hurtowe zapytanie prehashing, wyniki zapisywane do `out`.
- `contains_batch_vec(hashes)`: hurtowe zapytanie prehashing, zwraca nowo alokowany `Vec<bool>`.

Interfejsy hurtowe przetwarzają tylko wspólny przedrostek `keys` i `out`; nadwyżkowe elementy pozostają niezmienione.

### Pożyczanie i odtwarzanie

- `as_ref()`: pożyczka filtru bez kopiowania.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: odtwarza widok z deskryptora i wycinka odcisków w bloku bufora; weryfikuje tylko układ i długość.
- `Filter::from_parts` przyjmuje `Vec`, `Ref::from_parts` przyjmuje slice; pierwszy posiada odciski, drugi je pożycza.
- `desc()` zwraca `Desc`, `fingerprint_li()` zwraca surową tablicę odcisków.

`Bf8`, `Bf16`, `Bf32`, `Bf64` to aliasy czterech szerokości odcisku. Domyślnie `Bf8`; gdy potrzebny niższy błąd fałszywie dodatni, `Bf16` — ok. 18 bitów/klucz, błąd ok. 0,0015%.

### Słotowe sondowanie

Tablica odcisków SST może być przechowywana w nieciągłych surowych slotach 4 KiB. Wtedy nie tworzy się `Ref`, tylko bezpośrednio sonduje się przez `Desc`:

- `Desc::probe::<T>(hash)` zwraca `Probe { fingerprint, index_li }`; trzy indeksy spadają w trzy kolejne segmenty, okno to `3 * seg_len`.
- Warstwa storage przelicza `index * size_of::<T>()` na przesunięcie bajtowe, dzieli przez `slot_bytes`, by otrzymać numer slotu i przesunięcie w slocie; ładuje tylko sloty pokrywające okno (32K: zwykle 1–2, 64K: maks. 3), weryfikuje crc slotu, odczytuje trzy odciski i wykonuje XOR.
- `Desc::fingerprint_len()` zwraca całkowitą liczbę odcisków, używaną do weryfikacji zakresu pokrycia slotów.

Dla Bf8: partycja 32K kluczy ma `seg_len` = 1024, okno 3 KiB, maks. 2 sloty 4 KiB; partycja 64K kluczy ma okno 6 KiB, zawsze 2 sloty (Bf16: okno 12 KiB, 3 sloty).

### Metadane

- `len()`: liczba wstawionych hashy.
- `is_empty()`: czy filtr jest pusty.
- `bits_per_key()`: liczba bitów odcisku na klucz.
- `bytes()`: liczba bajtów tablicy odcisków, bez zewnętrznego nagłówka i sumy kontrolnej.

## Format eksportowany

Filtr nie zapisuje nagłówka ani magii. Zewnętrzny slot strony SST obsługuje kind, numer partycji, długość i crc32, więc ta sama tablica odcisków może trafić do strony SST, bufora lub mmap, bez ponownego dekodowania.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: liczba wstawionych hashy
- Tablica odcisków: `seg_count_len + 2 * seg_len` elementów, szerokość 8, 16, 32 lub 64 bitów
- Porządek bajtów i integralność: określone przez warstwę zewnętrzną, zapis i odczyt muszą być spójne

Długość tablicy odcisków jest jednoznacznie określona przez deskryptor. `seg_len` to potęga 2 nie mniejsza niż 4, maks. 1048576; `seg_count_len` jest wielokrotnością `seg_len`.

Pusty filtr ma `n` = 0 i pustą tablicę odcisków, nadal możliwe są zapytania.

## Nieudane budowanie i uszkodzenie

Budowanie Binary Fuse może się nie powieść przy ekstremalnych danych wejściowych; zwracane jest `Error::BuildFailed`, bez panic. Przy nieudanej budowie partycji: dzieli się partycję na pół i przebudowuje; jeśli nadal się nie uda, ta partycja nie dostanie filtru, ścieżka odczytu idzie bezpośrednio do strony danych. Brak fallbacku do Bloom.

Uszkodzenie treści odcisków nie jest wykrywalne przez weryfikację układu. Strona odczytu musi najpierw zweryfikować zewnętrzne crc32, a potem wywołać `Ref::from_parts`; pominięcie weryfikacji może skutkować fałszywym „nie istnieje" dla istniejącego klucza. Niespójny układ zwraca `Error::InvalidLayout` lub `Error::LengthMismatch`.

Implementacja zależy od [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) oraz [ihash](https://crates.io/crates/ihash); wszystkie te biblioteki można stosować w środowisku `no_std`. Po włączeniu funkcjonalności `std` moduły `FastLocalBloom`, `FastBloom` i `Ribbon` automatycznie wykorzystują przyspieszenie wektorowe na różnych platformach za pomocą `fearless_simd`; w przeciwnym razie przełączają się na implementacje skalarne.
