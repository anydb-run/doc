# anydb_fts

anydb-ren hiru bigarren mailako gaitasunak: bilaketa testu-osokoa, lerro-mailako segurtasuna eta kluser-ekitalien jakinarazpena.

Hiru azpisistema elkarrekiko independenteak dira, guztiak nukle bakarreko jabetzaren arabera diseinatuak: saioak, plan-cacheak eta biltegiratze-erroilak ez dira hultza-arte partekatzen, nukle artean soilik `hio_mesh` bidez mezuak bidali.

## Bilaketa testu-osokoa

`TsVector`-k ordena lexikografikoan antolatutako tokitoak, kokapenak eta pisuak gordetzen ditu; `TsQuery`-k `&`, `|`, `!` eta `<->` kokapen-eslohiak onartzen ditu.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Ingelesezko konfigurazioak stop-words-ak baztertu egiten ditu, baina kokapen-zerrendak jarraitzen du; horregatik, stop-words-ak zehazten dituen eslohi-distantzia PostgreSQL-ekin bat dator. Tokitokaketa soilik ASCII txiki-ihesa egiten du; byte anitzeko karaktereak jatorrizko byteak gordetzen dira.

Indize atzerkideak ez du posting zerrenda osorik giltza bakarrean sartzen. Lerro guztiak `t{phys}_i{idx}{scope}` aurrizkia partekatzen dute, eta `ShardedGin::with_prefix`-k SQL ez den motorrari `v{org}{db}V{ver}` aurrizki logikora aldatzea baimentzen dio:

- `\x00 || tokito || \x01 || u48 zatika`: zatiketa trantsuatua, balioa `roaring::RoaringBitmap`, zatika gehienez `2^16` dokumentu-deserrana.
- `\x02 || doc_id`: dokumentutik erroilera lerro trantsua; `\x03 || mota || erroila`: erroiltik dokumentu-zenbakira.
- `\x04 || tokito || \x01 || doc_id`: sarrera online-ko `+1` / `-1` gutxiak.
- `\x06 || doc_id`: `tsvector` osorik, soilik eslohi edo ordenamenduren balioztapen zuzenean irakurten dena.
- `\x07 || doc_id`: BM25 estatistika-lerroa, dokumentu-luzera eta tokito bakoitzaren maiztasuna kodetzen du; ordenamendurako ez da bektore osorak berriro irakur behar.

Dokumentu-zenbakia `anydb_autoid`-en `GinDoc` sekuentziak ematen dio; berrabioa, ezabatzea eta trantsuketa ez dute atzera eramateko.

Booleen balioztapenak bilaketa postfix programatzera konpilatzen du lehenik, eta iteratiboki exekutatzen du, nodo bakoitzarentzat etorkizun-kaxa sortu gabe. `Not`-ak osagarriaren eskaneatze orokorra erabiltzen du dokumentu-lerroak irakurtzeko, ez du aurrez dokumentu guztiak materializatzen; `And`-ren terminu negatiboak zuzenean aurrekoaren emaitzatik kenkitzen dira. Eslohi negatiboa eta pisu negatiboa oraindik kokapen edo pisu zehatzeko balioztapena behar du, beraz multzo osoko hautagaiak gordetzen dira, taula-jakinarazpenaren bidez estaltzen direnak. Taula-jakinarazpenak `SCAN_PAGE` orrialdekatuz irakurten ditu bektoreak eta erroilak, zabal bilaketek ez dute bektore guztiak aldi berean mantentzen.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Ekoizpen-eremuan `TiKvGinStore`-k `GinStore` unezko `SqlTxn`-ri lotzen dio; irakurta/idatzi metodo bakoitzak deitzen duenaren `TimeoutBudget`-a lehenik egiaztatu eta aplikatzen du, aurrekontua igotzean `Error::Timeout` itzultzen da lotura-errekikumea bidali aurretik. `GinStore`-ren gainerako inplementazioak murrizteko eta probatzeko erabil daitezke.

## Lerro-mailako segurtasuna

`RlsPolicy`-k `pg_policy` lerro bati dagokio. `RlsPlanner::compile`-k `RlsRequest` bat `using`, `check`, segurtasun-barrera eta plan-cache gildu gisa konpilatzen du.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Konbinazio-erregulak PostgreSQL-ekin bat datoz: `PERMISSIVE` politikak lehenik `OR` egiten du, `RESTRICTIVE` politikak gero `AND`, eta bi taldeen artean `AND`. Ez dago aplikagarriko politikarik balitz, isiltasunez ukatu egiten da. Politikaren `role_li` hutsa denean `PUBLIC` esan nahi du.

`WITH CHECK`-k `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` eta `COPY FROM` estaltzen ditu. `WITH CHECK` idatzi gabe egonean, `USING`-era itzultzen da. Balioztapenak huts egitean `Error::RlsViolation` itzultzen du, SQLSTATE `42501`; akatsak lehenengo politikaren adierazgarria `WITH CHECK`-n benetan kontribuitu duena jakinarazten du, ez `USING`-n soilik partehartzen duena edo `SELECT`-erako soilik erabilia dena.

`LEAKPROOF` barkerak politikaren predikatu bi zatitan zatitzen du:

- `barrier.pushdown`-k leakproof adierazgarriak soilik dituenak, seguru moduan biltegiratzean edo indizean behera bota daitezke;
- `barrier.local`-k gainerako adierazgarriak dituenak, barkeraren gainean balioztatu behar dira.

Erabiltzaileak emandako leakproof ez den baldintza ez da inoiz politikaren predikatu aurretik exekutatzen; `1 / (secret - 10)` ez du politikak ezkututako lerroak ikusten. `AND`-k terminu baka-baka zatitzen du, eta `OR`-ren adar bat ez bada leakproof, `OR` osoa lokalean mantentzen da.


Plan-cache gildua `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }`-k ikusizuneko segurtasun-kontestutik eratorritako rola baliozkoa eta predikatuan zimentatutako A moduko eremua barne hartzen ditu. `SECURITY DEFINER` ikusizunek jabearen rolarekin politikak datzen dituzte, eta `SecurityMode::definer`-rek jabeko `bypass_rls`/`is_owner` izen-izenak espresuki eraman, beraz `BYPASSRLS` edo taularen jabearen nortasuna duen deitzenek ez du funktio horren baimenak handitu ditzake; `SECURITY INVOKER`-k deitzen bere izen-izenak erabiltzen ditu.

`INSERT ... ON CONFLICT DO UPDATE` eta `MERGE`-k aginte batek adar bat baino gehiago jarraitzeko aukera du. `RlsPlan::branch_check_li` eta `branch_using_li`-k ekintza bakoitzarentzat predikatu independenteak gordetzen dituzte; `enforce_branch` eta `visible_branch`-k soilik benetan exekutatutako adarra balioztatzen dute, `enforce`-k berriz adar guztien kontserbatzaile `AND` mantentzen du.

`FilterPlan::barrier`-k politikaren predikatu eta erabiltzailearen baldintza uztartu ostean oraindik barrera behar den jakitortzen du; politika guztiak leakproof direnean ere, erabiltzailearen baldintza leakproof ez bada, flaga hau egia da.

## Kluser-ekitalien jakinarazpena

`NotifyBuffer`-k transakzio barnean `NOTIFY` unprovisionaltzat gordetzen du:

- Karga muga 8000 byte, kanal-izena muga 63 byte;
- Transakzio berean `(kanala, karga)` bikoiztaera kentzen da;
- `SAVEPOINT`-ek sakonera erregistratzen du, `RELEASE`-k barruko jakinarazpenak guraso-mailarekin batzen ditu, `ROLLBACK TO`-k barrukoa soilik baztertzen du;
- Soilik deitzaileak `COMMIT` deitzen duenean `commit_buffer`-ek transakzio bereko `MutationOverlay`-ra bizirailearen jakinarazpena idazten du.

`SYS_NOTIFY_LOG`-ren giltza:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Eskenatze eta GC guztiek `(org_id, database_id)` prefixotik hasten dira; erakunde artean ezin da ikusi. Denbora-barrilek TSO milisegundu fisikoetan 60 segundoz 60 segundoko zatiketa egiten dute; GCk barril osoak bakarrik ezabatzen ditu, eta uneko barrila ez du ukitzen.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` sortzean hasierako `now_tso` jasotzen du, eta marka horretatik aurrera harpidetzen da; iraganeko historikoa ez du berriz erreproduzitzen. `poll`-ek bakoitzean marka horretatik berriz eskenatzen du, eta permasio gisa gordutako giltzei bikoizteak kentzen zaizkio: giltzak `start_ts` ordenatzen dira, baina transakzioak aurkezpen-ordenan ikus daitezke; giltzen ordena markatzat erabiltzen bada, berandu aurkeztutako transakzio luzeak betiko saltatuko lirateke. Bikoizteak kentzeko multzoa da zuzentasun horren kostua; `advance_since_ts`-ek marka GCk seguru konfirmatutako mugara aurreratzen du, eta muga horren azpiko giltza guztiak garbitzen ditu, harpidetza luzeetan multzoaren tamaina mugatuta mantentzeko.

`poll`-ek `'A'` fotograma helburuko saioaren ilaran sartzen du, eta, ondoren, `WakeMatrix`-eko `CoreWakeGate` bidez Worker Core bakoitza esnatzen du; martxan dagoen nukleoak ez du sistema-deialdirik sortzen, eta loaldiko ertza soilik da benetan esnatzen duena. `drain_core_frame_li`-k nukleo baten bidali beharreko fotograma guztiak Infra Core-ari ematen dizkio, mesh bidez bidaltzeko; azkenik, `SessionNotifyQueue` Worker Core-ak berak edukitzen du, eta `ready_for_query` deitzen du askatzeko.

Saio bakoitzeko fotogramak `ReadyForQuery('I')` ertzean bakarrik igortzen dira. `T` edo `E` ertzetan cachean mantentzen dira; beraz, jakinarazpenek ez dute `DataRow` lerro anitzen artean sartzen.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Erabilera-mugak

- Indize bakoitza eta kanal-harpidetza-multzo bakoitza nukleo bakar batek ditu jabetzat; idazleek ez dute memoria partekatzen, eta nukleo arteko entrega `hio_mesh` bidez egiten da.
- Dokumentuko kokalekuak `u16` erabiltzen ditu; dokumentu bakar batek 16383 token-kokaleku adieraz ditzake.
- Tokenizazioak ASCII-ko maiuskulak eta minuskulak soilik bateratzen ditu; tokenizatzaileak ez du izenburu-errotikaketa egiten, eta `english` konfigurazioak hitz erabilgabeak bakarrik iragazten ditu.
- Kokaleku-frasen operandoek tokena edo frase-katea izan behar dute; azpiadierazpen boolear batek `<->`-rekin parte hartzen duenean ezin da kokaleku-tartea eman.
- `NotifyHub`-ek Hub-mailako markaren arabera harpidetzen da, eta giltzen bikoizte-kendeketa berandu aurkeztutako transakzioak ez galtzeko bermatzen du; permasio egunkaria bera ez da aurkezpen-ordena ilara.
- `drain_core_frame_li` nukleo arteko entrega-puntua da: fotogramak Hub-en mapatik irteten dira, mesh bidez igarotzen dira, eta saio horren jabe den Worker-era iristen dira.
- GCk denbora-barril osoetan egiten du lan, eta uneko barrila ez da aldez aurretik garbitzen.

## Probak

`engine/fts/tests/`-k honako hauek estaltzen ditu:

- Fragmentu arteko maiztasun handiko hitzen ebakidura eta konpresio-bategintza. Proban dokumentu-zenbakiak fragmentuaren mugaren aurretik hasten dira; automatikoko bategintza, eskuzko handitzeko garbitzea eta bategintzaren aurreko eta ondorengo trafiko-multzoen koherentzia egiaztatzen dira;
- Frases `<->` eta distantzia `<N>`, hilobia eta berreraikuntza;
- RLS modu laxoaren eta estuaren konbinazioa, uko egitea lehenetsita, `WITH CHECK`-eko `42501`, ON CONFLICT/`MERGE` adarren egiaztapena, `LEAKPROOF` hesia, A ereduaren eskualdea eta plangintza-kaxetako giltzak;
- Jakinarazpenen bikoizte-kendeketa, `SAVEPOINT` atzeraegitea, konfirmazioen eta atzeraegiteen egunkari-idazketak, erakundeen eta datu-baseen isolamendua, hasierako historikoa berriz erreproduzitzea, berandu aurkeztutako transakzioak, nukleo arteko fotograma-entrega, lo dagoen nukleoaren esnatzea eta `ReadyForQuery('I')` fotograma-ertzak.
