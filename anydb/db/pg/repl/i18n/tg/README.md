# anydb_pg_repl

Репликацияи мантиқии дуҷониба байни PostgreSQL 19-и стандартӣ ва TiKV.

Дар самти баромадан `TiKV CDC` ба `pgoutput` v1–v4 табдил дода мешавад; нусхаи зерии PostgreSQL 19-и тағйирнаёфта метавонад бевосита ба `anydb` фармони `CREATE SUBSCRIPTION`-ро иҷро кунад.

Дар самти даромадан нусхаи асосии стандартӣ истеъмол шуда, сутунҳои TOAST-и тағйирнаёфта нигоҳ дошта мешаванд ва ба ҳар навишт тамға гузошта мешавад, то `CDC`-и баромадан навиштро ба нусхаи асосӣ барнагардонад.

## Самти баромадан

`LsnTsoCodec` тамғаи вақти тасдиқи TiKV-ро ба се мавқеи PostgreSQL мувофиқ месозад:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ин мувофиқсозӣ дар 59 бити поёнии TSO тартиби комилро ташкил медиҳад. Ҳангоми оғоз бо `assert_commit_ts` тамғаҳои вақти берун аз тиреза рад карда мешаванд.

`PrimaryKeepalive.wal_end` аз `(min_unflushed_commit_ts - 1) << 1` зиёд намешавад; сигналҳои дилӣ муомилаҳое, ки ҳанӯз ба нусхаи зерӣ нарасидаанд, тасдиқ намекунанд.

`ReplHandlerSpi` фармонҳои `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ва `START_REPLICATION ... LOGICAL`-ро коркард мекунад. `systemid` аз `hash64(pd_cluster_id, keyspace_id)` гирифта мешавад ва шиносаи PD-ро ошкор намекунад.

Ихтиёриёти `streaming`, `two_phase` ва `messages`-и `START_REPLICATION` бе тағйир ба `StreamSetup` ва ҷараёни пахш ворид мешаванд. `streaming` талаб мекунад, ки `proto_version` на камтар аз 2 бошад; `two_phase` бошад, на камтар аз 3 бошад ва ҳангоми сохтани слот `two_phase` фаъол карда шуда бошад, вагарна хатои протокол бармегардад.

Ҳолати слот ба `SYS_REPL_SLOT` навишта шуда, epoch-и иҷора пайваста афзоиш меёбад. Гирифтан, тасдиқ кардан ва озод кардан ҳама бо навишти `compare-and-put` ба сатрҳои хондашуда анҷом дода мешаванд; ду worker наметавонанд ҳамзамон epoch-и якхелаеро ба даст оранд. Worker-и кӯҳна `LeaseFenced`-ро мегирад ва мавқеи тасдиқшударо иваз намекунад. Ҳар як `StandbyStatusUpdate` бо `confirmed_commit_ts - 1` ба PD фармони `SetGCBarrier`-ро фиристода, Barrier-и GC-ро насб мекунад; он бо префикси keyspace ҳамчун `anydb_ks{id}_slot_{id}` шинохта мешавад.

`SYS_REPL_SNAPSHOT` сабти `SNAPSHOT 'export' | 'use' | 'nothing'`-ро дар сатҳи кластер нигоҳ медорад; ҳар як `tablesync` worker дар ҳар як هستа метавонад ҳамон `snapshot_ts`-ро бихонад. Ҳангоми содир кардани snapshot нуқтаи амнияти хидмати PD низ сабт мешавад, то он пеш аз анҷоми `COPY`-и ибтидоӣ аз ҷониби GC нест карда нашавад.

## Фреймҳо

`ResolvedHeap` ҷараёни додаҳо ва ҳодисаҳои `SYS_META_OBJ` / `SYS_DDL_JOB`-ро мувофиқи `(commit_ts, start_ts)` ба як силсилаи мутартиб муттаҳид мекунад.

- `TRUNCATE`-и режими A дар тамғаи вақти тасдиқи худ `Truncate ('T')`-ро мефиристад, битҳои ихтиёриёти `CASCADE` ва `RESTART IDENTITY`-и иборо ҳамроҳ мекунад, доираҳои кӯҳнаи хориҷшударо сабт мекунад ва калимаҳои ҳазфи таъхиридоштаи `old_scope_id`-ро маҳдуд мекунад.
- Навъҳои васеъшуда (`i8..u128`, `vector`) пеш аз нахустин `Relation ('R')`, ки ба онҳо истинод мекунад, `Type ('Y')`-ро мефиристанд.
- `Relation` танҳо аломати калиди асосии `0x01`-ро муқаррар мекунад; `NOT NULL` ва қиматҳои пешфарз аз каталоги нусхаи зерӣ таъмин карда мешаванд.
- `OldValue`-и дар ҳолати сард ноёфта дар `commit_ts - 1` аз нав ҷустуҷӯ карда мешавад; агар ҳанӯз ҳам ноёфта бошад, хато ба вуҷуд меояд ва навсозӣ ҳеҷ гоҳ ҳамчун воридкунӣ қабул карда намешавад.
- Сабти бекоршавии v4 24 байт `abort_lsn` / `abort_time`-ро дар бар мегирад.
- Муомила сатр ба сатр тавлид мешавад ва байни ҳар сатр навбати фиристодан холӣ карда мешавад; як ҷараён ҳадди аксар 64 MiB-ро (`ReplConfig::max_buffer_len`) буфер мекунад.

## Самти даромадан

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

`SslMode` қиматҳои `disable`, `allow`, `prefer`, `require`, `verify-ca` ва `verify-full`-ро қабул мекунад.

`PgReplSubscriber` пайдарпай `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY`-и ибтидоӣ ва `START_REPLICATION ... (origin 'none', proto_version '4')`-ро иҷро мекунад. `applied_lsn` охирин мавқеи тасдиқшудаи ба диск навишташударо нишон медиҳад; тарафи талабкунанда метавонад онро доимӣ нигоҳ дорад ва пас аз дубора пайвастшавӣ ба `resume_from` интиқол диҳад.

`InboundState` паёмҳои қабулшударо ба `InboundSink` татбиқ мекунад. `Origin` охирин мавқеи манбаи болоиро сабт карда, истеъмол мекунад; `Message` истеъмол мешавад, вале ҳолатро тағйир намедиҳад; `BeginPrepare` муомилаи думарҳилавиро оғоз мекунад ва `Prepare` онро ба `InboundSink::prepare` супорад. Ҳангоми рӯ ба рӯ шудан бо сутуни `'u'` аввал сатри кунунии TiKV хонда шуда, қимати аслӣ дубора навишта мешавад; ҳеҷ гоҳ `NULL` навишта намешавад.

Ҳангоми навиштан ба диск, агар ҳамзамон `session_replication_role = replica` қабул шавад, муҳаррик ба ҳар муомила `REPL_INBOUND_SOURCE = 1`-ро мегузорад; ин бо `filter_loop`-и самти баромадан як ҳалқаи дуҷонибаи бе гардиши бозгашт ташкил медиҳад.

## Сарҳади қафо

`ReplBackend` ягона шартномаи нигоҳдорӣ мебошад. Қабати ҷойгиршавӣ онро бо мизоҷи keyspace, кэши каталог ва мизоҷи PD амалӣ мекунад; `pg/repl` дар поёни `pg/server` ҷойгир буда, танҳо ба `pg/spi` такя мекунад.

`PgReplService` `ReplHandlerSpi`-ро амалӣ мекунад; пайвастшавиро ҳанӯз сервер нигоҳ медорад ва он мувофиқи талаботи `tablesync`-и PostgreSQL 19 SQL ва дастурҳои репликациониро омехта роҳнамоӣ мекунад.

## Маҳдудиятҳо

- Фармоишҳои нусхабардории физикӣ (`BASE_BACKUP`, `UPLOAD_MANIFEST`) рад карда мешаванд.
- `DELETE` дар ҷадвалҳои дорои `REPLICA IDENTITY NOTHING` рад карда мешавад: `pgoutput` наметавонад корти калирро пешниҳод кунад.
- `prefer` аввал TLS-ро истифода мебарад ва танҳо ҳангоми рад кардани навсозӣ аз ҷониби сервер ба матни одӣ мегузарад; `allow` аввал матни одиро истифода мебарад ва ҳангоми рад кардани матни одӣ аз ҷониби сервер бо TLS аз нав кӯшиш мекунад. Дар сурати нокомии тасдиқ аз нав кӯшиш намешавад.
- Муҳаррик ва қисми қафо аз ҳам ҷудо шудаанд; санҷиши саросарии адаптери TiKV бо контейнери PostgreSQL 19 ба қабати ҷойгиркунӣ ва якҷояшавӣ тааллуқ дорад.
