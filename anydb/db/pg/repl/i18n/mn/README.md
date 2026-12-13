# anydb_pg_repl

Стандарт PostgreSQL 19 болон TiKV-ийн хоорондын хоёр чиглэлт логик репликаци.

Гарах чиглэлд TiKV CDC-г `pgoutput` v1–v4 болгон хөрвүүлнэ. Өөрчлөлтгүй PostgreSQL 19 дагуул сервер нь `anydb` дээр шууд `CREATE SUBSCRIPTION` гүйцэтгэж чадна.

Орох чиглэлд стандарт гол серверийн өгөгдлийг хэрэглэж, өөрчлөгдөөгүй TOAST баганадыг хадгална. Мөн бичлэг бүрд тэмдэглэгээ тавьж, гарах CDC-ийн бичлэгийг гол сервер рүү буцааж илгээхээс сэргийлнэ.

## Гарах чиглэл

`LsnTsoCodec` нь TiKV-ийн нэг commit timestamp-ыг PostgreSQL-ийн гурван байршилд харгалзуулна:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Энэ харгалзуулалт TSO-ийн доод 59 битэд бүрэн дараалал үүсгэнэ. Ачаалах үед `assert_commit_ts` ашиглан цонхны хугацаанаас гадуурх timestamp-ыг татан буулгана.

`PrimaryKeepalive.wal_end` нь `(min_unflushed_commit_ts - 1) << 1`-ээс хэтрэхгүй бөгөөд heartbeat нь дагуул серверт хүрээгүй транзакцийг баталгаажуулахгүй.

`ReplHandlerSpi` нь `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` болон `START_REPLICATION ... LOGICAL`-ыг боловсруулна. `systemid` нь `hash64(pd_cluster_id, keyspace_id)`-аас авна бөгөөд PD-ийн таних тэмдгийг ил гаргахгүй.

`START_REPLICATION`-ийн `streaming`, `two_phase` болон `messages` сонголтуудыг өөрчлөлтгүйгээр `StreamSetup` болон зарлах урсгал руу оруулна. `streaming`-д `proto_version` дор хаяж 2, `two_phase`-д дор хаяж 3 байх шаардлагатай; мөн слотыг үүсгэхдээ `two_phase`-ийг идэвхжүүлсэн байх ёстой. Эс тэгвэл протоколын алдаа буцаана.

Слотын төлөвийг `SYS_REPL_SLOT` руу бичиж, түрээсийн epoch нь монотоноор нэмэгдэнэ. Олж авах, баталгаажуулах болон суллуулах үйлдэл бүр уншсан мөр дээр compare-and-put бичлэг хийдэг тул хоёр worker ижил epoch-ыг зэрэг хүлээн авч чадахгүй. Хуучин worker `LeaseFenced` алдаа авч, баталгаажсан байршлыг давтан бичихгүй. `StandbyStatusUpdate` бүрийн үед `confirmed_commit_ts - 1`-ээр PD-ийн `SetGCBarrier`-ыг дуудаж GC Barrier суулгана. Тэмдэглэгээ нь keyspace префикстэй `anydb_ks{id}_slot_{id}` хэлбэртэй байна.

`SYS_REPL_SNAPSHOT` нь кластерын түвшинд `SNAPSHOT 'export' | 'use' | 'nothing'` бичлэгийг хадгална. Аль цөмийн `tablesync` worker ч ижил `snapshot_ts`-ыг уншиж чадна. Snapshot экспортолх үед PD-ийн үйлчилгээний safety point-ыг бүртгэж, анхны `COPY` дуусахаас өмнө GC-ээр устгагдахаас сэргийлнэ.

## Фрейм

`ResolvedHeap` нь өгөгдлийн урсгал болон `SYS_META_OBJ` / `SYS_DDL_JOB` үйл явдлуудыг `(commit_ts, start_ts)`-аар нэгтгэн нэг дараалал болгоно.

- A горимын `TRUNCATE` нь өөрийн commit timestamp дээр `Truncate ('T')` илгэж, мөрийн `CASCADE` болон `RESTART IDENTITY` сонголтын битүүдийг хамруулна. Мөн ашиглалтаас гарсан хуучин scope-ыг бүртгэж, `old_scope_id`-ийн хойшлуулсан устгалын түлхүүрийг хаана.
- Өргөтгөсөн төрлүүд (`i8..u128`, `vector`) тэдгээрийг эх удаа лавладаг `Relation ('R')` мөрийн өмнө `Type ('Y')` илгэнэ.
- `Relation` нь зөвхөн `0x01` гол түлхүүрийн тэмдэглэгээг тохируулна; `NOT NULL` болон default утгыг дагуул серверийн директорийн мэдээлэл хангана.
- `OldValue` хүйтнээр алга болсон бол `commit_ts - 1` дээр буцаан хайна. Тэгсэн ч олдохгүй бол алдаа гаргаж, шинэчлэлтийг хэзээ ч оруулалт гэж үзэхгүй.
- v4-ийн татан буулгалтын бичлэгт 24 байтын `abort_lsn` / `abort_time` агуулагдана.
- Транзакцийг мөр мөрөөр гаргаж, мөр бүрийн хооронд илгээх дарааллыг цэвэрлэнэ. Нэг урсгал дор хаяж 64 MiB (`ReplConfig::max_buffer_len`) буферлэж болно.

## Орох чиглэл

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

`SslMode` нь `disable`, `allow`, `prefer`, `require`, `verify-ca` болон `verify-full`-ыг хүлээн авна.

`PgReplSubscriber` нь дараах үйлдлүүдийг дараалан гүйцэтгэнэ: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, анхны `COPY` болон `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` нь дискэнд сүүлд бичигдсэн commit байршлыг өгнө. Дуудагч түүнийг тогтвортой хадгалж, дахин холбогдсоны дараа `resume_from` руу дамжуулж болно.

`InboundState` нь хүлээн авсан мессежийг `InboundSink` руу хэрэглэнэ. `Origin` нь дээд эх үүсвэрийн хамгийн сүүлийн байршлыг бүртгэж, мессежийг хэрэглэнэ. `Message` нь хэрэглэгдэх боловч төлөвийг өөрчлөхгүй. `BeginPrepare` нь хоёр үе шаттай транзакцийг эхлүүлж, `Prepare`-ийг дараа нь `InboundSink::prepare` руу шилжүүлнэ. `'u'` багана таарахад эхлээд TiKV-ийн тухайн мөрийг уншиж, дараа нь хуучин утгыг буцаан бичнэ; хэзээ ч `NULL` гэж бичихгүй.

Дискэнд бичих hook нь `session_replication_role = replica`-г мөн хүлээн авна. Тэгвэл хөдөлгүүр транзакц бүрд `REPL_INBOUND_SOURCE = 1` тэмдэглэгээ тавьж, гарах `filter_loop`-той хослон хоёр чиглэлт тэг эргэлтийг бүрдүүлнэ.

## Ар талын зааг

`ReplBackend` нь цорын ганц хадгалалтын гэрээ юм. Суулгалтын давхарга keyspace клиент, директорийн кэш болон PD клиент ашиглан түүнийг хэрэгжүүлнэ. `pg/repl` нь `pg/server`-ийн доор байрлаж, зөвхөн `pg/spi`-ээс хамаарна.

`PgReplService` нь `ReplHandlerSpi`-г хэрэгжүүлнэ. Холболтыг сервер эзэмшсээр байх бөгөөд PostgreSQL 19-ийн `tablesync`-ийн шаардлагад нийцүүлэн SQL болон репликацийн заавруудыг холиод замчилна.

## Хязгаарлалт

- Физик хуулбарлах заавруудыг (`BASE_BACKUP`, `UPLOAD_MANIFEST`) татгалзана.
- `REPLICA IDENTITY NOTHING` тохиролцоотой хүснэгт дээрх `DELETE` татгалзагдана: `pgoutput` нь түлхүүрийн кортежийг өгч чадахгүй.
- `prefer` нь эхлээд TLS ашиглах; зөвхөн сервер шинэчлэлтийг татгалзсан үед л нээлттэй текст рүү буцна. `allow` нь эхлээд нээлттэй текст ашиглах; сервер нээлттэй тексийг татгалзвал TLS ашиглан дахин оролдоно. Нотлох бүтэлгүйтэлд дахин оролдохгүй.
- Хөдөлгүүр болон арын хэсэг нь хоорондоо салсан; TiKV адаптер болон PostgreSQL 19 контейнерийн эцсээс эцэс хүртэлх тестүүд байршуулалт болон интеграцийн давхаргад хамаарна.
