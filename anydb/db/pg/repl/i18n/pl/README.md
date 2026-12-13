# anydb_pg_repl

Dwukierunkowa replikacja logiczna między standardowym PostgreSQL 19 a TiKV.

W kierunku wychodzącym TiKV CDC jest konwertowane na `pgoutput` w wersjach v1–v4, a niezmieniona replika PostgreSQL 19 może bezpośrednio wykonać `CREATE SUBSCRIPTION` dla `anydb`.

W kierunku przychodzącym konsumowane są dane ze standardowej bazy głównej, zachowywane są niezmienione kolumny TOAST, a każda operacja zapisu jest oznaczana tagiem, aby zapobiec sytuacji, w której wychodzące CDC odesłałoby zapis z powrotem do bazy głównej.

## Kierunek wychodzący

`LsnTsoCodec` mapuje znacznik czasu zatwierdzenia w TiKV na trzy pozycje w PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Mapowanie to zapewnia całkowitą kolejność w dolnych 59 bitach TSO. Podczas uruchamiania `assert_commit_ts` odrzuca znaczniki czasu wykraczające poza okno.

`PrimaryKeepalive.wal_end` nie przekracza `(min_unflushed_commit_ts - 1) << 1`, dzięki czemu sygnały odświeżające nie potwierdzają transakcji, które nie zostały jeszcze dostarczone do repliki.

`ReplHandlerSpi` obsługuje `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` oraz `START_REPLICATION ... LOGICAL`. `systemid` jest obliczane jako `hash64(pd_cluster_id, keyspace_id)` i nie ujawnia identyfikatora PD.

Opcje `streaming`, `two_phase` i `messages` z `START_REPLICATION` są przekazywane bez zmian do `StreamSetup` i strumienia publikacji. `streaming` wymaga co najmniej `proto_version` 2, a `two_phase` — co najmniej 3 oraz włączonej opcji `two_phase` w momencie tworzenia slotu; w przeciwnym razie zwracany jest błąd protokołu.

Stan slotu jest zapisywany w `SYS_REPL_SLOT`, a epoka najmu rośnie monotonicznie. Pobieranie, potwierdzanie i zwalnianie odbywają się poprzez operacje compare-and-put na odczytanych wierszach, więc dwa workerzy nie mogą jednocześnie wygrać tej samej epoki; stary worker otrzyma `LeaseFenced` i nie nadpisze potwierdzonej pozycji. Każde `StandbyStatusUpdate` wywołuje w PD `SetGCBarrier` z wartością `confirmed_commit_ts - 1`, instalując barierę GC oznaczoną jako `anydb_ks{id}_slot_{id}` z prefiksem keyspace.

`SYS_REPL_SNAPSHOT` przechowuje na poziomie klastra zapisy `SNAPSHOT 'export' | 'use' | 'nothing'`, a `tablesync` worker działający na dowolnym rdzeniu może odczytać ten sam `snapshot_ts`. Podczas eksportu migawki rejestrowany jest również bezpieczny punkt usługi PD, aby zapobiec jej usunięciu przez GC przed zakończeniem początkowego `COPY`.

## Ramki

`ResolvedHeap` łączy strumień danych oraz zdarzenia `SYS_META_OBJ` / `SYS_DDL_JOB` w jedną sekwencję według `(commit_ts, start_ts)`.

- W trybie A polecenie `TRUNCATE` wysyła `Truncate ('T')` ze swoim znacznikiem czasu zatwierdzenia, zawierając bity opcji `CASCADE` i `RESTART IDENTITY` z instrukcji, rejestruje wycofane stare zakresy oraz blokuje klucze opóźnionego usuwania o `old_scope_id`.
- Typy rozszerzone (`i8..u128`, `vector`) są wysyłane jako `Type ('Y')` przed pierwszą referencją do nich w `Relation ('R')`.
- `Relation` ustawia jedynie flagę klucza głównego `0x01`; informacje o `NOT NULL` i wartościach domyślnych dostarcza katalog repliki.
- Brakująca w trybie zimnym `OldValue` jest odpytywana dla `commit_ts - 1`; jeśli nadal jej nie ma, zgłaszany jest błąd — aktualizacja nigdy nie jest traktowana jako wstawienie.
- Zapisy anulowania w wersji v4 zawierają 24 bajty `abort_lsn` / `abort_time`.
- Transakcje są generowane wiersz po wierszu, a między wierszami kolejka wysyłania jest opróżniana; pojedynczy strumień może buforować maksymalnie 64 MiB (`ReplConfig::max_buffer_len`).

## Kierunek przychodzący

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` akceptuje wartości `disable`, `allow`, `prefer`, `require`, `verify-ca` i `verify-full`.

`PgReplSubscriber` kolejno wykonuje `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, początkowe `COPY` oraz `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` podaje ostatnie zapisane na dysku miejsce zatwierdzenia; wywołujący może je trwale zapisać i przekazać do `resume_from` po ponownym połączeniu.

`InboundState` stosuje otrzymane komunikaty w `InboundSink`. `Origin` rejestruje najnowsze miejsce źródła w górę strumienia i konsumuje dane, `Message` jest konsumowany bez zmiany stanu, `BeginPrepare` rozpoczyna transakcję dwufazową, a `Prepare` przekazuje ją dalej do `InboundSink::prepare`. W przypadku napotkania kolumny `'u'` najpierw odczytywany jest bieżący wiersz w TiKV, a następnie zapisywana jest jego oryginalna wartość — nigdy nie jest ona zastępowana przez `NULL`.

Podczas zapisu na dysk otrzymywany jest również `session_replication_role = replica`, a silnik oznacza każdą transakcję flagą `REPL_INBOUND_SOURCE = 1`, co w połączeniu z wychodzącym `filter_loop` tworzy dwukierunkową pętlę o zerowym zwrocie.

## Granice backendu

`ReplBackend` stanowi jedyną umowę dotyczącą przechowywania danych. Warstwa wdrożeniowa implementuje ją za pomocą klienta keyspace, pamięci podręcznej katalogu i klienta PD; `pg/repl` znajduje się pod `pg/server` i zależy wyłącznie od `pg/spi`.

`PgReplService` implementuje `ReplHandlerSpi`; połączenie nadal jest utrzymywane przez serwer, który zgodnie z wymaganiami `tablesync` w PostgreSQL 19 miesza routowanie SQL z poleceniami replikacji.

## Ograniczenia

- Odmowa wykonania poleceń fizycznej replikacji (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` na tabelach z `REPLICA IDENTITY NOTHING` zostanie odrzucone: `pgoutput` nie może dostarczyć krotki klucza.
- `prefer` najpierw próbuje TLS, a jedynie gdy serwer odrzuci uaktualnienie, cofa się do jawnych danych; `allow` najpierw próbuje jawne dane, a gdy serwer je odrzuci, ponawia próbę przez TLS. Niepowodzenie uwierzytelniania nie skutkuje ponowną próbą.
- Silnik jest rozłączony z warstwą backendową; testy end-to-end adaptera TiKV z kontenerem PostgreSQL 19 należą do warstwy wdrożenia i integracji.
