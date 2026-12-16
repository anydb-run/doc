# anydb_pg_repl

Стандарт PostgreSQL 19 болон TiKV хоорондын хоёр талт логик репликаци.

Гадагш чиглэсэн чиглэлд TiKV CDC-г `pgoutput` v1–v4 болгон хөрвүүлдэг; өөрчлөлт оруулаагүй PostgreSQL 19 реплика нь `anydb` руу шууд `CREATE SUBSCRIPTION` гүйцэтгэж болно.

Дотогш чиглэсэн чиглэл нь стандарт үндсэн инстанцыг хэрэглэж, өөрчлөгдөөгүй TOAST баганагуудыг хадгалж, гарч буй CDC-ийн бичлэгийг үндсэн инстанц руу буцааж илгээхээс сэргийлэхээр тус бүр тэмдэглэдэг.

## Гадагш чиглэл

`LsnTsoCodec` нь TiKV-ийн commit timestamp-ыг PostgreSQL-ийн гурван байрлалд дүрслэн хөрвүүлдэг:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Энэ дүрслэн хөрвөлт TSO-ийн доод 59 битийн дээр нийт эрэмбэ үүсгэнэ. Ачаалагдах үед `assert_commit_ts` нь цонхны хүрээнд багтахгүй timestamp-уудыг татгалзана.

`PrimaryKeepalive.wal_end` нь `(min_unflushed_commit_ts - 1) << 1`-ээс хэтрэхгүй; heartbeats нь репликад хараахан хүргэгдээгүй транзакциудыг хэзээ ч баталгаажуулахгүй.

`ReplHandlerSpi` нь `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` болон `START_REPLICATION ... LOGICAL`-ыг боловсруулна. `systemid` нь `hash64(pd_cluster_id, keyspace_id)` гэж тохируулагдсан тул PD-ийн таних мэдээллийг ил гаргахгүй.

`START_REPLICATION` дээрх `streaming`, `two_phase`, `messages` сонголтуудыг `StreamSetup` болон publish stream руу хуучнаар нь дамжуулна. `streaming` нь `proto_version` ≥ 2 шаарддаг; `two_phase` нь ≥ 3 шаарддаг бөгөөд слот үүсгэх үед `two_phase`-ыг идэвхжүүлсэн байх ёстой, эс бөгөөс протоколын алдаа буцаана.

Слотын төлөвийг `SYS_REPL_SLOT` руу бичнэ; lease epoch нь монотоноор нэмэгдэнэ. Эзэмших, баталгаажуулах, суллах бүх үйлдэл нь өмнө нь уншсан мөр дээрх compare-and-put бичлэгүүд тул хоёр ажилтан ижил epoch-ыг зэрэг эзэмшиж чадахгүй; хуучин ажилтан `LeaseFenced` хүлээн авч, аль хэдийн баталгаажсан байрлалыг давтан бичихгүй. `StandbyStatusUpdate` бүр PD-ийн `SetGCBarrier`-ыг `confirmed_commit_ts - 1`-ээр дуудаж, keyspace префикстэй `anydb_ks{id}_slot_{id}` гэж танигдах GC barrier суулгана.

`SYS_REPL_SNAPSHOT` нь `SNAPSHOT 'export' | 'use' | 'nothing'`-ийн кластер түвшний бүртгэлүүдийг хадгалдаг тул ямар ч цөмийн `tablesync` ажилтан ижил `snapshot_ts`-ыг уншиж чадна. Snapshot экспортолх үед эхний `COPY` дуусахаас өмнө GC-ээр устгагдахаас сэргийлэхийн тулд PD-ийн үйлчилгээний safe point-ыг мөн бүртгэнэ.

## Frame

`ResolvedHeap` нь `SYS_META_OBJ` / `SYS_DDL_JOB` үйл явдлуудтай хамт өгөгдлийн урсгалуудыг `(commit_ts, start_ts)`-аар эрэмбэлсэн нэг дараалалд нэгтгэнэ.

- Mode A-ийн `TRUNCATE` нь өөрийн commit timestamp дээр `Truncate ('T')`-г явуулж, мэдүүлгийн `CASCADE` болон `RESTART IDENTITY` сонголтын битүүдийг дагуулж, хуучин scope-уудыг бүртгэн, `old_scope_id`-ийн deferred-deletion key-г дарж өнгөрнө.
- Өргөтгөлийн төрлүүд (`i8..u128`, `vector`) өөрсдийг нь лавладаг эхний `Relation ('R')`-ийн өмнө `Type ('Y')`-г явуулна.
- `Relation` нь зөвхөн `0x01` primary-key flag-ыг тогтооно; `NOT NULL` болон default утгуудыг replica catalog хангана.
- Хүйтэн алдагдалтай `OldValue`-г `commit_ts - 1` дээр хайна; хэрэв тэр ч бас байхгүй бол алдаа гаргана — update-уудыг хэзээ ч insert гэж үздэггүй.
- v4 abort record-ууд 24 bait-ын `abort_lsn` / `abort_time`-г агуулна.
- Transaction-уудыг мөр мөрөөр явуулна; мөр хооронд send queue-г flush хийж, нэг stream хамгийн ихдээ 64 MiB (`ReplConfig::max_buffer_len`) buffer хийнэ.

## Орж ирэх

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

`SslMode` нь `disable`, `allow`, `prefer`, `require`, `verify-ca`, болон `verify-full`-ыг хүлээн авна.

`PgReplSubscriber` нь `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, эхний `COPY`, болон `START_REPLICATION ... (origin 'none', proto_version '4')`-ыг дараалан гүйцэтгэнэ. `applied_lsn` нь сүүлд persist хийгдсэн commit position-ыг өгдөг бөгөөд caller нь түүнийг persist хийж, дахин холбогдсоны дараа `resume_from` руу дамжуулж болно.

`InboundState` нь хүлээн авсан message-уудыг `InboundSink` руу хэрэглэнэ. `Origin` нь хамгийн сүүлийн upstream source position-ыг бүртгэж, хэрэглэгдэн дуусна; `Message` нь state-ыг өөрчлөхгүйгээр хэрэглэгдэн дуусна; `BeginPrepare` нь хоёр үе шаттай transaction нээнэ, харин `Prepare` нь `InboundSink::prepare` руу шилжүүлнэ. `'u'` column таарвал эхлээд одоогийн мөрийг TiKV-ээс уншиж, анхны утгыг буцаан бичнэ — түүнийг хэзээ ч `NULL` гэж бичихгүй.

Persistence hook нь мөн `session_replication_role = replica`-г хүлээн авна; engine нь transaction бүрийг `REPL_INBOUND_SOURCE = 1` гэж тамгална, энэ нь outbound `filter_loop`-той хослон хоёр талт zero-loop үүсгэнэ.

## Backend-ийн зааг

`ReplBackend` нь цорын ганц storage contract юм. Deployment layer нь түүнийг keyspace client, catalog cache, болон PD client-ээр хэрэгжүүлнэ; `pg/repl` нь `pg/server`-ийн доор байрлаж, зөвхөн `pg/spi`-ээс хамаарна.

`PgReplService` нь `ReplHandlerSpi`-ийг хэрэгжүүлнэ. Холболтыг серверийн тал барьж үлдэх бөгөөд PostgreSQL 19-ийн `tablesync` шаардлагын дагуу SQL болон репликацийн командуудыг холиж, зөв чиглүүлнэ.

## Хязгаарлалтууд

- Физик репликацийн командуудыг (`BASE_BACKUP`, `UPLOAD_MANIFEST`) татан хаяна.
- `REPLICA IDENTITY NOTHING` тохиргоотой хүснэгтүүд дээрх `DELETE`-ийг татан хаяна: `pgoutput` нь түлхүүрийн кортежийг өгч чадахгүй.
- `prefer` нь эхлээд TLS-ийг туршиж, сервер шинэчлэлтийг татгалзсан тохиолдолд л энгийн текст рүү буцна; `allow` нь эхлээд энгийн текстийг туршиж, сервер энгийн текстийг татгалзсан тохиолдолд TLS-ээр дахин оролдоно. Баталгаажуулалтын алдааг дахин оролдохгүй.
- Хөдөлгүүр нь бэкэндээс тусгаарлагдсан; TiKV адаптерыг PostgreSQL 19 контейнертэй холбон иж бүрэн туршилт хийх нь байршуулалт болон интеграцийн давхаргын хариуцлагад хамаарна.
