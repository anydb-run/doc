# Warstwa relacyjnej bazy danych

Powyżej warstwy obiektowej pamięci masowej zbudowano rozproszoną relacyjną bazę danych z natywną kompatybilnością z PostgreSQL, łączącą lekkość pojedynczej instancji z możliwością skalowania horyzontalnego.

## Kompatybilność z PostgreSQL

- Natywna kompatybilność protokołu i ekosystemu:

  Bezpośrednia kompatybilność z protokołem sieciowym PostgreSQL – można połączyć się za pomocą `psql` oraz istniejących sterowników w różnych językach, bez konieczności modyfikacji kodu aplikacji.

  Obsługuje pełne transakcje, optymalizację zapytań, online'owe modyfikacje schematu oraz replikację logiczną; oprócz działania jako samodzielna baza główna, może subskrybować istniejące strumienie replikacji logicznej PostgreSQL w celu tworzenia kopii zapasowych, obsługi odczytów rozproszonych lub płynnej migracji.

- Gotowe do użycia wbudowane rozszerzenia:

  Przepisaliśmy w Rust następujące popularne rozszerzenia PostgreSQL i zintegrowaliśmy je bezpośrednio z silnikiem – nie wymagają instalacji zewnętrznych bibliotek dynamicznych; wystarczy wykonać `CREATE EXTENSION`, aby je włączyć:

  - [pgvector](https://github.com/pgvector/pgvector): przechowywanie wektorów i wyszukiwanie podobieństw, wykorzystywane do pamięci agentów inteligentnych oraz wyszukiwania semantycznego.
  - [pg_cron](https://github.com/citusdata/pg_cron): wbudowane w bazę danych zadania cykliczne, wykonujące SQL w określonych odstępach czasu za pomocą standardowej składni Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): dopasowywanie nieprecyzyjne i wyszukiwanie podobieństw tekstowych oparte na trigramach.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): popularne funkcje kryptograficzne, takie jak haszowanie, szyfrowanie i generowanie skrótów kryptograficznych.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generowanie uniwersalnie unikalnych identyfikatorów UUID w wielu standardowych formatach.
  - [citext](https://www.postgresql.org/docs/current/citext.html): typ ciągu znaków ignorujący wielkość liter, często stosowany dla adresów e-mail i nazw użytkowników.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): usuwanie znaków diakrytycznych z tekstów w wielu językach, ułatwiające ujednolicone wyszukiwanie.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): obliczanie odległości edycyjnej i podobieństwa fonetycznego między ciągami znaków.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): przechowywanie lekkich zbiorów par klucz–wartość w pojedynczej kolumnie.

  Ponadto silnik natywnie obsługuje wyszukiwanie pełnotekstowe w języku chińskim i innych językach, a także zapewnia warstwę kompatybilności dla rozszerzeń C, umożliwiając ładowanie zewnętrznych rozszerzeń PostgreSQL w razie potrzeby.

## Silnik klucz–wartość zbudowany na pamięci obiektowej

- Rozproszony silnik zorientowany na pamięć obiektową (patrz [SlateDB](https://github.com/slatedb/slatedb)):

  Tradycyjne bazy danych zapisują tabele i indeksy bezpośrednio jako zbiór lokalnych plików, co ogranicza ich pojemność pojedynczej maszyny oraz liczbę otwartych deskryptorów plików.

  AnyDB, wzorując się na koncepcji [SlateDB](https://github.com/slatedb/slatedb), buduje rozproszony silnik LSM bezpośrednio na warstwie pamięci obiektowej: dane zapisywane są najpierw w dzienniku pisania uprzedniego, a po trwałym zapisie tworzą niezmienne, uporządkowane pliki danych wraz z wykazem wersji – wszystko to jest przechowywane w warstwie pamięci obiektowej.

  W porównaniu z tradycyjnymi rozproszonymi bazami danych opartymi na trzech replikach (gdzie dane są przechowywane w trzech kopiach, a każda z nich jest osobno i wielokrotnie scalana), bezpośrednie wykorzystanie pamięci obiektowej naturalnie zapewnia korzyści kodów korekcyjnych i transparentnej kompresji – zużycie miejsca na dysku spada o ponad połowę, a dodatkowo eliminowane jest marnotrawstwo zasobów zapisu i mocy obliczeniowej spowodowane powtarzalnym scalaniem wielu replik.

  Scalanie plików danych i odzyskiwanie pamięci w tle są wykonywane tylko raz, a ich obsługa może zostać delegowana do niezależnego procesu `anydb-compactd` uruchamianego na tańszych maszynach w trybie asynchronicznym, bez przejmowania zasobów CPU i przepustowości dysku przez zapytania online.

- Integracja pamięci obiektowej z silnikiem bazy danych eliminuje narzut związany z wywołaniami zdalnymi:

  Powszechnie stosowane w branży rozwiązania typu „baza danych plus chmurowa pamięć obiektowa" za każdym razem, gdy dziennik jest zapisywany na dysku lub dane zimne muszą zostać odzyskane, wymagają wywołania zewnętrznego serwisu S3 przez HTTPS – całego łańcucha obejmującego rozwiązywanie nazw domenowych, negocjację szyfrowania, uwierzytelnianie podpisem i przekazywanie przez bramę. Pojedyncze żądanie zwykle zajmuje od 10 do 50 ms, a w skrajnych przypadkach od 50 do ponad 150 ms; intensywny zapis generuje ponadto znaczące opłaty za wywołania interfejsu.

  AnyDB integruje pamięć obiektową i silnik bazy danych w ramach jednego systemu, całkowicie omijając ścieżkę przez zewnętrzną bramę S3:

  Na pojedynczej maszynie lub w węźle łączącym obliczenia z pamięcią silnik bazy danych wywołuje warstwę pamięci obiektowej w ramach tego samego procesu – bez żadnego narzutu serializacji sieciowej, korzystając bezpośrednio z lokalnych operacji odczytu/zapisu NVMe; czas pojedynczej podróży w obie strony wynosi od 0,1 do 0,5 ms.

  W klastrze wielu węzłów, nawet podczas odczytu i zapisu między maszynami, węzły komunikują się bezpośrednio za pomocą lekkich, długotrwałych połączeń binarnych QUIC (w sieci wewnętrznej dane są domyślnie przesyłane bez szyfrowania z weryfikacją CRC32C, a przy komunikacji przez internet publiczny w razie potrzeby włączane jest dwukierunkowe szyfrowanie i uwierzytelnianie TLS); czas podróży w obie strony w sieci lokalnej wynosi zazwyczaj od 0,5 do 2 ms.

  Szacunkowo, w porównaniu z architekturą wykorzystującą zewnętrzną chmurową pamięć obiektową, AnyDB zmniejsza opóźnienie na dwóch kluczowych ścieżkach – synchronicznym zapisie dziennika transakcyjnego i odzyskiwaniu danych zimnych podczas zapytań – o 10 do 50 razy (z kilkudziesięciu ms do poziomu submilisekundowego lub 1–2 ms), jednocześnie całkowicie eliminując opłaty za żądania do zewnętrznej pamięci obiektowej.

  W rzeczywistych testach wydajnościowych YCSB na maszynie z 8 rdzeniami mediana opóźnienia punktowego zapytania SQL w pełnym cyklu wynosi około 0,13 ms, a przy obciążeniu mieszającym odczyty i zapisy – około 0,86 ms; ogólna responsywność jest zbliżona do poziomu lokalnej bazy danych.

## Dwupoziomowa pamięć podręczna hybrydowa i odczyt zimnych danych na żądanie

- Dwupoziomowa pamięć podręczna hybrydowa łącząca pamięć RAM i lokalny dysk (patrz [foyer](https://github.com/foyer-rs/foyer)):

  Aby łączyć niski koszt i niemal nieograniczoną pojemność pamięci obiektowej z niskim opóźnieniem charakterystycznym dla lokalnych baz danych, silnik – wzorując się na [foyer](https://github.com/foyer-rs/foyer) – zaimplementował bezblokadową dwupoziomową pamięć podręczną hybrydową dla każdego rdzenia.

  Pierwszy poziom wykorzystuje pamięć podręczną `S3-FIFO` w pamięci RAM, drugi – pamięć podręczną na lokalnym dysku NVMe; filtr częstotliwości dostępu sprawia, że na dysku zapisywane są wyłącznie bloki danych często odwoływane, co zapobiega wyczyszczeniu ciepłej pamięci podręcznej przez sporadyczne skanowania dużych tabel.

  Równoległe żądania odzyskania tego samego bloku danych są automatycznie łączone i deduplikowane, co zapobiega załamaniu pamięci podręcznej spowodowanemu jednoczesną utratą wielu wpisów danych gorących.

- Dokładny odczyt zimnych danych na żądanie:

  Gdy zapytanie zimne nie trafi do pamięci podręcznej, nie ma potrzeby pobierania całego pliku danych.

  W przypadku zapytań punktowych dane są pobierane precyzyjnie w domyślnych blokach 16 KB (możliwa regulacja w zakresie 4–64 KB); przy pierwszym odczycie końcowej części zimnego pliku indeks i filtry są pobierane jednorazowo w bloku 64 KB.

  Skanowanie zakresowe automatycznie scala sąsiednie bloki w ciągłe fragmenty o maksymalnej wielkości 1 MB, co pozwala zrównoważyć opóźnienie startu zimnego z przepustowością odczytu sekwencyjnego.

## Obliczenia bezstanowe i gwarancje trwałości danych

- Warstwa obliczeniowa jest bezstanowa — skalowanie w górę i w dół w dowolnym momencie, awarie bez obciążenia:

  Brama SQL odpowiedzialna za połączenia i wykonywanie zapytań jest całkowicie bezstanowa, nie przechowuje lokalnie żadnych danych trwałych i pozwala w dowolnym momencie dodawać lub usuwać węzły w zależności od natężenia ruchu.

  Węzły obliczeniowe typu klucz–wartość obsługujące odczyt i zapis fragmentów również nie polegają na lokalnych dyskach w celu przechowywania danych autorytatywnych: bufor zapisu w pamięci oraz dwupoziomowa pamięć podręczna stanowią jedynie warstwy przyspieszające, które można w każdej chwili odrzucić; węzły zarządzają fragmentami wyłącznie za pomocą wyłączności opartej na wynajmie.

  W przypadku nieoczekiwanego odcięcia zasilania, przymusowego zakończenia lub bezpośredniego wyłączenia dowolnego węzła obliczeniowego nie jest wymagana żadna ręczna interwencja ani kopiowanie danych z lokalnego dysku.

  Po wygaśnięciu wynajmu starego węzła (domyślnie 15 sekund, konfigurowalne) lub jego dobrowolnym przekazaniu, pozostałe węzły w klastrze automatycznie przejmują fragmenty: najpierw atomowo inkrementują numer ery w warstwie magazynu obiektów, stawiając barierę i bezpośrednio odrzucając opóźnione zapisy, które mogły pozostać po starym węźle, aby zapobiec rozłamowi mózgu; następnie odczytują najnowszy spis z magazynu obiektów i odtwarzają logi niezapisane na dysk, co umożliwia szybkie przywrócenie usługi.

- Gwarancja trwałości (zerowa utrata zatwierdzonych transakcji):

  Wszystkie zatwierdzenia transakcji w bazie danych relacyjnej — niezależnie od tego, czy dotyczą jednego fragmentu, czy wielu — są zmuszane do przejścia przez ścieżkę synchronicznego zatwierdzania grupowego: logi przedzapisu wielu równoległych transakcji są łączone w partie i muszą zostać trwale zapisane w warstwie magazynu obiektów oraz potwierdzone, zanim klient otrzyma informację o powodzeniu zatwierdzenia.

  W klastrze wielowąłkowym logi są redundantnie zapisywane na dyskach wielu maszyn w warstwie niższej; o ile klient otrzyma pomyślne potwierdzenie `COMMIT`, zatwierdzone dane nigdy nie zostaną utracone (zerowa utrata danych), nawet jeśli węzeł obliczeniowy zostanie odłączony od zasilania w następnej milisekundzie; niezatwierdzone transakcje zostaną natomiast automatycznie wycofane po przywróceniu działania.

  Silnik klucz–wartość w warstwie niższej oferuje również opcjonalny tryb asynchronicznego grupowego zapisu na dysk, przeznaczony do scenariuszy typu pamięć podręczna, w których dopuszczalna jest utrata danych w bardzo krótkim oknie czasowym, a priorytetem jest maksymalna przepustowość; standardowe transakcje SQL domyślnie ściśle gwarantują synchroniczny zapis.

## Implementacja transakcji rozproszonych

- Bez centralnego dostarczania czasu i z migawkami wielowersyjnymi:

  AnyDB nie opiera się na niezależnym centralnym serwerze dostarczania czasu, co eliminuje wąskie gardło pojedynczego punktu centralnego oraz dodatkowe opóźnienia wynikające z pobierania znaczników czasu między węzłami.

  Każdy węzeł wykorzystuje hybrydowy zegar logiczny (HLC) do generowania globalnie monotonicznie rosnących znaczników czasu wersji; wszystkie dane są przechowywane w wielu wersjach, oznaczonych kluczem i znacznikiem czasu, a żądania odczytu bezpośrednio pobierają odpowiednią wersję migawki, dzięki czemu operacje odczytu i zapisu nie blokują się wzajemnie.

- Lokalny bufor zapisu i lekkie punkty zapisu:

  Zmiany wprowadzane podczas wykonywania transakcji są najpierw buforowane w lokalnej warstwie nakładkowej i nie modyfikują magazynu w warstwie niższej przed zatwierdzeniem.

  Zagnieżdżone `SAVEPOINT` i częściowe wycofywanie cofają jedynie klucze zmodyfikowane przez daną podtransakcję; koszty są proporcjonalne do zakresu zmian w podtransakcji, co jest odpowiednie dla złożonej logiki biznesowej i obsługi wyjątków.

- Szybka ścieżka bez koordynacji dla pojedynczego fragmentu:

  Zdecydowana większość transakcji obejmujących jedną bazę danych lub jeden fragment nie wymaga uruchamiania złożonego protokołu zatwierdzania dwufazowego.

  Jeśli podczas zatwierdzania wszystkie modyfikacje mieszczą się w tym samym fragmencie, silnik szeregowo weryfikuje konflikty zapisu i warunki wstępne w obrębie fragmentu, a atomowo wprowadza zmiany poprzez pojedyncze synchroniczne zapisanie logu w ramach zatwierdzania grupowego; nie ma potrzeby rejestrowania dodatkowego stanu transakcji ani ponoszenia kosztów koordynacji między węzłami.

- Zatwierdzanie dwufazowe na żądanie dla wielu fragmentów:

  Gdy transakcja jednocześnie modyfikuje wiele fragmentów, automatycznie przechodzi do zatwierdzania dwufazowego, w którym klucz główny pełni rolę pojedynczego punktu atomowego zatwierdzenia:

  Faza pierwsza (przygotowanie): równoległe zapisywanie trwałych blokad intencji (z lokalizacją klucza głównego i czasem wygaśnięcia) oraz oczekujących rekordów we wszystkich zaangażowanych fragmentach, z synchronicznym zapisem na dysk; jeśli jakikolwiek fragment wykryje konflikt, operacja jest natychmiast przerywana, a blokady intencji są usuwane.

  Faza druga (atomowe zatwierdzenie klucza głównego): zapisanie stanu zatwierdzenia oraz znacznika czasu zatwierdzenia w fragmencie zawierającym klucz główny, wraz z synchronicznym zapisem na dysk. Po pomyślnym wykonaniu tego kroku cała transakcja rozproszona zostaje atomowo uznana za skuteczną; nawet jeśli węzeł koordynujący ulegnie awarii, żądania, które później napotkają pozostałe blokady intencji, automatycznie sprawdzą stan klucza głównego, kontynuując zatwierdzenie lub usuwając wygasłe blokady.

  Faza trzecia (wprowadzenie zmian w fragmentach podrzędnych): równoległa konwersja blokad intencji w pozostałych zaangażowanych fragmentach na oficjalne wersje danych oraz czyszczenie rekordów blokad.

- Pełne poziomy izolacji i pesymistyczne blokady wierszy:

  Natywne wsparcie dla standardów PostgreSQL: `READ COMMITTED` (domyślnie, każde polecenie odczytuje najnowszą zatwierdzoną migawkę), `REPEATABLE READ` (izolacja na poziomie migawki transakcji) oraz rozproszonego `SERIALIZABLE` (weryfikacja zbioru odczytów i ery predykatów podczas zatwierdzania w celu zapobiegania skrzywieniom zapisu).

  Obsługiwane są również pesymistyczne blokady wierszy `SELECT ... FOR UPDATE` i `FOR SHARE`; w przypadku gorących wierszy o dużej konkurencji aktualizacje są kolejowane w celu uzyskania blokady, co pozwala uniknąć bezproduktywnych prób ponowienia w trybie optymistycznym.

## Nieskończone bazy danych i nieskończone tabele

W standardowym PostgreSQL utworzenie każdej nowej bazy danych lub tabeli wymaga utworzenia nowego katalogu w systemie plików, wielu plików fizycznych oraz skopiowania katalogów systemowych, co zajmuje kilka megabajtów miejsca na dysku oraz znaczną ilość pamięci stałej i deskryptorów plików; utworzenie dziesiątek tysięcy takich obiektów może przeciążyć węzeł.

W AnyDB każda organizacja, baza danych i tabela to jedynie lekki, numerowany prefiks w ujednoliconej, uporządkowanej przestrzeni kluczy; wszystkie dane wierszy, indeksy i katalogi systemowe są przechowywane w ujednoliconym kodowaniu klucz–wartość.

Tworzenie baz danych i tabel nie wiąże się z tworzeniem plików fizycznych ani przydzielaniem dedykowanych procesów czy stałych pul pamięci: utworzenie pustej organizacji lub bazy danych zwiększa zużycie dysku jedynie o około 1 KB metadanych; utworzenie pustej tabeli — o kilkaset bajtów metadanych struktury tabeli.

Metadane i bloki danych w czasie wykonania są ładowane na żądanie, a nieużywane są automatycznie usuwane. Nawet jeśli w klastrze znajdują się miliony baz danych i tabel utworzonych przez agentów inteligentnych, które przez długi czas pozostają uśpione, zużycie pamięci przy braku żądań jest niemal zerowe; w momencie pojawienia się żądania system reaguje natychmiast, a przy gwałtownym wzroście obciążenia ten sam mechanizm fragmentacji w warstwie niższej automatycznie skaluje się poziomo.

## Plany długoterminowe

W kolejnym etapie na tej samej platformie zostanie rozszerzone wsparcie dla protokołów Valkey, MariaDB i Oracle.

Nie jest to proste umieszczenie wielu baz danych w jednym procesie, lecz rezultat odseparowania komponentów w warstwie niższej:

- Odseparowanie protokołu od wykonania magazynu:

  Magazyn obiektów, klucz–wartość do transakcji rozproszonych, indeksy, wyszukiwanie pełnotekstowe oraz ogólne plany i wykonawcy zapytań SQL są całkowicie odseparowane od konkretnych protokołów liniowych baz danych.

  Podłączenie nowego protokołu baz danych wymaga jedynie implementacji odpowiedniej adaptacji protokołu sieciowego i dialektu składniowego, z jednoczesnym ponownym wykorzystaniem sprawdzonego rdzenia magazynu i wykonania.

- Ujednolicona izolacja wielodostępności i przestrzeni kluczy:

  Nasłuchiwanie sieciowe, izolacja organizacji, weryfikacja uprawnień oraz monitorowanie zużycia w czasie rzeczywistym zostały od początku zaprojektowane jako abstrakcje oparte na typach silników; różne protokoły przechowują dane w oddzielnych prefiksach przestrzeni kluczy, nie zakłócając się wzajemnie.

  Po wdrożeniu wielu protokołów baz danych w przyszłości nadal będzie wymagana jedynie jedna grupa magazynowa i jeden system operacyjny, bez potrzeby osobnego wdrażania i tworzenia kopii zapasowych dla każdej bazy danych.

## Następne kroki

- [Środowisko uruchomieniowe funkcji i usługi rozszerzeń](./runtime.md): Poznaj funkcje bezserwerowe działające w tym samym procesie, zadania okresowe oraz infrastrukturę backendową dla stron internetowych.
- [Udostępnianie PostgreSQL i uprawnienia](../pg/provision.md): Tworzenie organizacji, baz danych, ról oraz włączanie wbudowanych rozszerzeń.
- [Łączenie i codzienne użytkowanie](../pg/usage.md): Używanie `psql`, sterowników językowych, wyszukiwania wektorowego, zadań okresowych oraz sprawdzania rozliczeń.
- [Klaster produkcyjny](../deploy/cluster.md): Wdrażanie klastra o wysokiej dostępności z trzema węzłami lub klastra z oddzielonymi zasobami obliczeniowymi i magazynowymi.
