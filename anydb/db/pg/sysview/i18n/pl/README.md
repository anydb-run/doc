# anydb_sysview

Wirtualny katalog systemowy PostgreSQL 19: w czasie rzeczywistym syntezuje `pg_catalog` i `information_schema`, bez zapisu na dysk, bez kopiowania, bez czekania na synchronizację.

Rozwiązuje problem rozbudowy tabel systemowych w scenariuszu wielu organizacji: milion tabel nie generuje miliona wierszy w katalogu fizycznym, a obiekty widoczne dla klienta zawsze odpowiadają bieżącemu katalogowi.

## Skanowanie

`VirtualSysTableScan` wypływa wiersze strumieniowo, blok po bloku. Podczas wyliczania zużycie pamięci pozostaje stałe; predykaty `oid = X`, `attrelid = X` lub `(relnamespace, relname)` są interpretowane jako pojedyncze wyszukiwanie punktowe `SYS_META_OID`, bez przechodzenia przez całą przestrzeń nazw.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` w `SessionAuth` określa fizyczny zakres widoczności: role na poziomie bazy danych mają tylko odczyt do bieżącej bazy, administratorzy organizacji mają odczyt do całej organizacji, a superużytkownicy klastra działają między organizacjami. Izolacja międzyorganizacyjna nie opiera się na klauzuli `WHERE` w SQL.

Słowniki statyczne są generowane w czasie kompilacji: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` i inne; zapytania nie alokują pamięci na stercie.

## Nadpisywanie katalogu

- Katalog podstawowy obejmuje ewolucję kolumn w PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` odzwierciedlająca przełącznik bezpieczeństwa wierszy tabeli, `pg_attribute.attgenerated`, a także ukryte `tableoid` i `xmin`.
- OID sekwencji, ograniczeń, wartości domyślnych, polityk i wyzwalaczy są przydzielane z tej samej tabeli przydziału na poziomie migawki, w stałej kolejności: nasienie FNV-1a z sondowaniem liniowym, najpierw zachowywane są już zapisane OID, dzięki czemu wiele obiektów nigdy nie otrzymuje zduplikowanego numeru.
- `pg_roles`, `pg_user`, `pg_authid` oraz `pg_db_role_setting` są syntezowane na podstawie katalogu ról organizacyjnych: limity połączeń, okresy ważności i flagi uprawnień są pobierane z metadanych ról, a limity czasu wygaśnięcia dla baz danych i ról są odpowiednio rzutowane na wiersze ustawień; gdy źródło nie dostarcza metadanych ról, stosuje się rolę samej sesji.
- `pg_database.datconnlimit` odzwierciedla limit połączeń dla bazy danych; wartość `0` (dziedziczony/bez ograniczenia) jest mapowana na `-1`.
- Widoki monitorujące obejmują pulpity nawigacyjne i drzewa obiektów w pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` i inne. `rolbypassrls` odzwierciedla rzeczywistą właściwość `BYPASSRLS` roli; dla superużytkownika wartość domyślna to `true`.
- Pełny zestaw `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` i inne.
- `pg_trigger` generuje wewnętrzne wiersze wyzwalaczy na podstawie kluczy obcych; `pg_policy`/`pg_policies` rzutują polecenia polityk, tryb luźny lub restrykcyjny oraz listę ról, przy czym `pg_policies.schemaname` jest rozwiązywany na podstawie schematu, do którego należy tabela; `information_schema.triggers` i `information_schema.sequences` są syntezowane w czasie rzeczywistym z katalogów tabel i sekwencji.

## Widoki rozliczeniowe

Od `pg_stat_org_usage` (9001) do `pg_billing_current` (9005) znajdują się tylko do odczytu widoki wirtualne o zerowym zapotrzebowaniu na pamięć na organizację

`storage_byte_sec` wykorzystuje `u128` i opóźnione rozliczenie: nieaktywne bazy danych nie zapisują pustych pojemników, a podczas odczytu bieżący rozmiar logiczny mnoży się przez upływające sekundy. `pg_stat_org_usage` agreguje wszystkie widoczne bazy danych należące do tej samej organizacji w jednym wierszu; `storage_gb_month` i `storage_gib_month` w `pg_billing_current` są również obliczane na podstawie rozliczonych bajtosekund.

## Funkcje systemowe

`SysFuncEval` ocenia `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` oraz funkcje uprawnień i opisu. Deskryptory wyzwalaczy, reguł i partycji są odpytywane według OID za pomocą opcjonalnych metod `MetaSource`; wyszukiwanie indeksów i ograniczeń obejmuje widoczny zakres sesji (administratorzy organizacji i superużytkownicy klastra mogą działać między bazami), a w przypadku braku zwracany jest błąd „nie znaleziono". `pg_get_viewdef` akceptuje również OID widoku; `pg_database_size` wyszukuje w bieżącej widocznej bazie danych i uwzględnia bajty indeksów. Zmiany wprowadzone przez `set_config` są widoczne w ramach tej samej sesji.
