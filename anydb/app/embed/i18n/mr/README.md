# anydb

`anydb` हा anydb चा एम्बेडेड इंजिन crate आहे: प्रक्रियेच्या आत 「एक Infra/CDC/GC कोर + N SQL कार्यकोर」 जोडून तो थेट catalog, executor आणि TiKV client कॉल करतो आणि PostgreSQL Wire encoding/decoding वगळतो.

तो दोन प्रकारच्या समस्या सोडवतो:

- अॅप किंवा चाचणीमध्ये नेटवर्क आणि प्रोटोकॉलचा ओव्हरहेड न आणता, एकाच प्रक्रियेत वास्तविक multi-tenant SQL इंजिन चालवण्याची गरज असते;
- `anydbd` daemon प्रक्रियेला पुनर्वापरणीय runtime आधाराची गरज असते: कोर-निवड, binding, कोरांमधील विफलता-प्रसारण, शुल्क-संकलन आणि सुव्यवस्थित बंदी—हे सर्व येथे केंद्रित केलेले आहे.

## झटपट सुरुवात

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // आणखी 1 Infra कोर जोडा; एकूण 3 कोर
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` साठी सध्याच्या thread मध्ये फक्त एक instance slot उपलब्ध असते. पुन्हा तयार केल्यास `Error::DuplicateInstance` परत येतो; पहिला instance destruct होण्यानंतर तो पुन्हा तयार करता येतो.

## मुख्य प्रकार

- `AnyDbInstance`: Infra कोर आणि `worker_core_cnt` कार्यकोर धारण करतो; कोर-निवड, क्रमबद्ध CDC विफलता-प्रसारण, शुल्क आणि नियंत्रण कतार यांची जबाबदारी त्याची असते.
- `SessionHandle`: `!Send` असलेला एम्बेडेड SQL handle, जो सध्याच्या reactor शी बांधलेला असतो. कथने `anydb_parser -> anydb_plan -> anydb_exec` प्रक्रियेने चालवली जातात; virtual tables `anydb_sysview` द्वारे तयार केली जातात, तर `EXPLAIN` `anydb_gen` द्वारे render केले जाते; ते multi-table JOIN, `WHERE`, aggregation, window functions, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explicit transactions आणि extended-protocol parameters सपोर्ट करते.
- `PgTenantAuth`: `TenantPlane` वर आधारित login parsing आणि connection admission; TLS SNI, `tenant` parameter, `user@tenant` आणि default tenant या क्रमाने routing करते, तसेच `SYS_CONN_LEASE` द्वारे tenant/database/role या तीन स्तरांवर कनेक्शन-संख्येची कमाल मर्यादा लागू करते.
- `EmbedSqlSession`: `SqlSessionSpi` लागू करते आणि `pg/server` ला PG Wire कनेक्शनवर थेट चालवण्यासाठी उपलब्ध करून देते.
- `EmbedReplBackend`: `pg/repl` मधील `ReplBackend` लागू करते; slots आणि snapshot watermarks optimistic Percolator transactions वापरून atomic compare-and-put द्वारे हाताळले जातात, तर बदलांचा प्रवाह एकाच keyspace च्या CDC मधून येतो.
- `UsageFlushMsg`: `Copy` शुल्काचा slice, जो `hio::chan` वापरून कार्यकोराकडून Infra कोराकडे पाठवला जातो.

## वैशिष्ट्य-नियंत्रण

`pg` वैशिष्ट्य संपूर्ण SQL execution chain, Tier-2, full-text search आणि partitioning क्षमता सक्रिय करते तसेच `sql/*`, `anydb_fts`, `anydb_partition` इत्यादी dependencies आणते; `mariadb`, `oracle` आणि `valkey` सध्या केवळ स्वतःचे `EngineModuleSpi` descriptors नोंदवतात आणि SQL stack समाविष्ट करत नाहीत.

केवळ non-PostgreSQL इंजिनची गरज असल्यास `--no-default-features --features valkey` (किंवा `mariadb`, `oracle`) वापरता येतो: embedding layer केवळ configuration, module descriptors, runtime metrics आणि billing slices उघडते; `AnyDbInstance`, `EmbedSqlSession` यांसारखे SQL प्रकार compilation मध्ये समाविष्ट होत नाहीत.

## कॉन्फिगरेशन

`AnyDbConfig` मध्ये keyspace, कोर-निवड, work_mem, TiKV 9 tuning, gRPC compression, AutoID cache, TLS, billing flush आणि cold-layer placeholder यांचा समावेश होतो. `pd_endpoint_li` रिकामे असल्यास in-process deterministic mock cluster वापरले जाते; ते रिकामे नसल्यास PD शी कनेक्ट केले जाते, keyspace पार्स किंवा तयार केले जाते, stores शोधले जातात आणि वास्तविक TiKV client तयार केले जाते.

`tls_mode_explicit` नोंदवते की mode ऑपरेटरने स्पष्टपणे दिला होता की नाही: केवळ inference द्वारे निर्धारित केलेला modeच पूर्ण certificates असताना `allow` मध्ये upgrade होतो; स्पष्टपणे दिलेला `disabled` तसाच राहतो. `auto_create_keyspace` keyspace नसल्यास ते तयार करायचे की नाही हे नियंत्रित करते.

महत्त्वाच्या मर्यादा:

- `default_tenant_timeout` हा केवळ `CREATE TENANT` च्या निर्मिती-कालावधीसाठीचा template आहे; डिफॉल्ट `0` म्हणजे कोणतीही मर्यादा नाही. runtime मध्ये कोणतीही global hard timeout मर्यादा नसते.
- session timeout tenant, database, role आणि session या चार स्तरांवरील non-zero minimum घेते; `SET ... = 0` किंवा अतिमोठे मूल्यही वरच्या non-zero मर्यादेचे उल्लंघन करू शकत नाही.
- `autoid` चे डिफॉल्ट मूल्ये `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` आणि `max_step_i32 = 4096` आहेत.
- `cold_store` चे डिफॉल्ट मूल्य `None` आहे.

## कथन-निष्पादन सिमॅन्टिक्स

- एका `SimpleQuery` मध्ये अनेक कथने असू शकतात: `execute_simple` parser ने दिलेल्या कथन-सीमांनुसार प्रत्येक कथन एकेक करून चालवते, प्रत्येकाचा आउटपुट परत देते आणि पहिले कथन अपयशी झाल्यास थांबते. Explicit transaction मधील अपयश सध्याच्या transaction रोलबॅक करून त्याला `Failed` स्थितीत नेते. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` सध्याच्या transaction मधील savepoint depth राखतात; transaction बाहेर वापरल्यास `25P01` परत येतो. `BEGIN ISOLATION LEVEL ...` विनंतीनुसार isolation level वापरून transaction सुरू करते; serializable transaction मधील write skew commit वेळी predicate validation द्वारे नाकारले जाते आणि `40001` परत येतो.
- पेंडिंग Portal पहिल्या `Execute` वेळी सर्व rows materialize करून cache करतो; पुढील `Execute` केवळ offset-based slice वापरते आणि DML पुन्हा चालवत नाही. Timeout binding पूर्वी तपासली जाते.
- डेटा-मॉडिफाइंग CTE प्रथम `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` चालवते आणि returning rows `VALUES` relation मध्ये materialize करून मग मुख्य कथन चालवते; `RETURNING` नसलेले मॉडिफाइंग CTE सपोर्ट केले जात नाहीत. Implicit transaction मध्ये संपूर्ण कथन एकाच transaction अंतर्गत commit केले जाते.
- SQL कर्सर `DECLARE ... CURSOR FOR` द्वारे ट्रांजेक्शनमध्ये मेटरियलाइझ केले जातात, `FETCH`/`MOVE` मध्ये `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` व `BACKWARD` चा सहाय उपलब्ध आहे, `CLOSE` ने एक किंवा सर्व कर्सर बंद केले जातात; कमिट किंवा रोलबॅक दरम्यान न-होल्डिंग कर्सर बंद केले जातात, `WITH HOLD` साठी `0A000` परतीस मिळते.
- `now()`, `current_timestamp` यांसारखे स्टेटमेंट-टाइम एकाच स्टेटमेंटमधील सर्व रांग व इम्प्रेशनमध्ये एकसमान राहतात.
- `RETURNING` नसलेले DMLही वास्तविक प्रभावित रांग-संख्येनुसार `INSERT 0 N`, `UPDATE N`, `DELETE N` तयार करतात.
- `ON CONFLICT DO UPDATE` संघर्ष-रांगेतून सुरुवात करून फक्त `SET` कॉलम ओवरराइट करते, `EXCLUDED` व टार्गेट टेबलचे कॉलम एकाच इम्प्रेशनमध्ये एकत्र सहभागी असू शकतात; `anydb.on_conflict_defer_autoid` सुरू असताना आधी प्राथमिक की व युनिक इंडेक्स संघर्षाचा शोध घेतला जातो, नंतर AutoID वाटप केला जातो; लेखन अपयशी ठरल्यास शेवटचे वाटप रद्द केले जाते. एकाच कमांडमध्ये त्याच संघर्ष-लक्ष्याशी दुसरी भेट झाल्यास `21000` परतीस मिळते, `DO UPDATE`, `DO SELECT` व `MERGE` प्रत्येक स्वतःचे PostgreSQL मूळ संदेश सोबत घेऊन आणतात.

## टियर-२ क्षमता

`SessionHandle` प्लॅनरपूर्वी एका समूह विस्तारित स्टेटमेंट्सचे प्रोसेसिंग करते:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` व पॅरामीटरविरहित `SELECT func()` हे `anydb_plpgsql` द्वारे कम्पाइल व निष्पादित केले जातात. सध्याचा होस्ट फक्त कंट्रोल-फ्लो, असाइनमेंट, `RAISE` व इम्प्रेशन निष्पादित करतो; फंक्शन बॉडीमधील अंतर्भूत SQL साठी `0A000` परतीस मिळते.
- `CREATE TRIGGER` / `DROP TRIGGER` ने `anydb_trigger` मधील डिस्क्रिप्टर्स नोंदवले जातात, `INSERT`/`UPDATE`/`DELETE` च्या पूर्वी व नंतर प्रत्येक इव्हेंटनुसार एकदा स्टेटमेंट-स्तरीय `BEFORE`/`AFTER` ट्रिगर फायर होतात; साधे क्वेरी व विस्तारित क्वेरी प्रोटोकॉल एकाच ट्रिगर-वाटीवरून जातात, रांग-स्तरीय व transition table ट्रिगरांसाठी अजूनही एक्झीक्यूटर रांग-पाईपलाइन आवश्यक आहे.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ने `anydb_partition` डायरेक्टरी तयार केली जाते, `partition_for(table, key)` टिपलेला भौतिक पार्टिशन परतीस देतो.
- `to_tsvector(...) @@ to_tsquery(...)` चे मूल्यंकन थेट `anydb_fts` द्वारे केले जाते, पॅरामीटर्स टॉप-लेव्हल कॉमांनी विभाजित केले जातात, स्ट्रिंगमधील कॉमेस विभाजित होत नाहीत; `LISTEN`/`UNLISTEN`/`NOTIFY` इंजिनमधील सत्र-लिस्टनिंग टेबलमार्फत वितरित केले जातात, `take_notification_li()` ने ते घेऊन वितरण केले जाते. `NOTIFY` फक्त ट्रांजेक्शन कमिट झाल्यावर वितरित केला जातो, रोलबॅक किंवा स्टेटमेंट अपयशी झाल्यास साठवलेली आयटमस हटवली जातात. `rls_visible(table, cmd, ...)` रांग-दृश्यता ठरवण्यासाठी `RlsPolicy`/`RlsPlan` वापरतो.

## टॉपॉलॉजी व बंद करणे

`new()` ने `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` द्वारे कोर निवडला जातो; `pin_cpu_li` रिकामे नसेल तर `Placement::PinList` वापरले जाते. मर्यादित कंटेनरने CPU बाइंडिंग नाकारल्यास निवडलेला कोर राखून ठेवला जातो आणि एक स्पष्ट इशारा नोंदवला जातो.

`run_topology()` ने `hio::run_each` वापरून खऱ्या `N + 1` बाइंडेड थ्रेड्स सुरू केले जातात: प्रत्येक थ्रेडच्या आत `pin_verify` कॉल केले जाते, Infra कोर प्रत्येक वर्क कोरचा `CoreState` गोळा करतो, `ChangeWatcher` पासून वेगळे केलेले रिसिव्हिंग एंडपॉइंट्स संबंधित वर्क कोरला हस्तांतरित करतो, बिलिंग स्लाइस कॉम्पॅक्ट करतो आणि खऱ्या क्लस्टरवर GC सुरक्षित-बिंदू पुढे ढकलतो. वर्क कोर प्रत्येक स्वतः इंजिन तयार करून कॉलरने दिलेला वर्क-लूप चालवतो.

Infra कोरने क्रमबद्ध catalog CDC पाइपलाइन, GC समन्वय आणि बिलिंग कॉम्पॅक्शन यांचे एक्सक्लुसिव्ह नियंत्रण ठेवले आहे; वर्क कोरमध्ये लिहिता येणारा व्यावसायिक स्टेट शेअर केला जात नाही. `CdcPipeline` ने सबमिट केलेल्या बदलांना कॉम्पॅक्ट `InvalidationKey` मध्ये प्रक्षेपित केले जाते, `ChangeWatcher` सबमिशनच्या क्रमानुसार प्रत्येक वर्क कोरच्या catalog, tenant, AutoID आणि पार्टिशन इनव्हॅलिडेशन प्रोसेसरकडे ते पोहोचवतो; वर्क कोरची रिंग क्यू भरली की त्यांना एका पूर्ण इनव्हॅलिडेशनमध्ये एकत्र केले जाते, पुनर्स्थापनानंतर पुन्हा पोहोचवले जाते आणि कोणतेही पॅकेट मूकपणे गमावले जात नाही. एम्बेडेड सिंगल-थ्रेड असेंब्ली आणि `run_topology` दोन्ही एकाच `ChangeWatcher` एंडपॉइंट संचाचा वापर करतात.

सिंगलटन स्लॉट हे प्रक्रिया-स्तरीय अणु-चिह्न आहे: एकाच प्रक्रियेतील दुसरा इन्स्टन्स `Error::DuplicateInstance` परत करतो, पहिल्या इन्स्टन्सचे डिस्ट्रक्टर पूर्ण झाल्यानंतर ते चिह्न मुक्त केले जाते. `shutdown()` काम स्वीकारणे थांबवते आणि हे चिह्न मुक्त करते; कोणतेही अवशिष्ट हँडल उरत नाही.
