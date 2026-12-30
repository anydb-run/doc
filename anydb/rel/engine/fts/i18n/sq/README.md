# anydb_fts

Tre aftësitë sekondare të anydb: kërkim me tekst të plotë, siguri në nivelin e rreshtit dhe njoftim i ngjarjeve të klasterit.

Tri nën-sistemat janë të pavarur nga njëri-tjetri, të gjitha të dizajnuara sipas parimit të pronësisë bërthameje të vetme: sesionet, koshumi i planeve dhe duartësitë e ruajtjes nuk ndahen ndërrrjetore, ndërrrjetore komunikohet vetëm përmes `hio_mesh`.

## Kërkim me tekst të plotë

`TsVector` ruan tokenet e renditura sipas rendit fjalor, pozicionet dhe peshat; `TsQuery` mbështet `&`, `|`, `!` dhe fjalëzvarrat me pozicion `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Konfigurimi anglisht i hud fjalët e ndaluar, por numërimi i pozicioneve vazhon siç duhet, prandaj intervale midis fjalëve të ndaluar në fjalëzvarra janë në përputhje me PostgreSQL. Skanimi bën vetëm foldim ASCII në shkronja të vogla; karakteret multibyte ruhen sipas byte-ave origjinale.

Indeksi invers nuk vendos një listë të plotë posting në një çelës. Të gjitha rreshtet ndajnë parafiksin `t{phys}_i{idx}{scope}`, `ShardedGin::with_prefix` lejon që motorët jo-SQL ta zëvendësojnë me parafiks logjik `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 segment`: segmente të kompresuara, vlera `roaring::RoaringBitmap`, çdo segment deri në `2^16` ofse dokumentesh.
- `\x02 || doc_id`: rresht kompakt nga dokumenti te duartësia; `\x03 || lloji || duartësia`: nga duartësia te numri i dokumentit.
- `\x04 || token || \x01 || doc_id`: rritje `+1` / `-1` për shkrim online.
- `\x06 || doc_id`: `tsvector` i plotë, lexohet vetëm kur bëhet fjalë për verifikim të saktë të fjalëzvarrave ose renditjes.
- `\x07 || doc_id`: rresht statistikash BM25, kodon gjatësinë e dokumentit dhe frekuencën e çdo tokeni, renditja nuk kërkon rilexim të vektorit të plotë.

Numrat e dokumenteve shpërndahen nga sekuencat `GinDoc` të `anydb_autoid`; rifilatja, fshirja dhe kompresimi nuk i kthejnë mbrapsht.

Evaluimi bolean fillimisht kompilon pyetjen në një program pasafiks, pastaj e ekzekuton iterativisht, pa krijuar future të mbuksur për çdo nyje. `Not` përdor skanim me rrjedhë të suplementit mbi rreshtet e dokumenteve, nuk materializon më të gjitha dokumentet fillimisht; `And` zbrit termat negativë direkt nga rezultati i termit të parë. Invertimi i fjalëzvarrave dhe invertimi me peshë kërkon ende verifikim të saktë sipas pozicionit ose peshës, prandaj mbahet grupi i plotë i kandidateve, i ngushtuar nga verifikimi i kthimit te tabela. Verifikimi i kthimit te tabela lexon vektorët dhe duartësitë me faqe `SCAN_PAGE`; pyetjet e gjera nuk mbajnë të gjitha vektorët njëkohësisht në memoriam.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Mjedesi prodhimor përdor `TiKvGinStore` për të lidhur `GinStore` me `SqlTxn` aktual; çdo metodë leximi/shkrimi fillimisht kontrollon dhe aplikon `TimeoutBudget` të thirrësit, buxheti i skaduar kthen `Error::Timeout` përpara se të dërgohet kërkesa e grumbulluar. Implementimi tjetër i `GinStore` mund të përdoret për përfshirje dhe teste.

## Siguri në nivelin e rreshtit

`RlsPolicy` korrespondon me një rresht të `pg_policy`. `RlsPlanner::compile` kompilon një `RlsRequest` në `using`, `check`, barrierë sigurie dhe çelës koshumi të planeve.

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

Rregullat e kombinimit janë në përputhje me PostgreSQL: strategjitë `PERMISSIVE` bëhen `OR` fillimisht, strategjitë `RESTRICTIVE` bëhen `AND` më pas, midis dy grupeve `AND`. Nëse s'ka asnjë strategji të largët e të zbatueshme, mohohet parazburim. `role_li` bosh i strategjisë do të thotë `PUBLIC`.

`WITH CHECK` mbulon `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` dhe `COPY FROM`. Kur fjala me ndryshim nuk e ka `WITH CHECK`, kthehet te `USING`. Dështimi i verifikimit kthen `Error::RlsViolation`, SQLSTATE `42501`; raporti i gabimit tregon strategjinë e parë që me të vërtët kontribuoi me shprehje `WITH CHECK`, jo strategjinë që u përdor vetëm për `USING` ose vetëm për `SELECT`.

Barriera `LEAKPROOF` e ndan predikatin e strategjisë në dy pjesë:

- `barrier.pushdown` përmban vetëm shprehjet leakproof, mund të shtyhet me siguri te ruajtja ose indeksi;
- `barrier.local` përmban shprehjet e tjera, duhet të vlerësohet mbi barrierë.

Kushtet jo-leakproof të përdoruesit nuk ekzekutohen kurrë përpara predikatit të strategjisë, `1 / (secret - 10)` nuk sheh rreshtet e fshestra nga Strategjia. `AND` ndahet term pas termi; sa kohë ka një degë jo-leakproof në `OR`, i gjithë `OR` mbetet lokal.


Çelësi i koshumit të planeve `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` përfshin rolin e vlefshëm pas zgjidhjes së kontekstit të sigurores së pamjes, si dhe skopin e Modelit A të fikuar në predikat. Pamjet `SECURITY DEFINER` përputhen me strategjinë sipas rolit të pronarit dhe mbajnë shenjat `bypass_rls`/`is_owner` të pronarit eksplicitisht përmes `SecurityMode::definer`, prandaj thirrësi me `BYPASSRLS` ose identiteti i pronarit të tabelës nuk mund të ngrejë privilegjat e funksionit; `SECURITY INVOKER` përdor shenjat e vetë thirrësit.

`INSERT ... ON CONFLICT DO UPDATE` dhe `MERGE` një fjalë mund të ndjekë shumë degë. `RlsPlan::branch_check_li` dhe `branch_using_li` mbajnë predikate të pavarura për çdo veprim; `enforce_branch` dhe `visible_branch` verifikojnë vetëm degën e ekzekutuar në fakt, `enforce` ruan `AND` konservativ të të gjitha degëve.

`FilterPlan::barrier` tregon nëse është ende e nevojshme barrierë pasi predikati i strategjisë u bashkua me kushtet e përdoruesit; edhe nëse të gjitha strategjitë janë leakproof, sa kohë kushti i përdoruesit nuk është leakproof, shenja mbetet e vërtetë.

## Njoftim i klasterit

`NotifyBuffer` ruaj tempore `NOTIFY` brenda tranzaksionit:

- Kufiri i barres së pagës 8000 byte, kufiri i emrit të kanalit 63 byte;
- Hiq dyfishimin e `(kanali, barra e pagës)` brenda të njëjtit tranzaksion;
- `SAVEPOINT` regjistron thellësinë, `RELEASE` bashkon njoftimet e shtresës së brendshme te shtresa prind, `ROLLBACK TO` hedh vetëm shtresën e brendshme;
- Vetëm kur thirrësi lëshon `COMMIT`, `commit_buffer` e shkruan njoftimin e mbijetesës në `MutationOverlay` të së njëjtës transaksioni.

Çelësit e `SYS_NOTIFY_LOG` janë:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Të gjitha skanimet dhe GC-ja nisin nga parashtesa `(org_id, database_id)` dhe nuk janë të dukshme ndërmjet organizatave. Shkallët kohore ndahen çdo 60 sekonda sipas milisekondave fizike të TSO-së; GC-ja fshin vetëm shkallë të plota dhe nuk prek shkallën aktuale.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` merr `now_tso`-në e nisjes gjatë ndërtimit dhe fillon abonimin nga ky vulë kohore, pa ribërtuar historikun më të hershëm. `poll` ribëhet skanim nga ky nivel çdo herë dhe heq duplikatat sipas çelësave të ruajtur: çelësat renditen sipas `start_ts`, por transaksionet shfaqen sipas rendit të komitimit; nëse renditja e çelësave përdoret si nivel, transaksionet e gjata të komituara më vonë do të anashkalojnë përgjithmonë. Koleksioni i heqjes së duplikatave është kostoja e kësaj korrektesie; `advance_since_ts` e avanon nivelin deri te kufiri i komitimit i sigurt për GC-në dhe pastron të gjithë çelësat nën të, duke e mbajtur madhësinë e koleksionit të kufizuar në abonimet afatgjata.

`poll` vendos kuadrin `'A'` në radhën e seancës së synuar dhe, përmes `CoreWakeGate` të `WakeMatrix`, zgjon Worker Core-in përkatës; bërthamat aktive nuk prodhojnë thirrje sistemi, zgjimi i vërtetë ndodh vetëm në skajin e gjumit. `drain_core_frame_li` ua dorëzon të gjitha kuadratet në pritje të një bërthame Infra Core-it, i cili i dërgon përmes mesh-it; në fund, `SessionNotifyQueue` mbahet nga vetë Worker Core-i dhe çlihet me thirrjen `ready_for_query`.

Kuadratet e çdo seance dërgohen vetëm në kufirin `ReadyForQuery('I')`. Në kufijtë `T` ose `E` vazhdohet me keshë, prandaj njoftimet nuk iu nëfishojnë rreshtave të shumtë të `DataRow`-it.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Kufizime përdorimi

- Një indeks dhe një koleksion abonimesh kanali zotërohen nga një bërthamë; shkruesit nuk ndajnë memorie, dorëzimi ndërbërthamor bëhet përmes `hio_mesh`.
- Pozicionet e dokumentit përdorin `u16`; një dokument mund të përfaqësojë 16383 pozicione termash.
- Ndarja në terma thjesht bashkon shkronjat e mëdha dhe të vogla ASCII; ndarësi nuk kryen rrënjëzim dhe konfigurimi `english` vetëm filtron fjalët stop.
- Operandët e frazave pozicionale duhet të jenë terma ose zinxhirë frazash; nëse një nënshprehje logjike bashkëson në `<->`, nuk mund të jepet një interval pozicionesh.
- `NotifyHub` abonohet sipas nivelit të Hub-it dhe, falë heqjes së duplikatave sipas çelësave, siguron që transaksionet e komituara me vonesë të mos humbasin; logu i ruajtur vetë nuk është një radhë sipas rendit të komitimit.
- `drain_core_frame_li` është pika e dorëzimit ndërbërthamor: kuadratet largohen nga hartimi i Hub-it dhe, përmes mesh-it, mbërrijnë te Worker Core-i që zotëron seancën.
- GC-ja vepron në njësi të plota kohore; shkalla aktuale nuk pastrohet paraprakisht.

## Testimi

`engine/fts/tests/` mbulon:

- Interseksioni i termave me frekuencë të lartë ndërmjet fragmenteve dhe bashkimi i kompresuar. Testi fillon të caktojë numra dokumentesh para kufirit të fragmenteve dhe verifikon bashkimin automatik, pastrimin manual të shtesave si dhe konformitetin e koleksioneve të përputhjeve para dhe pas bashkimit;
- Frazat `<->` dhe distanca `<N>`, varret dhe rindërtimi;
- Kombinimet e lehta/të rrehta të RLS, refuzimi parazgjedhës, `42501` i `WITH CHECK`, verifikimi i degëve ON CONFLICT/`MERGE`, pengesa `LEAKPROOF`, fusha veprimi i skemës A dhe çelësi i keshës së planeve;
- Heqja e duplikatave të njoftimeve, kthimi prapa i `SAVEPOINT`-it, shkrimi i logut gjatë komitimit/kthimit prapa, izolimi i organizatave dhe bazave të të dhënave, mos-ribërtimi i historikut të nisjes, transaksionet e komituara me vonesë, dorëzimi i kuadrave ndërbërthamor, zgjimi i bërthamave në gjumë dhe kufiri i kuadrit `ReadyForQuery('I')`.
