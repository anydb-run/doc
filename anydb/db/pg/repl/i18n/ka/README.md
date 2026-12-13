# anydb_pg_repl

სტანდარული PostgreSQL 19-ისა და TiKV-ის შორის ორმხრივი ლოგიკური რეპლიკაცია.

გამომავალი მიმართულება TiKV CDC-ს `pgoutput` v1–v4-ად გარდაქმნის; შეუცვლელი PostgreSQL 19-ის რეპლიკა პირდაპირ `anydb`-ზე `CREATE SUBSCRIPTION`-ს შეასრულებს.

შემომავალი მიმართულება სტანდარულ მთავარს იწერს, ინარჩუნებს შეუცვლელ TOAST სვეტებს და თითოეულ ჩაწერას აღნიშვნას უმატებს, რათა გამომავალმა CDC-მ ჩაწერა მთავარში უკან არ დააბრუნოს.

## გამომავალი მიმართულება

`LsnTsoCodec` TiKV-ის ერთ კომიტეტის დროის ბეჭდვას სამ PostgreSQL-ის პოზიციაზე ასახავს:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ეს ასახვა TSO-ის ქვედა 59 ბიტზე სრულ წესრიგს ქმნის. გაშვებისას `assert_commit_ts` უარყოფს ფანჯრას მიღმა მყოფ დროის ბეჭდვებს.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1`-ს არ აღემატება; გულისცემა არ დაადასტურებს ტრანზაქციებს, რომლებიც ჯერ კიდევ არ მიუღწევიათ რეპლიკას.

`ReplHandlerSpi` ამუშავებს `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` და `START_REPLICATION ... LOGICAL`-ს. `systemid`-ად იღება `hash64(pd_cluster_id, keyspace_id)`; PD-ის იდენტიფიკატორი არ გამოივლის.

`START_REPLICATION`-ის `streaming`, `two_phase` და `messages` პარამეტრები უცვლელად გადადის `StreamSetup`-ში და გამომავალ ნაკადში. `streaming` მოითხოვს, რომ `proto_version` სულ მცირე 2 იყოს; `two_phase` — სულ მცირე 3 და რომ სლოტის შექმნისას `two_phase` ჩართული იყოს; წინააღმდეგ შემთხვევაში პროტოკოლის შეცდომა დაბრუნდება.

სლოტის მდგომარეობა `SYS_REPL_SLOT`-ში იწერება; იჯარის epoch მონოტონურად იზრდება. მიღება, დადასტურება და გათავისუფლება წაკითხული სტრიქონის compare-and-put ჩაწერებია; ორ მუშაკს ერთდროულად იმავე epoch-ის მოგება არ შეუძლია. ძველი მუშაკი `LeaseFenced`-ს მიიღებს და უკვე დადასტურებულ პოზიციას არ გადაწერს. თითოეული `StandbyStatusUpdate` `confirmed_commit_ts - 1`-ით PD-ს `SetGCBarrier`-ს სწოდის GC ბარიერის დასმისთვის; სახელი keyspace-ის პრეფიქსით `anydb_ks{id}_slot_{id}`-ია.

`SYS_REPL_SNAPSHOT` კლასტერის დონეზე ინახავს `SNAPSHOT 'export' | 'use' | 'nothing'` ჩანაწერებს; ნებისმიერ ბირთვზე მოქმედი `tablesync` მუშაკი იმავე `snapshot_ts`-ს კითხულობს. სნაპშოტის ექსპორტისას ასევე რეგისტრირდება PD-ის სერვისის უსაფრთხო წერტილი, რათა საწყისი `COPY` დასრულებამდე GC მას არ მოიშოროს.

## ჩარჩოები

`ResolvedHeap` მონაცემთა ნაკადსა და `SYS_META_OBJ` / `SYS_DDL_JOB` მოვლენებს `(commit_ts, start_ts)` მიხედვით ერთ მიმდევრობად აერთიანებს.

- A რეჟიმში `TRUNCATE` საკუთარი კომიტეტის დროის ბეჭდვაზე `Truncate ('T')`-ს გამოგზავნის, ატარებს განცხადების `CASCADE` და `RESTART IDENTITY` პარამეტრების ბიტებს, რეგისტრირებს გასაუქმებელ ძველ სკოპს და აბლოკავს `old_scope_id`-ის დაყოვნებული წაშლის გასაღებს.
- გაფართოებული ტიპები (`i8..u128`, `vector`) მათზე პირველი მითითებამდე `Relation ('R')`-ის გამოგზავნამდე `Type ('Y')`-ს აგზავნის.
- `Relation` მხოლოდ `0x01` მთავარი გასაღების ნიშანს აყენებს; `NOT NULL` და ნაგულისხმევი ღირებულებები რეპლიკის კატალოგიდან მოწოდებულია.
- ცილ ნაკლებობას `OldValue` `commit_ts - 1`-ზე უკანა მოძიებით იძებნება; თუ მაინც არ გააქვს, შეცდომა გამოდის — განახლება არასოდეს ჩასმად არ ითვლება.
- v4-ის შეწყვეტის ჩანაწერი 24 ბაიტის `abort_lsn` / `abort_time`-ს ატარებს.
- ტრანზაქცია სტრიქონ-სტრიქონად წარმოიქმნება; თითოეულ სტრიქონს შორის გაგზავნის რიგი ცარიელდება, ერთი ნაკადი კი მაქსიმუმ 64 MiB-ს ბუფერავს (`ReplConfig::max_buffer_len`).

## შემომავალი მიმართულება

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

`SslMode` იღებს `disable`, `allow`, `prefer`, `require`, `verify-ca` და `verify-full`-ს.

`PgReplSubscriber` თანმიმდევრობით ასრულებს `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, საწყის `COPY` და `START_REPLICATION ... (origin 'none', proto_version '4')`-ს. `applied_lsn` უკანასკნელ დისკზე დაწერილ კომიტეტის პოზიციას აჩვენებს; მომხმარებელს შეუძლია მისი მდგრადი შენახვა და ხელახლა დაკავშირების შემდეგ `resume_from`-ში გადაცემა.

`InboundState` მიღებულ შეტყობინებებს `InboundSink`-ში ანხორციელებს. `Origin` უახლეს ზემდინარე წყაროს პოზიციას იხსენებს და იწერს, `Message` იწერება, მაგრამ მდგომარეობას არ ცვლის, `BeginPrepare` ორფაზიან ტრანზაქციას იწყებს, `Prepare` კი `InboundSink::prepare`-ს უშვებს. `'u'` სვეტზე შეხვედრისას ჯერ TiKV-ის მიმდინარე სტრიქონი კითხულდება და შემდეგ საწყისი ღირებულება უკან იწერება; `NULL`-ად არასოდეს იწერება.

დისკოზე დაწერის ჰუკი ერთდროულად იღებს `session_replication_role = replica`-ს; ძრავა თითოეულ ტრანზაქციას `REPL_INBOUND_SOURCE = 1` აღნიშვნას უდებს, რაც გამომავალ `filter_loop`-თან ერთად ორმხრივ ნულოვან ციკლს ქმნის.

## უკანა ფენის საზღვრები

`ReplBackend` ერთადერთი საცავის კონტრაქტია. განლაგების ფენა მას keyspace კლიენტით, კატალოგის ქეშით და PD კლიენტით ახორციელებს; `pg/repl` მდებარეობს `pg/server`-ის ქვეშ და მხოლოდ `pg/spi`-ზეა დამოკიდებული.

`PgReplService` `ReplHandlerSpi`-ს ახორციელებს; კავშირი მაინც სერვერს ეკუთვნის და მას PostgreSQL 19-ის `tablesync` მოთხოვნების შესაბამისად SQL-ისა და რეპლიკაციის მითითებების მარშრუტიზაციას აერთიანებს.

## შეზღუდვები

- ფიზიკური რეპლიკაციის მითითებების (`BASE_BACKUP`, `UPLOAD_MANIFEST`) უარყოფა.
- `REPLICA IDENTITY NOTHING`-ის მქონე ცხრილებზე `DELETE` უარყოფილ იქნება: `pgoutput`-ს საკვანძო მონაცემთა წყვილის მიწოდება არ შეუძლია.
- `prefer` პირველ რიგში TLS-ით იწყებს და მხოლოდ მაშინ გადადის დაუშიფრულ კავშირზე, თუ სერვერი TLS-ის განახლებას უარყოფს; `allow` კი პირველ რიგში დაუშიფრულ კავშირს იყენებს და, თუ სერვერი მას უარყოფს, TLS-ით ხელახლა ცდილობს. ავტორიზაციის შეცდომის შემთხვევაში ხელახალი მცდელობა არ ხდება.
- ძრავა და ბექენდი ერთმანეთისგან განცალკევებულია; TiKV ადაპტერისა და PostgreSQL 19 კონტეინერის საწყისიდან ბოლომდე ტესტირება განეკუთვნება განთავსებისა და ინტეგრაციის ფენას.
