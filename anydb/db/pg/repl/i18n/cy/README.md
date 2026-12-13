# anydb_pg_repl

Atgyweirio rhesymegol deublogynol yn safonol rhwng PostgreSQL 19 a TiKV.

Yn y cyfeiriad allan, mae TiKV CDC yn cael ei drawsnewid yn `pgoutput` fersiynau v1–v4; gall plentyn PostgreSQL 19 heb ei newid weithredu `CREATE SUBSCRIPTION` yn uniongyrchol ar `anydb`.

Yn y cyfeiriad i mewn, mae'n defnyddio'r prif gronfa safonol, yn cadw colofnau TOAST heb eu newid, ac yn labelu pob ysgrifenniad er mwyn atal y CDC allan rhag anfon yr ysgrifenniad yn ôl i'r brif gronfa.

## Allan

Mae `LsnTsoCodec` yn mapio stamp amser cyflwyno TiKV i dri lleoliad PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Mae'r mapiad hwn yn ffurfio trefn gyflawn ar y 59 bit isaf o'r TSO. Wrth ddechrau, mae `assert_commit_ts` yn gwrthod stampiau amser sy'n mynd y tu hwnt i'r ffenestr.

Nid yw `PrimaryKeepalive.wal_end` yn fwy na `(min_unflushed_commit_ts - 1) << 1`; ni fydd y curiad calon yn cadarnhau trafodion nad ydynt wedi'u cyflwyno i'r plentyn eto.

Mae `ReplHandlerSpi` yn prosesu `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` a `START_REPLICATION ... LOGICAL`. Mae `systemid` yn cymryd `hash64(pd_cluster_id, keyspace_id)` heb ddatgelu manylion PD.

Mae opsiynau `streaming`, `two_phase` a `messages` o `START_REPLICATION` yn cael eu pasio'n uniongyrchol i `StreamSetup` a'r llif. Mae `streaming` yn gofyn am `proto_version` o leiaf 2, tra bod `two_phase` yn gofyn am leiaf 3 a bod `two_phase` wedi'i alluogi wrth greu'r slot; fel arall, mae'n dychwelyd gwall protocol.

Mae cyflwr y slot yn cael ei ysgrifennu i `SYS_REPL_SLOT`, ac mae epoch y rhent yn cynyddu'n unffurf. Mae cael, cadarnhau a rhyddhau i gyd yn ysgrifennu compare-and-put ar y rhesi a ddarllenwyd; ni all dau weithiwr ennill yr un epoch ar yr un pryd. Bydd y gweithiwr hŷn yn derbyn `LeaseFenced` heb orysgrifennu'r lleoliad a gadarnhawyd. Ym mhob `StandbyStatusUpdate`, mae `SetGCBarrier` PD yn cael ei alw gyda `confirmed_commit_ts - 1` i osod barrier GC, a dynodir gan `anydb_ks{id}_slot_{id}` â rhagflaenydd keyspace.

Mae `SYS_REPL_SNAPSHOT` yn cadw cofnodion `SNAPSHOT 'export' | 'use' | 'nothing'` ar lefel y clwstwr; gall unrhyw weithiwr `tablesync` ar unrhyw gronfa ddarllen yr un `snapshot_ts`. Wrth allforio'r ffrâm, mae hefyd yn cofrestru pwynt diogel gwasanaeth PD er mwyn atal ei adfer gan GC cyn i'r `COPY` cychwynol gael ei gwblhau.

## Fframiau

Mae `ResolvedHeap` yn uno'r llif data a digwyddiadau `SYS_META_OBJ` / `SYS_DDL_JOB` yn un drefn yn ôl `(commit_ts, start_ts)`.

- Mae `TRUNCATE` mewn modd A yn anfon `Truncate ('T')` ar ei stamp amser cyflwyno ei hun, yn cynnwys baeau opsiynau `CASCADE` a `RESTART IDENTITY` y gorchymyn, yn cofrestru'r hen amgylcheddau a ymddeolwyd, ac yn rhwystro allweddi dileu oedi `old_scope_id`.
- Cyn anfon y `Relation ('R')` cyntaf sy'n cyfeirio at fathau estynedig (`i8..u128`, `vector`), anfonir `Type ('Y')`.
- Mae `Relation` yn gosod y nod allwed prifallwedd `0x01` yn unig; mae `NOT NULL` a gwerthoedd rhagosodedig yn cael eu darparu gan gyfeiriadur y plentyn.
- Mae `OldValue` sydd ar goll oherwydd oeri yn cael ei chwilio'n ôl ar `commit_ts - 1`; os yw'n dal ar goll, mae'n dychwelyd gwall, ac ni chaiff diweddariad ei ystyried yn fewnosodiad byth.
- Mae cofnodion cau v4 yn cynnwys `abort_lsn` / `abort_time` 24 bait.
- Mae trafodion yn cael eu cynhyrchu rhes ar ôl rhes, gyda'r ciw anfon yn cael ei glirio rhwng pob rhes; ni all un llif fyfyrro fwy na 64 MiB (`ReplConfig::max_buffer_len`).

## I mewn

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

Mae `SslMode` yn derbyn `disable`, `allow`, `prefer`, `require`, `verify-ca` a `verify-full`.

Mae `PgReplSubscriber` yn gweithredu `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, y `COPY` cychwynol a `START_REPLICATION ... (origin 'none', proto_version '4')` yn olynol. Mae `applied_lsn` yn rhoi'r lleoliad cyflwyno diwethaf a ysgrifennwyd i ddisg; gall y galwwr ei gadw'n barhaol a'i anfon i `resume_from` ar ôl ailgysylltu.

Mae `InboundState` yn cymhwyso'r negeseuon a dderbyniwyd i `InboundSink`. Mae `Origin` yn cofrestru a defnyddio'r lleoliad tarddiad uwchafol diwethaf; mae `Message` yn cael ei ddefnyddio heb newid y cyflwr; mae `BeginPrepare` yn agor trafodion dau gam, ac yna mae `Prepare` yn ei drosglwyddo i `InboundSink::prepare`. Pan fydd colofn `'u'` yn cael ei chwrdd, darllenir y rhes bresennol o TiKV yn gyntaf ac yna ysgrifennir y gwerth gwreiddiol yn ôl; ni chaiff `NULL` ei ysgrifennu byth.

Pan fydd y croc ysgrifennu i ddisg yn derbyn `session_replication_role = replica` ar yr un pryd, mae'r peiriant yn labelu pob trafodiad â `REPL_INBOUND_SOURCE = 1`, gan gydweithio â `filter_loop` allan i ffurfio cylch sero deublog.

## Ffiniau cefndir

Mae `ReplBackend` yn unig gytundeb storio. Mae'r haen gosod yn ei gwireddu gan gleientiaid keyspace, storio cachu cyfeiriadur a chleientiaid PD; mae `pg/repl` o dan `pg/server` ac yn dibynnu ar `pg/spi` yn unig.

Mae `PgReplService` yn gwireddu `ReplHandlerSpi`; mae'r cysylltiad yn dal yn cael ei ddal gan y gwasanaeth, sy'n cymysgu a phwyntio SQL a gorchmynion atgyweirio yn ôl gofynion `tablesync` PostgreSQL 19.

## Cyfyngiadau

- Gwrthod gorchmynion copïo ffisegol (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Bydd `DELETE` ar dtablau â `REPLICA IDENTITY NOTHING` yn cael ei wrthod: ni all `pgoutput` ddarparu'r tupl allwedd.
- Mae `prefer` yn defnyddio TLS yn gyntaf, ac yn dychwelyd at destun plaen dim ond pan fydd y gweinydd yn gwrthod y uwchraddio; mae `allow` yn defnyddio destun plaen yn gyntaf, ac os yw'r gweinydd yn gwrthod destun plaen, mae'n ailgeisio gan ddefnyddio TLS. Os yw'r dilysu'n methu, ni chânt ailgeisio.
- Mae'r peirianneg a'r cefndir wedi'u datgysylltu; mae profion pen i ben y cyfaddawdwr TiKV a'r cynhwysydd PostgreSQL 19 yn perthyn i haen gosod ac integreiddio.
