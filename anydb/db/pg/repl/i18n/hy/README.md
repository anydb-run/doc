# anydb_pg_repl

Ստանդարտ PostgreSQL 19 և TiKV միջև երկու ուղղությունների տրամաբանական ռեպլիկացիա։

Դուրսհոսքի ուղղությունը TiKV CDC-ն փոխակերպում է `pgoutput` v1–v4, և անփոփոխ PostgreSQL 19 սլեյվները կարող են անմիջապես `anydb`-ի նկատմամբ կատարել `CREATE SUBSCRIPTION`։

Մուտքհոսքի ուղղությունը սպառում է ստանդարտ գլխավոր բազան, պահպանում է անփոփոխ TOAST սյունակները և յուրաքանչյուր գրության վրա դրոշմ է դնում՝ խուսափելու, որ դուրսհոսքի CDC-ն գրումը հետ փսթ է անի գլխավոր բազա։

## Դուրսհոսք

`LsnTsoCodec`-ը TiKV-ի մեկ կատարման ատամնաբերնի արժեքը արտապատկերում է PostgreSQL-ի երեք դիրքի վրա․

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Այս արտապատկերումը TSO-ի ցածր 59 բիթերի վրա կազմում է լրիվ կարգ։ Գործարկման ժամանակ `assert_commit_ts`-ը մերժում է պատուհանի սահմաններից դուրս ատամնաբերնի արժեքները։

`PrimaryKeepalive.wal_end`-ը չի գերազանցում `(min_unflushed_commit_ts - 1) << 1`-ը, և սրտխփոցները չեն հաստատում դեռևս սլեյվ չհասած գործարքները։

`ReplHandlerSpi`-ն մշակում է `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` և `START_REPLICATION ... LOGICAL` հրամանները։ `systemid`-ը վերցվում է որպես `hash64(pd_cluster_id, keyspace_id)`՝ PD նույնականացուցիչը չբացահայտելով։

`START_REPLICATION`-ի `streaming`, `two_phase` և `messages` տարբերակները անփոփոխ փոխանցվում են `StreamSetup` և հրապարակման հոսք։ `streaming`-ը պահանջում է `proto_version` առնվազն 2, իսկ `two_phase`-ը՝ առնվազն 3 և սլոտի ստեղծման ժամանակ `two_phase`-ի ակտիվացում, այլապես վերադարձվում է արձանագրության սխալ։

Սլոտի վիճակը գրվում է `SYS_REPL_SLOT`-ում, իսկ վարձակալության epoch-ը միապաղաղ աճում է։ Ստացումը, հաստատումը և ազատումը բոլորը կատարվում են որպես արդեն կարդացված տողերի նկատմամբ compare-and-put գրումներ․ երկու worker-ները չեն կարող միաժամանակ շահել նույն epoch-ը։ Հին worker-ը ստանում է `LeaseFenced` և չի գրանցում արդեն հաստատված դիրքերը։ Յուրաքանչյուր `StandbyStatusUpdate`-ի ժամանակ `confirmed_commit_ts - 1`-ով կանչվում է PD-ի `SetGCBarrier`-ը՝ GC Barrier տեղադրելու համար, նշված keyspace-ի նախածանցով՝ `anydb_ks{id}_slot_{id}`։

`SYS_REPL_SNAPSHOT`-ը կլաստերի մակարդակով պահպանում է `SNAPSHOT 'export' | 'use' | 'nothing'` գրառումները, և ցանկացած միջուկի `tablesync` worker-ը կարող է կարդալ նույն `snapshot_ts`-ը։ Սնապատկերը արտածելիս նաև գրանցվում է PD ծառայության անվտանգության կետ՝ խուսափելու, որ սկզբնական `COPY`-ն ավարտվելուց առաջ այն հավաքվի GC-ի կողմից։

## Ֆրեյմներ

`ResolvedHeap`-ը տվյալների հոսքը և `SYS_META_OBJ` / `SYS_DDL_JOB` իրադարձությունները միավորում է մեկ հերթական հոսքի մեջ՝ ըստ `(commit_ts, start_ts)`-ի։

- A ռեժիմի `TRUNCATE`-ն իր կատարման ատամնաբերնի արժեքում ուղարկում է `Truncate ('T')`՝ ներառելով հրահանգի `CASCADE` և `RESTART IDENTITY` տարբերակների բիթերը, գրանցում ծառայությունից դուրս գալիս հին տիրույթը և արգելափակում `old_scope_id`-ի ուշացված ջնջման բանալիները։
- Ընդլայնված տիպերը (`i8..u128`, `vector`) ուղարկվում են որպես `Type ('Y')`՝ դրանց հղում անող առաջին `Relation ('R')`-ից առաջ։
- `Relation`-ը սահմանում է միայն `0x01` հիմնական բանալու նշանը․ `NOT NULL`-ը և լռելյայն արժեքը տրամադրվում են սլեյվի կատալոգով։
- `OldValue`-ի սառը բացակայության դեպքում այն վերադարձվում է `commit_ts - 1` դիրքից․ եթե դեռևս բացակայում է, առաջանում է սխալ, և թարմացումը երբեք չի համարվում որպես ներդրում։
- v4-ի ընդհատման գրառումը պարունակում է 24 բայթանոց `abort_lsn` / `abort_time`։
- Գործարքները արտադրվում են տող առ տող, և յուրաքանչյուր տողի միջև ուղարկման հերթը մաքրվում է․ մեկ հոսքը բուֆերացնում է առավելագույնը 64 MiB (`ReplConfig::max_buffer_len`)։

## Մուտքհոսք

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

`SslMode`-ն ընդունում է `disable`, `allow`, `prefer`, `require`, `verify-ca` և `verify-full`։

`PgReplSubscriber`-ը հերթականությամբ կատարում է `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, սկզբնական `COPY` և `START_REPLICATION ... (origin 'none', proto_version '4')`։ `applied_lsn`-ը տալիս է վերջին սկավառակի վրա գրված կատարման դիրքը, և կանչող կողմը կարող է այն մշտապես պահել և վերամիացումից հետո փոխանցել `resume_from`։

`InboundState`-ն ստացված հաղորդագրությունները կիրառում է `InboundSink`-ի նկատմամբ։ `Origin`-ը գրանցում է վերջին վերին հոսքի աղբյուրի դիրքը և սպառում այն, `Message`-ը սպառվում է, բայց վիճակը չի փոխվում, `BeginPrepare`-ը բացում է երկփուլ գործարքը, իսկ `Prepare`-ն փոխանցվում է `InboundSink::prepare`-ին։ `'u'` սյունակի հանդիպման դեպքում նախ կարդվում է TiKV-ի ներկայիս տողը, ապա գրվում է սկզբնական արժեքը․ `NULL` երբեք չի գրվում։

Սկավառակի վրա գրման կախիչը միաժամանակ ստանում է `session_replication_role = replica`․ շարժիչը յուրաքանչյուր գործարքին դնում է `REPL_INBOUND_SOURCE = 1` դրոշը, ինչը դուրսհոսքի `filter_loop`-ի հետ միասին ապահովում է երկու ուղղությունների զրոյական օղակ։

## Հետին սահման

`ReplBackend`-ը պահպանման միակ պայմանագիրն է։ Գործարկման շերտը այն իրականացնում է keyspace-ի հաճախորդի, կատալոգի կաշեպահի և PD-ի հաճախորդի միջոցով․ `pg/repl`-ը գտնվում է `pg/server`-ի ներքո և կախված է միայն `pg/spi`-ից։

`PgReplService`-ն իրականացնում է `ReplHandlerSpi`-ն, իսկ կապը շարունակում է պահել սերվերի կողմը, որն էլ PostgreSQL 19-ի `tablesync`-ի պահանջներին համապատասխան խառնառոտում է SQL և ռեպլիկացիայի հրամանները։

## Սահմանափակումներ

- Մերժել ֆիզիկական պատճենման հրահանգները (`BASE_BACKUP`, `UPLOAD_MANIFEST`)։
- `REPLICA IDENTITY NOTHING` ունեցող աղյուսակների վրա `DELETE`-ը մերժվում է: `pgoutput`-ը չի կարող տրամադրել բանալու տուպլ։
- `prefer`-ը նախ օգտագործում է TLS, և միայն սերվերի կողմից TLS անցման մերժման դեպքում վերադառնում է բաց տեքստի: `allow`-ը նախ օգտագործում է բաց տեքստ, իսկ սերվերը բաց տեքստը մերժելիս TLS-ով վերափորձում է։ Հավաստագրման ձախողման դեպքում վերափորձ չի կատարվում։
- Շարժիչը և հետնաբաժինը անկախ են միմյանցից: TiKV ադապտերի և PostgreSQL 19 կոնտեյների վերջի-վերջ թեստավորումը պատկանում է տեղակայման և ինտեգրման շերտին։
