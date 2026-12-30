# anydb_fts

Þrír annarsstigsgetur anydb: fulltextaleit, öryggi á röðastigi og tilkynningar um atburði í klöstrum.

Undirkerfin þrjú eru óháð hvoru öðru og hönnuð öll með einkaeigna eðli eins kjarna: sessir, skipulagsgeymsla og geymsluhandföng eru ekki deild milli þráða, en miðlar milli kjarna eiga sér stað eingöngu með skilaboðum um `hio_mesh`.

## Fulltextaleit

`TsVector` geymir orðþætti, staðsetningar og vægi í orðabókarstefnu; `TsQuery` styður `&`, `|`, `!` og staðsetningarfrasa með `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Ensku uppsetningin sleppir burtumálum, en staðsetningartalningin heldur áfram eins og venjulega, þannig að fjarlægðin milli orða yfir burtumál samsvarar PostgreSQL. Orðaskipting breytir aðeins ASCII-stöfum í smástöfi; fleirbæta stafir varðveitast eins og þeir eru í bætum.

Innbyrðisvísillinn setur ekki heila posting list í einn lykil. Allar raðir deila forskeytinu `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` gerir ó-SQL vélum kleift að skipta því út fyrir forritlegt forskeyti á forminu `v{org}{db}V{ver}`:

- `\x00 || orðþáttur || \x01 || u48-brot`: þjappað brot, þar sem gildið er `roaring::RoaringBitmap` og hvert brot getur hýst að hámarki `2^16` skjölunarbeygjur.
- `\x02 || doc_id`: þjappað röð frá skjölum til handfanga; `\x03 || gerð || handfang`: röð frá handföngum til skjölunúmera.
- `\x04 || orðþáttur || \x01 || doc_id`: `+1` / `-1` aukning sem skrifuð er í beinni.
- `\x06 || doc_id`: fullur `tsvector`, sem er aðeins lesinn þegar nákvæm athugun á frösum eða raðstöðu er nauðsynleg.
- `\x07 || doc_id`: BM25-tölfræðiröð sem kóðar lengd skjalsins og tíðni hvers orðþáttar, svo ekki þarf að lesa fulla vektorinn aftur við raðstöðu.

Skjölunúmer eru úthlutað af `GinDoc`-raðtölunni í `anydb_autoid`; endurræsingar, eyðingar og þjöppun draga þau aldrei til baka.

Sannleitsmat á booleyskum skilaboðum þýðir fyrst fyrirspurnina í eftirfylgni og keyrir hana síðan í íhaldi án þess að búa til pakkaðar future fyrir hvert hnút. `Not` skannar skjölaraðir með streymdu fyllingarsafni og myndar ekki lengra öll skjöl fyrirfram; neikvæð lið í `And` eru dregin beint frá úrslitum fyrri liða. Andhverfa frasa og andhverfa með vægi þarf enn að sannreyna nákvæmlega eftir staðsetningu eða vægi, því er öll frumvalin haldið og fínstillt með endurlestri úr töflu. Endurlesturinn les vektor og handföng í síðum samkvæmt `SCAN_PAGE`, svo breiðar fyrirspurnir halda ekki öllum vektorum í minni samtímis.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Í framleiðslu umhverfi bindur `TiKvGinStore` `GinStore` að núverandi `SqlTxn`; hver lesi- og skriftaraðferð athugar og beitir fyrst `TimeoutBudget` aðilans sem kallar á hana, og ef tíminn rennur út er `Error::Timeout` skilað áður en hópfyrirspurnir eru sendar. Aðrir hlutar útfærslu `GinStore` má nota í innbyggðum kerfum og prófunum.

## Öryggi á röðastigi

`RlsPolicy` samsvarar einni röð í `pg_policy`. `RlsPlanner::compile` þýðir `RlsRequest` í `using`, `check`, öryggishindrun og lykil fyrir skipulagsgeymslu.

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

Samsetningareglurnar eru sömu og í PostgreSQL: `PERMISSIVE` stefnur eru fyrst sameinaðar með `OR`, `RESTRICTIVE` stefnur með `AND`, og hóparnir tveir eru síðan sameinaðir með `AND`. Ef engin viðeigandi `PERMISSIVE` stefna er er aðgangur hafnaður sem staðall. Tómt `role_li` í stefnu táknar `PUBLIC`.

`WITH CHECK` nær yfir `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` og `COPY FROM`. Ef `WITH CHECK` er ekki tekið fram í uppfærsluskipun er aftur farið yfir í `USING`. Ef athugunin mistekst er `Error::RlsViolation` skilað með SQLSTATE `42501`; villutilkynningin nefnir fyrstu stefnuna sem raunverulega kom fram með `WITH CHECK`-tjáningu, ekki þá sem aðeins tóku þátt í `USING` eða voru aðeins notaðar við `SELECT`.

`LEAKPROOF`-hindrunin skiptir stefnuskilyrðinu í tvo hluta:

- `barrier.pushdown` inniheldur aðeins leakproof-tjáningar og má örugglega færa niður til geymslu eða vísils;
- `barrier.local` inniheldur hina táknana og verður að meta ofan við hindrunina.

Skilyrði sem notandinn gefur upp og eru ekki leakproof fara aldrei á undan stefnuskilyrðinu; `1 / (secret - 10)` sér ekki þær raðir sem stefnan felur. `AND` er skipt í liði, en ef ein grein í `OR` er ekki leakproof verður allur `OR`-hlutinn eftir á staðnum.


Lykill skipulagsgeymslunnar `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` inniheldur gilda hlutverkið eftir að öryggissamhengi sjónarhornsins hefur verið greint, ásamt scope mynsturs A sem hefur verið fest í stefnuskilyrðinu. `SECURITY DEFINER`-sjónarhorn velur stefnu samkvæmt hlutverki eiganda þess og ber skýrt með sér `bypass_rls`/`is_owner`-merki eigandans í gegnum `SecurityMode::definer`; því geta hvorki kallendur með `BYPASSRLS` né þeir sem eiga töfluna aukið heimildir þessarar föllgerðar; `SECURITY INVOKER` notar merki kallandans sjálfs.

`INSERT ... ON CONFLICT DO UPDATE` og `MERGE` geta farið eftir fleiri greinum í einni skilun. `RlsPlan::branch_check_li` og `branch_using_li` varðveita óháð stefnuskilyrði fyrir hvert aðgerðarform; `enforce_branch` og `visible_branch` athuga aðeins þá grein sem var í raun keyrð, en `enforce` varðveitir varlega `AND`-samsetningu allra greina.

`FilterPlan::barrier` táknar hvort hindrun sé enn þörf eftir að stefnuskilyrði og skilyrði notanda hafa verið sameinuð; jafnvel þótt öll stefnan sé leakproof er merkið satt ef skilyrði notandans er ekki leakproof.

## Tilkynningar í klöstrum

`NotifyBuffer` geymir `NOTIFY` tímabundið innan viðskipta:

- hámark á gögnunum er 8000 bait, og hámark lengdar rásarheitis er 63 bait;
- `(rás, gögn)` eru fjarlægð tvítekjur innan sömu viðskipta;
- `SAVEPOINT` skráir dýpt, `RELEASE` sameinar tilkynningar úr innra lagi við foreldralagið, en `ROLLBACK TO` fjarlægir aðeins tilkynningar úr innra lagi;
- `commit_buffer` skrifar lífsboð í `MutationOverlay` sömu viðskipta aðeins þegar kallandinn keyrir `COMMIT`.

Lykill í `SYS_NOTIFY_LOG` er:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Allar skannanir og GC-aðgerðir byrja við forskeytið `(org_id, database_id)` og eru ósýnilegar milli stofnana. Tímakubbarnir skiptast í 60 sekúndna hluta eftir eðlilegum millisekúndum TSO; GC eyðir aðeins heilum kubbum og snertir ekki núverandi kubban.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Þegar `NotifyHub` er búið til tekur það við upphafstímanum `now_tso` og áskriftin hefst við þann tímastimpil; eldri sögu er ekki endurspiluð. `poll` skannar aftur frá stöðustiginu í hvert sinn og eyðir tvítekningum með varanlegum lyklum: lyklarnir raðast eftir `start_ts`, en viðskiptin birtast í innsendingarröð. Ef lyklaröðin væri notuð sem stöðustig yrðu seint innsend löng viðskipti stöðugt sleppt. Tvítekningasafnið er verðið fyrir þessa réttleika; `advance_since_ts` færir stöðustigið fram að öruggri innsendingarmörkum GC og hreinsar alla lykla undir mörkunum, þannig að stærð safnsins haldist takmörkuð við langvarandi áskrift.

`poll` setur rammann `'A'` í röð marksetningarinnar og vaktar samsvarandi Worker Core með `CoreWakeGate` í `WakeMatrix`; kjarni sem er í vinnslu framkallar ekki kerfisfyrirspurnir, aðeins svæfi-hliðin vaktar í raun. `drain_core_frame_li` afhendir öllum biðrömmum einn kjarna til Infra Core, sem sendir þau um mesh; að lokum heldur Worker Core sjálfur á `SessionNotifyQueue` og kallar `ready_for_query` til að fríggefa hana.

Römm hvers setningar eru aðeins sendir við `ReadyForQuery('I')`-mörkin. Við `T`- eða `E`-mörkin er þeim áfram geymt, þannig að tilkynningar skipta ekki upp fjölda `DataRow`-lína.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Notkunartakmarkanir

- Einn kjarni á einn vísir og eitt áskriftarsafn fyrir eina rás; ritendur deila ekki minni og afhending milli kjarna fer fram með `hio_mesh`.
- Staðsetningar í skjölum nota `u16`, sem gerir einu skjali kleift að tákna 16383 orðþáttsstaðsetningar.
- Orðaskipting felur aðeins saman ASCII-stór- og smástafi; orðaskiptirinn gerir enga rótun, og `english`-stillingin sía aðeins út stoppingarorð.
- Aðgerðir orðsamsetninga í staðsetningum verða að vera orðþættir eða keðjur orðþátta; bólsk undirútfærslur geta ekki gefið staðsetningarsvið þegar þær taka þátt í `<->`.
- `NotifyHub` áskrifar eftir stöðustigi á Hub-stigi og tryggir með lyklafjöldun að seint innsend viðskipti glatnist ekki; varanlegi skráningarskráin sjálf er ekki röð innsendinga.
- `drain_core_frame_li` er afhendingarpunktur milli kjarna: ramminn yfirgefur Hub-myndun og kemst um mesh til Worker sem á setninguna.
- GC vinnur í heilum tímakubbum og hreinsar núverandi kubba ekki fyrir fram.

## Prófanir

`engine/fts/tests/` nær yfir:

- Skurðmúnnur tíðmargra orða milli skipta og þjöppuð sameining. Prófunin byrjar að úthluta skjalasnúmerum frá framan við skiptamörk og sannar sjálfvirkri sameiningu, handvirkt tæmingu aukninga og samræmi skotfjölda fyrir og eftir sameiningu;
- Orðsamsetningar `<->` og fjarlægð `<N>`, grafmísur og endurgerð;
- Samsetningar af RLS-lausum/ströngum stillingum, sjálfgefin neikvæðing, `42501` í `WITH CHECK`, greining greina við ON CONFLICT/`MERGE`, `LEAKPROOF`-hindranir, A-háttur svið og lykill áætlunargóðsöfnunar;
- Tvítekningafjöldun tilkynninga, afturkallanir með `SAVEPOINT`, skráning ritana við innsendingu/afturköllun, aðskilnaður stofnana og gagnagrunna, engin endurspun upphafssögu, seint innsend viðskipti, afhending ramma milli kjarna, vöktun sofandi kjarna og rammmörk `ReadyForQuery('I')`.
