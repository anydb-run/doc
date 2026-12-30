# anydb_fts

anydb kolm teisetaseme võimet: täistekstisisseotsing, ridade turvalisus ja klasteri sündmuste teavitamine.

Kolm alamsüsteemi on omavahel sõltumatud ja kõik on kavandatud ühetuumalise omandi põhimõttel: seanss, plaanimälu ja salvestushaldur ei jagata voogude vahel; tuumade vahel edastatakse sõnumeid ainult `hio_mesh` kaudu.

## Tervikteksti otsing

`TsVector` salvestab leksikograafilises järjekorras sõnaosad, asukohad ja kaalud; `TsQuery` toetab `&`, `|`, `!` ning `<->` asukohafraase.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Ingliskeelne konfiguratsioon jätab stoppsõnad välja, kuid asukohaloend jätkub tavapäraselt, mistõttu stoppsõnade vaheliste fraaside vahe vastab PostgreSQLi omale. Sõnaosadeks jaotamisel tehakse ainult ASCII-tähtede väiketäheliseks teisendamine; mitmebaidilised tähed säilitatakse algsete baitidena.

Invertseks indeksi puhul ei paigutata tervet posting-listi ühte võtmesse. Kõik read jagavad eesliidet `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` võimaldab mittesql-mootoritel asendada see loogilise eesliitega `v{org}{db}V{ver}`:

- `\x00 || sõnaosa || \x01 || u48 fragment`: tihendatud fragment, väärtusega `roaring::RoaringBitmap`, igas fragmendis maksimaalselt `2^16` dokumendi määreväge.
- `\x02 || doc_id`: kompaktne rida, mis seob dokumendi halduriga; `\x03 || tüüp || haldur`: rida, mis seob halduri dokumendinumbriga.
- `\x04 || sõnaosa || \x01 || doc_id`: veebikirjutamise `+1` / `-1` inkrement.
- `\x06 || doc_id`: täielik `tsvector`, loetav ainult fraaside või sorteerimise täpse kontrollimise korral.
- `\x07 || doc_id`: BM25 statistilise rida, kodeerib dokumendi pikkuse ja iga sõnaosa sageduse, sorteerimisel ei pea täielikku vektorit uuesti lugema.

Dokumendinumbrid eraldab `anydb_autoid` `GinDoc` seeria; taaskäivitamine, kustutamine ja tihendamine ei too neid kunagi tagasi.

Bulaarhinde hindamisel kompileeritakse päring kõigepealt järelmärgiprogrammiks ja täidetaksee seejärel iteratiivselt, ilma et iga sõlme jaoks luuakseks kastitud future. `Not` skaneerib dokumendiridu voogedastusliku täiendusega, ega enam esmalt materialiseeri kõiki dokumente; `And` negatiivsed liikmed lahutatakse otse eelmise liikme tulemusest. Fraaside pööramine ja kaalutud pööramine vajavad endiselt asukoha või kaalu järgi täpset kontrollimist, mistõttu säilitatakse kogu kandidaatide hulk ja kitsendatakse tabeli tagasivaatamise kontrolliga. Tagasivaatamise kontroll lugemist vektoreid ja haldureid lehekülje kaupa `SCAN_PAGE` järgi; laiaulatuslikud päringud ei hoi korraga mällu kõiki vektoreid.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Tootmiskeskkonnas sidub `TiKvGinStore` `GinStore` aktuaalse `SqlTxn`-iga; iga lugemis- ja kirjutamismeetod kontrollib esmalt kõneleja `TimeoutBudget`-i ning rakendab seda, aegunud eelarve korral tagastatakse `Error::Timeout` enne partii päringute saatmist. `GinStore` ülejäänud rakendused on kasutatavad sisseehitamiseks ja testimiseks.

## Reade taseme turvalisus

`RlsPolicy` vastab ühele `pg_policy` reale. `RlsPlanner::compile` kompileerib `RlsRequest`-i `using`-iks, `check`-iks, turvabarjääriks ja plaanimälu võtmeks.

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

Reeglite kombinatsioon vastab PostgreSQLi omale: `PERMISSIVE` poliitikad tehakse esmalt `OR`-iga, `RESTRICTIVE` poliitikad seejärel `AND`-iga, kahe rühma vahel `AND`. Kui kohaldatavat leebemat poliitikat ei ole, on vaikimisi keelatud. Poliitika tühi `role_li` tähistab `PUBLIC`-i.

`WITH CHECK` hõlmab `INSERT`-i, `UPDATE`-i, `INSERT ... ON CONFLICT DO UPDATE`-i, `MERGE`-i ja `COPY FROM`-i. Kui uuenduslauses puudub `WITH CHECK`, tagastatakse `USING`-ile. Kontrolli ebaõnnestumisel tagastatakse `Error::RlsViolation`, SQLSTATE on `42501`; veateade viitab esimesele poliitikale, mis tegelikult panustas `WITH CHECK` avaldise, mitte poliitikale, mis osales ainult `USING`-is või mida kasutati üksnes `SELECT`-i jaoks.

`LEAKPROOF` barjäär jagab poliitika predikaadi kaheks osaks:

- `barrier.pushdown` sisaldab ainult leakproof avaldisi ja saab ohutult allapoole salvestusse või indeksi tuletada;
- `barrier.local` sisaldab ülejäänud avaldisi ja neid tuleb hinnata barjääri kohal.

Kasutaja esitatud mittaleakproof tingimused ei täideta kunagi enne poliitika predikaati; `1 / (secret - 10)` ei näe poliitika varjatud ridu. `AND` jagatakse liikmete kaupa; kui `OR`-is on üks mittaleakproof haru, jääb kogu `OR` kohalikuks.


Plaanimälu võti `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` sisaldab vaate turvakonteksti lahendamisel saadud kehtivat rolli ning predikaati kinnistatud mudeli A ulatust. `SECURITY DEFINER` vaade sobitab poliitikaid omaniku rolli järgi ja kannab selgesõnaliselt omaniku `bypass_rls`/`is_owner` lippe kaudu `SecurityMode::definer`, seega ei saa isegi `BYPASSRLS`-i või tabeli omaniku staatusega kõneleja selle funktsiooni õigusi tõsta; `SECURITY INVOKER` kasutab kõneleja enda lippe.

`INSERT ... ON CONFLICT DO UPDATE` ja `MERGE` üks lause võib läbida mitu haru. `RlsPlan::branch_check_li` ja `branch_using_li` säilitavad iga teo jaoks sõltumatud predikaadid; `enforce_branch` ja `visible_branch` kontrollivad ainult tegelikult täidetud haru, `enforce` säilitab aga kõigi harude konservatiivse `AND`-i.

`FilterPlan::barrier` näitab, kas poliitika predikaadi ja kasutaja tingimuse ühendamisel on endiselt vaja barjääri; isegi kui kõik poliitikad on leakproof, jääb lipp tõeks niikaua, kui kasutaja tingimus pole leakproof.

## Klasteri teavitamine

`NotifyBuffer` puhvab transaktiooni sees `NOTIFY`-sõnumeid:

- koormise ülemine piir on 8000 baiti, kanalinime ülemine piir 63 baiti;
- samas transaktioonis `(kanal, koormine)` dubleerimiste eemaldamine;
- `SAVEPOINT` salvestab sügavuse, `RELEASE` liidab sisemise taseme teavitused vanemtasemega, `ROLLBACK TO` viskab ära ainult sisemise taseme;
- `commit_buffer` kirjutab elusateadise sama transaktiooni `MutationOverlay`-sse ainult siis, kui kutsepool teeb `COMMIT`-i.

`SYS_NOTIFY_LOG`-i klahvid on:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Kõik skaneerimised ja GC algavad eesliitest `(org_id, database_id)` ning ei ole organisatsioonide vahel nähtavad. Aegmügarikud jaotatakse TSO füüsiliste millisekundite järgi iga 60 sekundi järel; GC kustutab ainult terviklikke mügarikke ega puutu käimasolevasse mügarikku.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` võtab konstrueerimisel vastu käivituse `now_tso` ja hakkab sellest ajatemplist alates tellima, varasemat ajalugu tagasi mängimata. `poll` skaneerib iga kord uuesti sellest veetasemest ning eemaldab duplikaadid püsivalt salvestatud klahvide põhjal: klahvid on järjestatud `start_ts` järgi, kuid transaktsioonid on nähtavad esitamise järjekorras. Kui veetaseme määramiseks kasutataks klahvide järjekorda, jääksid hiljem esitatud pikad transaktsioonid igaveseks vahele. Duplikaatide eemaldamise kogum ongi selle õigsuse hind; `advance_since_ts` viib veetaseme GC jaoks ohutule esitamise piirile ja puhastab kõik sellest allpool olevad klahvid, hoides pikaajaliste tellimuste korral kogumi suuruse piiratud.

`poll` lisab `'A'`-raami sihtsessiooni järjekorda ja äratab seejärel `WakeMatrix`-i `CoreWakeGate` kaudu vastava Worker Core'i. Töötav tuum ei tee süsteemikõnesid; äratus toimub tegelikult ainult magamajäämise piiril. `drain_core_frame_li` annab ühe tuuma kõik saatmisootel raamid Infra Core'ile, mis saadab need meshi kaudu. Lõpuks hoiab `SessionNotifyQueue`-i ise Worker Core ja vabastab selle `ready_for_query` kutsega.

Iga sessiooni raamid saadetakse ainult `ReadyForQuery('I')` piiril. `T`- või `E`-piiril jätkatakse puhverdamist, mistõttu teatised ei satu mitme `DataRow`-i vahele.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Kasutuse piirangud

- Üht indeksit ja üht kanalitellimuste kogumit omab üks tuum; kirjutajad ei jaga mälu ning tuumade vahel toimub üleandmine `hio_mesh`i kaudu.
- Dokumendi asukohtade jaoks kasutatakse `u16`-d, mis võimaldab ühes dokumendis esindada 16383 leksemi asukohta.
- Sõnaeraldus muudab ainult ASCII suurtähti väikesteks; sõnaeraldaja ei tee stemmitamist ning `english`-konfiguratsioon filtreerib ainult stoppsõnad.
- Asukohafraasi operandid peavad olema leksemid või fraaside ahelad; boolealised alalausendid ei saa `<->`-ga osaledes anda asukohaintervalli.
- `NotifyHub` tellib Hubi taseme veetaseme järgi ning klahvidel põhinev duplikaatide eemaldamine tagab, et hiljem esitatud transaktsioone ei kaota; püsiv logi ise ei ole esitamise järjekord.
- `drain_core_frame_li` on tuumadevaheline üleandmispunkt: raamid lahkuvad Hubi kaardistusest ja jõuavad meshi kaudu sessiooni omavasse Worker Core'i.
- GC töötab täielike aegmügarikena ning käimasolevat mügarikku ei puhastata ette.

## Testid

`engine/fts/tests/` hõlmab:

- Shardidevaheliste sagedaste sõnade lõike ja kompressiooniühendamist. Test alustab dokumentide numbrite eraldamist shardide piirist veidi enne ning kontrollib automaatse ühendamise, käsitsi tühjendatud lisandite ning enne ja pärast ühendamist saadud tabamuste kogumite järjepidevust;
- Fraasid `<->`, kaugus `<N>`, hauakivid ja rekonstrueerimine;
- RLS-i lõdva/rangete reeglite kombinatsioonid, vaikimisi keeld, `WITH CHECK`-i `42501`, ON CONFLICT/`MERGE` harude kontroll, `LEAKPROOF`-barjäär, skeemi A ulatus ja kavade vahemälu klahvid;
- Teadete duplikaatide eemaldamine, `SAVEPOINT`-i tagasivõtmine, esitamise/tagasivõtmise logimine, organisatsioonide ja andmebaaside isoleerimine, käivituse ajaloo tagasimängimata jätmine, hiljem esitatud transaktsioonid, tuumadevaheline raamide üleandmine, magavate tuumade äratamine ning `ReadyForQuery('I')` raami piirid.
