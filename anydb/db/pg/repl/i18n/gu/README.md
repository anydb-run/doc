# anydb_pg_repl

માનક PostgreSQL 19 અને TiKV વચ્ચેની દ્વિદિશાત્મક તાર્કિક નકલ.

બહાર જતી દિશામાં TiKV CDCને `pgoutput` v1–v4માં રૂપાંતરિત કરવામાં આવે છે; અપરિવર્તિત PostgreSQL 19 સ્ટેન્ડબાય ડેટાબેઝ `anydb` પર સીધું `CREATE SUBSCRIPTION` ચલાવી શકે છે.

અંદર આવતી દિશામાં માનક મુખ્ય ડેટાબેઝના ડેટાને ખપાવવામાં આવે છે, અપરિવર્તિત TOAST કૉલમો જાળવવામાં આવે છે અને દરેક લખાણને ટૅગ આપવામાં આવે છે, જેથી બહાર જતું CDC લખાણને પાછું મુખ્ય ડેટાબેઝમાં ન મોકલે.

## બહાર જતી દિશા

`LsnTsoCodec` TiKVના એક કમિટ ટાઇમસ્ટૅમ્પને PostgreSQLના ત્રણ સ્થાનોમાં મેપ કરે છે:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

આ મેપિંગ TSOના નીચલા 59 બિટ્સ પર સંપૂર્ણ ક્રમ સ્થાપિત કરે છે. શરૂઆત સમયે `assert_commit_ts` વડે વિન્ડોની બહારના ટાઇમસ્ટૅમ્પોને નકારી કાઢવામાં આવે છે.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1`થી વધુ નથી; હાર્ટબીટ એવા ટ્રાન્ઝેક્શનની પુષ્ટિ નથી કરતું જે હજી સ્ટેન્ડબાય ડેટાબેઝ સુધી પહોંચ્યાં નથી.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` અને `START_REPLICATION ... LOGICAL`ને સંભાળે છે. `systemid` માટે `hash64(pd_cluster_id, keyspace_id)` લેવામાં આવે છે અને PD ઓળખ બહાર નથી દેખાડવામાં આવતી.

`START_REPLICATION`ના `streaming`, `two_phase` અને `messages` વિકલ્પો જેમના છે તેમ `StreamSetup`માં પસાર થાય છે અને પ્રકાશિત સ્ટ્રીમમાં મોકલાય છે. `streaming` માટે `proto_version` ઓછામાં ઓછું 2 હોવું જરૂરી છે; `two_phase` માટે ઓછામાં ઓછું 3 હોવું જરૂરી છે અને સ્લોટ બનાવતી વખતે `two_phase` સક્રિય હોવું જોઈએ, નહીં તો પ્રોટોકોલ ત્રુટિ પાછી આવે છે.

સ્લોટની સ્થિતિ `SYS_REPL_SLOT`માં લખવામાં આવે છે અને લીઝ epoch સતત વધે છે. મેળવવું, પુષ્ટિ કરવી અને મુક્ત કરવું—આ ત્રણેય વાંચેલી હરોળ પર compare-and-put લખાણીઓ છે; બે worker એકસાથે એક જ epoch જીતી શકતા નથી. જૂના workerને `LeaseFenced` મળે છે અને તે પુષ્ટિ કરાયેલા સ્થાનને ઓવરરાઇટ કરતો નથી. દરેક `StandbyStatusUpdate`માં `confirmed_commit_ts - 1` સાથે PDના `SetGCBarrier`ને બોલાવીને GC Barrier સ્થાપિત કરવામાં આવે છે; તેની ઓળખ keyspace પ્રીફિક્સવાળા `anydb_ks{id}_slot_{id}` તરીકે હોય છે.

`SYS_REPL_SNAPSHOT` ક્લસ્ટર-સ્તરે `SNAPSHOT 'export' | 'use' | 'nothing'`ના રેકોર્ડ સાચવે છે; કોઈપણ કોર પરનો `tablesync` worker એક જ `snapshot_ts` વાંચી શકે છે. સ્નેપશોટ એક્સપોર્ટ કરતી વખતે PD સર્વિસનું સેફ્ટી પોઇન્ટ પણ રજિસ્ટર કરવામાં આવે છે, જેથી પ્રારંભિક `COPY` પૂર્ણ થાય તે પહેલાં તેને GC દ્વારા રિસાયકલ ન થવા દેવામાં આવે.

## ફ્રેમ

`ResolvedHeap` ડેટા સ્ટ્રીમ અને `SYS_META_OBJ` / `SYS_DDL_JOB` ઇવેન્ટ્સને `(commit_ts, start_ts)` અનુસાર એક ક્રમિક હરોળમાં વિલય કરે છે.

- મોડ Aમાં `TRUNCATE` પોતાના કમિટ ટાઇમસ્ટૅમ્પ પર `Truncate ('T')` મોકલે છે; તે સાથે સ્ટેટમેન્ટના `CASCADE` અને `RESTART IDENTITY` વિકલ્પોના બિટ્સ પણ મોકલે છે, નિષ્ક્રિય કરાયેલા જૂના સ્કોપને નોંધાવે છે અને `old_scope_id`ના વિલંબિત ડિલીટ કીને અવરોધે છે.
- વિસ્તૃત પ્રકારો (`i8..u128`, `vector`)ને તેમનો ઉલ્લેખ કરતી પહેલી `Relation ('R')` પહેલાં `Type ('Y')` મોકલવામાં આવે છે.
- `Relation` માત્ર `0x01` પ્રાથમિક કી ફ્લેગ સેટ કરે છે; `NOT NULL` અને ડિફૉલ્ટ મૂલ્યો સ્ટેન્ડબાય ડેટાબેઝના ડિરેક્ટરી દ્વારા પૂરા પાડવામાં આવે છે.
- કોલ્ડ મિસના `OldValue`ને `commit_ts - 1` પર પાછા વાંચવામાં આવે છે; જો તે હજી પણ ગુમ હોય તો ત્રુટિ આપવામાં આવે છે અને અપડેટને ક્યારેય ઇન્સર્ટ તરીકે ગણવામાં આવતું નથી.
- v4ના અબોર્ટ રેકોર્ડમાં 24 બાઇટના `abort_lsn` / `abort_time` હોય છે.
- ટ્રાન્ઝેક્શન દરેક હરોળ અનુસાર ઉત્પન્ન થાય છે અને દરેક હરોળ વચ્ચે સેન્ડ ક્યૂ ખાલી કરવામાં આવે છે; એક સ્ટ્રીમ વધુમાં વધુ 64 MiB (`ReplConfig::max_buffer_len`) બફર કરી શકે છે.

## અંદર આવતી દિશા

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` અને `verify-full` સ્વીકારે છે.

`PgReplSubscriber` ક્રમશઃ `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, પ્રારંભિક `COPY` અને `START_REPLICATION ... (origin 'none', proto_version '4')` ચલાવે છે. `applied_lsn` છેલ્લા ડિસ્ક પર લખાયેલા કમિટ સ્થાનને દર્શાવે છે; બોલાવનાર તેને ટકાઉ રીતે સાચવી શકે છે અને ફરી જોડાણ પછી `resume_from`માં આપી શકે છે.

`InboundState` મેળવેલા સંદેશોને `InboundSink`માં લાગુ કરે છે. `Origin` સૌથી નવીનતા અપસ્ટ્રીમ સ્રોત સ્થાનને રેકોર્ડ કરે છે અને તેને ખપાવે છે; `Message` ખપાવવામાં આવે છે પરંતુ સ્થિતિ બદલતો નથી; `BeginPrepare` દ્વિ-પ્રાંતરીય ટ્રાન્ઝેક્શન શરૂ કરે છે અને `Prepare` પછી તેને `InboundSink::prepare`ને સોંપે છે. `'u'` કૉલમ મળતાં પહેલાં TiKVની વર્તમાન હરોળ વાંચીને મૂળ મૂલ્ય પાછું લખવામાં આવે છે અને તેને ક્યારેય `NULL` તરીકે લખવામાં આવતું નથી.

ડિસ્ક પર લખાણના હૂકને એકસાથે `session_replication_role = replica` પણ મળે છે; એન્જિન દરેક ટ્રાન્ઝેક્શન પર `REPL_INBOUND_SOURCE = 1` ટૅગ લગાવે છે, જે બહાર જતા `filter_loop` સાથે મળીને દ્વિદિશાત્મક શૂન્ય-લૂપ બનાવે છે.

## બૅકએન્ડ સીમા

`ReplBackend` એ એકમાત્ર સ્ટોરેજ કરાર છે. ડિપ્લોયમેન્ટ સ્તર keyspace ક્લાયન્ટ, ડિરેક્ટરી કૅશ અને PD ક્લાયન્ટનો ઉપયોગ કરીને તેને અમલમાં મૂકે છે; `pg/repl` એ `pg/server`ની નીચે આવેલું છે અને માત્ર `pg/spi` પર નિર્ભર છે.

`PgReplService` `ReplHandlerSpi`ને અમલમાં મૂકે છે; કનેક્શન હજી પણ સર્વર પાસે રહે છે અને તે PostgreSQL 19ના `tablesync`ની આવશ્યકતાઓ અનુસાર SQL તથા નકલ સૂચનાઓને મિશ્રિત રીતે રૂટ કરે છે.

## મર્યાદાઓ

- ભૌતિક પ્રતિકૃતિના નિર્દેશો (`BASE_BACKUP`, `UPLOAD_MANIFEST`) નકારો.
- `REPLICA IDENTITY NOTHING` ધરાવતા કોષ્ટક પરના `DELETE` નકારી કાઢવામાં આવશે: `pgoutput` કી ટુપલ આપી શકતું નથી.
- `prefer` પહેલા TLS વાપરે છે અને માત્ર સર્વર અપગ્રેડ નકારે ત્યારે જ પ્લેનટેક્સ્ટ પર પાછું ફરે છે; `allow` પહેલા પ્લેનટેક્સ્ટ વાપરે છે અને સર્વર પ્લેનટેક્સ્ટ નકારે ત્યારે TLS સાથે પુનઃપ્રયાસ કરે છે. પ્રમાણીકરણ નિષ્ફળ થાય તો પુનઃપ્રયાસ કરવામાં આવતો નથી.
- એન્જિન અને બેકએન્ડને પરસ્પર અલગ કરવામાં આવ્યાં છે; TiKV એડેપ્ટર અને PostgreSQL 19 કન્ટેનર સાથેનું એન્ડ-ટુ-એન્ડ પરીક્ષણ ડિપ્લોયમેન્ટ અને ઇન્ટિગ્રેશન સ્તરમાં આવે છે.
