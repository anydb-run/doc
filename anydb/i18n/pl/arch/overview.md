# Przegląd architektury

AnyDB integruje przyłączanie protokołów, runtime funkcji, bazę danych relacyjnych i magazyn obiektów z kodowaniem korekcyjnym w wspólnej podstawie procesowej, z możliwością podziału na żądanie na niezależnie skalowalne węzły ról.

```mermaid
flowchart TD
  subgraph app["Runtime funkcji i usługi rozszerzeń"]
    direction LR
    WEB["DNS / certyfikaty / e-mail<br>włączane na żądanie"]
    WK["Runtime funkcji<br>wbudowany workerd"]
    CRON["Zadania okresowe<br>pg_cron / wyzwalacze"]
  end

  subgraph db["Warstwa bazy danych i interfejsu"]
    direction LR
    PG["Protokół PostgreSQL<br>pgvector / wyszukiwanie pełnotekstowe"]
    KV["Rozproszone pary klucz–wartość i transakcje<br>LSM / dwupoziomowe buforowanie hybrydowe"]
    S3["Brama obiektów S3<br>9000"]
  end

  subgraph obj["Warstwa magazynu obiektów"]
    direction LR
    OBJ[("Magazyn obiektów z kodowaniem korekcyjnym<br>ściślanie warstwowe / rozszerzanie na gorąco w trybie online")]
    CON["Konsensus QuePaxa<br>routing MementoHash"]
  end

  subgraph base["Silnik bazowy"]
    direction LR
    HIO["Async runtime hio<br>io_uring / przypięcie do rdzenia / hibernacja połączeń"]
    DISK["Nośnik pamięci masowej<br>katalog lokalny / surowy NVMe Linux"]
  end

  WEB --> WK
  CRON -. budzenie .-> WK
  WK ==>|odczyt/zapis SQL| PG
  WK ==>|odczyt/zapis obiektów| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. członek topologii .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Nawigacja po dokumentacji warstw

- [Warstwa magazynu obiektów](./storage.md): zgodność z protokołem S3, kodowanie korekcyjne, ściślanie warstwowe, rozszerzanie na gorąco, routing konsensusowy i bezpośredni zapis na surowy dysk.
- [Warstwa bazy danych relacyjnych](./db.md): zgodność z PostgreSQL, silnik par klucz–wartość oparty na magazynie obiektów, buforowanie dwupoziomowe, obliczenia bezstanowe i transakcje rozproszone.
- [Runtime funkcji i usługi rozszerzeń](./runtime.md): wbudowany runtime funkcji `workerd`, rozproszone zadania okresowe, e-mail, certyfikaty i rozwiązywanie nazw domen.

## Jak warstwy tworzą całość

Warstwowość nie oznacza wielu usług mikrousługowych przesyłających dane między sobą. AnyDB integruje wszystkie możliwości w spójną całość dzięki dwóm mechanizmom.

- Bezpośrednie połączenie w tym samym procesie i transparentne przełączanie między węzłami:

  W instalacji jednowęzłowej wszystkie warstwy wywołują się bezpośrednio w ramach jednego procesu, bez kosztu serializacji sieciowej.

  Po rozdzieleniu na wiele maszyn ten sam zestaw interfejsów automatycznie przełącza się na wywołania sieciowe QUIC między węzłami (wewnętrzna sieć domyślnie bez szyfrowania + weryfikacja CRC32C obniżająca nakład, na sieci publicznej włączane jest wzajemne szyfrowanie i uwierzytelnianie TLS), a logika na warstwach wyższych pozostaje bez zmian.

- Przycinanie na żądanie i orkiestracja ról w formacie katalogowym:

  Serwer obsługuje przycinanie modułów w czasie kompilacji; w czasie działania wystarczy umieścić odpowiedni plik `.nt` w katalogu konfiguracji, aby określić rolę lokalnego węzła.

  Ten sam obraz pozwala uruchomić zarówno pełnoprawny jednowęzłowy system, jak i podzielić go na węzeł wyłącznie magazynowy, węzeł świadka konsensusu, węzeł tła do scalania lub bezstanową bramę protokołową.

## Zarządzanie wielodostępem

Zintegrowany mechanizm wielodostępny obejmuje wszystkie protokoły, umożliwiając bezpieczne współdzielenie tego samego klastra przez rzesze organizacji.

- Lekka izolacja: przestrzeń danych i uprawnienia są izolowane per organizacja i per baza danych; nieaktywne organizacje praktycznie nie zużywają stałych wątków ani pamięci.
- Limitowanie czasu oczekiwania i kwoty: ograniczenia na czterech poziomach — organizacja, baza danych, rola i sesja — z jednolitymi kwotami zasobów dla PostgreSQL i S3.
- Pomiar w czasie rzeczywistym: ciągłe statystyki obliczeń, odczytu/zapisu i zużycia pamięci masowej per organizacja, gotowe do bezpośredniego podłączenia rozliczeń i rozdziału kosztów.

## Kolejne kroki

- [Warstwa magazynu obiektów](./storage.md): wnikliwy opis projektowania podstawy trwałej pamięci masowej.
- [Warstwa bazy danych relacyjnych](./db.md): wnikliwy opis transakcji rozproszonych i mechanizmów buforowania.
- [Runtime funkcji i usługi rozszerzeń](./runtime.md): wnikliwy opis runtime funkcji i zadań okresowych.
- [Środowisko deweloperskie](../deploy/dev.md): szybkie uruchomienie jednowęzłowej instancji na lokalnej maszynie za pomocą Dockera.
