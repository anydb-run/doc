# anydb_fts

„anydb" trys antrinio lygio gebėjimai: visatekstė paieška, eilučių lygio saugumas ir klasterio įvykių pranešimai.

Trys podalys yra tarpusavyje nepriklausomos ir suprojektuotos pagal vieno branduolio nuosavybės principą: sesijos, planų talpykla ir saugojimo rankenos nėra bendrinamos tarp gijų, o tarp branduolių pranešimai perduodami tik per `hio_mesh`.

## Visatekstė paieška

`TsVector` saugo žodyno tvarka surūšiuotus terminus, jų pozicijas ir svorius; `TsQuery` palaiko `&`, `|`, `!` ir `<->` pozicinius posakius.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Anglų kalbos konfigūracija atmeta stopžodžius, tačiau pozicijų skaičiavimas tęsiamas kaip įprasta, todėl tarp stopžodžių esančių posakių atstumas sutampa su PostgreSQL. Žodžių skaidymas atlieka tik ASCII mažųjų raidžių konvertavimą; daugiabaičiai simboliai paliekami nepakeisti.

Atvirkštinis indeksas neįdeda visos įrašymo sąrašo į vieną raktą. Visos eilutės naudoja bendrą `t{phys}_i{idx}{scope}` priešdėlę, o `ShardedGin::with_prefix` leidžia ne SQL varikliams pakeisti ją į `v{org}{db}V{ver}` loginę priešdėlę:

- `\x00 || terminas || \x01 || u48 fragmentas`: suspaustas fragmentas, kurio vertė yra `roaring::RoaringBitmap`; kiekviename fragmente – ne daugiau kaip `2^16` dokumentų poslinkių.
- `\x02 || doc_id`: kompaktiška eilutė, susiejanti dokumentą su rankena; `\x03 || tipas || rankena`: eilutė, susiejanti rankeną su dokumento numeriu.
- `\x04 || terminas || \x01 || doc_id`: tiesioginio įrašymo `+1` / `-1` inkrementai.
- `\x06 || doc_id`: visas `tsvector`, skaitomas tik tikrinant posakius arba atliekant tikslų rikiavimo patikrinimą.
- `\x07 || doc_id`: BM25 statistikos eilutė, koduojanti dokumento ilgį ir kiekvieno termino dažnį, todėl rikiuojant nereikia iš naujo skaityti viso vektoriaus.

Dokumentų numerius skiria `anydb_autoid` sekos `GinDoc`; paleidus iš naujo, trinant ar kompaktuojant, numeriai neatsitraukia atgal.

Vertinant loginius išraiškas, užklausa pirmiausia sukompiuojama į postfiksų programą ir vykdoma iteraciniu būdu, todėl kiekvienam mazgui nesukuriama supakuota `future`. `Not` skenuoja dokumentų eilutes srautiniu būdu apskaičiuodama komplementą, nebedarydama visų dokumentų materializacijos; `And` neigiami elementai tiesiog atimami iš ankstesnių rezultatų. Posakių neigimas ir svirties neigimas vis dar reikalauja tikslaus patikrinimo pagal poziciją ar svorį, todėl išlaikomas visų kandidatų rinkinys, o jis susiaurinamas grįžtant prie lentelės. Grįžtant prie lentelės vektoriai ir rankenos skaitomi puslapiais pagal `SCAN_PAGE`, todėl plačios užklausos neužima visų vektorių vienu metu.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Produkcijoje `TiKvGinStore` susieja `GinStore` su einamuoju `SqlTxn`; kiekvienas skaitymo ar rašymo metodas pirmiausia patikrina ir taiko kviečiančiojo `TimeoutBudget`, o pasibaigus biudžetui, prieš siunčiant partinius užklausimus grąžinamas `Error::Timeout`. Likusi `GinStore` implementacija tinka įterpinimui ir testavimui.

## Eilučių lygio saugumas

`RlsPolicy` atitinka vieną `pg_policy` eilutę. `RlsPlanner::compile` sukompiuliuoja `RlsRequest` į `using`, `check`, saugumo barjerą ir planų talpyklos raktą.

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

Taisyklių derinimas atitinka PostgreSQL: `PERMISSIVE` politikos pirmiausia sujungiamos per `OR`, `RESTRICTIVE` – per `AND`, o tarp dviejų grupių taip pat `AND`. Nėra nė vienos taikytinos atlaidžios politikos – pagal nutylėjimą atmetama. Tuščia politikos `role_li` reikšmė reiškia `PUBLIC`.

`WITH CHECK` taikomas `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` ir `COPY FROM`. Jei `UPDATE` instrukcijoje nenurodyta `WITH CHECK`, grįstama prie `USING`. Patikrai nepavykus grąžinamas `Error::RlsViolation`, SQLSTATE `42501`; klaidos pranešime nurodoma pirmoji politika, iš tiesų pateikusi `WITH CHECK` išraišką, o ne tik dalyvavusi `USING` arba naudota tik `SELECT`.

`LEAKPROOF` barjeras suskaido politikos predikatą į dvi dalis:

- `barrier.pushdown` apima tik leakproof išraiškas ir gali būti saugiai nuleistas į saugojimo sistemą ar indeksą;
- `barrier.local` apima likusias išraiškas ir turi būti įvertinta virš barjero.

Vartotojo pateiktos ne leakproof sąlygos niekada nevykdomos prieš politikos predikatą, todėl `1 / (secret - 10)` nemato politikos paslėptų eilučių. `AND` skaidomas elementais atskirai; jei bent viena `OR` šaka yra ne leakproof, visas `OR` paliekamas lokalioje srityje.


Planų talpyklos raktas `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` apima veikiamą vaidmenį, nustatytą išsprendus vaizdo saugumo kontekstą, taip pat į predikatą įtvirtintą A modelio taikymo sritį. `SECURITY DEFINER` vaizdas politiką atitinka pagal savininko vaidmenį ir per `SecurityMode::definer` aiškiai perduoda savininko `bypass_rls`/`is_owner` žymas, todėl net kviečiantysis, turintis `BYPASSRLS` arba lentelės savininko teises, negali padidinti šios funkcijos privilegijų; `SECURITY INVOKER` naudoja paties kviečiančiojo žymas.

`INSERT ... ON CONFLICT DO UPDATE` ir `MERGE` instrukcija gali eiti per kelias šakas. `RlsPlan::branch_check_li` ir `branch_using_li` kiekvienam veiksmui išsaugo atskirus predikatus; `enforce_branch` ir `visible_branch` tikrina tik faktiškai vykdomas šakas, o `enforce` išlaiko konservatyvų visų šakų `AND`.

`FilterPlan::barrier` nurodo, ar sujungus politikos predikatą su vartotojo sąlygomis vis dar reikia barjero; net jei visa politika yra leakproof, šis ženklas išlieka teisingas, jei vartotojo sąlyga nėra leakproof.

## Klasterio pranešimai

`NotifyBuffer` transakcijos metu laikinai saugo `NOTIFY`:

- naudos įkrovos dydis – ne daugiau kaip 8000 baitų, kanalo pavadinimas – ne daugiau kaip 63 baitai;
- toje pačioje transakcijoje `(kanalas, nauda)` poros deduplicuojamos;
- `SAVEPOINT` įrašo gylį, `RELEASE` sujungia vidinių sluoksnių pranešimus su tėviniu sluoksniu, o `ROLLBACK TO` išmeta tik vidinių sluoksnių pranešimus;
- `commit_buffer` gyvybės pranešimą į toje pačioje transakcijoje esantį `MutationOverlay` įrašo tik tada, kai kviečiantysis atlieka `COMMIT`.

`SYS_NOTIFY_LOG` raktai yra šie:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Visi skenavimai ir GC prasideda nuo prefikso `(org_id, database_id)` ir tarp organizacijų nėra matomi. Laiko kibirai skirstomi pagal TSO fizines milisekundes kas 60 sekundžių; GC ištrina tik visus kibirus ir neliečia einamojo kibiro.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Konstruojant `NotifyHub` priimamas paleidimo `now_tso`; prenumerata prasideda nuo šio žymens, o senesnė istorija neatkurama. Kaskart `poll` iš naujo skenuoja nuo šio vandens lygio ir pašalina dublikatus pagal išsaugotus raktus: raktai surūšiuojami pagal `start_ts`, tačiau transakcijos matomos pateikimo tvarka. Jei vandens lygiui būtų naudojama raktų tvarka, vėlai pateiktos ilgos transakcijos būtų visam laikui praleidžiamos. Dublikatų rinkinys yra kaina už tokį teisingumą; `advance_since_ts` pakelia vandens lygį iki GC saugios pateikimo ribos ir išvalo visus raktus žemiau jos, todėl ilgalaikėje prenumeratoje rinkinio dydis išlieka apribotas.

`poll` įdeda `'A'` kadrą į tikslo sesijos eilę, o tada per `WakeMatrix` `CoreWakeGate` pažadina atitinkamą Worker Core. Veikiantis branduolys nesukelia sistemos kvietimų – pažadinimas iš tikrųjų įvyksta tik miego ribos perėjimo metu. `drain_core_frame_li` perduoda visus branduolio dar išsiuntinusius kadrus Infra Core, kuris juos išsiunčia per mesh; galiausiai `SessionNotifyQueue` išlieka pačio Worker Core rankose ir išlaisvinamas iškviečiant `ready_for_query`.

Kiekvienos sesijos kadrai siunčiami tik per `ReadyForQuery('I')` ribą. `T` arba `E` ribose kadrai ir toliau kaupiami talpykloje, todėl pranešimai neįterpiami tarp kelių `DataRow` eilučių.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Naudojimo apribojimai

- Vieną indeksą ir vieną kanalo prenumeratų rinkinį valdo vienas branduolys; rašytojai nesidalija atmintimi, o tarp branduolių duomenys perduodami per `hio_mesh`.
- Dokumentų pozicijoms naudojamas `u16`, todėl viename dokumente galima nurodyti 16383 žetonų pozicijas.
- Žetonavimas tik sujungia ASCII didžiąsias ir mažąsias raides; žetonuotuvas neatlieka žodžių kamienavimo, o `english` konfigūracija tik filtruoja stopžodžius.
- Pozicinių frazių operandais privalo būti žetonai arba frazių grandinės; boole'inės subreikšmės, dalyvaujančios `<->` operacijoje, negali pateikti pozicijų intervalo.
- `NotifyHub` prenumeratą nustato pagal Hub lygio vandens lygį, o raktų dublikatų pašalinimas užtikrina, kad vėlai pateiktos transakcijos neprarandamos; išsaugotas žurnalas savaime nėra pateikimo tvarkos eilė.
- `drain_core_frame_li` yra tarpbranduolinis perdavimo taškas: kadrai palieka Hub atvaizdavimą ir per mesh pasiekia sesiją valdantį Worker Core.
- GC vykdomas visais laiko kibirais; einamojo kibiro iš anksto neišvaloma.

## Testavimas

`engine/fts/tests/` apima:

- Tarp fragmentų dažnų žodžių sankirta ir suspaustas sujungimas. Testuojama, ar dokumentų numeriai pradedami priskirti prieš fragmento ribą, ir patikrinamas automatinis sujungimas, rankinis inkrementų išvalymas bei sutapusių rezultatų aibių vienodumas prieš ir po sujungimo;
- Frazė `<->` ir atstumas `<N>`, kapo žyma ir perkūrimas;
- RLS laisvojo/griežtojo derinys, numatytasis atsisakymas, `WITH CHECK` klaida `42501`, ON CONFLICT/`MERGE` šakų patikra, `LEAKPROOF` barjeras, A modelio veikimo sritis ir planų talpyklos raktai;
- Pranešimų deduplikavimas, `SAVEPOINT` atšaukimas, fiksavimo/atšaukimo žurnalo rašymas, organizacijų ir duomenų bazių izoliacija, paleisties istorijos neatkūrimas, vėlai fiksuojamos transakcijos, tarp branduolių kadrų perdavimas, miegančio branduolio pažadinimas ir `ReadyForQuery('I')` kadro ribos.
