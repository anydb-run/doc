# anydb_usage

Czas CPU i zmiany pamięci masowej różnych organizacji są zapisywane partiami do TiKV. Żądania front-endowe przekazują do kolejki lokalnej wyłącznie przyrosty. Usługi PostgreSQL i Valkey korzystają z `UsageReceiver::into_metered` i zapisują jedynie pozycje rozliczeniowe oraz postęp składania. Wskaźniki diagnostyczne, takie jak role logowania, ruch sieciowy czy liczba operacji odczytu i zapisu, pozostają w widoku pamięciowym po stronie administratora.

## Sumowanie CPU według użytkownika

Nanosekundy rzeczywistego czasu CPU wątków są akumulowane według organizacji, silnika, instancji bazy danych, godziny UTC oraz identyfikatora użytkownika bazy danych. Połączenia, role i węzły korzystające z tego samego identyfikatora użytkownika są łączone w całość. Różne organizacje, silniki lub instancje baz z tym samym identyfikatorem są prowadzone niezależnie. Żądania niepowiązane z identyfikatorem użytkownika są wykazywane osobno. Żądania systemowe i dedykowane bazy administracyjne nie podlegają rozliczeniu.

`TiKvUsageStore::cpu_usage` odczytuje pełny przedział godzinowy dla jednej bazy danych według `UsagePeriod`, obejmujący punkt początkowy, a nie zawierający punktu końcowego. Jednostronicowe odczyty zakresu kluczy pobierają zsumowane nanosekundy wszystkich użytkowników; `None` w wartości zwrotnej oznacza zużycie nienależące do żadnego użytkownika. Suma całej bazy jest sumą wszystkich pozycji detalicznych, bez dodatkowego przechowywania ani fakturowania całości bazy. Konwersja jednostek odbywa się wyłącznie przy wydatnianiu; dwie instrukcje po 500 nanosekund każda dają łącznie 1 mikrosekundę.

`cpu_usage`, `storage_usage` i `database_usage` to interfejsy weryfikacyjne na poziomie dolnym, korzystające z przedziału podanego przez wywołującego. Wydawanie faktur korzysta z `confirmed_usage`, jednocześnie weryfikując trwały postęp.

## Weryfikacja całej bazy

`TiKvUsageStore::database_usage` odczytuje CPU i pojemność z tego samego snapshota TiKV. CPU jest odczytywane wyłącznie dla wskazanego przedziału. Pojemność jest odczytywana stronami według właściciela i godziny z historii zmian danej bazy; saldo jest odtwarzane na podstawie netto zmian sprzed początku okresu. Między stronami przechowywany jest jedynie stan obliczeniowy bieżącego właściciela oraz zsumowane odczyty użytkowników.

Na przykład, jeśli w poprzednim miesiącu zapisano 24 bajty, a pierwszego dnia bieżącego miesiąca nie wykonano żadnej operacji, przez całą dobę utrzymuje się zajęcie 24 bajty·doba. Przy odczycie tle ten okres jest domyślnie wyliczany, bez potrzeby zapisywania godzinowych rekordów dla bazy w stanie bezczynności. Historyczne zmiany służą również do odtworzenia salda początkowego i muszą być w pełni zachowane do czasu wprowadzenia rekordów przejściowych.

Wartość zwracana rozróżnia `Share` według identyfikatora użytkownika. CPU przypada wykonawcy, pojemność — właścicielowi. Pozycje nienależące do żadnego użytkownika są wykazywane osobno. Zużycie odczytu nie jest zapisywane do TiKV; im więcej historycznych zmian, tym więcej odczytów potrzebnych do przeliczenia.

## Spisanie

- `UsageCollector::flush_in` zwraca czas do następnego składania. Zarejestrowany węzeł zapisujący w stanie bezczynności czeka wyłącznie do następnej pełnej godziny UTC, bez uruchamiania osobnego timera dla każdej organizacji. Wszystkie organizacje danego kolektora współdzielą ten sam termin wygasa.
- Szczegóły i postęp zapisów PostgreSQL znajdują się w `<prefix>_pg`, Valkey — w `<prefix>_valkey`. Zmiany w każdej docelowej przestrzeni kluczy są sortowane po kluczu i składane partiami. Przy ponownej próbie zatwierdzonej partii pomija się ukończone fragmenty. Odstęp między ponowieniami wynosi mniejszą z wartości: konfigurowanego cyklu i 5 sekund — bez konieczności czekania na nowe żądanie.
- W hybrydowej konfiguracji PostgreSQL i Valkey niezależnie sumują zużycie wszystkich rdzeni roboczych. Oba współdzielą widok po stronie administratora, ale prowadzą postęp składania osobno. Widok administracyjny służy wyłącznie do obserwacji i nie może być ponownie ujęty w rozliczeniu.

Gdy kolejka jest pełna, PostgreSQL ponawia próbę przed następnym odczytem pomiaru. Jeśli ponowna próba również natrafi na pełną kolejkę, nowe instrukcje są odrzucane, aby uniknąć sytuacji, w której wywołujący osadzony czeka w tym samym zadaniu, aż sam zwolni kolejkę. Przy przełączaniu tożsamości lub bazy w Valkey zachowywane jest poprzednie przypisanie; dostawa odbywa się dopiero, gdy w kolejce pojawi się miejsce. Czas oczekiwania nie jest wliczany do CPU. W razie niepowodzenia trwałego zapisu i osiągnięcia progu szczegółów CPU oczekujących na zapis kolektor wstrzymuje pobieranie nowych danych z kolejki i ponownie skłania partię według oryginalnego numeru. Przy zatrzymaniu PostgreSQL pozostałe dane w kolejce są pobierane przez `finish_input`, po czym składana jest ostatnia partia. Ponowna próba partii może objąć wyłącznie rekordy nadal dostępne — danych pamięciowych niezagłoszonych przed nieprawidłowym zakończeniem procesu nie da się odzyskać.

## Zapis wyłącznie zmienionego zużycia pamięci masowej

Każdy proces niezależnie akumuluje lokalne zmiany pojemności. CPU domyślnie jest składany co minutę partiami. Gdy netto zmiana pamięci masowej osiągnie 128 MB, składanie odbywa się na granicy minuty. Pozostałe zmiany czekają do następnej pełnej godziny UTC. Bazy bez zmian nie generują rekordów. Prawidłowe zakończenie, jawne spisanie oraz presja na pojemność mogą wywołać wcześniejsze składanie.

## Eliminacja duplikatów między węzłami

De-duplikacja dotyczy wyłącznie ponowień w tej samej partii. Dwa węzły zużywające po 5 ms każdy sumują się do 10 ms, nawet jeśli wartości są identyczne. Dwa węzły zwiększające pojemność o po 80 MB pozostawiają dane lokalnie do składania o pełnej godzinie — nie inicjuje się zapytania międzywęzłowego w celu sprawdzenia, czy przekroczono 128 MB.

Gdy dwa węzły zwiększają pojemność o po 128 MB, łącznie przyrost powinien wynosić 256 MB. TiKV w jednej transakcji partiami odczytuje postęp składania i wiersze zmian, a po scaleniu zapisuje atomowo. Ponowne próby po przekroczeniu limitu czasu ponownie wykorzystują oryginalny numer partii. Ukończone fragmenty są pomijane, fragmenty w konflikcie są ponownie odczytywane. Każdy węzeł zapisujący musi mieć własny identyfikator węzła; ta sama zmiana biznesowa jest przekazywana tylko jednemu węzłowi zapisującemu.

- Szacowanie lokalne opiera się na netto zmianach zgłoszonych przez sesję i przypisuje je do godziny według czasu zebrania. PostgreSQL tymczasowo księguje dane wierszy; usunięcie indeksu nie zawiera pełnych rozmiarów oryginalnych wartości. Przy nadpisywaniu ciągów w Valkey netto różnicy jest wyliczane na podstawie starej długości odczytanej w transakcji zapisu; masowe ustawianie tego samego klucza liczy tylko ostatnią wartość. Pojemność o nieokreślonym właścicielu jest wykazywana osobno. Zmian zniweczonych przed zgłoszeniem przez sesję nie da się odtworzyć.
- Gdy jest dostępna każda zmiana, użyj `StorageBatch::record`, podając właściciela, czas składania oraz liczbę bajtów przed i po zmianie. Dla minut potwierdzonych przez źródło wywołaj `advance`, a następnie `flush` kolektora. Dla jednej partii zmian wybierz tylko jedno źródło.
- `TiKvUsageStore::storage_usage` zwraca pojemność końcową i skumulowane bajty·milisekundy na podstawie pojemności początkowej oraz potwierdzonych całych przedziałów godzinowych. Zapytanie pomija okresy bezczynności i oblicza bezpośrednio z salda i odstępów. Przyrost o 100 MB oraz usunięcie po pół godzinie, o ile oba zdarzenia zostały zgłoszone, dają 50 MB·godzina.

## Weryfikacja kompletności zgłoszeń

Każdy węzeł danego silnika wykorzystuje jeden wiersz postępu składania. Przy starcie usługi wywołuje się `register_writer`, rejestrując w TiKV znacznik czasu bieżącego procesu. Rdzenie robocze przyjmują żądania biznesowe dopiero po zakończeniu rejestracji. Numery partii są przyrastane osobno dla każdej docelowej przestrzeni kluczy; przy odtwarzaniu nie zależy się od kolejności przetwarzania w innych silnikach. W trakcie wydania rotacyjnego każdy jednoczenie działający węzeł zapisujący wymaga własnego identyfikatora węzła.

Co pełna godzina `flush_metered` najpierw przetwarza dane oczekujące w kolejce; postęp jest aktualizowany dopiero po zatwierdzeniu wszystkich fragmentów. Nawet jeśli dany węzeł nie ma zużycia, aktualizowany jest wyłącznie ten jeden wiersz. Kolektor potwierdza na podstawie dostarczonych przyrostów. CPU dostarczone po zamknięciu okresu księgowego są przypisane do jeszcze niezamkniętej godziny; szacunki pojemności są ujmowane w momencie zebrania. Zmian nieprzekazanych lub już zniweczonych nie da się odtworzyć.

`source_progress` zwraca identyfikator węzła i stan. Godzina stanowi wartość graniczną nieuwzględnioną w potwierdzonym przedziale.

- `Starting` oznacza, że identyfikator węzła został zarejestrowany i trwa weryfikacja czasu potwierdzenia poszczególnych węzłów tego silnika. W tym momencie nie można zapisywać zużycia. W razie niepowodzenia weryfikacji można ponowić próbę z tym samym identyfikatorem węzła — nie powstanie przy tym żadna luka.
- `Active` oznacza, że zapis jest dozwolony. Po utracie połączenia z węzłem postęp pozostaje w miejscu ostatniego potwierdzenia.
- `Closed` oznacza zakończenie i potwierdzenie wyłączania. Gdy aktywne są wciąż węzły zapisu, nie czekać na zamknięte węzły. Po zamknięciu wszystkich węzłów odczyt może sięgać co najwyżej do ostatniej potwierdzonej pełnej godziny.
- `Gap` oznacza nietypowe przejęcie, niedosłonięcie bufora przy wyłączaniu lub utratę rejestru pojemności. Kolejne cykle zbierania mogą nadrobić braki; ponowne uruchomienie nie usuwa luki automatycznie.
- `Unknown` oznacza obecność niezarejestrowanych źródeł zapisu. W przypadku braku jakichkolwiek wpisów rejestracyjnych lub nieznanych źródeł potwierdzenie jest odrzucane.

`confirmed_usage` odczytuje w jednym snapshotcie TiKV zużycie wszystkich węzłów danego silnika oraz zużycie pojedynczej bazy. Potwierdzenie czasu ustalane jest jako wartość minimalna z węzłów aktywnych i zaległych. Zarejestrowane węzły mogą jedynie ograniczać ten czas, ale nie stanowią samodzielnie dowodu zerowego zużycia. Luka w dowolnym węźle blokuje publikację kolejnych okresów dla wszystkich organizacji w tym samym silniku. Przy diagnostyce najpierw zweryfikować numer węzła, czas i surowe dane szczegółowe, zachować postęp składania, wstrzymać rozliczenie dla dotkniętych okresów. Nadrobienie luk i ponowne potwierdzenie nie są jeszcze spięte.

W tej iteracji zmieniono binarny format postępu składania. Prototypowy sprzężony test używa pustej przestrzeni kluczy testowej. Odczyt starego formatu powoduje błąd; nie wolno bezpośrednio usunąć wiersza postępu i ponownie odtworzyć starych partii.

Nieskładańe dane w pamięci, powtórne zbieranie tego samego zdarzenia przez wiele węzłów oraz ponowne odtworzenie po restarcie z nowym numerem partii wymagają kalibracji po stronie upstream. Dane szacunkowe nie podlegają bezpośredniemu rozliczeniu.

## Przykład odczytu

`examples/read_cpu.rs` demonstruje zaufany odczyt w tle dla potwierdzonego przedziału. Przykład

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Wyjście najpierw wypisuje postęp węzłów zaczynających się od `source`, a następnie każda linia zawiera kolejno identyfikator użytkownika bazy danych i liczbę nanosekund CPU. Identyfikator 0 oznacza brak przypisania. Numeracja godzin jest liczona od epoki Unix; czas potwierdzenia w przykładzie należy zastąpić faktycznym terminem, do którego źródło zgłosiło komplet danych.
