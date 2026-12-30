# anydb_store

Przechowywanie wierszy i routing transakcji w anydb.

Dane wierszy są kodowane zgodnie z TiKV Row Format v2 i opatrzone sumą kontrolną CRC32; `values` zawiera ładunek v2 po usunięciu tagów (liczby całkowite w najmniejszej szerokości w formacie little-endian, liczby zmiennoprzecinkowe w 8-bajtowym kodowaniu porównywalnym, tekst i wektory jako surowe bajty), co jest zgodne z `write_v2_as_datum` w TiKV, a bajt sumy kontrolnej jest obliczany zgodnie ze specyfikacją `encode_for_checksum` dla `i64_le`, `u64_le` oraz `u32_le(len) || raw`. Suma kontrolna jest ponownie obliczana bezpośrednio na surowym fragmencie ładunku; projekcja części kolumn nie dekoduje ani nie kopiuje niezażądanych kolumn. Podczas odczytu stosuje się projekcję na podstawie maski kolumn, a brakujące kolumny są automatycznie uzupełniane wartością `ColumnMeta::default_val`, dzięki czemu `ADD COLUMN DEFAULT <stała>` nie wymaga przepisywania istniejących wierszy.

W trybie A każdy klucz odczytu i zapisu współdzielonej tabeli zawiera `_scope_id`, a zakresy skanowania są ograniczone do `[0x04 || scope, 0x04 || (scope + 1))`, co zapobiega wzajemnemu odczytywaniu danych między organizacjami.

Warstwa transakcyjna ujednolica trzy tryby: pesymistyczny

`READ COMMITTED` domyślnie włącza `RcCheckTs`: konflikty są ponawiane z ograniczoną liczbą prób w ramach `TimeoutBudget`; skanowanie stronnicze po odświeżeniu znacznika czasowego ponownie otwiera całe skanowanie, aby ten sam statement nie widział różnych snapshotów między stronami.

`SAVEPOINT` w lokalnej warstwie nakładkowej zapisuje na każdym poziomie głębokości operacje zapisu, `NOTIFY` oraz moc blokady każdego klucza; wycofanie transakcji podrzędnej uwalnia jedynie nowe blokady wierszy dodane na tym poziomie; gdy ten poziom eskaluje zewnętrzną blokadę współdzieloną na wyłączającą, wycofanie deeskaluje ją z powrotem do współdzielonej, a blokada zewnętrzna pozostaje bez zmian. Blokady oczekujące na uwolnienie są deduplikowane za pomocą zbioru haszującego; koszt wycofania jest proporcjonalny do liczby blokad na tym poziomie.

`SERIALIZABLE` za pomocą `Mutation::Lock` kluczy punktowych oraz weryfikacji wiersza wersji tabelowego `SYS_SSI_EPOCH` odrzuca równoległe write skews podczas commitu i zwraca `40001`. Blokada zbioru odczytu i pre-writing wiersza epoki mają `DoConstraintCheck`, aby uniknąć pominięcia sprawdzania konfliktu wersji w TiKV 9. Przy bezpośrednim wywołaniu `SqlTxn::scan*` rejestruje się epokę według przedrostku zakresu: niesygnatuowany lub wspólny handle klucza głównego i zakres Mode A są nierozróżnialne bajt po bajcie, dlatego rejestruje się jednocześnie dwa epoki – bez zakresu i kandydujący zakres – aby skan Mode B nie pominął table-level phantom reads. Epoka dla tej samej tabeli lub zakresu jest odczytywana tylko raz.

## Użycie

Poniższe przykłady włączają funkcję `mock`, bezpośrednio sterując symulowanym klastrym w procesie:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Zapisy pozostają w lokalnej warstwie nakładkowej i trafiają do TiKV dopiero przy commitcie.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfejs

### Magazynowanie wierszy

- `TableStore::new`: wiąże opis tabeli i kolumny klucza głównego, weryfikuje fizyczny numer tabeli i zakres Mode A.
- `TableStore::row_key`, `row_range`: zakresowy klucz wiersza i zakres wiersza.
- `TableStore::get`, `batch_get`, `scan`: odczyt według maski kolumn; brakujące kolumny są uzupełniane wartościami domyślnymi z katalogu; `batch_get` najpierw sprawdza warstwę nakładki transakcyjnej, a pozostałe klucze są łączone w jedno zbiorcze odczytanie migawki, używane do ponownego pobierania wierszy przez `BatchPointGet` i `IndexLookUp`.
- `TableStore::scan_index`: skanowanie indeksu drugiego rzędu; w trybie `SERIALIZABLE` jednocześnie rejestrowana jest wersja predykatu na poziomie tabeli. Zakres kluczy przekształca końcówki `Included` / `Excluded` w półotwarte granice skanowania.
- `TableStore::put_row`, `insert`, `update`, `delete`: zapis i utrzymanie indeksu drugiego rzędu; `put_row` nie utrzymuje indeksu; gdy `tier_policy` odrzuca zapis, zwracany jest `Error::ReadOnlyTier` (`25006`). `insert` dodaje `Assertion::NotExist` dla klucza głównego wiersza oraz kluczy unikalnych indeksów, które nie zostały zdegradowane do `NULL`; duplikat wstawiania jest odrzucany przez prewrite. Operacje usuwania i aktualizacji ponownie wykorzystują długość oryginalnego wiersza, który został już odczytany; usuwanie dekoduje jedynie kolumny potrzebne do klucza i predykatu; w przypadku usuwania indeksu pokrywającego klucz jest konstruowany wyłącznie za pomocą `IndexSpec::key_of`, dlatego kolumny `INCLUDE` nie muszą wchodzić w projektowanie usuwania.
- `TableStore::prepare_backfill`: generuje ponownie używalną specyfikację indeksu do budowania indeksu online, do ponownego wykorzystania wiersz po wierszu podczas wypełniania DDL.
- `encode_row`, `decode_row`: kodowanie i dekodowanie wierszy w formacie Row v2; ładunek jest pozbawiany metadanych, a `decode_row` ponownie oblicza CRC32 dla oryginalnego ładunku zgodnie ze specyfikacją TiKV.

### Transakcje

- `SqlTxn::begin_mock`, `begin_tikv`: tworzenie transakcji; `SqlTxnCfg` określa poziom izolacji, tryb współbieżności, `txn_source` oraz budżet czasu oczekiwania. `begin_mock` jest kompilowane wyłącznie po włączeniu funkcji `mock`; domyślnie w buildzie produkcyjnym nie dołącza się symulowanego klastra wewnątrz procesu.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: odczyt punktowy najpierw sprawdza warstwę nakładki, a następnie odczytuje migawkę TiKV; `batch_get` przekazuje do jednego zbiorczego odczytu migawki wyłącznie klucze, które nie trafiły do warstwy nakładki; skanowanie odczytuje dane stronami i łączy je z lokalnymi zapisami — lokalne usunięcia nie powodują, by wynik zawierał mniej wpisów niż `limit`; skanowanie zakresu po zsynchronizowanym odpisie strumieniowym jest niedostępne.
- `SqlTxn::lock_key_li`, `get_for_update`: uzyskiwanie blokady zgodnie z `LockStrength` i `LockWait`; `NoWait` zwraca `55P03`, a `SkipLocked` pomija klucze powodujące konflikt.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: zapis i buforowanie powiadomień w podtransakcji; na podstawowej głębokości nie rejestruje się dziennika cofania dla warstw nakładkowych; `RELEASE` i `ROLLBACK TO` bezpośrednio usuwają podtransakcję z dziennika i włączają ją do warstwy nadrzędnej, bez klonowania każdego klucza.
- `SqlTxn::flush_chunk`: potokowe zapisywanie jest włączane tylko wtedy, gdy nie ma pesymistycznych blokad ani punktów zapisu; po zapisaniu odrzuca polecenie `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: przed zatwierdzeniem wykonuje weryfikację SSI, a przy wycofywaniu natychmiast zwalnia wszystkie blokady. W rzeczywistym TiKV do jednorazowego wykrywania współbieżnych zatwierdzeń wykorzystuje się odczyt zbioru `RcCheckTs` na poziomie `start_ts`, bez dodatkowego żądania znacznika czasu od PD; emulator odpytuje lokalną tabelę wersji.
- `SqlTxn::attach_schema_validator`: podłącza lokalny dowód najmu węzła; gdy najem jest ważny, a wersja się zgadza, podczas zatwierdzania pomija odczyt katalogu. W przypadku wygaśnięcia lub niezgodności wersji przełącza się na autorytatywną weryfikację bariery katalogu.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: rejestruje `UsageDelta` (liczba bajtów wierszy, bajtów indeksów, liczba zapisanych wierszy) w zależności od głębokości punktu zapisu; przy `RELEASE` dane są łączone, przy `ROLLBACK TO` odrzucane, a składane wyłącznie w `TxnOutcome.usage` polecenia `COMMIT`.

### Stan i błędy

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; po niepowodzeniu dozwolone jest tylko wycofanie, kod błędu `25P02`.
- `Error::sqlstate`: `40001` — błąd serializacji, `55P03` — brak dostępnych blokad, `57014` — przekroczenie czasu wykonania instrukcji, `25P04` — przekroczenie czasu trwania transakcji, `25P03` — przekroczenie czasu bezczynności w transakcji, `25006` — warstwa tylko do odczytu, `0A000` — brak obsługi; opakowane błady katalogu i indeksów zachowują własne kody SQLSTATE, zgodne z `to_pg_diag().sqlstate`.
