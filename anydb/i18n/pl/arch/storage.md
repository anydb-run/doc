# Warstwa przechowywania obiektów

Warstwa przechowywania obiektów stanowi trwały fundament całego systemu. Architektura peer-to-peer umożliwia ustanowienie konsensusu bez zależności od zewnętrznych usług. Dane są przechowywane w oparciu o kodowanie erasure i hierarchiczną kompresję przezroczystą; system obsługuje bezprzerwową rozbudowę online.

## Zgodność z protokołem S3

- Standardowe interfejsy gotowe do użycia:

  Natywna zgodność z protokołem S3; obsługa: uwierzytelnianie po podpisie, przesyłanie wieloczęściowe, kontrola wersji, szyfrowanie po stronie serwera, polityki dostępu, konfiguracja CORS oraz automatyczne czyszczenie po wygaśnięciu cyklu życia.

  Istniejące klienci i narzędzia S3 w różnych językach programowania podłączają się bezpośrednio, bez konieczności modyfikacji.

- Zintegrowana optymalizacja obiektów małych i dużych:

  Małe obiekty są automatycznie pakowane i konsolidowane przed zapisem, co zapobiega przeładowaniu indeksu przez ogromną liczbę małych plików. Duże obiekty korzystają ze strumieniowych odczytów i zapisów, bez trzymania całego pliku w pamięci.

  Metadane bucketów i obiektów współdzielą rozproszoną warstwę klucz–wartość; faktyczne bloki danych trafiają bezpośrednio do warstwy przechowywania obiektów.

## Przechowywanie z kodowaniem erasure

- Elastyczna konfiguracja w zależności od skali klastra:

  Kodowanie erasure dzieli jednostkę danych na `K` bloków danych, a następnie oblicza `M` bloków parzystości, łącznie `K+M` shardów rozproszonych po różnych węzłach lub dyskach.

  Niezależnie od tego, czy uszkodzone są bloki danych, czy parzystości – o ile jednocześnie nie ulegnie uszkodzeniu więcej niż `M` sztuk – dowolne pozostałe `K` shardów pozwala w pełni odtworzyć oryginalne dane。

  Np. konfiguracja `2+1` daje łącznie 3 shardy; awaria dowolnego 1 sharda jest naprawialna z pozostałych 2. Konfiguracja `4+2` daje 6 shardów; jednoczesna awaria dowolnych 2 nadal pozwala na pełne odtworzenie.

  W trybie pojedynczego węzła domyślnie stosuje się bezpośredni zapis (`1+0`), bez żadnej dodatkowej redundancji。

  Im więcej węzłów w klastrze, tym efektywniej bloki parzystości rozkładają się na większą liczbę bloków danych, co obniża koszt jednostkowy efektywnej przestrzeni。

  Mały klast 3-węzłowy może korzystać z `2+1`, wymagając jedynie 1,5× przestrzeni – o 50% mniej dysków niż potrójna replikacja. Przy 6 i więcej dyskach można zastosować `4+2`, tolerując jednoczesną awarię dwóch dysków przy tym samym mnożniku 1,5×. Duże klastry z 10 i więcej dysków mogą używać `8+2` lub `16+4`, wymagając zaledwie 1,25× przestrzeni – ponad 58% oszczędności dysków w porównaniu z potrójną replikacją.

- Omijanie wolnych dysków i równoległe odczyty:

  System w czasie rzeczywistym monitoruje stan zdrowia każdego dysku; wolne lub uszkodzone dyski są automatycznie pomijane。

  Podczas odczytu dane są pobierane równolegle z wielu dysków; gdy zbierze się `K` shardów, pełne dane są natychmiast składane, bez spowalniania całości przez pojedynczy wolny dysk.

- Samo naprawa w tle i automatyczne ustępowanie:

  Rutynowe przeglądy w tle naprawiają uszkodzone lub brakujące shardy danych.

  Po wykryciu obciążenia odczytów i zapisów zadania samonaprawy automatycznie zwalniają, nie zabierając pasma pracy.

## Hierarchiczna kompresja przezroczysta

- Kompresja z podziałem na dane gorące i zimne:

  Warstwa podstawowa integruje czysto Rust-owy `mzstd` (Zstandard) i LZ4。

  Dane gorące są kompresowane w trybie ultraszybkim, by utrzymać niskie opóźnienia; dane ciepłe i zimne przechodzą przez `mzstd` o wyższym stopniu kompresji z obsługą wspólnego słownika. Dla typowych danych, takich jak rekordy baz danych, JSON, logi i teksty, uzyskuje się zwykle dodatkowe 50–75% oszczędności przestrzeni.

- Automatyczne pomijanie danych niekompresowalnych:

  System automatycznie rozpoznaje formaty już skompresowane (JPEG, PNG, WebP, MP4, GZIP) oraz zaszyfrowane dane o wysokiej entropii. Gdy kompresja nie przynosi zysku, dane są zapisywane na dysku w postaci oryginalnej, bez niepotrzebnego obciążania CPU; przy bardzo niskim zysku kompresji również automatycznie zapisuje się oryginał.

- Skumulowane obniżenie kosztów:

  Kodowanie erasure w połączeniu z kompresją przezroczystą, w porównaniu z tradycyjną niekompresowaną potrójną replikacją, obniża zużycie dysków dla typowych danych tekstowych i strukturalnych do 1/4–1/8 poprzedniej wartości.

## Rozbudowa online bez przerwy i eleganckie wycofanie

- Online upgrade nowych puli (np. z `2+1` na `8+2`):

  Układ `K+M` istniejących puli jest zamknięty na dysku; rozbudowa nie wymaga kasowania starych dysków i ponownego obliczania danych.

  Po rozszerzeniu klastra z małej skali wystarczy przyporządkować nowe maszyny do nowej puli o szerszym, bardziej oszczędnym stosunku (np. `8+2`). Po weryfikacji, że wszystkie nowe węzły są online, liczba dysków się zgadza i nie ma konfliktów adresów, pula jest uruchamiana atomowo – cały proces bez przerwy serwisu.

  Każdy węzeł w tle stale monitoruje zmiany topologii klastra; przy dodawaniu, usuwaniu węzłów lub zmianie adresów połączenia są automatycznie odświeżane bez restartu usługi.

- Kierowanie nowych danych według wag:

  Każda pula może niezależnie regulować wagę zapisu. Po uruchomieniu nowej puli zwiększenie jej wagi sprawia, że nowe dane automatycznie spływają do bardziej oszczędnej puli, podczas gdy stare dane pozostają w oryginalnej puli i są czytane normalnie.

- Ograniczanie prędkości opróżniania i bezpieczne wycofanie starych pul:

  Aby wycofać starą pulę `2+1` lub wyeliminować stare maszyny, ustaw wagę starej puli na 0, włączając tryb opróżniania.

  W tle system ogranicza prędkość migracji starych danych do nowej puli; obsługuje wznowienie od punktu przerwania i weryfikację treści. Stare dane są usuwane dopiero po przełączeniu indeksu. Równoległe zapisy są automatycznie omijane; po pełnej migracji stara pula może zostać bezpiecznie wycofana lub stare maszyny odzyskane.

## Protokół konsensusu i spójny routing

- Konsensus świadków QuePaxa:

  W oparciu o autorski [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) – zarządzanie członkostwem klastra, przypisaniem shardów i przełączaniem główny/zapas, bez zależności od osobnego klastra metadanych.

  W normalnych warunkach jedno round-trip sieci potwierdza commit; przy fluktuacjach sieciowych lub awarii węzła system automatycznie przełącza się i dochodzi do konwergencji, zapobiegając split-brain.

- Spójny routing MementoHash:

  W oparciu o [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) – shardy są równomiernie mapowane na węzły, bez konieczności utrzymywania ciężkiego pierścienia wirtualnych węzłów.

  Przy dodawaniu lub usuwaniu węzła migracji ulega tylko ta niewielka część danych, której dotyczy zmiana, co zapobiega masowej migracji danych po całej sieci w wyniku rozbudowy.

## Lokalny katalog i bezpośredni zapis na surowe dyski w Linux

Środowisko developerskie i lżejsze wdrożenia odczytują i zapisują bezpośrednio do lokalnych katalogów – gotowe do użycia od razu.

Produkcyjny klast Linux może bezpośrednio przejąć surowe dyski twarde, omijając system plików i eliminując dodatkowy overhead.

## Następne kroki

- [Warstwa bazy danych relacyjnych](./db.md): Poznanie rozproszonego silnika klucz–wartość opartego na warstwie przechowywania obiektów, dwupoziomowego cache'a oraz kompatybilnej implementacji PostgreSQL.
- [Włączenie i wdrożenie obiektowego przechowywania](../storage/provision.md): Konfiguracja puli przechowywania i kluczy dostępowych.
- [Odczyt, zapis i integracja kliencka](../storage/usage.md): Korzystanie z AWS CLI i SDK do odczytu i zapisu obiektów.
- [Rozbudowa online i operacje](../storage/ops.md): Weryfikacja wstępna, montowanie nowych pul, kierowanie ruchu wagą i opróżnianie starych pul.
- [Referencja plików konfiguracyjnych](../deploy/config.md): Pełny opis parametrów konfiguracyjnych `obj.nt` i `s3.nt`.
