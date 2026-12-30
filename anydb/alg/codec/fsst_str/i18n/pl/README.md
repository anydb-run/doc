# fsst_str

Biblioteka kompresji krótkich ciągów znaków oparta na statycznej tablicy symboli algorytmu FSST, z obsługą niezależnego dekompresowania pojedynczego ciągu oraz środowiskiem bez standardowej biblioteki.

Nadaje się do krótkich tekstów o wysokiej powtarzalności, takich jak URL-e, ścieżki plików, klucze najemców oraz pola logów.

Wymaga [fearless_simd](https://crates.io/crates/fearless_simd) do skanowania bajtów escape'owych; na blokach danych wolnych od escape'ów wykonywana jest ścieżka kopiowania symboli bez rozgałęzień.

${ ./bench.md }

## Funkcje

- Losowe dekompresowanie pojedynczego krótkiego ciągu znaków bez konieczności dekompresowania całego bloku danych
- Wielorundowy trening iteracyjny statycznej tablicy symboli z selekcją często występujących krótkich ciągów według zysku kompresji
- Deterministyczna, kompaktowa serializacja tablicy symboli z rygorystyczną walidacją formatu — uszkodzone dane wejściowe zwracają błąd zamiast wywoływać awarię
- Skanowanie bajtów escape'owych opiera się na przenośnym i bezpiecznym SIMD; domyślnie włączone jest wykrywanie zbioru instrukcji w trakcie wykonania, a po wyłączeniu domyślnych funkcji biblioteka działa w środowisku bez standardowej biblioteki
- Zero niebezpiecznego kodu, zero dodatkowych zależności w trakcie wykonania

## Przykład użycia

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Trening statycznej tablicy symboli z próbek
  let compressor = Compressor::train(&sample_li);
  // Serializacja tablicy symboli i rygorystyczna walidacja deserializacji
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Kompresja i dekompresja z ponownym użyciem bufora wyjściowego
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Opis interfejsu

### Compressor

- `train`: przyjmuje wycinek próbek, wykonuje wielorundowy trening iteracyjny i buduje kompresor
- `compress`: po wyczyszczeniu bufora wyjściowego zapisuje skompresowany strumień bajtów, co ułatwia cykliczne współdzielenie
- `compress_vec`: kompresuje i zwraca nowo alokowaną tablicę bajtów
- `decompressor`: tworzy niezależny dekompresor współdzielący tę samą tablicę symboli
- `symbol_count`: zwraca liczbę symboli w bieżącej tablicy symboli

### Decompressor

- `to_bytes`: eksportuje tablicę symboli jako deterministyczną sekwencję bajtów
- `from_bytes`: ładuje tablicę symboli po walidacji magicznej liczby, wersji, długości i granic obciążenia
- `decompress`: po wyczyszczeniu bufora wyjściowego wykonuje niezależne dekompresowanie pojedynczego ciągu
- `decompress_vec`: dekompresuje i zwraca nowo alokowaną tablicę bajtów
- `symbol_count`: zwraca liczbę symboli w bieżącej tablicy symboli

### Error

- `InvalidFormat`: nieprawidłowa magiczna liczba, wersja lub układ końcowych bajtów
- `Truncated`: obcięte metadane tablicy, obciążenie tablicy lub strumień bajtów escape'owych
- `InvalidSymbolCode`: strumień kompresji odwołuje się do kodu wykraczającego poza zakres bieżącej tablicy symboli
- `InvalidTable`: zserializowana tablica symboli deklaruje nieprawidłową długość symbolu
