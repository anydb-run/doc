# anydb_catalog

Nieograniczony katalog `u64` anydb, jednotorowy układ fizyczny `phys_table_id` i wygaszanie z dokładnością do milisekundy.

Czteropoziomowa przestrzeń nazw `OrgId -> DatabaseId -> SchemaId -> TableId` nie ma limitu; metadane przechowywane są w zarezerwowanych tabelach systemowych o `phys_table_id` z zakresu `1..=1023`, z punktowym odczytem pojedynczego obiektu na żądanie – pamięć rezydentowa zależy wyłącznie od liczby gorących tabel.


## Użycie

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Identyfikatory globalne są przydzielane wyłącznie przez `anydb_autoid::SysIdAllocator`; warstwa katalogu nie przechowuje już lokalnego przydzielacza.

## Interfejs

### Przestrzenie nazw i tabele systemowe

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: wiersze odczytu punktowego zorganizowane według `(org, database, schema, table)`.
- `SYS_META_OID`: odwrotna wyszukiwarka `(org, database, oid) -> obj_key`; zakres `1..=16383` jest stało zarezerwowany dla wbudowanych obiektów startowych, obiekty użytkownika zaczynają się od `16384`.
- Zakres metadanych CDC to `[SYS_META_DB, 64)`, obejmujący bazy, schematy, obiekty, odwrotny OID, tabele ról oraz tabele systemowe organizacji; `meta_stream_range` wykorzystuje dziewięcio­bajtowy prefiks tabeli jako granicę, jednocześnie pokrywając przestrzeń wierszy `_r` i przestrzeń indeksów `_i`.
- Tabele koordynacyjne znajdują się w `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; o wysokiej częstotliwości `SYS_SSI_EPOCH=72`. Żadna z nich nie trafia do strumienia metadanych CDC.
- Zakres systemowy spoza CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` pokrywa cały ten odcinek; kodowanie i dekodowanie kluczy kończy się sekwencją `org_id_be || db_id_be || ... || node_id`, obsługując bezblokową aktualizację per węzeł.
- `SYS_AUTOID`: poziom okna autoinkrementacji, klucz to `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` określają precyzyjny zakres do czyszczenia per organizacja.
- `SYS_GC_LEASE`: najem koordynatora GC per przestrzeń kluczy. Posiadaczem jest 128-bitowy unikalny identyfikator procesu; czas wygaśnięcia pobierany jest z fizycznych milisekund PD TSO; `Catalog::acquire_gc_lease` wykonuje odczyt, ocenę wygaśnięcia i zapis CAS w jednej operacji z tym samym `start_ts`, a dla nieistniejącego wiersza stosuje `Assertion::NotExist`.
- `SYS_NODE_LEASE`: heartbeat węzła, rejestrujący numer węzła, posiadacza najmu, zastosowaną wersję schematu oraz `start_ts` najstarszej aktywnej transakcji.

Wszystkie tabele systemowe stosują wzorzec `b't' || encode_i64(id) || b"_r"`, co pozwala bezpośrednio korzystać z transakcji TiKV, Row v2 i CDC. Warstwa katalogu i warstwa autoinkrementacji współdzielą ten sam rdzeń zatwierdzania: w przypadku pojedynczego obszaru i liczby kluczy nieprzekraczającej limitu próbuje się jednofazowe zatwierdzenie; trafienie `already_committed_ts` oznacza natychmiastowy sukces; przy nierozstrzygniętym pierwszym etapie wykonuje się wyłącznie odczyt stanu klucza podstawowego; po przejściu do drugiego etapu nie wysyła się już rollbacku dla kluczy pomocniczych.

### Jednotorowy układ fizyczny `phys_table_id`

- Tabele fizyczne, schematy, widoki, sekwencje, OID, numery wierszy, numery dokumentów GIN, numery zadań GC i numery operacji DDL są przydzielane spójnie przez bezstanowe monotoniczne okno `anydb_autoid`; wszystkie węzły obliczeniowe współdzielą ten sam wiersz poziomu.

### Pamięć podręczna i wygaszanie

- `BoundedLru`: sloty `hio_slab::Slab` połączone z inwazyjną listą dwukierunkową – trafienie, wstawienie i usuwanie mają złożoność O(1); tablica slotów i indeks rosną na żądanie, podczas odzyskiwania wolnej pamięci są przycinane i uwalnia się kontener.
- `CatalogCache` przechowuje `Rc<TableMeta>` wraz z rozszerzeniami dialekty; trafienie nie wymaga kopiowania; `get_cached` zwraca bezpośrednio współdzielony wpis.
- `CatalogInvalidation`: komunikat `Copy` zawierający wyłącznie pięć wartości `u64`, możliwy do rozgłoszenia między rdzeniami przez siatkę `hio`; `table_id == 0` oznacza wyczyszczenie całego bufora, pozostałe wartości usuwają tylko tabelę docelową. `apply_invalidation` korzysta wyłącznie z `&self`.
- `MetaStream::invalidation`: projekcja zdarzeń CDC z dziewięcio­bajtowego zakresu metadanych na komunikaty wygaszania; klucze niemetadataowe są pomijane bez żadnego przydziału pamięci.

### Model metadanych

- `ColumnMeta`: `col_id >= 1`, `default_val` umożliwia dodanie kolumny w Row v2 bez przepisowywania wierszy; `attgenerated` rozróżnia kolumny zwykłe, generowane przechowywane i generowane wirtualne.
- `ConstraintMeta`: obsługuje pierwszorzędowe ograniczenie `NOT NULL` w PostgreSQL 17+ (`contype = 'n'`) oraz `conenforced`, `conperiod`.
- `IndexMeta`: przechowuje bajty wyrażenia indeksowego, `nulls_not_distinct`, kolumny `INCLUDE` oraz stan online.
- `OrgMeta`: `timeout_ceiling` jest autorytetem najwyższego poziomu organizacji, `max_conn` ogranicza liczbę połączeń organizacji (`0` oznacza brak limitu), `require_tls` wymusza TLS dla danej organizacji.
- `DatabaseMeta`: poza nazwą bazy, właścicielem i informacjami o porządkowaniu, dodano `timeout_ceiling` i `max_conn`; przy zapisie nie mogą być szersze niż w organizacji nadrzędnej.
- `RoleMeta`: przechowywane według `(org_id, role_id)`, indeks nazw według `(org_id, name)`; zawiera `scope`, `allowed_db_id`, flagi logowania oraz tworzenia baz/roli/audytu/replikacji, `conn_limit`, `rolvaliduntil`, parametr weryfikacji SCRAM i `timeout_ceiling`. Różne organizacje mogą posiadać role o tej samej nazwie, np. `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: przy zapisie weryfikuje się, że warstwa podrzędna nie jest szersza niż organizacja; przekroczenie limitu zwraca SQLSTATE `42501`, rola o tej samej nazwie w tej samej organizacji zwraca `42710`; tworzenie i zmiana nazwy gwarantują unikalność indeksu nazw przez asercję nieistnienia, a usuwanie i zmiana nazwy synchronizują indeks nazw.
- `TableMeta.tier_policy`: polityka warstwiczenia danych (ciepłe/zimne) i strategia zapisu, domyślnie `HOT_ONLY`.
- `DatabaseMeta`: uzupełniono o `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Kodowanie ma jeden kanoniczny kompaktowy format: stałe pola rdzeniowe z opcjonalnym ogonem TLV dialektowym. Kolumny tablicowe zachowują jednocześnie dwa przedstawienia: konkretne `*Array` oraz `AnyArray + elem_type`; `elem_type` jest odwracalne bez strat.
- Wszystkie złożone operacje zapisu wykonują czytanie, weryfikację i wstępną aktualizację w ramach tego samego `start_ts`; `register_table` przed zapisem rejestruje zaobserwowany poziom nieaktualności, a po zatwierdzeniu wypełnia pamięć podręczną według świeżości.
