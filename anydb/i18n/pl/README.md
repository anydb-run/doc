<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknij, aby wypróbować rozproszoną bazę danych AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

W erze sztucznej inteligacji głównymi użytkownikami baz danych coraz częściej stają się agenci, a nie ludzie.

Jedna rozmowa, jedno zadanie, jedno wygenerowanie aplikacji – bazy danych tworzą się w dowolnym miejscu i czasie, rosnąc nieustannie.

Ten nowy model nieskończenie wielu baz danych burzy tradycyjną architekturę baz danych:

- Zbyt duża liczba mikrobaz do obsłużenia:

  Tradycyjne bazy danych przydzielają procesy, współdzieloną pamięć i pula połączeń per instancja – nawet w trybie bezczynnym zużywają znaczną ilość pamięci.

  W obliczu nieskończonych mikrobaz tworzonych w dowolnym momencie i przez długi czas pozostających w uśpieniu, sprzęt jest niewystarczający, a pozostaje jedynie rozkładanie rąk.

- Wysoka złożoność operacyjna:

  W miarę nieustannego spadania kosztów rozwoju „zbuduj stronę jednym zdaniem" staje się normą.

  Konfigurowanie środowisk i kluczy dla agentów staje się nowym kosztem operacyjnym.

  Bazy danych, przechowywanie obiektów, domeny, certyfikaty, poczta, zadania okresowe i tak dalej.

  Wiele usług działa osobno, co znacząco podnosi koszty utrzymania.

- Ograniczona skalowalność:

  Rozwiązania takie jak [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) opierają się na SQLite i przechowywaniu obiektów – choć start jest lekki, pojemność pojedynczej bazy jest ograniczona do 10 GB, a zapisy ogranicza sekwencyjność pojedynczego punktu.

  Gdyby jakaś przypadkowo stworzona aplikacja doświadczyła gwałtownego wzrostu ruchu i danych, szybko natrafiłaby na architektoniczny limit pojemności i przepustowości.

Nowa era wymaga nowej architektury.

AnyDB powstał właśnie po to — zbudowany od zera w oparciu o Rust, stanowi pełnopłatformowe podłoże zaprojektowane z myślą o erze sztucznej inteligencji, wspierające nieskończoną liczbę baz danych.

AnyDB = przechowywanie obiektów + baza danych + runtime funkcji bezserwerowych + zadania okresowe + serwer poczty + automatyczne wydawanie certyfikatów + rozwiązywanie nazw domen + …

## Zalety architektury

### Nieskończona liczba baz danych i tabel

W tradycyjnych bazach danych utworzenie nowej bazy lub tabeli wymagało za każdym razem utworzenia w systemie plików nowego katalogu i wielu plików fizycznych, skopiowania katalogów systemowych oraz zużycia kilku MB przestrzeni dyskowej i znacznych ilości pamięci i deskryptorów plików; przy dziesięciu tysiącach takich obiektów węzeł ulegał przeciążeniu.

W AnyDB każda organizacja, baza danych i tabela to jedynie lekki prefiks numeracyjny w zunifikowanej przestrzeni kluczy — nie tworzy się plików fizycznych, nie przydziela się niezależnych procesów ani stałych pul pamięci.

Utworzenie pustej organizacji lub pustej bazy danych zwiększa zajętość dysku o około 1 KB metadanych; utworzenie pustej tabeli zwiększa ją o zaledwie kilkaset bajtów metadanych.

Dane i metadane są ładowane na żądanie, a po okresie bezczynności automatycznie wyrzucane: nawet jeśli w klastrze spoczywają miliony baz danych i tabel utworzonych przez agentów, przez długi czas pozostających w uśpieniu, zużycie pamięci przy braku żądań jest bliskie zeru, a przy napływających żądaniach odpowiedź nadchodzi natychmiast.

### Jedna podstawa obejmuje cały stos, obniżając koszty operacyjne

Jeden obraz dostarcza zintegrowanie wszystkie funkcje potrzebne do kompletnego backendu strony internetowej, włączane na żądanie:

- Rozproszona baza relacyjna (zgodna z PostgreSQL, z wbudowaną wyszukiwarką wektorową i pełnotekstową)
- Magazyn obiektowy zgodny z S3
- Środowisko uruchomienia funkcji serverless
- Rozproszone zadania harmonogramowane
- Serwer pocztowy
- Automatyczne wystawianie certyfikatów
- Autorytatywne rozwiązywanie nazw domen

Nie ma już potrzeby wielokrotnego konfigurowania kluczy uwierzytelniających między kilkunastoma zewnętrznymi usługami chmurowymi; dla pojedynczej organizacji można scentralizować autoryzację, limity i odzyskiwanie zasobów jednym kliknięciem.

Zintegrowanie środowiska uruchomienia funkcji serverless, silnika bazy danych i magazynu obiektów w jednym procesie pozwala całkowicie wyeliminować koszty komunikacji międzyusługowej, co daje wymierne zwiększenie wydajności:

- Eliminacja kosztów wielu skoków sieciowych i bram:

  W tradycyjnej architekturze chmurowej zapytanie funkcji do bazy danych musi przejść przez sieć, uścisk TLS i proxy puli połączeń (w tej samej sali serwerów zwykle 1–5 ms, między strefami lub przez bramę HTTP często 10–30 ms); odczyt i zapis do magazynu obiektów w chmurze przez funkcję lub bazę danych wymagają dodatkowo HTTPS, uwierzytelnienia opartego na sygnaturach i przekazywania przez bramę (10–50 ms za operację, w ogonie opóźnień często 50–150 ms).

  Pojedyncze żądanie biznesowe zawierające zaledwie kilka zapytań do bazy i jeden–dwa odczyty lub zapisy plików potrafi kosztować kilkadziesiąt do ponad stu milisekund samej komunikacji sieciowej między usługami.

- Bezpośrednie połączenie wewnątrz procesu, znaczące przyspieszenie end-to-end:

  AnyDB integruje wbudowane środowisko uruchomienia funkcji `workerd`, silnik bazy danych i magazyn obiektów w tym samym procesie, współdzieląc wspólną pętlę zdarzeń `hio`. Dostęp funkcji do bazy danych, magazynu obiektów i wyzwalaczy zdarzeń na danym węźle odbywa się bezpośrednio przez kanały wewnątrzprocessowe — zero HTTP, zero dodatkowych uścisków szyfrujących, zero przekazywania przez zewnętrzną bramę.

  Pojedyncze zapytanie do bazy oraz odczyt/zapis obiektu na danym węźle spada do poziomu 0,1–0,5 ms (między węzłami w klastrze przez wewnętrzną sieć QUIC zaledwie 0,5–2 ms).

  W porównaniu z tradycyjną architekturą wielousługową opóźnienia pojedynczej komunikacji z magazynem i bazą danych można zmniejszyć 10- do 50-krotnie; w typowych interfejsach i zadaniach agentów, w których w jednym żądaniu następuje ciąg zapytań do bazy, odczyt/zapis plików i wywołanie wywołań zwrotnych, szybkość odpowiedzi end-to-end rośnie zwykle 5- do 20-krotnie, a długie ogony opóźnień przy wysokim współczynniku jednoczesności wyraźnie się skraca.

### Znaczący spadek kosztów magazynowania

- Magazyn obiektów: kodowanie erasure i wielopoziomowa kompresja przezroczysta

  W przeciwieństwie do tradycyjnego trzykrotnego replikowania, które zajmuje 3-krotnie więcej przestrzeni dyskowej, kodowanie erasure wymaga zaledwie 1,5-krotnego wolumenu (małe klastry `2+1`, `4+2`) lub nawet 1,25-krotnego (duże klastry `8+2`, `16+4`) — samo to podejście do redundancji oszczędza 50% do ponad 58% przestrzeni.

  Do tego dochodzi wielopoziomowa kompresja przezroczysta oparta na czysto Rustowym `mzstd` i LZ4, która dla obiektów logów, JSON i tekstów zwykle oszczędza dodatkowo 50% do 75% (skompresowane wcześniej audio, wideo i obrazy są automatycznie pomijane, bez marnowania mocy obliczeniowej).

- Baza relacyjna: znaczące obniżenie kosztów w porównaniu z tradycyjnym trzykrotnym replikowaniem PostgreSQL

  Traditionalny PostgreSQL o wysokiej dostępności jest zazwyczaj wdrażany w konfiguracji jeden węzeł główny i dwa replikaty, co oznacza trzykrotne przechowywanie danych tabel, indeksów i dzienników.

  Jednocześnie PostgreSQL domyślnie uruchamia kompresję pojedynczej wartości (TOAST, z użyciem `pglz` lub `lz4`) tylko dla pól przekraczających 2 KB; w typowych tabelach biznesowych wiele małych wierszy, krótkich tekstów i stron indeksowych pozostaje praktycznie niekompresowanych.

  AnyDB kompresuje tabele i indeksy w całości, blok po bloku, metodą wielopoziomową (poziom gorący: LZ4; poziom ciepły/zimny: `mzstd` o wyższym współczynniku kompresji z obsługą współdzielonego słownika), a następnie zapisuje na dysku zgodnie z kodowaniem erasure (1,5× lub 1,25×); w tle wystarcza jedno scalenie.

  Łączny efekt kompresji i kodowania erasure: nawet jeśli obciążenie jest zdominowane przez duże teksty (gdzie PostgreSQL już aktywuje kompresję TOAST), całkowite zajęcie dysku zwykle wynosi jedynie od jednej trzeciej do jednej piątej tradycyjnego trzykrotnego replikowania; w przypadku dominacji małych wierszy i wielu indeksów zajęcie dysku może spaść nawet do jednej piątej lub jednej dziesiątej.

### Przełamanie limitów pojedynczej bazy i płynne skalowanie horyzontalne

- Bardzo lekki start, brak migracji bazy przy gwałtownym wzroście obciążenia:

  W warstwie bazowej AnyDB jest od podstaw oparty na rozproszonym magazynowaniu z podziałem na shardy.

  Mikro-bazy tworzone na bieżąco automatycznie rozszerzają się na kolejne fragmenty i węzły w przypadku gwałtownego wzrostu ruchu, bez konieczności przerywania pracy w celu podziału czy migracji między różnymi silnikami.

- Warstwa obliczeniowa bezstanowa:

  Wszystkie dane trwałe są gromadzone w warstwie magazynowania obiektów; węzły obliczeniowe lokalnie przechowują wyłącznie cache przyspieszający, który można w każdej chwili odrzucić.

  Węzły obliczeniowe można w dowolnym momencie skalować w górę lub w dół w zależności od ruchu; nawet w przypadku nieplanowanego zatrzymania nie ma potrzeby ratowania lokalnego dysku — po wygaśnięciu leasingu (domyślnie 15 s, konfigurowalne) inne węzły automatycznie przejmują obsługę, a zatwierdzone transakcje są w 100% zachowane.

- Obsługa rozszerzania online:

  Węzły magazynowe i pula magazynowe obsługują rozszerzanie online bez przerywania usług; nie jest wymagane zatrzymanie dla migracji danych ani odbudowa starych danych.

  Na przykład na etapie startu utworzono pulę magazynową `2+1` na 3 maszynach; wraz ze wzrostem danych i dodaniem nowych maszyn można od razu zamontować nową pulę w bardziej oszczędnym stosunku `8+2` — podniesienie wagi nowej puli sprawia, że nowe dane automatycznie trafiają do niej.

  Gdy konieczne jest wycofanie starych maszyn, wystarczy obniżyć wagę starej puli do 0 — w tle system automatycznie z ograniczeniem przepustowości przenosi stare dane do nowej puli, ustępując miejsca online'owym odczytom i zapisom; po opróżnieniu stara pula może zostać bezpiecznie wycofana.

- Oddzielenie fuzji w tle od zapytań online:

  Intensywne dyskowo scalanie danych i odzyskiwanie pamięci (garbage collection) można wydzielić na dedykowane, niskokosztowe maszyny działające asynchronicznie, bez rywalizacji z zapytaniami online o moc obliczeniową i przepustowość dysku, co gwarantuje stabilne opóźnienia przy wysokim współczynniku jednoczesności.

### Własny runtime bazowy i uśpianie połączeń

- Własny asynchroniczny runtime i biblioteka sieciowa:

  Warstwa bazowa opiera się na autorskim [hio](https://atomgit.com/anydb/hio), który w pełni obsługuje asynchroniczne harmonogramowanie, I/O plików oraz stosy sieciowe TCP, UDP, TLS, HTTP i QUIC; w systemie Linux domyślnie włączany jest `io_uring` z automatyczną kompatybilnością z `epoll`.

  Zastosowano architekturę jeden wątek na rdzeń; wątki robocze są przypisane w stosunku 1:1 do rdzeni CPU; każdy rdzeń dysponuje własną pętlą zdarzeń i pulą pamięci, co eliminuje rywalizację o bloki międzyrdzeniowe i przełączanie kontekstu na gorących ścieżkach.

  W porównaniu przeprowadzonym na 11 rzeczywistych maszynach o różnych platformach i w 103 scenariuszach benchmarkowych osiągnięto średnie przyspieszenie ×1,4 w stosunku do popularnych asynchronicznych środowisk uruchomieniowych w Rust.

- Olbrzymia liczba bezczynnych połączeń prawie nie zajmuje pamięci:

  Mierzone na Linuxie: 20 000 nieaktywnych połączeń TCP zajmuje zaledwie 311,2 KiB pamięci dynamicznej (heap), co daje 15 bajtów na połączenie.

  Gdy połączenie stanie się nieaktywne, system uwalnia jego buffery odczytu/zapisu i kontekst wykonania, zostawiając jedynie bardzo mały znacznik nasłuchu portu — pamięć nie jest marnowana bezcelowo.

  Dla połączeń o długim braku aktywności stan sesji jest dodatkowo konsolidowany i spakowany; uwolniona pamięć fizyczna jest regularnie porządkowana i zwracana systemowi operacyjnemu.

  W momencie nadejścia nowego żądania od klienta system natychmiast się budzi i odtwarza kontekst — dla warstwy biznesowej jest to niewyczuwalne.

## Szybkie wprowadzenie

Uruchomienie pojedynczego węzła z wolumenem trwałym jednym poleceniem Docker (zamień hasło na własne):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Więcej o lokalnym środowisku deweloperskim, kontrolkach stanu i orkiestracji Compose w [Środowisko deweloperskie](./deploy/dev.md); o instalacji binarnej na gołej maszynie produkcyjnej i klastrach o wysokiej dostępności w [Klastrze produkcyjnym](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` służy wyłącznie do ustawienia hasła domyślnego PostgreSQL; aby jednocześnie zainicjować klucz dostępu do magazynu obiektów S3, zobacz [Inicjalizacja i zarządzanie poświadczeniami](./deploy/init.md).

## Nawigacja dokumentacji

- [Przegląd architektury](./arch/overview.md): warstwowe pozycjonowanie pełnego stacku, zarządzanie wielodzierżczawczością oraz mechanizmy integrowania warstw w jednym procesie.
- [Warstwa magazynu obiektów](./arch/storage.md): zgodność z protokołem S3, erasure coding, kompresja hierarchiczna, rozszerzanie w locie, routowanie konsensusowe oraz bezpośredni zapis na surowy dysk.
- [Warstwa bazy danych relacyjnych](./arch/db.md): zgodność z PostgreSQL, silnik klucz–wartość dla magazynu obiektowego, dwupoziomowa pamięć podręczna, obliczenia bezstanowe oraz transakcje rozproszone.
- [Runtime funkcji i usługi rozszerzeń](./arch/runtime.md): wbudowany runtime funkcji `workerd`, rozproszone zadania okresowe, e-mail, certyfikaty oraz rozwiązywanie nazw domen.
- [Środowisko deweloperskie](./deploy/dev.md): szybki start pojedynczego węzła w Dockerze, weryfikacja trwałości, zarządzanie wieloma organizacjami oraz orkiestracja Compose.
- [Klaster produkcyjny](./deploy/cluster.md): pakiet instalacyjny binarny dla Linuxa i wdrożenie przez systemd, trójwęzłowy klaster wysokiej dostępności z rozdzieleniem przechowywania i obliczeń.
- [Inicjalizacja i zarządzanie poświadczeniami](./deploy/init.md): hasło pojedynczego węzła, inicjalizacja wszystkich silników (klucze PostgreSQL i S3) oraz przywracanie administratora głównego.
- [Podział ról płaszczyzny sterującej i żetony](./deploy/control.md): podział obowiązków między interfejsem bazy danych a HTTP oraz zunifikowany model żetonów.
- [Uruchomienie PostgreSQL i uprawnienia](./pg/provision.md): zarządzanie wieloma organizacjami i bazami danych, przydzielanie ról oraz rozszerzenia wbudowane.
- [Uruchomienie i wdrożenie magazynu obiektów](./storage/provision.md): pule magazynowe, klucze dostępu, przyłączanie klientów oraz rozszerzanie online.
- [Uruchomienie i wdrożenie runtime funkcji](./fn/provision.md): publikowanie funkcji, wywoływanie przez wyzwalacze oraz wiązanie wewnątrzprocesowe.
- [Referencja konfiguracji](./deploy/config.md): pełny opis pliku `node.nt`, plików `.nt` dla poszczególnych opcjonalnych ról oraz zmiennych środowiskowych.
- [Rozwiązywanie nazw domen](./dns/provision.md): strefy i rekordy autorytatywne, dynamicznie syntezowane rekordy e-mail.
- [Automatyzacja certyfikatów](./cert/provision.md): automatyczne wydawanie i przedłużanie ACME, ładowanie w locie oraz rozesłanie do wielu punktów końcowych.
- [Usługa e-mail](./mail/provision.md): uruchomienie domeny e-mail, DKIM, routing i przekierowanie oraz konta nadawcze.

## Budowanie z kodu źródłowego

Jeśli chcesz przyciąć rozmiar binarny według ról lub brać udział w rozwoju jądra, możesz bezpośrednio sklonować otwartoźródłowe repozytorium `anydb` i wykonać build (wcześniej zainstaluj łańcuch narzędzi Rust oraz [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Pobierz zablokowaną wersję niezależnego workerd (wymagana do analizy zależności przestrzeni roboczej aplikacji)
./sync.js

# Zbuduj serwer (anydbd) i narzędzie wiersza poleceń (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Domyślny build zawiera już PostgreSQL, S3, magazyn obiektów, rozproszony klucz–wartość, konsensus, zadania okresowe, rozwiązywanie nazw domen i obsługę e-mail – nie wymaga instalacji Bazel. Aby dołączyć serverless runtime funkcji (`workerd`), zainstaluj Bazel i włącz funkcję `worker_workerd`.

Przykłady niezależnych budowań z różnymi kombinacjami ról:

```sh
# Zbuduj tylko podstawę pamięci (obiekty, para klucz-wartość, konsensus i zagęszczanie)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Zbuduj tylko PostgreSQL i bramę S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Aby współtworzyć i uruchomić zestaw testów, wykonaj `./init.sh`, by zainstalować wspólne skrypty deweloperskie, a następnie uruchom `./test.sh`; przed buildem możesz też użyć `./sync.js --dry-run` do wstępnej weryfikacji katalogów przestrzeni roboczej. Więcej informacji na temat walidacji przestrzeni roboczej, testów modułowych i budowania offline znajduje się w [Build i testy w jednym repozytorium](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Powiązane repozytoria i materiały do dalszej lektury

- [Oficjalne obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): prekompilowane obrazy dla architektur Linux AMD64 i ARM64.
- [Orkiestracja kontenerów i środowisko deweloperskie jednym kliknięciem](https://github.com/anydb-run/docker): orkiestracja środowisk deweloperskich na jednym hostie i z dwoma bazami danych, porównawcze środowisko z natywnym PostgreSQL oraz konsola webowa.
- [Zestaw testów kompatybilności](https://atomgit.com/anydb/compat): weryfikacja kompatybilności od końca do końca z użyciem rzeczywistych sterowników i aplikacji open source.
- [Obszar roboczy do testów wydajności](https://atomgit.com/anydb/bench): testy porównawcze oparte na mieszanych obciążeniach YCSB, TPC-H i pamięci obiektowej.
