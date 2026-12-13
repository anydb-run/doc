# anydb_pg_repl

Стандардна двонасочна логичка репликација меѓу PostgreSQL 19 и TiKV.

Во излезна насока TiKV CDC се претвора во `pgoutput` v1–v4, а непроменето PostgreSQL 19 репно копје директно може да изврши `CREATE SUBSCRIPTION` врз `anydb`.

Во влезна насока се консумира стандардно главно копје, се зачувуваат непроменетите TOAST-колони и се става ознака на секоја запишување за да се спречи излежниот CDC да ги врати запишувањата во главното копје.

## Излезна насока

`LsnTsoCodec` го мапира еден TiKV временски печат на потврда во три PostgreSQL-позиции:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ова мапирање го обезбедува целосниот редослед врз долните 59 бита на TSO. При стартување `assert_commit_ts` ги одбива временските печати надвор од прозорецот.

`PrimaryKeepalive.wal_end` не ја надминува вредноста `(min_unflushed_commit_ts - 1) << 1`, па потврдите за активност не потврдуваат трансакции што сè уште не се доставени до репното копје.

`ReplHandlerSpi` ги обработува `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` и `START_REPLICATION ... LOGICAL`. `systemid` ја зема вредноста `hash64(pd_cluster_id, keyspace_id)` и не го изложува PD-идентификаторот.

Опциите `streaming`, `two_phase` и `messages` од `START_REPLICATION` непроменети влегуваат во `StreamSetup` и во текот на објавување. `streaming` бара `proto_version` да биде најмалку 2, а `two_phase` најмалку 3 и да биде овозможено при создавањето на слотот; во спротивно се враќа грешка на протоколот.

Состојбата на слотот се запишува во `SYS_REPL_SLOT`, а епохата на закупот монотоно се зголемува. Добивање, потврдување и ослободување се `compare-and-put` записи врз веќе прочитаните редови; двајца работници не можат истовремено да ја освојат истата епоха; стариот работник добива `LeaseFenced` и не ги преписува веќе потврдените позиции. Секоја `StandbyStatusUpdate` повикува PD `SetGCBarrier` со `confirmed_commit_ts - 1` за да постави GC Barrier, со ознака `anydb_ks{id}_slot_{id}` со префикс на keyspace.

`SYS_REPL_SNAPSHOT` на ниво на кластер ги зачувува записите `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync` работникот на кој било процесор може да го прочита истиот `snapshot_ts`. При извоз на снимка се регистрира и безбедносна точка на PD-услугата за да се спречи отстранување од GC пред почетниот `COPY` да заврши.

## Фрејмови

`ResolvedHeap` ги спојува текот на податоците и настаните `SYS_META_OBJ` / `SYS_DDL_JOB` во една последователност според `(commit_ts, start_ts)`.

- `TRUNCATE` во режим A испраќа `Truncate ('T')` на сопствениот временски печат на потврда, со опциските битови `CASCADE` и `RESTART IDENTITY` од изјавата, ги регистрира повлечените стари опсези и ги блокира клучевите за одложено бришење на `old_scope_id`.
- Проширените типови (`i8..u128`, `vector`) испраќаат `Type ('Y')` пред првата `Relation ('R')` што ги референцира.
- `Relation` го поставува само главниот клучен флаг `0x01`; `NOT NULL` и вредностите по подразбирање ги обезбедува директориумот на репното копје.
- За студени недостаскувачки `OldValue` се врши повратна проверка на `commit_ts - 1`; ако сè уште недостасува, се пријавува грешка — ажурирањето никогаш не се третира како вметнување.
- Записите за прекинување во v4 носат 24-бајтови `abort_lsn` / `abort_time`.
- Трансакциите се генерираат ред по ред; меѓу секој ред се празни редот за испраќање; еден тек може да буферира најмногу 64 MiB (`ReplConfig::max_buffer_len`).

## Влезна насока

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

`SslMode` ги прифаќа `disable`, `allow`, `prefer`, `require`, `verify-ca` и `verify-full`.

`PgReplSubscriber` последователно ги извршува `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, почетниот `COPY` и `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` ја дава последната запишана позиција на потврда; повикувачот може да ја персистира и по повторното поврзување да ја пренесе преку `resume_from`.

`InboundState` ги применува примените пораки врз `InboundSink`. `Origin` го зачувува најновото место на горен извор и го консумира; `Message` се консумира без промена на состојбата; `BeginPrepare` ја отвора трансакцијата во две фази; `Prepare` се пренесува на `InboundSink::prepare`. При налетување на колона `'u'`, прво се чита тековниот ред од TiKV, а потоа се запишува првобитната вредност — никогаш не се запишува `NULL`.

Хукот за записување на диск истовремено ја прима `session_replication_role = replica`; механизмот на секоја трансакција ѐ ставува ознака `REPL_INBOUND_SOURCE = 1`, што заедно со излежниот `filter_loop` создава двонасочна нулта-петља.

## Граница на заден дел

`ReplBackend` е единствениот договор за складирање. Слойот за деплојмент го имплементира преку keyspace клиент, кеш за директориум и PD клиент; `pg/repl` се наоѓа под `pg/server` и зависи само од `pg/spi`.

`PgReplService` го имплементира `ReplHandlerSpi`; врската и понатаму ја држи серверот, кој ги комбинира и насочува SQL-задачите и наредбите за репликација според барањата на `tablesync` во PostgreSQL 19.

## Ограничувања

- Одбијте ги физичките репликациски инструкции (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` врз табели со `REPLICA IDENTITY NOTHING` ќе биде одбиен: `pgoutput` не може да го обезбеди клучниот кортеж.
- `prefer` прво ја користи TLS, а се враќа на нешифрирана врска само ако серверот ја одбие надградбата; `allow` прво ја користи нешифрирана врска, а ако серверот ја одбие, повторно се обидува со TLS. Неуспешна автентификација не се повторува.
- Моторот е одвоен од бекендот; крај-до-крај тестирањето на TiKV адаптерот со PostgreSQL 19 контејнер припаѓа на слојот за поставување и интеграција.
