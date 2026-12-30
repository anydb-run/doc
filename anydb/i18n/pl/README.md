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

  W obliczu nieograniczonej liczby mikrobaz danych, które mogą być tworzone w każdej chwili, a następnie przez długi czas pozostawać uśpione, zasoby sprzętowe szybko się wyczerpują, pozostawiając nas bezradnymi.

- Wysoka złożoność operacyjna:

  W miarę nieustannego spadania kosztów rozwoju „zbuduj stronę jednym zdaniem" staje się normą.

  Konfigurowanie środowisk i kluczy dla agentów staje się nowym kosztem operacyjnym.

  Bazy danych, przechowywanie obiektów, domeny, certyfikaty, poczta, zadania okresowe i tak dalej.

  Wiele usług działa osobno, co znacząco podnosi koszty utrzymania.

- Ograniczona skalowalność:

  Rozwiązania takie jak [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) opierają się na SQLite i przechowywaniu obiektów – choć start jest lekki, pojemność pojedynczej bazy jest ograniczona do 10 GB, a zapisy ogranicza sekwencyjność pojedynczego punktu.

  Gdyby jakaś przypadkowo stworzona aplikacja doświadczyła gwałtownego wzrostu ruchu i danych, szybko natrafiłaby na architektoniczny limit pojemności i przepustowości.

Nowa era wymaga nowej architektury.

AnyDB powstało właśnie po to: zbudowane od zera w Rust, stanowi w pełni zintegrowaną bazę dla nieograniczonych baz danych, stworzoną specjalnie na potrzeby ery sztucznej inteligencji.

AnyDB = przechowywanie obiektów + baza danych + runtime funkcji bezserwerowych + zadania okresowe + serwer poczty + automatyczne wydawanie certyfikatów + rozwiązywanie nazw domen + …

## Zalety architektury

### Obsługa nieograniczonych baz danych i tabel

W tradycyjnych bazach danych utworzenie każdej nowej bazy lub tabeli wymaga utworzenia nowego katalogu w systemie plików oraz wielu fizycznych plików, a także skopiowania katalogów systemowych. Zajmuje to kilka MB na dysku oraz znaczną ilość pamięci i deskryptorów plików. Utworzenie dziesiątek tysięcy takich obiektów może doprowadzić do załamania węzła.

W AnyDB każda organizacja, baza danych i tabela to jedynie lekki, numerowany prefiks w ujednoliconej przestrzeni kluczy. Nie tworzy się fizycznych plików ani nie przydziela oddzielnych procesów czy stałych pul pamięci.

Utworzenie pustej organizacji lub pustej bazy danych zwiększa zużycie dysku jedynie o około 1 KB metadanych; utworzenie pustej tabeli dodaje zaledwie kilkaset bajtów metadanych.

Dane i metadane są ładowane na żądanie, a w stanie bezczynności automatycznie usuwane: nawet jeśli w klastrze znajdują się miliony baz danych i tabel utworzonych przez agentów, które od dawna pozostają uśpione, zużycie pamięci przy braku żądań jest niemal zerowe, a przy ich pojawieniu się odpowiedź jest natychmiastowa.

### Jedna podstawa obejmuje cały stos, obniżając koszty operacyjne

Jedna wersja obrazu integruje wszystkie funkcjonalności potrzebne do obsługi backendu pełnej witryny internetowej, a poszczególne komponenty można włączać na żądanie:

- Rozproszona baza danych relacyjnych (kompatybilna z PostgreSQL, z wbudowanym wsparciem dla wektorów i wyszukiwania pełnotekstowego)
- Odczyt i zapis kluczy-wartości w Valkey, skrypty Lua oraz repliki tylko-do-odczytu (włączane na żądanie)
- Przechowywanie obiektów kompatybilne z S3
- Środowisko uruchomieniowe dla funkcji bezserwerowych
- Rozproszone zadania harmonogramu
- Serwer poczty elektronicznej
- Automatyczne ubieganie się o certyfikaty
- Autorytatywne rozwiązywanie nazw domenowych

Nie ma już potrzeby wielokrotnego konfigurowania kluczy uwierzytelniających między kilkunastoma zewnętrznymi usługami chmurowymi; dla pojedynczej organizacji można scentralizować autoryzację, limity i odzyskiwanie zasobów jednym kliknięciem.

Zintegrowanie środowiska uruchomieniowego dla funkcji bezserwerowych, silnika bazy danych i systemu przechowywania obiektów w jednym procesie pozwala całkowicie wyeliminować narzut związany z komunikacją między usługami, co przynosi znaczną poprawę wydajności:

- Eliminacja narzutu związanego z wieloma skokami sieciowymi i bramkami:

  W tradycyjnej architekturze chmurowej zapytanie funkcji do bazy danych musi przejść przez sieć, proces uzgadniania TLS oraz proxy puli połączeń (w obrębie tego samego centrum danych zajmuje to zwykle 1–5 ms, a między regionami lub przez bramkę HTTP nawet 10–30 ms); odczyt lub zapis funkcji bądź bazy danych do obiektów w chmurze wymaga ponadto protokołu HTTPS, uwierzytelniania podpisem oraz przekazywania przez bramkę (pojedyncze żądanie zajmuje 10–50 ms, a w skrajnych przypadkach nawet 50–150 ms).

  Jeśli pojedyncze żądanie biznesowe obejmuje zaledwie kilka zapytań do bazy danych oraz jeden lub dwa odczyty/zapisy plików, sam czas podróży sieciowej między usługami może pochłonąć od kilkudziesięciu do ponad stu milisekund.

- Bezpośrednie połączenia wewnątrz procesu znacznie przyspieszają komunikację od początku do końca:

  AnyDB integruje osadzone środowisko uruchomieniowe funkcji `workerd`, silnik bazy danych i system przechowywania obiektów w jednym procesie, udostępniając im wspólną pętlę zdarzeń `hio`. Dostęp funkcji do bazy danych, obiektów oraz wyzwalaczy zdarzeń na tym samym węźle odbywa się bezpośrednio kanałami wewnątrzprocesowymi — bez HTTP, bez dodatkowego uzgadniania szyfrowania i bez przekazywania przez zewnętrzne bramki.

  Pojedyncze zapytanie do bazy danych oraz odczyt/zapis obiektu na tym samym węźle skracają się do poziomu 0,1–0,5 ms (a komunikacja między węzłami klastra przez wewnętrzną sieć QUIC zajmuje zaledwie 0,5–2 ms).

  W porównaniu z tradycyjną architekturą składającą się z wielu usług, opóźnienie pojedynczej komunikacji z pamięcią masową i bazą danych może spaść od 10 do 50 razy. W przypadku typowych interfejsów i zadań agentów, które w ramach jednego żądania kolejno odpytują bazę danych, odczytują i zapisują pliki oraz wyzwalają funkcje zwrotne, całkowity czas odpowiedzi zazwyczaj skraca się od 5 do 20 razy, a opóźnienia w skrajnych przypadkach przy dużym obciążeniu również znacznie maleją.

### Znaczący spadek kosztów magazynowania

- Przechowywanie obiektów: kody erazji plus warstwowa, transparentna kompresja

  W porównaniu z tradycyjnymi trzema replikami, które zajmują 3-krotnie więcej miejsca na dysku, kody erazji wymagają zaledwie 1,5-krotności (w małych klastrach: `2+1`, `4+2`), a nawet 1,25-krotności (w dużych klastrach: `8+2`, `16+4`). Samo podejście oparte na nadmiarowości pozwala zaoszczędzić od 50% do ponad 58% miejsca.

  Dodatkowo, dzięki warstwowej, transparentnej kompresji `mzstd` i LZ4, zaimplementowanej w czystym Rust, w przypadku logów, danych JSON oraz obiektów tekstowych można zaoszczędzić kolejne 50%–75% miejsca (skompresowane pliki audio, wideo i grafiki są automatycznie pomijane, aby nie marnować zasobów obliczeniowych).

- Baza danych relacyjnych: znaczne obniżenie kosztów w porównaniu z tradycyjnym PostgreSQL z trzema replikami

  Tradycyjne, wysokodostępne wdrożenia PostgreSQL zazwyczaj wykorzystują architekturę z jednym węzłem głównym i dwoma podrzędnymi — łącznie trzy repliki. Dane tabel, indeksy oraz logi są przechowywane w trzech kopiach.

  Co więcej, PostgreSQL domyślnie uruchamia kompresję pojedynczych wartości (TOAST, z użyciem `pglz` lub `lz4`) tylko dla dużych pól przekraczających 2 KB. W typowych tabelach biznesowych, zawierających wiele małych wierszy, krótkich tekstów i stron indeksów, kompresja w zasadzie nie jest stosowana.

  AnyDB stosuje warstwową kompresję całych bloków danych tabel i indeksów (warstwa gorąca wykorzystuje LZ4, a warstwy ciepła i zimna — `mzstd` o wyższym współczynniku kompresji, z obsługą współdzielonych słowników), a następnie zapisuje je na dysku przy użyciu kodów erazji (1,5-krotnie lub 1,25-krotnie więcej danych). W tle wystarczy wykonać tylko jedną operację łączenia.

  Dzięki połączeniu korzyści płynących z kompresji i kodów erazji: nawet gdy dane biznesowe składają się głównie z dużych tekstów (dla których PostgreSQL już zastosował kompresję TOAST), całkowite zużycie dysku wynosi zazwyczaj od jednej trzeciej do jednej piątej wartości dla tradycyjnych trzech replik. W przypadku danych zdominowanych przez małe wiersze i liczne indeksy zużycie dysku może spaść nawet do jednej piątej lub jednej dziesiątej.

### Przełamanie limitów pojedynczej bazy i płynne skalowanie horyzontalne

- Bardzo lekki start, brak migracji bazy przy gwałtownym wzroście obciążenia:

  Podstawowa architektura AnyDB od początku opiera się na rozproszonym przechowywaniu danych w fragmentach.

  Mikro-bazy tworzone na bieżąco automatycznie rozszerzają się na kolejne fragmenty i węzły w przypadku gwałtownego wzrostu ruchu, bez konieczności przerywania pracy w celu podziału czy migracji między różnymi silnikami.

- Bezstanowa warstwa obliczeniowa:

  Wszystkie dane trwałe są przechowywane w warstwie obiektowej, a na węzłach obliczeniowych pozostaje jedynie pamięć podręczna, którą można w każdej chwili odrzucić.

  Liczba węzłów obliczeniowych może być dowolnie zwiększana lub zmniejszana w zależności od natężenia ruchu. Nawet w przypadku awarii nie ma potrzeby ratowania lokalnego dysku — po wygaśnięciu dzierżawy (domyślnie po 15 sekundach, z możliwością konfiguracji) inne węzły automatycznie przejmują obsługę, a zatwierdzone transakcje nie są tracone.

- Obsługa skalowania w locie:

  Węzły pamięci masowej oraz pule pamięci mogą być rozszerzane online w trakcie pracy systemu, bez konieczności zatrzymywania serwera, migracji baz danych czy ponownego tworzenia starych danych.

  Na przykład na początkowym etapie można utworzyć pulę pamięci `2+1` na 3 maszynach. W miarę wzrostu ilości danych i dodawania nowych maszyn można bezpośrednio zamontować nową pulę o proporcjach `8+2`, które zużywają mniej miejsca, a następnie zwiększyć jej wagę, aby nowe dane automatycznie trafiały właśnie tam.

  Gdy trzeba wycofać stare maszyny, wystarczy obniżyć wagę starej puli do 0. System w tle automatycznie ograniczy prędkość migracji, przenosząc stare dane do nowej puli i uwalniając zasoby dla bieżących operacji odczytu i zapisu. Po całkowitym przeniesieniu starą pulę można bezpiecznie wyłączyć.

- Oddzielenie fuzji w tle od zapytań online:

  Łączenie danych wymagające dużej przepustowości dysku oraz usuwanie niepotrzebnych danych (garbage collection) można przenieść na oddzielne, tanie maszyny i uruchamiać asynchronicznie, aby nie zabierać zasobów obliczeniowych ani przepustowości dysku zapytaniom online, co zapewnia stabilne opóźnienia nawet przy dużym obciążeniu.

### Własne środowisko uruchomieniowe na najniższym poziomie oraz uśpienie połączeń

- Autorski asynchroniczny runtime i biblioteka sieciowa:

  Podstawowa warstwa opiera się na autorskim [hio](https://atomgit.com/anydb/hio), w pełni obejmującym asynchroniczne planowanie zadań, operacje wejścia/wyjścia na plikach oraz stosy sieciowe TCP, UDP, TLS, HTTP i QUIC. W systemie Linux domyślnie włączany jest `io_uring`, z automatycznym fallbackiem na `epoll`.

  Architektura jeden wątek na rdzeń: wątki robocze są przypisane do rdzeni CPU w relacji jeden do jednego, każdy rdzeń posiada własną, niezależną pętlę zdarzeń i pulę pamięci – co eliminuje międzyrdzeniową konkurencję o blokady oraz przełączania kontekstu na gorących ścieżkach.

  W porównaniu przeprowadzonym na 11 rzeczywistych maszynach o różnych platformach i w 103 scenariuszach benchmarkowych osiągnięto średnie przyspieszenie ×1,4 w stosunku do popularnych asynchronicznych środowisk uruchomieniowych w Rust.

- Olbrzymia liczba bezczynnych połączeń prawie nie zajmuje pamięci:

  W pomiarach na systemie Linux 20 000 bezczynnych połączeń TCP zajmuje zaledwie 311,2 KiB pamięci sterty, co daje 15 bajtów na połączenie.

  Gdy połączenie staje się bezczynne, system zwalnia jego bufory odczytu i zapisu oraz kontekst wykonawczy, pozostawiając jedynie minimalny znacznik nasłuchujący na porcie – bez dalszego zużywania pamięci.

  W przypadku połączeń bez aktywności przez dłuższy czas stany sesji są dodatkowo zbierane i pakowane, a zwolniona pamięć fizyczna jest regularnie defragmentowana i zwracana systemowi operacyjnemu.

  Gdy klient wyśle nowe żądanie, system natychmiast przywraca poprzedni stan – usługa nie odczuwa żadnego zakłócenia.

## Szybki start

Uruchom jednowęzłową instancję z trwałym woluminem jednym poleceniem Docker (zamień hasło na swoje):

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

Więcej informacji o lokalnym środowisku deweloperskim, sprawdzaniu stanu oraz orkiestracji Compose znajdziesz w [środowisku deweloperskim](./deploy/dev.md); instalacja binarna na maszynach produkcyjnych i klastry wysokiej dostępności – w [dokumentacji klastra produkcyjnego](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` służy wyłącznie do ustawienia domyślnego hasła PostgreSQL; jeśli chcesz jednocześnie zainicjować klucze dostępu do obiektowego magazynu S3, zobacz [Inicjalizacja i zarządzanie poświadczeniami](./deploy/init.md).

## Nawigacja po dokumentacji

- [Przegląd architektury](./arch/overview.md): pozycjonowanie warstwowe pełnego stosu, zarządzanie wielodostępnością oraz mechanizmy integracji poszczególnych warstw w ramach jednego procesu.
- [Warstwa obiektowego magazynu danych](./arch/storage.md): zgodność z protokołem S3, kodowanie korekcyjne, kompresja warstwowa, skalowanie w locie, routing konsensusowy i bezpośredni zapis na surowym dysku.
- [Warstwa relacyjnej bazy danych](./arch/db.md): zgodność z PostgreSQL, silnik klucz-wartość oparty na obiektowym magazynie danych, dwupoziomowa pamięć podręczna, obliczenia bezstanowe i transakcje rozproszone.
- [Środowisko uruchomieniowe funkcji i usługi rozszerzeń](./arch/runtime.md): wbudowane środowisko uruchomieniowe funkcji `workerd`, rozproszone zadania okresowe, poczta elektroniczna, certyfikaty oraz rozwiązywanie nazw domenowych.
- [Środowisko programistyczne](./deploy/dev.md): szybkie uruchomienie pojedynczego węzła za pomocą Dockera, weryfikacja trwałości danych, zarządzanie wieloma organizacjami oraz orkiestracja Compose.
- [Klaster produkcyjny](./deploy/cluster.md): pakiety instalacyjne binarne dla Linuxa i wdrożenie za pomocą systemd, wysoka dostępność na trzech węzłach oraz klaster z oddzielnymi zasobami obliczeniowymi i pamięci masowej.
- [Inicjalizacja i zarządzanie poświadczeniami](./deploy/init.md): hasło dla pojedynczej instancji, inicjalizacja wszystkich silników (PostgreSQL i klucze S3) oraz odzyskiwanie konta administratora głównego.
- [Podział ról w płaszczyźnie sterowania i tokeny](./deploy/control.md): podział zadań między bazę danych a interfejs HTTP, autoryzacja na podstawie natywnych ról oraz jednolity model tokenów.
- [Wdrażanie i uprawnienia PostgreSQL](./pg/provision.md): zarządzanie wieloma organizacjami i bazami danych, autoryzacja ról oraz wbudowane rozszerzenia.
- [Wdrażanie i autoryzacja Valkey](./valkey/provision.md), w tym [połączenie oraz operacje odczytu i zapisu](./valkey/usage.md), [wykonywanie skryptów Lua](./valkey/lua.md), [odczytne repliki](./valkey/replica.md) oraz [zapytania o zużycie](./valkey/metering.md).
- [Wdrażanie i konfiguracja obiektowego magazynu danych](./storage/provision.md): puli pamięci masowej, klucze dostępu, podłączanie klientów oraz skalowanie online.
- [Wdrażanie i konfiguracja środowiska uruchomieniowego funkcji](./fn/provision.md): publikowanie funkcji, wywoływanie wyzwalaczy oraz wiązanie w ramach procesu.
- [Referencja plików konfiguracyjnych](./deploy/config.md): pełny opis plików `node.nt` oraz plików `.nt` dla poszczególnych opcjonalnych ról i zmiennych środowiskowych.
- [Rozwiązywanie nazw domenowych](./dns/provision.md): strefy autorytatywne i rekordy, dynamicznie generowane rekordy pocztowe.
- [Automatyzacja certyfikatów](./cert/provision.md): automatyczne wystawianie i odnawianie certyfikatów przez ACME, ładowanie na gorąco oraz przesyłanie do wielu punktów końcowych.
- [Usługa poczty elektronicznej](./mail/provision.md): wdrażanie domeny pocztowej, DKIM, przekazywanie wiadomości oraz konta do wysyłania poczty.

## Budowanie z kodu źródłowego

Jeśli chcesz zmniejszyć rozmiar pliku binarnego poprzez wyłączenie niepotrzebnych ról lub wziąć udział w rozwoju jądra, możesz bezpośrednio sklonować repozytorium open source `anydb` i zbudować oprogramowanie (wcześniej zainstaluj zestaw narzędzi Rust oraz [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Pobierz izolowaną wersję workerd o ustalonej wersji (potrzebną do analizy zależności środowiska roboczego aplikacji)
./sync.js

# Zbuduj serwer (anydbd) oraz narzędzie wiersza poleceń (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Domyślne budowanie obejmuje PostgreSQL, S3, obiektowy magazyn danych, rozproszony silnik klucz-wartość, konsensus, zadania okresowe, rozwiązywanie nazw domenowych oraz funkcjonalność poczty elektronicznej; nie ma potrzeby instalowania Bazel. Jeśli chcesz również dołączyć bezserwerowe środowisko uruchomieniowe funkcji (`workerd`), zainstaluj Bazel, a następnie włącz funkcjonalność `worker_workerd`.

Przykłady niezależnych budowań z różnymi kombinacjami ról:

```sh
# Zbuduj tylko podstawę pamięci (obiekty, para klucz-wartość, konsensus i zagęszczanie)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Zbuduj tylko PostgreSQL i bramę S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Jeśli chcesz wziąć udział w rozwoju i uruchomić zestaw testów, wykonaj `./init.sh`, aby zainstalować współdzielone skrypty deweloperskie, a następnie uruchom `./test.sh`; przed budowaniem możesz również użyć `./sync.js --dry-run` do wstępnej weryfikacji katalogu środowiska roboczego. Więcej informacji na temat walidacji środowiska roboczego, testowania poszczególnych modułów oraz budowania w trybie offline znajdziesz w dokumencie [Budowanie i testowanie w jednym repozytorium](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Powiązane repozytoria i materiały do dalszej lektury

- [Oficjalne obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): prekompilowane obrazy dla architektur Linux AMD64 i ARM64.
- [Orkiestracja kontenerów i środowisko deweloperskie jednym kliknięciem](https://github.com/anydb-run/docker): orkiestracja środowisk deweloperskich na jednym hostie i z dwoma bazami danych, porównawcze środowisko z natywnym PostgreSQL oraz konsola webowa.
- [Zestaw testów kompatybilności](https://atomgit.com/anydb/compat): weryfikacja kompatybilności od końca do końca z użyciem rzeczywistych sterowników i aplikacji open source.
- [Obszar roboczy do testów wydajności](https://atomgit.com/anydb/bench): testy porównawcze oparte na mieszanych obciążeniach YCSB, TPC-H i pamięci obiektowej.
