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

  W obliczu nieskończenie wielu mikrobaz tworzonych w dowolnym momencie i długo pozostających w uśpieniu – ani budżet sprzętowy, ani koszty operacyjne nie wytrzymują tego obciążenia.

- Wysoka złożoność operacyjna:

  W miarę nieustannego spadania kosztów rozwoju „zbuduj stronę jednym zdaniem" staje się normą.

  Konfigurowanie środowisk i kluczy dla agentów staje się nowym kosztem operacyjnym.

  Bazy danych, przechowywanie obiektów, domeny, certyfikaty, poczta, zadania okresowe i tak dalej.

  Wiele usług działa osobno, co znacząco podnosi koszty utrzymania.

- Ograniczona skalowalność:

  Rozwiązania takie jak [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) opierają się na SQLite i przechowywaniu obiektów – choć start jest lekki, pojemność pojedynczej bazy jest ograniczona do 10 GB, a zapisy ogranicza sekwencyjność pojedynczego punktu.

  Gdyby jakaś przypadkowo stworzona aplikacja doświadczyła gwałtownego wzrostu ruchu i danych, szybko natrafiłaby na architektoniczny limit pojemności i przepustowości.

Nowa era wymaga nowej architektury.

AnyDB powstał właśnie z myślą o tym – zbudowany od zera w języku Rust.

## Architektura techniczna

AnyDB = przechowywanie obiektów + baza danych + runtime funkcji bezserwerowych + zadania okresowe + serwer poczty + automatyczne wydawanie certyfikatów + rozwiązywanie nazw domen + …

### Warstwa przechowywania obiektów

Warstwa przechowywania obiektów stanowi trwały fundament całego systemu. Projektowana w architekturze peer-to-peer, buduje konsensus bez zależności od zewnętrznych usług, przechowuje dane kodowaniem odporności na uszkodzenia i przezroczystym skompresowaniem warstwowym oraz obsługuje rozszerzanie online bez przerywania.

#### Zgodność z protokołem S3

- Standardowe interfejsy działają od razu po instalacji:

  Natywna zgodność z protokołem S3; obsługa uwierzytelniania podpisowego, przesyłania w częściach, kontrolowania wersji, szyfrowania po stronie serwera, polityk dostępu, konfiguracji przekroczenia domen oraz automatycznego usuwania po upływie cyklu życia.

  Istniejące klienty i narzędzia S3 w dowolnym języku mogą łączyć się bezpośrednio, bez modyfikacji.

- Jednolita optymalizacja obiektów małych i dużych:

  Małe obiekty są automatycznie pakowane i łączone przed zapisem, zapobiegając przepełnieniu indeksu przez masę małych plików; duże obiekty obsługuje się w trybie strumieniowym, bez buforowania całego pliku w pamięci.

  Metadane bucketów i obiektów współdzielą rozproszoną warstwę kluczo-wartości; faktyczne bloki danych są zapisywane bezpośrednio w warstwie przechowywania obiektów.

#### Kodowanie odporności na uszkodzenia

- Elastyczna konfiguracja w zależności od rozmiaru klastra:

  Kodowanie odporności na uszkodzenia dzieli dane na `K` bloków danych, a następnie oblicza `M` bloków kontrolnych – łącznie `K+M` fragmentów rozproszonych po różnych węzłach lub dyskach.

  Niezależnie od tego, czy uszkodzeniu uległy bloki danych, czy kontrolne – o ile jednocześnie nie zostanie uszkodzonych więcej niż `M` fragmentów – z dowolnych pozostałych `K` fragmentów można w pełni odtworzyć oryginalne dane.

  Na przykład `2+1` daje 3 fragmenty – uszkodziwszy dowolny 1, z pozostałych 2 można odbudować dane; `4+2` daje 6 fragmentów – nawet jednoczesne uszkodzenie dowolnych 2 pozwala na pełną odbudowę.

  W trybie pojedynczego węzła domyślny zapis bezpośredni (`1+0`), zero dodatkowej redundancji.

  Im więcej węzłów w klastrze, tym efektywniej bloki kontrolne są rozkładane na bloki danych, a koszt jednostkowy efektywnego przechowywania jest niższy.

  Mały klaster 3 węzłów może użyć `2+1` – wymaga tylko 1,5-krotności przestrzeni, oszczędzając 50% dysków w porównaniu z potrójną kopią zapasową; od 6 dysków można skonfigurować `4+2`, który przy tej samej 1,5-krotności przestrzeni toleruje jednoczesną awarię dwóch dysków; duży klaster od 10 dysków może użyć `8+2` lub `16+4` – wymaga tylko 1,25-krotności przestrzeni, oszczędzając ponad 58% dysków w porównaniu z potrójną kopią zapasową.

- Pomijanie wolnych dysków i odczyt równoległy:

  System na bieżąco śledzi stan zdrowia każdego dysku i automatycznie pomija wolne lub wadliwe.

  Podczas odczytu dane są pobierane równolegle z wielu dysków – gdy uzbiera się `K` fragmentów, dane są natychmiast rekonstruowane, bez opóźnień powodowanych przez pojedynczy wolny dysk.

- Samonaprawa w tle i automatyczne ustępowanie:

  W tle system okresowo skanuje i naprawia uszkodzone lub brakujące fragmenty danych.

  Gdy wykryje się intensywne odczyty lub zapisy, zadania samonaprawy automatycznie zwalniają i ustępują, nie zabierając pasma przepływowego od ruchu biznesowego.

#### Przezroczyste skompresowanie warstwowe

- Kompresja według temperatury danych (gorące/zimne):

  W warstwie bazowej zintegrowano czyste Rustowe implementacje `mzstd` (Zstandard) i LZ4.

  Dane gorące używają ultra-szybkiej kompresji w celu zachowania niskiego opóźnienia; dane ciepłe i zimne stosują `mzstd` o wysokim współczynniku skompresowania z obsługą współdzielonego słownika; dla typowych danych takich jak rekordy baz danych, JSON, dzienniki i teksty – często oszczędza się dodatkowe 50–75% przestrzeni.

- Automatyczne pomijanie danych nieskompresowalnych:

  System automatycznie rozpoznaje skompresowane formaty (JPEG, PNG, WebP, MP4, GZIP itp.) oraz zaszyfrowane dane o wysokiej entropii – jeśli nie da się ich skompresować, zapisuje je niezmienione na dysk, nie marnując mocy CPU; gdy korzyść z kompresji jest minimalna, również automatycznie zapisuje dane oryginalne.

- Skumulowane obniżenie kosztów:

  Kodowanie odporności na uszkodzenia w połączeniu z przezroczystym skompresowaniem – w porównaniu z tradycyjnym, nieskompresowanym rozwiązaniem z potrójną kopią zapasową – typowe dane tekstowe i strukturalne zajmują zwykle od jednej czwartej do jednej ósmej oryginalnej przestrzeni dyskowej.

#### Rozszerzanie online i eleganckie wycofywanie

- Podniesienie klasy nowego pula online (np. z `2+1` do `8+2`):

  Zapis `K+M` istniejących pul przechowywania jest zablokowany na dysku – rozszerzanie nie wymaga wyzerowania starych dysków i ponownego obliczenia danych.

  Po powiększeniu klastra wystarczy przydzielić nowe maszyny do nowego pula w szerszej, bardziej oszczędnej proporcji (np. `8+2`). System weryfikuje, że wszystkie nowe węzły są online, liczba dysków się zgadza, a adresy się nie zderzają, po czym włącza nową pulę atomowo – bez żadnego przestoju.

  Każdy węzeł w tle stale nasłuchuje zmian topologii klastra – przy dodaniu lub usunięciu węzła bądź zmianie adresu połączenia są automatycznie odświeżane „na żywo", bez konieczności ponownego uruchamiania usługi.

- Kierowanie nowych danych według wag:

  Wagę zapisów można niezależnie regulować dla każdego pula. Po uruchomieniu nowego pula zwiększenie jego wagi sprawia, że nowe dane automatycznie płyną do bardziej oszczędnego w przestrzeń pula, a stare pozostają w poprzednim i są czytane jak dotąd.

- Ograniczanie przepływu przy opróżnianiu i bezpieczne wycofywanie starych pul:

  Gdy trzeba wycofać stary `2+1` pula lub wycofać stare maszyny, ustaw wagę starego pula na 0, przechodząc w stan opróżniania.

  W tle ogranicza się przepływ podczas migracji starych danych do nowego pula – z obsługą wznowienia przerwanych transferów i weryfikacją treści; po przełączeniu indeksu stare dane są usuwane. Przy równoległych zapisach system automatycznie je omija; po opróżnieniu można bezpiecznie wycofać stary pula i odzyskać stare maszyny.

#### Protokół konsensusu i spójne kierowanie

- Konsensus świadecki QuePaxa:

  Na podstawie autorskiego [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) system zarządza członkami klastra, przypisaniem fragmentów do węzłów oraz przełączaniem głównego i zapasowego – bez zależności od osobnego klastra metadanych.

  Normalnie jedna runda sieciowa wystarczy do potwierdzenia zapisu; przy wahaniach sieci lub awarii węzła system automatycznie konwerguje do spójnego stanu, eliminując podział klastra (split-brain).

- Spójne kierowanie MementoHash:

  Na podstawie [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) fragmenty są równomiernie mapowane na węzły – bez konieczności utrzymywania ciężkiego pierścienia węzłów wirtualnych.

  Przy dodawaniu lub wycofywaniu węzłów migrowana jest wyłącznie dotknięta część danych, co zapobiega masowej migracji danych w całym klastrze przy rozszerzaniu.

#### Lokalny katalog i bezpośredni zapis na surowy dysk w Linux

Dla celów rozwojowych i lekkich wdrożeń – bezpośredni odczyt/zapis do lokalnego katalogu, gotowe do użycia od razu.

Klaster produkcyjny Linux może bezpośrednio przejąć surowe dyski twarde, omijając system plików i zmniejszając dodatkowe obciążenie.

### Warstwa relacyjnej bazy danych

Powyżej warstwy obiektowej pamięci masowej zbudowano rozproszoną relacyjną bazę danych z natywną kompatybilnością z PostgreSQL, łączącą lekkość pojedynczej instancji z możliwością skalowania horyzontalnego.

#### Kompatybilność z PostgreSQL

- Kompatybilność z protokołem i ekosystemem:

  Bezpośrednia kompatybilność z protokołem sieciowym PostgreSQL umożliwia płynne łączenie się za pomocą `psql` oraz istniejących sterowników w różnych językach, bez konieczności modyfikacji kodu aplikacji.

  Obsługuje pełne transakcje, optymalizację zapytań, modyfikacje schematu online oraz replikację logiczną; oprócz działania jako samodzielna baza główna, może również subskrybować istniejące strumienie replikacji logicznej PostgreSQL w celu tworzenia kopii zapasowych, obsługi odczytów rozproszonych lub płynnej migracji.

- Wbudowane wtyczki gotowe do użycia:

  Przepisaliśmy w Rust następujące popularne wtyczki PostgreSQL i zintegrowaliśmy je bezpośrednio z silnikiem. Nie ma potrzeby instalowania zewnętrznych bibliotek dynamicznych; wystarczy wykonać `CREATE EXTENSION`, aby je włączyć:

  - [pgvector](https://github.com/pgvector/pgvector): przechowywanie wektorów i wyszukiwanie podobieństw, wykorzystywane do pamięci agentów inteligentnych oraz wyszukiwania semantycznego.
  - [pg_cron](https://github.com/citusdata/pg_cron): wbudowane w bazę danych zadania cykliczne, które wykonują SQL w określonych odstępach czasu za pomocą standardowej składni Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): dopasowywanie nieprecyzyjne i wyszukiwanie podobieństw tekstowych oparte na trigramach.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): popularne funkcje kryptograficzne, takie jak haszowanie, szyfrowanie i generowanie skrótów haseł.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generowanie uniwersalnie unikalnych identyfikatorów UUID w różnych standardowych formatach.
  - [citext](https://www.postgresql.org/docs/current/citext.html): typ ciągu znaków ignorujący wielkość liter, często stosowany dla adresów e-mail i nazw użytkowników.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): usuwanie znaków diakrytycznych z wielu języków, co ułatwia ujednolicone wyszukiwanie.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): obliczanie odległości edycyjnej i podobieństwa fonetycznego między ciągami znaków.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): przechowywanie lekkich zbiorów par klucz-wartość w pojedynczej kolumnie.

  Ponadto silnik natywnie obsługuje wyszukiwanie pełnotekstowe w języku chińskim i innych językach, a także zapewnia warstwę kompatybilności dla rozszerzeń C, umożliwiając ładowanie zewnętrznych wtyczek PostgreSQL w zależności od potrzeb.

#### Silnik typu klucz-wartość zbudowany na pamięci obiektowej

- Rozproszony silnik zorientowany na pamięć obiektową (patrz [SlateDB](https://github.com/slatedb/slatedb)):

  Tradycyjne bazy danych zapisują tabele i indeksy jako zbiór lokalnych plików, co jest ograniczone pojemnością pojedynczej maszyny oraz liczbą otwartych deskryptorów plików.

  AnyDB, wzorując się na koncepcji [SlateDB](https://github.com/slatedb/slatedb), buduje rozproszony silnik LSM bezpośrednio na warstwie pamięci obiektowej: zapisy najpierw trafiają do dziennika zapisu wstępnego, a po zapisaniu danych na dysku tworzą niezmienne, uporządkowane pliki danych oraz listę wersji, które są przechowywane w pamięci obiektowej.

  W porównaniu z tradycyjnymi rozproszonymi bazami danych wykorzystującymi trzy repliki (gdzie dane są przechowywane w trzech kopiach, a każda z nich jest osobno scalana), bezpośrednie umieszczenie danych w pamięci obiektowej naturalnie zapewnia korzyści płynące z kodów korekcyjnych i transparentnej kompresji, zmniejszając zużycie miejsca na dysku o ponad połowę oraz eliminując nadmiarowe obciążenie związane z zapisem i przetwarzaniem wynikające ze scalania wielu replik.

  Scalanie plików danych w tle i odzyskiwanie pamięci są wykonywane tylko raz, a ich zadania można oddelegować do niezależnego procesu `anydb-compactd` uruchamianego na tańszych maszynach, co pozwala na asynchroniczne wykonanie bez przejmowania zasobów CPU i przepustowości dysku przez zapytania online.

- Integracja pamięci obiektowej z silnikiem bazy danych eliminuje koszty zdalnych wywołań:

  W popularnych na rynku rozwiązaniach typu „baza danych plus chmurowa pamięć obiektowa" każdy zapis dziennika lub pobieranie zimnych danych wymaga wywołania zewnętrznego usługi S3 przez HTTPS. Proces ten obejmuje rozwiązywanie nazw domenowych, negocjację szyfrowania, uwierzytelnianie podpisem oraz przekazywanie przez bramę, przez co pojedyncze żądanie zwykle zajmuje od 10 do 50 milisekund, a w przypadku długich ogonów często sięga 50–150 milisekund lub więcej. Częste operacje zapisu generują również znaczne koszty związane z liczbą wywołań API.

  AnyDB integruje pamięć obiektową i silnik bazy danych w ramach jednego systemu, całkowicie omijając zewnętrzną ścieżkę bramki S3:

  Na pojedynczej maszynie lub w węźle łączącym obliczenia i pamięć, silnik bazy danych wywołuje warstwę pamięci obiektowej w ramach tego samego procesu, eliminując koszty serializacji sieciowej i korzystając bezpośrednio z lokalnych operacji odczytu/zapisu NVMe. Czas pojedynczej transakcji w obie strony wynosi od 0,1 do 0,5 milisekundy.

  W klastrze wielowymiarowym, nawet podczas odczytu i zapisu między maszynami, węzły komunikują się bezpośrednio za pomocą lekkich, długotrwałych połączeń binarnych QUIC (w sieci wewnętrznej domyślnie przesyłane bez szyfrowania z weryfikacją CRC32C, a w sieci publicznej z opcjonalnym dwukierunkowym szyfrowaniem TLS i uwierzytelnianiem). Czas odpowiedzi w sieci lokalnej wynosi zazwyczaj od 0,5 do 2 milisekund.

  Zgodnie z przybliżonymi szacunkami, w porównaniu z architekturą opartą na zewnętrznej chmurowej pamięci obiektowej, AnyDB może zredukować opóźnienie na dwóch kluczowych ścieżkach — synchronizacji i zapisie dziennika transakcji oraz pobieraniu zimnych danych — od 10 do 50 razy (z kilkudziesięciu milisekund do poziomu poniżej milisekundy lub 1–2 milisekund), jednocześnie całkowicie eliminując opłaty za żądania do zewnętrznej pamięci obiektowej.

  W rzeczywistych testach wydajnościowych YCSB na maszynie z 8 rdzeniami mediana opóźnienia punktowego zapytania SQL wynosi około 0,13 milisekundy, a przy obciążeniu mieszającym odczyty i zapisy — około 0,86 milisekundy. Całkowita responsywność jest zbliżona do poziomu lokalnej bazy danych.

#### Dwupoziomowa pamięć podręczna hybrydowa i odczyt zimny na żądanie

- Dwupoziomowa pamięć podręczna hybrydowa łącząca pamięć RAM i lokalny dysk (patrz [foyer](https://github.com/foyer-rs/foyer)):

  Aby połączyć niski koszt i niemal nieograniczoną pojemność pamięci obiektowej z niskim opóźnieniem charakterystycznym dla lokalnych baz danych, silnik, wzorując się na [foyer](https://github.com/foyer-rs/foyer), zaimplementował dwupoziomową pamięć podręczną hybrydową bez bloków, przeznaczoną dla każdego rdzenia.

  Pierwszy poziom to pamięć podręczna `S3-FIFO` w pamięci RAM, a drugi — pamięć podręczna na lokalnym dysku NVMe. Filtr częstotliwości zapewnia, że na dysk trafiają jedynie bloki danych wielokrotnie dostępowane, co zapobiega wyczyszczeniu pamięci podręcznej przez sporadyczne skanowania dużych tabel.

  Jednoczesne żądania pobrania tego samego bloku danych są automatycznie łączone i deduplikowane, co zapobiega załamaniu pamięci podręcznej spowodowanemu utracie popularnych zasobów.

- Odczyt zimny na żądanie z dużą szczegółowością:

  W przypadku braku trafienia do pamięci podręcznej podczas zapytania zimnego nie ma potrzeby pobierania całego pliku danych.

  Zapytania punktowe pobierają dokładnie określony zakres danych w domyślnych blokach o rozmiarze 16 KB (można go dostosować w zakresie od 4 KB do 64 KB). Podczas pierwszego odczytu końcowej części zimnego pliku indeks i filtry są pobierane jednorazowo w bloku o rozmiarze 64 KB.

  Skan zakresu automatycznie łączy sąsiednie bloki w ciągłe odczyty o rozmiarze do 1 MB, równoważąc opóźnienie zimnego startu z przepustowością sekwencyjną.

#### Bezstanowe obliczenia i gwarancje trwałości

- Warstwa obliczeń jest bezstanowa — skalowanie w górę i w dół w dowolnym momencie, brak obciążenia przy awarii:

  Brama SQL odpowiedzialna za połączenia i wykonywanie zapytań jest w pełni bezstanowa — lokalnie nie przechowuje żadnych danych trwałych, a węzły można w dowolnym momencie dodawać lub usuwać w zależności od ruchu.

  Węzły obliczeniowe klucze-wartości obsługujące odczyt i zapis szardów również nie polegają na lokalnym dysku do przechowywania danych autorytatywnych: bufor zapisów w pamięci i dwuwarstwowa pamięć podręczna to jedynie warstwy przyspieszenia, które można w każdej chwili odrzucić — węzeł serwuje szard wyłącznie przez wyłączność opartą na najmie czasowym.

  Niezależnie od tego, czy węzeł obliczeniowy straci zasilanie, zostanie zabity czy bezpośrednio wycofany z eksploatacji, nie jest wymagane żadne ręczne ratowanie ani kopiowanie dysku lokalnego.

  Po wygaśnięciu najmu czasowego starego węzła (domyślnie 15 s, konfigurowalnie) lub po aktywnym przekazaniu przy wyłączaniu, inne węzły w klastrze automatycznie przejmują szard: najpierw atomowo zwiększają numer epoki na warstwie magazynu obiektowego, stawiając barierę bezpośrednio odrzucającą potencjalnie opóźnione zapisy pozostałe po starym węźle i zapobiegając rozdwójniemu mózgowi (split-brain); następnie odczytują najnowszy manifest z magazynu obiektowego i ponownie odtwarzają dziennik jeszcze nieprzepisany na dysk, co pozwala szybko przywrócić serwis.

- Gwarancje trwałości (zero utraty zatwierdzonych transakcji):

  Wszystkie zatwierdzenia transakcji w bazie relacyjnej — niezależnie od tego, czy dotyczą jednego szardu, czy wielu szardów — przechodzą wymuszoną ścieżką synchronicznego grupowego commitu: dzienniki pre-write z wielu równolegich transakcji są łączone w partie; system musi odczekać na trwałe zapisanie na warstwie obiektowego magazynu i otrzymanie potwierdzenia, zanim zwróci klientowi sukces commitu.

  W klastrze wielowęzłowym dzienniki są zapisywane z wykorzystaniem wielomaszynowej redundancji na niższej warstwie; o ile klient otrzymał sukces `COMMIT`, nawet jeśli węzeł obliczeniowy straci zasilanie w następnej milisekundzie, zatwierdzone dane w żaden sposób się nie utracą (zero utraty danych), a niezatwierdzone transakcje zostaną automatycznie wycofane po odzyskaniu awaryjnym.

  Nadleżący silnik klucze-wartości zachowuje również opcjonalny tryb asynchronicznego zapisu partiami na dysk, przeznaczony dla scenariuszy cache tolerujących bardzo krótkie okno utraty danych i dążących do maksymalnej przepustowości — dostępny na żądanie; standardowe transakcje SQL domyślnie gwarantują ścisły synchroniczny zapis na dysk.

#### Implementacja rozproszonych transakcji

- Brak centralnego źródła czasu i wielowariantowe snapshoty:

  AnyDB nie zależy od niezależnego centralnego serwera czasowego, co eliminuje jednopunktowy wąłszykiel i dodatkową wymianę wiadomości po uzyskanie znacznika czasu między węzłami.

  Każdy węzeł wykorzystuje hybrydowy zegar logiczny (HLC) do generowania globalnie monotonicznie rosnących znaczników czasu wersji; wszystkie dane są przechowywane wielowariantowo według klucza i znacznika czasu, odczyty bezpośrednio pobierają odpowiednią wersję snapshota, a operacje odczytu i zapisu nie blokują się wzajemnie.

- Lokalny bufor zapisu i lekkie punkty kontrolne:

  Zmiany dokonywane podczas wykonywania transakcji są najpierw buforowane w lokalnej warstwie nakładkowej; podłoże magazynowe nie zostaje zabrudzone przed zatwierdzeniem.

  Zagnieżdżone `SAVEPOINT` i częściowy rollback cofają wyłącznie klucze zmodyfikowane przez daną podtransakcję; koszt jest proporcjonalny do wolumenu zmian w podtransakcji, co czyni to mechanizmem odpowiednim dla złożonej logiki biznesowej i obsługi wyjątków.

- Szybka ścieżka o zerowej koordynacji dla pojedynczego szardu:

  Zdecydowana większość transakcji w jednej bazie lub na jednym szardzie nie wymaga uruchamiania złożonego commitu dwufazowego.

  W momencie commitu, jeśli wszystkie modyfikacje mieszczą się w jednym szardzie, silnik bezpośrednio wewnątrz szardu sekwencyjnie weryfikuje konflikty zapisów i warunki wstępne; jednorazowy synchroniczny grupowy commit zapisuje dziennik i atomowo staje się skuteczny — bez dodatkowych rekordów stanu transakcji i bez kosztu koordynacji międzywęzłowej.

- Dwufazowy commit między szardami na żądanie:

  Gdy jedna transakcja jednocześnie modyfikuje wiele szardów, automatycznie następuje eskalacja do commitu dwufazowego, w którym klucz główny stanowi jedyny atomowy punkt commitu:

  Faza 1 (przygotowanie): równoległe zapisanie na wszystkich uczestniczących szardach trwałych blokad intencji (z lokalizacją klucza głównego i czasem wygaśnięcia) oraz rekordów oczekujących, z synchronicznym zapisem na dysk; jeśli którykolwiek szard wykryje konflikt, natychmiast przerywa proces i czyści blokady intencji.

  Faza 2 (atomowy commit klucza głównego): zapisanie na szardzie, w którym znajduje się klucz główny, stanu zatwierdzonego oraz znacznika czasu commitu, z synchronicznym zapisem na dysk. Po udanym wykonaniu tego kroku cała rozproszona transakcja zostaje ogłoszona atomowo skuteczną; nawet gdy węzeł koordynujący w tym momencie ulegnie awarii, późniejsze zapytania napotykające pozostałe blokady intencji automatycznie odczytają status klucza głównego, dokończą commit lub wyczyszczą wygasłe blokady.

  Faza 3 (obowiązywanie na szardach podrzędnych): równoległe przekształcenie blokad intencji na pozostałych uczestniczących szardach w docelowe wersje danych i usunięcie rekordów blokad.

- Pełne poziomy izolacji i pesymistyczne blokiady wierszowe:

  Natywne wsparcie standardów PostgreSQL: `READ COMMITTED` (domyślny — każda instrukcja odczytuje najnowszy zatwierdzony snapshot), `REPEATABLE READ` (izolacja snapshota na poziomie transakcji) oraz rozproszony `SERIALIZABLE` (weryfikacja zbioru odczytów i epoki predykatów w momencie commitu, zapobiegająca write skew).

  Obsługiwane są jednocześnie pesymistyczne blokiady wierszowe `SELECT ... FOR UPDATE` oraz `FOR SHARE`; aktualizacje wysoko konkurencyjnych wierszy gorących są bezpośrednio kolejkowane z blokadą, eliminując jałowe pętle optymistycznych ponowień.

#### Nieskończona liczba baz i tabel

W natywnym PostgreSQL utworzenie każdej bazy lub tabeli wymaga założenia nowych katalogów, wielu plików fizycznych w systemie plików oraz skopiowania katalogów systemowych, co zużywa kilka MB dysku oraz znaczną ilość pamięci rezydowanej i uchwytów plików; utworzenie dziesięciu tysięcy takich obiektów przytłoczy węzeł.

W AnyDB każda organizacja, baza danych i tabela to jedynie lekki numerowany prefiks w zunifikowanej, uporządkowanej przestrzeni kluczy; wszystkie dane wierszy, indeksy i katalogi systemowe są przechowywane w zunifikowanym kodowaniu klucze-wartości.

Tworzenie baz i tabel nie generuje plików fizycznych, nie alokuje osobnych procesów ani stałych pul pamięci: nowa pusta organizacja lub pusta baza danych zwiększa zajętość dysku o ok. 1 KB metadanych; nowa pusta tabela dodaje jedynie kilkaset bajtów metadanych struktury tabeli.

Metadane i bloki danych w czasie pracy są ładowane na żądanie i automatycznie usuwane po bezczynności. Nawet gdy w klastrze leżą miliony baz i tabel utworzonych przez agentów i pozostających w długim uśpieniu, zużycie pamięci przy braku zapytań jest niemal zerowe; zapytania są obsługiwane natychmiast, a przy nagłym wzroście obciążenia ten sam podstawowy mechanizm szaradowania automatycznie skaluje się poziomo.

#### Długoterminowe plany

W kolejnych etapach na tej samej platformie rozszerzone zostanie wsparcie protokołów Valkey, MariaDB i Oracle.

Nie chodzi o proste upchnięcie wielu baz w jednym procesie; wynika to z warstwy dolnej zaprojektowanej na zasadzie odczepienia:

- Odczepienie protokołu od wykonania na warstwie magazynowej:

  Magazyn obiektowy, rozproszona transakcyjna warstwa klucze-wartości, indeksy, wyszukiwanie pełnotekstowe oraz uniwersalny planista i wykonawca zapytań SQL — całość jest w pełni odłączona od konkretnego protokołu drutowego bazy danych.

  Podłączenie nowego protokołu bazy danych wymaga jedynie zaimplementowania odpowiadającego protokołu sieciowego i adaptera dialektu składni; sprawdzony rdzeń magazynowy i wykonawczy jest bezpośrednio ponownie wykorzystywany.

- Zunifikowana izolacja wielodzierżawcza i przestrzeni kluczy:

  Słuchanie sieciowe, izolacja organizacyjna, weryfikacja uprawnień i pomiar użycia w czasie rzeczywistym są abstrahowane według typu silnika już na etapie projektowania; różne protokoły przechowują dane pod niezależnymi prefiksami przestrzeni kluczy, wzajemnie się nie przeszkadzając.

  Gdy w przyszłości włączone zostanie wiele protokołów baz danych, nadal wystarczy utrzymywać ten sam klast magazynowy i ten sam system operacyjny i utrzymania — bez konieczności osobnego wdrażania i backupu dla każdej bazy.

### Warstwa runtime funkcji serverless

Zintegrowano otwartoźródłowy silnik Cloudflare [workerd](https://github.com/cloudflare/workerd) jako runtime funkcji serverless, umożliwiający bezpośrednie uruchamianie kodu JavaScript i WebAssembly — agentom i deweloperom pozwala to wdrażać logikę biznesową tuż przy danych.

- Bezpośrednie połączenie w tym samym procesie z bazą, obiektowym magazynem i pocztą:

  Funkcje działają w ramach tej samej infrastruktury serwisowej co AnyDB; dzięki wbudowanym powiązaniom mają bezpośredni dostęp do baz danych własnej organizacji (w trybie tylko do odczytu lub odczytu i zapisu), kontenerów magazynu obiektowego oraz funkcji wysyłania e-maili.

  Kod biznesowy nie musi już składać zewnętrznych łańcuchów połączeń i kompletu kluczy API trzecich dostawców, a także eliminuje dodatkową latencję związaną z przechodzeniem przez zewnętrzne bramy sieciowe.

  Równolegle zapewnia się zarządzanie kluczami kryptograficznymi, standardowe zapytania `fetch` oraz kontrolę strategii sieciowych dla ruchu wychodzącego.

- Atomowe publikowanie i transakcyjne wyzwalanie zdarzeń:

  Pakiety kodu są atomowo publikowane i przełączane za pomocą manifestów wersji; podczas wdrożenia automatycznie synchronizowane są powiązane konfiguracje zadań okresowych.

  Wbudowany mechanizm wyzwalania zdarzeń oparty na transakcyjnej skrzynce nadawczej bazy danych: podczas zapisu danych biznesowych w tej samej transakcji rejestrowane jest zdarzenie wyzwalające, co gwarantuje ścisłą zgodność commitu danych z wywołaniem funkcji; nieudane dostarczenie jest automatycznie ponawiane z wykładniczym opóźnieniem.

- Izolacja wielodzierżawcza i bariery zasobów:

  Działa w odizolowanej piaskownicy V8, kontroluje liczbę równoległych instancji per rdzeń i narzuca limity pamięci na pojedynczą instancję (domyślnie 64 MB) oraz czasu wykonania pojedynczego żądania (domyślnie 30 s), aby zapobiec przeciążeniu węzła przez nieprawidłowe skrypty.

### Warstwa zadań okresowych

Ujednolicona warstwa harmonogramu zbudowana na rozproszonym podkładzie klucz-wartość; jeden silnik obsługuje zarówno cykliczne zadania bazodanowe, jak i okresowe wybudzanie funkcji bezserwerowych, eliminując potrzebę oddzielnego wdrożenia zewnętrznego systemu harmonogramu.

- Kompatybilność z `pg_cron` i harmonogramem między usługami:

  Baza danych oferuje natywną kompatybilność z `pg_cron` 1.6, umożliwiając zarządzanie zadaniami cyklicznymi i jednorazowymi za pomocą standardowego SQL oraz przeglądanie historii ich wykonania.

  Ten sam silnik harmonogramu może również planowo wywoływać funkcje bezserwerowe lub strumienie zdarzeń, co nadaje się do okresowego czyszczenia danych, regularnego generowania raportów zbiorczych oraz harmonogramowanego wybudzania agentów.

- Rozproszona ochrona przed ponownym uruchomieniem i samonaprawa po awarii:

  Stan harmonogramu jest utrwalany w rozproszonych fragmentach bazy klucz-wartość, a wykonanie przypisywane jest za pomocą mechanizmu barier epok fragmentów i dzierżaw zadań (domyślnie 30 s).

  Każde zadanie, którego termin upłynął, jest w tym samym momencie przypisywane tylko raz przez uprawniony węzeł główny; jeśli węzeł wykonujący ulegnie awarii, po wygaśnięciu dzierżawy inne węzły automatycznie przejmą zadanie, co zapobiega zarówno pominięciu, jak i wielokrotnemu wykonaniu.

- Wybudzanie sterowane zdarzeniami i kontrola współbieżności:

  Pętla harmonogramu precyzyjnie uśpia i wybudza zadania zgodnie z najwcześniejszym terminem; natychmiast reaguje na dodanie nowego zadania lub zmianę fragmentu, unikając zużywania procesora na częste, bezowocne odpytywanie. Jednocześnie ogranicza maksymalną współbieżność na pojedynczej maszynie, aby zapobiec przeciążeniu systemów docelowych przez skoncentrowane wywołania.

### Poczta elektroniczna, certyfikaty i rozwiązywanie nazw domenowych

Z myślą o scenariuszu „uruchomienia pełnej witryny jednym poleceniem", funkcje te można włączać w miarę potrzeb, aby uzupełnić typową infrastrukturę sieciową i komunikacyjną backendu witryny, korzystając ze wspólnego magazynu danych i systemu uprawnień wielozasobowych:

- Usługa poczty elektronicznej: włączenie w razie potrzeby możliwości odbierania i wysyłania wiadomości, w tym integracji z funkcjami bezserwerowymi do przetwarzania poczty.
- Automatyczne ubieganie się o certyfikaty: scentralizowane weryfikowanie, przechowywanie i wydawanie certyfikatów TLS dla domen, co upraszcza obsługę HTTPS dla wielu domen.
- Autorytatywne rozwiązywanie nazw domenowych: wbudowana autorytatywna usługa rozwiązywania nazw domenowych UDP/TCP, która wraz z bazą danych i magazynem obiektów umożliwia kompleksowe hostowanie witryn.

### Warstwa zarządzania wielozasobowością

Ujednolicony mechanizm wielozasobowości przenika wszystkie protokoły, umożliwiając bezpieczne współdzielenie tego samego klastra przez ogromną liczbę organizacji.

- Lekka izolacja:

  Izolacja przestrzeni danych i uprawnień na poziomie organizacji oraz bazy danych; nieaktywne organizacje prawie nie zajmują stałych wątków ani pamięci.

- Czasy oczekiwania i limity:

  Obsługa czteropoziomowych limitów czasu oczekiwania dla organizacji, bazy danych, ról i sesji, z ujednoliconymi ograniczeniami limitów zasobów dla PostgreSQL i S3.

- Pomiar w czasie rzeczywistym:

  Ciągłe gromadzenie statystyk zużycia zasobów obliczeniowych, odczytu, zapisu i pamięci masowej na poziomie organizacji, co ułatwia bezpośrednie powiązanie z rozliczeniami i alokacją kosztów.

### Jak poszczególne warstwy są zintegrowane

Podział na warstwy nie oznacza wielokrotnego przekazywania danych między mikroserwisami. AnyDB integruje wszystkie funkcje w jedną całość za pomocą dwóch mechanizmów.

- Bezpośrednie połączenia w obrębie tego samego procesu i transparentne przełączanie między węzłami:

  W wdrożeniu na jednej maszynie poszczególne warstwy wywołują się bezpośrednio w tym samym procesie, bez narzutu związanego z serializacją sieciową.

  Po rozdzieleniu na wiele maszyn ten sam interfejs automatycznie przełącza się na wywołania sieciowe QUIC między węzłami (w sieci wewnętrznej domyślnie bez szyfrowania + z kontrolą CRC32C w celu zmniejszenia narzutu; w sieci publicznej włączane jest dwukierunkowe szyfrowanie i uwierzytelnianie TLS), a logika wyższego poziomu pozostaje niezmieniona.

- Cięcie w miarę potrzeb i orkiestracja ról za pomocą katalogów:

  Serwer obsługuje cięcie modułów w czasie kompilacji w miarę potrzeb; w czasie uruchomienia wystarczy umieścić w katalogu konfiguracyjnym odpowiedni plik `.nt`, aby określić rolę danej maszyny.

  Ten sam obraz może zostać użyty zarówno do uruchomienia wszechstronnego pojedynczego węzła, jak i do podziału na czysty węzeł magazynowy, węzeł świadka konsensusu, węzeł fuzji w tle lub bezstanową bramkę protokołu.

## Zalety architektury

### Mikro-bazy o wysokiej gęstości i niezwykle niski koszt bezczynności

- Niezwykle niski poziom szumów na pojedynczym rdzeniu:

  Podstawowy mechanizm opiera się na autorskim, jednowątkowym środowisku uruchomieniowym na rdzeń [hio](https://atomgit.com/anydb/hio); stałe zużycie pamięci na pojedynczym rdzeniu jest niższe niż 64 KB, a harmonogramowanie wewnątrz rdzenia odbywa się bez blokad.

  W porównaniu przeprowadzonym na 11 rzeczywistych maszynach o różnych platformach i w 103 scenariuszach benchmarkowych osiągnięto średnie przyspieszenie ×1,4 w stosunku do popularnych asynchronicznych środowisk uruchomieniowych w Rust.

- Olbrzymia liczba bezczynnych połączeń prawie nie zajmuje pamięci:

  W testach na systemie Linux 20 000 bezczynnych połączeń TCP zajęło zaledwie 311,2 KiB pamięci heap, co daje 15 bajtów na każde połączenie (patrz [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Długo bezczynne sesje są automatycznie osuszane i uśpiane, a zwolniona pamięć fizyczna jest zwracana systemowi operacyjnemu.

- Brak stałych procesów dla bezczynnych mikro-baz:

  Organizacje i bazy danych są lekko izolowane w ramach wspólnej przestrzeni kluczy; dla bezczynnych baz nie przydzielane są niezależne procesy ani stałe puli pamięci, dzięki czemu pojedyncza maszyna może obsługiwać ogromną liczbę uśpionych baz.

### Znaczący spadek kosztów magazynowania

- Kody korekcyjne w połączeniu z transparentną kompresją:

  Kody korekcyjne już same w sobie pozwalają zaoszczędzić od 50% do ponad 58% miejsca na dysku w porównaniu z tradycyjnymi trzema replikami; po dodaniu warstwowej, transparentnej kompresji `mzstd` i LZ4 rzeczywiste zużycie dysku dla danych strukturalnych i tekstowych może spaść do jednej czwartej lub nawet jednej ósmej wartości tradycyjnych, nieskompresowanych trzech replik.

- Brak rachunków za zewnętrzne magazyny obiektów:

  Dane są przechowywane bezpośrednio na własnych dyskach, co eliminuje opłaty za żądania i transfer danych wychodzących związane z zakupem zewnętrznego chmurowego magazynu obiektów.

### Przełamanie limitów pojedynczej bazy i płynne skalowanie horyzontalne

- Bardzo lekki start, brak migracji bazy przy gwałtownym wzroście obciążenia:

  W odróżnieniu od rozwiązań opartych na pojedynczej bazie, ograniczonej do 10 GB i z pojedynczym punktem zapisu, AnyDB od podstaw wykorzystuje rozproszony magazyn fragmentów.

  Mikro-bazy tworzone na bieżąco automatycznie rozszerzają się na kolejne fragmenty i węzły w przypadku gwałtownego wzrostu ruchu, bez konieczności przerywania pracy w celu podziału czy migracji między różnymi silnikami.

- Oddzielenie fuzji w tle od zapytań online:

  Fuzja i odzyskiwanie danych intensywnie obciążających dysk mogą być przeniesione na oddzielne, tanie maszyny, co zapewnia stabilne opóźnienia zapytań nawet przy dużej współbieżności.

### Jedna podstawa obejmuje cały stos, obniżając koszty operacyjne

- Koniec z łączeniem wielu zewnętrznych usług:

  Jeden obraz łączy w sobie bazę danych (w tym wyszukiwanie wektorowe i pełnotekstowe), magazyn obiektów S3 oraz włączane w razie potrzeby usługi rozwiązywania nazw domenowych, automatycznego ubiegania się o certyfikaty, poczty elektronicznej, zadań okresowych i środowiska uruchomieniowego funkcji bezserwerowych.

  Nie ma już potrzeby wielokrotnego konfigurowania kluczy uwierzytelniających między kilkunastoma zewnętrznymi usługami chmurowymi; dla pojedynczej organizacji można scentralizować autoryzację, limity i odzyskiwanie zasobów jednym kliknięciem.

- Natywne zabezpieczenia i rozliczanie według zużycia:

  Czteropoziomowa kontrola czasu oczekiwania, limity zasobów i pomiar zużycia w czasie rzeczywistym obejmują wszystkie protokoły, co pozwala zarówno powstrzymać niekontrolowane zadania, jak i łatwo rozliczać się na podstawie rzeczywistego zużycia.

## Samouczek rozwoju na pojedynczej maszynie

Oficjalny obraz jest dostępny na [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), w wersjach dla architektur Linux AMD64 i ARM64, zbudowany na bazie nieuprzywilejowanego obrazu `distroless`.

Obraz zawiera serwer `anydbd`, klienta `anydb` oraz domyślną konfigurację pojedynczego węzła; po uruchomieniu automatycznie włącza magazyn obiektów, PostgreSQL, bramkę S3 oraz interfejsy do zarządzania i monitorowania.

### Uruchomienie jednym poleceniem

Pobierz obraz i uruchom instancję pojedynczego węzła z trwałym wolumenem, zastępując hasło własnym:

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

Domyślnie udostępniane są następujące porty lokalne:

- `127.0.0.1:5432`: punkt wejściowy protokołu PostgreSQL; domyślne nazwa użytkownika i nazwa bazy danych to `anydb`.
- `127.0.0.1:9000`: punkt wejściowy magazynu obiektów S3; domyślnie włączona jest weryfikacja podpisu SigV4.
- `127.0.0.1:9187`: punkt wejściowy do zarządzania operacyjnego, udostępniający końcowe punkty `/livez` do sprawdzania aktywności, `/healthz` do sprawdzania gotowości oraz `/metrics` do metryk monitoringu.

Jeśli chcesz zamontować dane bezpośrednio w katalogu na maszynie hosta, zaleca się przekazanie tego samego `--user`, co bieżący użytkownik, aby uniknąć braku uprawnień do zapisu w kontenerze nieuprzywilejowanym (domyślnie UID `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Sprawdzanie stanu zdrowia węzła

Potwierdź gotowość węzła i sprawdź wyjście metryk:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Można również bezpośrednio uruchomić wbudowane w obraz polecenie diagnostyczne, aby sprawdzić stos protokołu PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Połącz się z bazą danych i zweryfikuj trwałość danych

Obraz zawiera wbudowanego klienta `anydb`, dzięki czemu nawet bez zainstalowanego na hoście `psql` można bezpośrednio tworzyć tabele i wykonywać zapytania:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Jeśli na lokalnej maszynie zainstalowano `psql` lub sterownik PostgreSQL dla dowolnego języka, należy połączyć się w standardowy sposób:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Uruchom ponownie kontener i potwierdź, że dane zostały zapisane w przechowywaniu segmentów obiektów na niższym poziomie:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Wypróbuj zarządzanie wieloma organizacjami oraz bramę S3

Utwórz organizację za pomocą wbudowanego klienta i wyświetl listę organizacji:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Sprawdź port bramy S3 na tym samym węźle. Anonimowy dostęp do ścieżki głównej zwróci zgodnie ze specyfikacją S3 błąd `403 AccessDenied`, co oznacza, że mechanizm uwierzytelniania działa poprawnie:

```sh
curl -i http://127.0.0.1:9000/
```

Po wygenerowaniu kluczy dostępu dla organizacji dowolny SDK lub narzędzie wiersza poleceń zgodne z S3 można skierować do `http://127.0.0.1:9000`, aby odczytywać i zapisywać obiekty w ramach tej samej instancji.

### Utwórz lokalne środowisko programistyczne za pomocą Compose

Do długotrwałej lokalnej pracy deweloperskiej zaleca się użycie pliku `compose.yaml` do zarządzania hasłami, wolumenami danych i sprawdzaniem stanu:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Uruchom kontenery i poczekaj, aż sprawdzenie stanu przejdzie pomyślnie:

```sh
docker compose up -d --wait
docker compose ps
```

Jeśli potrzebujesz jednoklikowej konfiguracji z bezhasłową konsolą webową (np. pgAdmin 4, DbGate) lub natywnym środowiskiem porównawczym PostgreSQL, możesz bezpośrednio skorzystać z osobnego [repozytorium wdrożeń kontenerowych](https://github.com/anydb-run/docker) (obraz krajowy: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Poradnik wdrożenia klastra

Przejście z pojedynczej instancji na klaster nie wymaga zmiany obrazu ani wprowadzania zewnętrznych komponentów koordynujących.

Wystarczy przygotować dla każdego hosta katalog konfiguracyjny [NestedText](https://nestedtext.org/) i zamontować go w `/etc/anydb`, aby uruchomić trójwęzłowy klaster o wysokiej dostępności lub dalej podzielić go na architekturę z oddzielonymi warstwami obliczeniową i pamięciową.

### Planowanie portów i sieci

Oprócz portów udostępnianych na zewnątrz (`5432`, `9000`, `9187`), komunikacja QUIC między węzłami zajmuje trzy kolejne porty UDP, począwszy od `peer_listen` (domyślnie od `9200` do `9202`).

Przed wdrożeniem należy zezwolić na przepływ ruchu przez te porty UDP w zaporze sieci wewnętrznej klastra.

### Scenariusz 1: Symetryczny klaster o wysokiej dostępności z trzema węzłami

Załóżmy, że trzy hosty sieci wewnętrznej to odpowiednio `10.0.0.1` (węzeł 1), `10.0.0.2` (węzeł 2) i `10.0.0.3` (węzeł 3). Razem tworzą pulę obiektów z trzema replikami, mechanizmem konsensusu z udziałem świadków oraz kodem korekcyjnym `2+1`, co pozwala tolerować awarię jednego węzła bez utraty danych i przerw w działaniu usług.

Na węźle 1 utwórz katalog konfiguracyjny `./conf` i zapisz w nim następujące cztery pliki:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Na węzłach 2 i 3 użyj tego samego katalogu, zmieniając jedynie wartości `node_id` i `peer_listen` w pliku `node.nt` odpowiednio na `2` / `10.0.0.2:9200` oraz `3` / `10.0.0.3:9200`.

Na każdym z trzech hostów zamontuj lokalne katalogi konfiguracyjne i danych, a następnie uruchom kontenery w trybie sieciowym hosta:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Po uruchomieniu wszystkich trzech węzłów zweryfikuj ich gotowość oraz członków konsensusu z udziałem świadków:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

W tym momencie dane zapisane do dowolnego portu `5432` lub `9000` na którekolwiek z węzłów zostaną automatycznie zrównane między węzłami za pośrednictwem routingu fragmentów i warstwy obiektów. Strona biznesowa może podłączyć do front-endu standardowy równoważnik obciążenia warstwy 4, aby zapewnić jednolity punkt dostępu na zewnątrz.

### Scenariusz 2: Podział na klaster z oddzielonymi warstwami pamięci i obliczeń zgodnie z rolami

Gdy przepustowość usług nadal rośnie, można oddzielnie wdrożyć warstwę pamięci ze stanem oraz bezstanowe punkty dostępu obliczeniowego, umożliwiając niezależne skalowanie każdej z nich.

- Niezależna bezstanowa brama protokołu (np. węzeł 4 `10.0.0.4`):

  W pliku `node.nt` wyłącz lokalne przechowywanie danych i konsensus, pozostawiając jedynie listę tras do klastra backendowego, a w katalogu konfiguracyjnym umieść wyłącznie plik `pg.nt` lub `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Niezależny węzeł asynchronicznego zagęszczania:

  Na tańszej maszynie skonfiguruj plik `compact.nt` i uruchom `anydbd --roles compact` lub osobny proces strażniczy `anydb-compactd`.

  Przenieś operacje łączenia LSM i odśmiecania danych z węzłów obsługujących zapytania online.

- Wzmacnianie komunikacji między centrami danych za pomocą dwukierunkowego TLS:

  W przypadku komunikacji między węzłami przez sieć publiczną w sekcji `tls` pliku `node.nt` należy skonfigurować pełne ścieżki `peer_ca_cert`, `peer_cert` i `peer_key`, aby włączyć dwukierunkowe uwierzytelnianie oraz szyfrowanie komunikacji QUIC między węzłami.

- Bezpośredni zapis do surowego urządzenia NVMe w systemie Linux:

  Węzły pamięci produkcyjnej mogą określić ścieżki do surowych urządzeń blokowych w sekcji `nvme_li` pliku `obj.nt`.

  Podczas pierwszej inicjalizacji pustego surowego dysku należy jawnie zatwierdzić tożsamość urządzenia za pomocą opcji `--roles obj --init-raw-cluster <32-cyfrowy identyfikator klastra w systemie szesnastkowym> --init-raw-device <numer_główny:numer_poboczny:rozmiar_w_bajtach>`, aby uniknąć przypadkowego zapisu na dysku systemowym.

### Szybki przegląd opcji konfiguracyjnych

Wyjaśnienie najczęściej używanych pól w pliku `node.nt`:

- `node_id`: unikalny numer węzła w klastrze.
- `worker_core_cnt`: liczba rdzeni roboczych. System przypisuje do każdego rdzenia roboczego osobną pętlę zdarzeń, a dodatkowo rezerwuje rdzenie infrastrukturalne do obsługi odśmiecania w tle i strumieni zmian.
- `pin_cpu_li`: opcjonalna lista rdzeni CPU do przypisania (np. `1,2,3,4`), stosowana w środowiskach produkcyjnych w celu izolacji między rdzeniami.
- `keyspace_prefix`: logiczny prefiks współdzielonej przestrzeni kluczy przez wszystkie silniki.
- `data_dir`: ścieżka lokalnego dysku, na której zapisywane są segmenty obiektów i metadane katalogów.
- `admin_listen`: adres nasłuchu dla sprawdzania stanu, metryk monitorowania i interfejsu zarządzania.
- `peer_listen`: adres nasłuchu wewnętrznego kanału QUIC między węzłami.
- `consensus`: identyfikator klastra `cluster_id`, lista członków konsensusu `consensus_peer_li`, lista adresów zalążkowych `seed_li`, lista świadków `witness_li` oraz początkowa liczba fragmentów `shard_count`.
- `tls`: konfiguracja bezpieczeństwa transmisji dla klientów i komunikacji między węzłami, w tym tryb `mode` (`disabled`, `allow`, `require`), pliki `cert` i `key` oraz, w przypadku dwukierunkowego uwierzytelniania między węzłami, `peer_ca_cert`, `peer_cert` i `peer_key`.
- Opcjonalne pliki ról: w tym samym katalogu można w razie potrzeby dodawać lub usuwać pliki `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` i `mail.nt`.

## Budowanie z kodu źródłowego

Jeśli potrzebujesz zmniejszyć rozmiar pliku binarnego poprzez wybranie konkretnych ról lub chcesz przyczynić się do rozwoju jądra, możesz zainicjować i skompilować projekt w głównym katalogu repozytorium:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Przykłady niezależnych budowań z różnymi kombinacjami ról:

```sh
# Zbuduj tylko podstawę pamięci (obiekty, para klucz-wartość, konsensus i zagęszczanie)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Zbuduj tylko PostgreSQL i bramę S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Informacje o weryfikacji obszaru roboczego w jednym repozytorium, uruchamianiu testów według modułów i kompilacji w trybie offline: zobacz [Kompilacja i testowanie w jednym repozytorium](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Powiązane repozytoria i materiały do dalszej lektury

- [Oficjalne obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): prekompilowane obrazy dla architektur Linux AMD64 i ARM64.
- [Orkiestracja kontenerów i środowisko deweloperskie jednym kliknięciem](https://github.com/anydb-run/docker): orkiestracja środowisk deweloperskich na jednym hostie i z dwoma bazami danych, porównawcze środowisko z natywnym PostgreSQL oraz konsola webowa.
- [Zestaw testów kompatybilności](https://atomgit.com/anydb/compat): weryfikacja kompatybilności od końca do końca z użyciem rzeczywistych sterowników i aplikacji open source.
- [Obszar roboczy do testów wydajności](https://atomgit.com/anydb/bench): testy porównawcze oparte na mieszanych obciążeniach YCSB, TPC-H i pamięci obiektowej.
