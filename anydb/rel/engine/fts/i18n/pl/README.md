# anydb_fts

Trzy zdolności drugiego poziomu anydb: wyszukiwanie pełnotekstowe, bezpieczeństwo na poziomie wierszy oraz powiadomienia o zdarzeniach w klastrze.

Trzy podsystemy są od siebie niezależne i zaprojektowano je w oparciu o zasadę własności pojedynczego rdzenia: sesje, pamięć podręczna planów oraz deskryptory przechowywania nie są współdzielone między wątkami, a między rdzeniami komunikaty przesyłane są wyłącznie przez `hio_mesh`.

## Wyszukiwanie pełnotekstowe

`TsVector` przechowuje tokeny, ich pozycje i wagi uporządkowane według porządku leksykalnego; `TsQuery` obsługuje operatory `&`, `|`, `!` oraz frazy pozycyjne `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Konfiguracja angielska odrzuca słowa stopu, ale licznik pozycji jest kontynuowany, dzięki czemu odległość między słowami stopu w frazie jest zgodna z PostgreSQL. Tokenizacja ogranicza się do konwersji znaków ASCII na małe litery; znaki wielobajtowe pozostają w niezmienionej formie bajtowej.

Indeks odwrócony nie umieszcza całej listy wpisów (posting list) w jednym kluczu. Wszystkie wiersze współdzielą prefiks `t{phys}_i{idx}{scope}`, a `ShardedGin::with_prefix` pozwala silnikom innym niż SQL na zastąpienie go logicznym prefiksem `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 fragment`: fragment skompresowany, w którym wartość to `roaring::RoaringBitmap`, a każdy fragment zawiera co najwyżej `2^16` przesunięć dokumentów.
- `\x02 || doc_id`: zwarty wiersz łączący dokument z deskryptorem; `\x03 || typ || deskryptor`: deskryptor łączący z numerem dokumentu.
- `\x04 || token || \x01 || doc_id`: przyrosty `+1` / `-1` zapisywane online.
- `\x06 || doc_id`: pełny `tsvector`, odczytywany wyłącznie podczas weryfikacji fraz lub dokładnego sortowania.
- `\x07 || doc_id`: wiersz statystyk BM25, kodujący długość dokumentu oraz częstotliwość każdego tokenu, dzięki czemu sortowanie nie wymaga ponownego odczytu pełnego wektora.

Numery dokumentów są przydzielane przez sekwencję `GinDoc` w `anydb_autoid` i nie są cofane podczas restartu, usuwania ani kompresji.

Ocena wyrażeń boolowskich najpierw kompiluje zapytanie do programu w notacji postfiksowej, a następnie wykonuje go iteracyjnie, bez tworzenia opakowanych future dla każdego węzła. `Not` skanuje wiersze dokumentów, obliczając dopełnienie strumieniowo, zamiast najpierw materializować wszystkie dokumenty; negatywne elementy `And` są bezpośrednio odejmowane od wyników poprzednich elementów. Negacja fraz i negacja z wagami nadal wymagają dokładnej weryfikacji według pozycji lub wagi, dlatego zachowywany jest pełny zbiór kandydatów, zawężany podczas weryfikacji powrotnej do tabeli. Weryfikacja powrotna odczytuje wektory i deskryptory stronami zgodnie z `SCAN_PAGE`, dzięki czemu szerokie zapytania nie trzymają jednocześnie w pamięci wszystkich wektorów.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

W środowisku produkcyjnym `TiKvGinStore` wiąże `GinStore` z bieżącym `SqlTxn`; każda metoda odczytu lub zapisu najpierw sprawdza i stosuje `TimeoutBudget` wywołującego, a po wyczerpaniu budżetu, przed wysłaniem żądań wsadowych, zwraca `Error::Timeout`. Pozostała implementacja `GinStore` może być wykorzystywana w systemach osadzonych oraz do testów.

## Bezpieczeństwo na poziomie wierszy

`RlsPolicy` odpowiada jednemu wierszowi w `pg_policy`. `RlsPlanner::compile` kompiluje `RlsRequest` do `using`, `check`, bariery bezpieczeństwa oraz klucza pamięci podręcznej planu.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Reguły łączenia są zgodne z PostgreSQL: polityki `PERMISSIVE` są łączone operatorem `OR`, polityki `RESTRICTIVE` — operatorem `AND`, a obie grupy — operatorem `AND`. Brak jakiejkolwiek stosowalnej polityki luźnej skutkuje domyślną odmową. Puste `role_li` w polityce oznacza `PUBLIC`.

`WITH CHECK` obejmuje `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` oraz `COPY FROM`. Jeśli instrukcja aktualizacji nie zawiera `WITH CHECK`, stosuje się `USING`. Niepowodzenie weryfikacji skutkuje `Error::RlsViolation` ze stanem SQL `42501`; w zgłoszeniu błędu podawana jest pierwsza polityka, która faktycznie przyczyniła się do wyrażenia `WITH CHECK`, a nie polityka biorąca udział wyłącznie w `USING` lub używana tylko w `SELECT`.

Bariera `LEAKPROOF` dzieli predykat polityki na dwie części:

- `barrier.pushdown` zawiera wyłącznie wyrażenia leakproof, które można bezpiecznie przenieść niżej, do warstwy przechowywania lub indeksu;
- `barrier.local` zawiera pozostałe wyrażenia, które muszą być oceniane powyżej bariery.

Podane przez użytkownika warunki nieleakproofowe nigdy nie są wykonywane przed predykatem polityki; wyrażenie `1 / (secret - 10)` nie może zobaczyć wierszy ukrytych przez politykę. `AND` jest dzielone na poszczególne elementy, a jeśli w `OR` istnieje choćby jedna nieleakproofowa gałąź, całe `OR` pozostaje w warstwie lokalnej.


Klucz pamięci podręcznej planu `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` zawiera rolę w jej efektywnym stanie po rozpatrzeniu kontekstu bezpieczeństwa widoku oraz zakotwiczony w predykacie zakres schematu A. Widoki `SECURITY DEFINER` dobierają polityki według roli właściciela i jawnie przekazują flagi właściciela `bypass_rls`/`is_owner` za pomocą `SecurityMode::definer`, dzięki czemu nawet wywołujący z uprawnieniami `BYPASSRLS` lub tożsamością właściciela tabeli nie może podnieść uprawnień tej funkcji; `SECURITY INVOKER` wykorzystuje flagi samego wywołującego.

Instrukcje `INSERT ... ON CONFLICT DO UPDATE` i `MERGE` mogą realizować wiele gałęzi. `RlsPlan::branch_check_li` oraz `branch_using_li` zachowują niezależne predykaty dla każdej akcji; `enforce_branch` i `visible_branch` weryfikują wyłącznie faktycznie wykonywane gałęzie, natomiast `enforce` zachowuje konserwatywny `AND` wszystkich gałęzi.

`FilterPlan::barrier` wskazuje, czy po połączeniu predykatu polityki z warunkami użytkownika nadal jest potrzebna bariera; nawet jeśli cała polityka jest leakproof, flaga ta pozostaje prawdziwa, jeśli warunki użytkownika nie są leakproof.

## Powiadomienia w klastrze

`NotifyBuffer` tymczasowo przechowuje `NOTIFY` w obrębie transakcji:

- limit ładunku wynosi 8000 bajtów, a nazwy kanału — 63 bajty;
- w obrębie tej samej transakcji duplikaty `(kanał, ładunek)` są eliminowane;
- `SAVEPOINT` rejestruje głębokość; `RELEASE` łączy powiadomienia z warstwy wewnętrznej z warstwą nadrzędną, a `ROLLBACK TO` odrzuca wyłącznie powiadomienia z warstwy wewnętrznej;
- `commit_buffer` zapisuje powiadomienie o przeżyciu do `MutationOverlay` tej samej transakcji wyłącznie w przypadku wykonania `COMMIT` przez wywołującego.

Klucz `SYS_NOTIFY_LOG` ma następującą strukturę:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Wszystkie skanowania i operacje GC rozpoczynają się od prefiksu `(org_id, database_id)`; elementy nie są widoczne między organizacjami. Przedziały czasowe są dzielone co 60 sekund według fizycznych milisekund TSO; GC usuwa wyłącznie całe przedziały, nie dotykając bieżącego.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` w momencie tworzenia przyjmuje początkowy `now_tso` i subskrybuje od tego znacznika czasu, nie odtwarzając wcześniejszej historii. Każde wywołanie `poll` ponownie skanuje od tego poziomu i usuwa duplikaty na podstawie kluczy trwałych: klucze są sortowane według `start_ts`, ale transakcje stają się widoczne w kolejności zatwierdzenia. Gdyby do określania poziomu używać kolejności kluczy, późno zatwierdzone długotrwałe transakcje byłyby na stałe pomijane. Zbiór de duplikacji jest ceną za tę poprawność; `advance_since_ts` przesuwa poziom do granicy zatwierdzeń bezpiecznej dla GC i usuwa wszystkie klucze poniżej niej, dzięki czemu przy długotrwałej subskrypcji rozmiar zbioru pozostaje ograniczony.

`poll` umieszcza ramkę `'A'` w kolejce docelowej sesji, a następnie za pomocą `CoreWakeGate` w `WakeMatrix` budzi odpowiedni rdzeń Worker; działający rdzeń nie generuje wywołań systemowych — rzeczywiste przebudzenie następuje wyłącznie na krawędzi uśpienia. `drain_core_frame_li` przekazuje wszystkie oczekujące ramki danego rdzenia do rdzenia Infra, który wysyła je przez mesh; ostatecznie `SessionNotifyQueue` jest utrzymywany przez sam rdzeń Worker, który wywołuje `ready_for_query`, aby ją zwolnić.

Ramki każdej sesji są wysyłane wyłącznie na granicy `ReadyForQuery('I')`. Na granicach `T` lub `E` są nadal buforowane, więc powiadomienia nie są wstawiane wewnątrz wielowierszowej `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Ograniczenia użytkowania

- Jeden indeks i jeden zbiór subskrypcji kanału są własnością jednego rdzenia; pisarze nie współdzielą pamięci, a przekazywanie między rdzeniami odbywa się za pomocą `hio_mesh`.
- Pozycje w dokumencie są reprezentowane za pomocą `u16`, co pozwala na określenie 16383 pozycji tokenów w pojedynczym dokumencie.
- Tokenizacja łączy wyłącznie wielkość liter ASCII; tokenizator nie wykonuje stemmingu, a konfiguracja `english` jedynie filtruje słowa stop.
- Operandy fraz pozycyjnych muszą być tokenami lub łańcuchami fraz; gdy podwyrażenie boolowskie bierze udział w operacji `<->`, nie można podać przedziału pozycji.
- `NotifyHub` subskrybuje na podstawie poziomu na poziomie huba, a usuwanie duplikatów na podstawie kluczy gwarantuje, że późno zatwierdzone transakcje nie zostaną utracone; sam dziennik trwały nie jest kolejką w kolejności zatwierdzeń.
- `drain_core_frame_li` jest punktem przekazywania między rdzeniami: ramki opuszczają mapowanie huba i przez mesh docierają do Workera, który obsługuje daną sesję.
- GC działa w jednostkach całych przedziałów czasowych; bieżący przedział nie jest czyszczony przedwcześnie.

## Testy

`engine/fts/tests/` obejmuje:

- Przecięcie i kompresyjne scalanie często występujących słów między fragmentami. Test rozpoczyna przydzielanie numerów dokumentów przed granicą fragmentów, aby zweryfikować automatyczne scalanie, ręczne czyszczenie przyrostów oraz spójność zbiorów trafień przed i po scalaniu;
- Frazy `<->` i odległość `<N>`, znaczniki usunięcia oraz odbudowa;
- Kombinacje trybów RLS „luźny"/„ścisły", domyślne odrzucanie, `42501` dla `WITH CHECK`, weryfikacja gałęzi ON CONFLICT/`MERGE`, bariera `LEAKPROOF`, zakres schematu A oraz klucz pamięci podręcznej planu;
- Usuwanie duplikatów powiadomień, wycofywanie `SAVEPOINT`, zapis do dziennika przy zatwierdzeniu/annulowaniu, izolacja organizacji i baz danych, brak odtwarzania historii przy uruchomieniu, późno zatwierdzone transakcje, przekazywanie ramek między rdzeniami, budzenie uśpionych rdzeni oraz granice ramek `ReadyForQuery('I')`.
