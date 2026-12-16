# anydb_pg_repl

Репликатсияи мантиқии дупараҳ байни PostgreSQL 19-и стандартӣ ва TiKV.

Самти хориҷшаванда CDC-и TiKV-ро ба `pgoutput` v1–v4 табдил медиҳад; репликаи PostgreSQL 19-и тағйирнаёфта метавонад мустақиман бар `anydb` фармони `CREATE SUBSCRIPTION`-ро иҷро кунад.

Самти дохилшаванда primary-и стандартиро истеъмол мекунад, унвурҳои TOAST-и тағйирнаёфаро нигоҳ медорад ва ба ҳар навишт нишона мезанад, то CDC-и хориҷшаванда навишҳоро боз ба primary нагардонад.

## Хориҷшаванда

`LsnTsoCodec` вақти commit-и TiKV-ро ба се мавқеи PostgreSQL нигарониш мекунад:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ин нигарониш тартиби умумиро дар 59 бити поёнии TSO ташкил медиҳад. Дар оғоз, `assert_commit_ts` вақтҳоеро, ки аз масоҳати муайян берунанд, рад мекунад.

`PrimaryKeepalive.wal_end` аз `(min_unflushed_commit_ts - 1) << 1` зиёд нест; heartbeat-ҳо ҳеҷ гоҳ муомилатҳое, ки ҳанӯз ба реплика расонида нашудаанд, тасдиқ намекунанд.

`ReplHandlerSpi` фармонҳои `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ва `START_REPLICATION ... LOGICAL`-ро дастрасӣ мекунад. `systemid` ба `hash64(pd_cluster_id, keyspace_id)` муайян карда шудааст, ҳувиатияти PD-ро намоён накарда.

Имконоти `streaming`, `two_phase` ва `messages` дар `START_REPLICATION` бе тағйирот ба `StreamSetup` ва ҷараёни пахшиш гузашта мешаванд. `streaming` `proto_version`-и ≥ 2-ро талаб мекунад; `two_phase` ≥ 3-ро ва он ки `two_phase` дар ҳангоми эҷоди слот фаъол карда шуда бошад, талаб мекунад, агар на, хатои протокол баргашта мешавад.

Ҳолати слот ба `SYS_REPL_SLOT` навишта мешавад; давраи ҷайра монотонан афзоиш меёбад. Гирифтани, тасдиқкунии ва озодкунии ҷайра ҳама навишҳои compare-and-put нисбат ба сатри қаблан хондашуда мебошанд, бинобар ин ду коргар ҳеҷ гоҳ дар як давра ҳамзамон бартарӣ пайдо карда наметавонанд; коргари қадимӣ `LeaseFenced`-ро гирифта, мавқеи аллакай тасдиқшударо пахл карда наметавонад. Ҳар `StandbyStatusUpdate` ба PD `SetGCBarrier`-ро бо `confirmed_commit_ts - 1` даъват мекунад, то сарҳади GC-ро муқаррар кунад, ки бо `anydb_ks{id}_slot_{id}`-и пешвозидаи keyspace шинохта мешавад.

`SYS_REPL_SNAPSHOT` сабтҳои сатҳи кластерии `SNAPSHOT 'export' | 'use' | 'nothing'`-ро нигоҳ медорад, то ки коргари `tablesync` дар яҳе ядрои метавонад ҳамон `snapshot_ts`-ро бихонад. Дар экспорти snapshot, ниҳоди бехатарии хидмати PD низ ба қайд гирифта мешавад, то `COPY`-и ибтидоӣ пеш аз хатмаш бо GC нест карда нашавад.

## Фрейм

`ResolvedHeap` ҷараёнҳои додаҳоро бо ҳодисаҳои `SYS_META_OBJ` / `SYS_DDL_JOB` ба як зерияи ягонаи мутаносиб бо `(commit_ts, start_ts)` якҷо мекунад.

- `TRUNCATE`-и режими A дар мӯҳлати commit-и худ `Truncate ('T')`-ро мебарорад, битҳои опционии `CASCADE` ва `RESTART IDENTITY`-ро бо худ мебарад, scope-ҳои кӯҳнаи бекоршударо сабт мекунад ва калиди ҷудокунии мулоҳазашудаи `old_scope_id`-ро хомӯш мекунад.
- Намвои васеъкардашуда (`i8..u128`, `vector`) пеш аз аввалин `Relation ('R')`, ки ба онҳо ишора мекунад, `Type ('Y')`-ро мефираванд.
- `Relation` танҳо нишонаи `0x01`-и калиди асосиро мегузорад; `NOT NULL` ва қиматҳои пешфарз аз каталоги копия таъмин мешаванд.
- `OldValue`-и cold-miss дар `commit_ts - 1` ҷустуҷӯ мешавад; агар ҳанӯз ноёфта бошад, хатогӣ ба вуҷуд меояд — тағйирот ҳеҷ гоҳ ба ҳайси вҷудбарорӣ надида намешаванд.
- Сатрҳои abort-и v4 24 байти `abort_lsn` / `abort_time`-ро мебаранд.
- Муомилотҳо қатор ба қатор мебароянд; навбатии фиристодан байни қаторҳо тоза карда мешавад ва як роҳак то 64 MiB (`ReplConfig::max_buffer_len`) ба хотира ҷамъ мекунад.

## Воридот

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

`PgReplSubscriber` бо тартиб `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY`-и ибтидоӣ ва `START_REPLICATION ... (origin 'none', proto_version '4')`-ро иҷро мекунад. `applied_lsn` мавқеи охирини commit-и сабтшударо нишон медиҳад, ки корбара метавонад онро ҳифз кунад ва пас аз пайвастшавии дубора ба `resume_from` убур кунад.

`InboundState` паёмҳои қабулшударо ба `InboundSink` мегузорад. `Origin` мавқеи охирини манбаи болопурро сабт мекунад ва истеъмол мешавад; `Message` бе тағйир додани ҳолат истеъмол мешавад; `BeginPrepare` муомилоти ду марҳилавиро мекушояд ва `Prepare`-ро ба `InboundSink::prepare` мусаррор мекунад. Вақте сутуни `'u'` ба даст меояд, қатори ҷорӣ аввал аз TiKV хонда мешавад ва қимати аслӣ дубора навишта мешавад — он ҳеҷ гоҳ ҳамчун `NULL` навишта намешавад.

Қанчаи ҳифзшавӣ инчунин `session_replication_role = replica`-ро қабул мекунад; муҳаррик ҳар муомилотро бо `REPL_INBOUND_SOURCE = 1` мӯҳр мезанад, ки бо `filter_loop`-и берунӣ як ҳалқаи сифрии дурангро ташкил медиҳад.

## Сарҳади backend

`ReplBackend` ягона шартномаи захира аст. Қабаки ҷойгиркунӣ онро бо муштарии фазои калидҳо, кэши каталог ва муштарии PD иҷро мекунад; `pg/repl` зери `pg/server` ҷойгир аст ва танҳо ба `pg/spi` вобаста аст.

`PgReplService` интерфейси `ReplHandlerSpi`-ро амалӣ мекунад. Пайвастшавӣ дар тарафи сервер нигоҳ дошта мешавад, ки мутобиқи талаботи `tablesync`-и PostgreSQL 19 фармонҳои SQL ва репликасиониро омехта карда, роҳнамоӣ мекунад.

## Маҳдудиятҳо

- Фармонҳои репликасияи физикӣ (`BASE_BACKUP`, `UPLOAD_MANIFEST`) рад карда мешаванд.
- `DELETE` барои ҷадвалҳое, ки `REPLICA IDENTITY NOTHING` доранд, рад карда мешавад: `pgoutput` наметавонад кортежи калидро пешниҳод кунад.
- `prefer` аввал TLS-ро санҷида, танҳо ҳангоми рад кардани сервер аз навсозӣ ба матни одӣ мегузарад; `allow` аввал матни одиро санҷида, ҳангоми рад кардани сервер аз матни одӣ бо TLS аз нав кӯшиш мекунад. Нокомии тасдиқи ҳуқуқ аз нав санҷида намешавад.
- Муҳаррик аз қисми қафо ҷудо карда шудааст; санҷиши саросарии адаптери TiKV бо контейнери PostgreSQL 19 ба қабати ҷойгиркунӣ ва якҷошавӣ тааллуқ дорад.
