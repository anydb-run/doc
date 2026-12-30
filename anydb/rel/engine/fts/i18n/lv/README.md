# anydb_fts

anydb trīs sekundārās iespējas: pilnteksta meklēšana, rindu līmeņa drošība un klastera notikumu paziņojumi.

Visas trīs apakšsistēmas ir savstarpēji neatkarīgas un izstrādātas pēc viena kodola īpašuma modeļa: sesijas, plānu kešatmiņa un glabāšanas rokturi netiek koplietoti starp pavedieniem, bet starp kodoliem ziņas tiek pārraidītas tikai ar `hio_mesh`.

## Pilnteksta meklēšana

`TsVector` glabā vārdus, to pozīcijas un svarus, sakārtotus pēc vārdnīcas secības; `TsQuery` atbalsta `&`, `|`, `!` un `<->` pozīcijas frāzes.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Angļu konfigurācija izmet stopvārdus, taču pozīciju skaitīšana turpinās kā ierasts, tāpēc stopvārdu starpā esošo frāžu attālums atbilst PostgreSQL. Tokenizācija veic tikai ASCII mazo burtu normalizāciju; daudzbaiteņu rakstzīmes tiek saglabātas to sākotnējos baetos.

Invertajā indeksā visa posting list netiek ievietota vienā atslēgā. Visām rindām ir kopīgs prefikss `t{phys}_i{idx}{scope}`, bet `ShardedGin::with_prefix` ļauj ne-SQL dzinējiem to aizstāt ar loģisko prefiksu `v{org}{db}V{ver}`:

- `\x00 || tokens || \x01 || u48 fragments`: kompresēts fragments, kura vērtība ir `roaring::RoaringBitmap`; katrā fragmentā var būt ne vairāk kā `2^16` dokumentu ofseti.
- `\x02 || doc_id`: kompakta rinda, kas saista dokumentu ar rokturi; `\x03 || tips || rokturis`: roktura saite ar dokumenta numuru.
- `\x04 || tokens || \x01 || doc_id`: tiešsaistes rakstīšanas inkrementālie pieaugumi `+1` / `-1`.
- `\x06 || doc_id`: pilns `tsvector`, ko lasa tikai tad, ja nepieciešama precīza frāžu vai kārtotās meklēšanas pārbaude.
- `\x07 || doc_id`: BM25 statistikas rinda, kurā kodēts dokumenta garums un katra tokena biežums, lai kārtotā meklēšana neprasītu pilna vektora atkārtotu lasīšanu.

Dokumentu numurus piešķir `anydb_autoid` sekvence `GinDoc`; restartēšana, dzēšana un kompresija to neatgriezeniski nesamazina.

Boolea izvērtēšana vispirms kompilē vaicājumu pēcpieauguma programmā un pēc tam to izpilda iteratīvi, neradot iepakotus future katram mezglam. `Not` izmanto straumisku komplementa skenēšanu pār dokumentu rindām, vairs nevis iepriekš materializē visus dokumentus; `And` negatīvos locekļus atņem tieši no iepriekšējā rezultāta. Frāžu un svērtu izteiksmu negācija joprojām prasa precīzu pārbaudi pēc pozīcijas vai svara, tāpēc tiek saglabāti visi kandidāti, kurus sašaurina, atgūstot datus no tabulas. Datu atgūšana notiek pa `SCAN_PAGE` lapām, lasot vektorus un rokturus, tāpēc plaši vaicājumi neuztur atmiņā visus vektorus vienlaikus.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Ražošanas vidē `TiKvGinStore` piesaista `GinStore` pašreizējam `SqlTxn`; katra lasīšanas vai rakstīšanas metode vispirms pārbauda un piemēro izsaukuma `TimeoutBudget`, un, ja budžets ir izsmelts, pirms masveida pieprasījumu nosūtīšanas tiek atgriezts `Error::Timeout`. Pārējo `GinStore` implementāciju var izmantot iestrādāšanai un testēšanai.

## Rindu līmeņa drošība

`RlsPolicy` atbilst vienai `pg_policy` rindai. `RlsPlanner::compile` kompilē `RlsRequest` par `using`, `check`, drošības barjeru un plāna kešatmiņas atslēgu.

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

Noteikumu kombinēšana atbilst PostgreSQL: `PERMISSIVE` politikas vispirms tiek apvienotas ar `OR`, `RESTRICTIVE` politikas — ar `AND`, bet abas grupas savstarpēji — ar `AND`. Ja nav nevienas piemērojamas atļaujošas politikas, piekļuve pēc noklusējuma tiek atteikta. Ja politikas `role_li` ir tukšs, tas nozīmē `PUBLIC`.

`WITH CHECK` attiecas uz `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` un `COPY FROM`. Ja `UPDATE` instrukcijā nav norādīts `WITH CHECK`, tiek izmantots `USING`. Pārbaudes neveiksme atgriež `Error::RlsViolation` ar SQLSTATE `42501`; kļūdas ziņojumā tiek norādīta pirmā politika, kas faktiski ietvēra `WITH CHECK` izteiksmi, nevis politika, kas piedalījās tikai `USING` vai tika izmantota tikai `SELECT`.

`LEAKPROOF` barjera sadala politikas predikātu divās daļās:

- `barrier.pushdown` satur tikai leakproof izteiksmes un to var droši pārvietot uz glabāšanas vai indeksa līmeni;
- `barrier.local` satur pārējās izteiksmes, kuras jāizvērtē virs barjeras.

Lietotāja norādītie ne-leakproof nosacījumi nekad netiek izpildīti pirms politikas predikāta; izteiksme `1 / (secret - 10)` neredz politikas slēptos dokumentus. `AND` tiek sadalīts pa locekļiem, un, ja kaut vienā `OR` zarā ir ne-leakproof nosacījums, viss `OR` paliek lokālā izvērtēšanā.


Plāna kešatmiņas atslēga `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` ietver skata drošības konteksta izšķiršanas rezultātā iegūto derīgo lomu, kā arī predikātā fiksēto modeļa A darbības jomu. `SECURITY DEFINER` skats saskaņo politikas ar tā īpašnieka lomu un ar `SecurityMode::definer` nepārprotami norāda īpašnieka `bypass_rls`/`is_owner` karogus; tādēļ pat izsaukējs ar `BYPASSRLS` vai tabulas īpašnieka tiesībām nevar paaugstināt šīs funkcijas privilēģijas; `SECURITY INVOKER` izmanto paša izsaukēja karogus.

Viena `INSERT ... ON CONFLICT DO UPDATE` vai `MERGE` instrukcija var izpildīties vairākos zarus. `RlsPlan::branch_check_li` un `branch_using_li` katrai darbībai saglabā atsevišķu predikātu; `enforce_branch` un `visible_branch` pārbauda tikai faktiski izpildīto zaru, savukārt `enforce` saglabā visu zaru konservatīvo `AND`.

`FilterPlan::barrier` norāda, vai pēc politikas predikāta un lietotāja nosacījumu apvienošanas joprojām ir nepieciešama barjera; pat ja visa politika ir leakproof, šis karogs joprojām ir patiesais, ja lietotāja nosacījums ir ne-leakproof.

## Klastera paziņojumi

`NotifyBuffer` transakcijas laikā īslaicīgi uzglabā `NOTIFY`:

- slodzes maksimālais apjoms ir 8000 baiti, bet kanāla nosaukuma — 63 baiti;
- tajā pašā transakcijā dublējumi tiek noņemti pēc `(kanāls, slodze)` pāra;
- `SAVEPOINT` reģistrē dziļumu; `RELEASE` apvieno iekšējā līmeņa paziņojumus ar vecāka līmeņa paziņojumiem, bet `ROLLBACK TO` izmet tikai iekšējā līmeņa paziņojumus;
- Tik tad, kad izsaucējs izpilda `COMMIT`, `commit_buffer` ieraksta dzīvotspējas paziņojumu tās pašas transakcijas `MutationOverlay`.

`SYS_NOTIFY_LOG` atslēgas ir:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Visi skenējumi un GC sākas ar `(org_id, database_id)` prefiksu; dati starp organizācijām nav redzami. Laika spaiņus dal pa TSO fiziskajām milisekundēm ik pēc 60 sekundēm; GC dzēš tikai veselus spaiņus, neierodoties pašreizējā spainī.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` konstrukcijas laikā saņem sākuma `now_tso`, sākt abonēšanu no šī laika zīmoga un neatkārtojot agrāku vēsturi. `poll` katru reizi pārskenē no šī ūdenslīmeņa un novērš dublikātus pēc noturīgajām atslēgām: atslēgas tiek kārtotas pēc `start_ts`, taču transakcijas ir redzamas to apstiprināšanas secībā. Ja ūdenslīmenim izmantotu atslēgu secību, vēlāk apstiprinātas ilgstošas transakcijas tiktu pastāvīgi izlaistas. Dublikātu kopa ir šīs pareizības cena; `advance_since_ts` pārvieto ūdenslīmeni līdz GC drošajai apstiprināšanas robežai un notīra visas tās zem esošās atslēgas, saglabājot ilgtermiņa abonementa kopas lielumu ierobežotu.

`poll` ievieto `'A'` kadru mērķa sesijas rindā un pēc tam ar `WakeMatrix` `CoreWakeGate` modina atbilstošo Worker Core; darbojošies kodols nerada sistēmas izsaukumus, un patiesi modināšana notiek tikai miega robežas brīdī. `drain_core_frame_li` nodoš visa kodola gaidošos kadrus Infra Core, kas tos nosūta caur mesh; galu galā `SessionNotifyQueue` pieder pašam Worker Core, kas izsauc `ready_for_query`, lai to atbrīvotu.

Katras sesijas kadri tiek nosūtīti tikai pie `ReadyForQuery('I')` robežas. `T` vai `E` robežās kadri joprojām tiek kešoti, tādēļ paziņojumi netiek ievietoti starp vairākām `DataRow` rindām.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Izmantošanas ierobežojumi

- Vienu indeksu un vienu kanāla abonēšanas kopu pieder viens kodols; rakstītāji nekoplieto atmiņu, un starpkodolu piegāde notiek caur `hio_mesh`.
- Dokumentu pozīcijām tiek izmantots `u16`, tādēļ vienā dokumentā var norādīt 16383 tokenu pozīcijas.
- Tokenizācija apvieno tikai ASCII lielos un mazos burtus; tokenizators neveic stammēšanu, un `english` konfigurācija tikai filtrē stopvārdus.
- Pozīciju frāžu operāndiem jābūt tokeniem vai frāžu ķēdēm; ja booleiska apakšizteiksme piedalās `<->` operācijā, tā nevar norādīt pozīciju diapazonu.
- `NotifyHub` abonē atbilstoši Hub līmeņa ūdenslīmenim un ar atslēgu dublikātu novēršanu nodrošina, ka vēlāk apstiprinātas transakcijas netiek zaudētas; pats noturīgais žurnāls nav apstiprināšanas secības rinda.
- `drain_core_frame_li` ir starpkodolu nodošanas punkts: kadri pamet Hub kartējumu un caur mesh nonāk līdz Worker, kuram pieder attiecīgā sesija.
- GC darbojas ar veseliem laika spaiņiem; pašreizējais spainis netiek notīrīts pirms laika.

## Testēšana

`engine/fts/tests/` aptver:

- Augstas frekvences vārdu kopas un kompresijas apvienošana starp shantiem. Testā dokumentu numuri tiek piešķirti, sākot no shanta robežas priekšpuses, lai pārbaudītu automātisko apvienošanu, manuālo pieauguma iztīrīšanu un sakritību starp trāpījumu kopām pirms un pēc apvienošanas;
- Frāzes `<->`, attālums `<N>`, kapakmeņi un pārveidošana;
- RLS brīvās/strogu kombinācijas, noklusējuma atteikums, `WITH CHECK` `42501`, ON CONFLICT/`MERGE` zaru validācija, `LEAKPROOF` barjera, A modeļa darbības joma un plāna keša atslēgas;
- Paziņojumu dublikātu novēršana, `SAVEPOINT` atkāpšanās, apstiprināšanas/atkāpšanās žurnālrakstīšana, organizāciju un datubāžu izolācija, sākuma vēstures neatkārtošana, vēlāk apstiprinātas transakcijas, starpkodolu kadru nodošana, miega kodolu modināšana un `ReadyForQuery('I')` kadru robežas.
