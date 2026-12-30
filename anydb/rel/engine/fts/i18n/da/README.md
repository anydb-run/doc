# anydb_fts

anydb's tre sekundære evner: fuldtekstsøgning, rækkesikkerhed og cluster-begivenhedsnotifikationer.

De tre delsystemer er uafhængige af hinanden og er alle designet efter single-core-ejerskab: sessioner, plan-cache og lagerhåndtag deles ikke på tværs af tråde; på tværs af kerne sker kommunikation udelukkende via `hio_mesh`.

## Fuldtekstsøgning

`TsVector` gemmer tokens, positioner og vægte i ordbogsorden; `TsQuery` understøtter `&`, `|`, `!` og `<->` positionsfraser.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Den engelske konfiguration forkaster stopord, men positionstællingen fortsætter som normalt, så afstanden på tværs af stopord i fraser matcher PostgreSQLs. Tokeniseringen udfører kun ASCII-litersortering; multibyte-tegn bevares i deres oprindelige byteform.

Det inverserede indeks placerer ikke hele en posting list i én nøgle. Alle rækker deler præfikset `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` gør det muligt for ikke-SQL-motorer at skifte til det logiske præfiks `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48-shard`: komprimeret shard, hvor værdien er `roaring::RoaringBitmap`, og hver shard indeholder højst `2^16` dokumentoffsets.
- `\x02 || doc_id`: kompakt række fra dokument til håndtag; `\x03 || type || håndtag`: fra håndtag til dokumentnummer.
- `\x04 || token || \x01 || doc_id`: inkrementer på `+1` / `-1` ved online-skrivning.
- `\x06 || doc_id`: komplet `tsvector`, kun læst ved nøjagtig kontrol af fraser eller sortering.
- `\x07 || doc_id`: BM25-statistikrække, der koder dokumentlængde og termfrekvens for hvert token, så sortering ikke kræver genlæsning af den fulde vektor.

Dokumentnumre allokeres af `GinDoc`-sekvensen i `anydb_autoid`; genstart, sletning og komprimering forårsager ingen tilbagerulning.

Boolean-evaluering kompilerer først forespørgslen til et suffixprogram og udfører det derefter iterativt, uden at oprette emballerede futures for hver node. `Not` scanner dokumentrækker med en strømmende komplementoperation og materialiserer ikke længere alle dokumenter forinden; negative led i `And` trækkes direkte fra resultatet af de foregående led. Negation af positionsfraser og vægtede negationer kræver stadig nøjagtig kontrol efter position eller vægt, derfor bevares det fulde kandidatfelt, og indsnævring sker via tabelopslag. Tabelopslag læser vektorer og håndtag sidevis efter `SCAN_PAGE`, så brede forespørgsler ikke holder alle vektorer i hukommelsen på én gang.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

I produktionsmiljøet binder `TiKvGinStore` `GinStore` til den aktuelle `SqlTxn`; hver læse- og skrivemetode kontrollerer først og anvender den kaldendes `TimeoutBudget`. Et udløbet budget returnerer `Error::Timeout`, før batchforespørgsler sendes. De øvrige implementeringer af `GinStore` kan bruges til indlejring og test.

## Rækkesikkerhed

`RlsPolicy` svarer til én række i `pg_policy`. `RlsPlanner::compile` kompilerer en `RlsRequest` til `using`, `check`, en sikkerhedsbarriere og en plan-cache-nøgle.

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

Kombinationsreglerne følger PostgreSQL: `PERMISSIVE`-politikker evalueres først med `OR`, `RESTRICTIVE`-politikker derefter med `AND`, og de to grupper kombineres med `AND`. Manglende passende lempelige politikker medfører afvisning som standard. En tom `role_li` i en politik betyder `PUBLIC`.

`WITH CHECK` dækker `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` og `COPY FROM`. Hvis en update-sætning ikke angiver `WITH CHECK`, bruges `USING` i stedet. Mislykket kontrol returnerer `Error::RlsViolation` med SQLSTATE `42501`; fejlrapporten angiver den første politik, der faktisk bidrog med et `WITH CHECK`-udtryk, ikke en politik, der kun deltog i `USING` eller kun anvendtes til `SELECT`.

`LEAKPROOF`-barrieren opdeler politikpredikatet i to dele:

- `barrier.pushdown` indeholder kun leakproof-udtryk og kan sikkert skubbes ned til lageret eller indekset;
- `barrier.local` indeholder de resterende udtryk og skal evalueres oven for barrieren.

Brugerleverede ikke-leakproof-betingelser udføres aldrig før politikpredikatet; `1 / (secret - 10)` kan ikke se rækker, der skjules af politikken. `AND` opdeles element for element, og hvis én gren i en `OR` er ikke-leakproof, forbliver hele `OR`-udtrykket lokalt.


Plan-cache-nøglen `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` indeholder den effektive rolle efter fortolkning af visningens sikkerhedskontekst samt det i predikatet fastgjorte mønster-A-område. `SECURITY DEFINER`-visninger matcher politikker efter ejerrollen og bærer explicit ejerens `bypass_rls`/`is_owner`-flag via `SecurityMode::definer`, så hverken en kaldende med `BYPASSRLS` eller tabellejerstatus kan øge funktionens privilegier; `SECURITY INVOKER` bruger den kaldendes egne flag.

`INSERT ... ON CONFLICT DO UPDATE` og `MERGE` kan i én sætning følge flere grene. `RlsPlan::branch_check_li` og `branch_using_li` bevarer uafhængige predikater for hver handling; `enforce_branch` og `visible_branch` validerer kun den gren, der faktisk udføres, mens `enforce` bevarer en konservativ `AND` over alle grene.

`FilterPlan::barrier` angiver, om der stadig kræves en barriere efter samling af politikpredikat og brugerbetingelser; selv hvis alle politikker er leakproof, er flaget sandt, så længe brugerbetingelsen ikke er leakproof.

## Cluster-notifikationer

`NotifyBuffer` gemmer midlertidigt `NOTIFY`-notifikationer inden for en transaktion:

- Payload er begrænset til 8000 bytes, kanalnavn til 63 bytes;
- `(kanal, payload)` dedupliceres inden for samme transaktion;
- `SAVEPOINT` registrerer dybde; `RELEASE` slår notifikationer fra det indre niveau sammen med forældreniveauet, mens `ROLLBACK TO` kun kasserer notifikationerne fra det indre niveau;
- `commit_buffer` skriver livsnotifikationen til `MutationOverlay` i den samme transaktion kun, når kalderen udfører `COMMIT`.

Nøglen i `SYS_NOTIFY_LOG` er:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Alle scanninger og GC begynder med præfikset `(org_id, database_id)` og er ikke synlige på tværs af organisationer. Tidsintervaller opdeles hver 60. sekund baseret på TSO's fysiske millisekunder; GC sletter kun hele intervaller og berører ikke det aktuelle interval.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` modtager ved initialisering en startværdi for `now_tso` og abonnerer fra dette tidsstempel uden at genafspille tidligere historik. Hver `poll` gen scanner fra dette vandstandsniveau og fjerner duplikater ved hjælp af de persisterede nøgler: Nøglerne er sorteret efter `start_ts`, men transaktioner bliver synlige i commit-rækkefølge. Hvis nøglerækkefølgen anvendes som vandstandsniveau, vil sene committede, langvarige transaktioner permanent blive oversprunget. Duplikatsamlingen er prisen for denne korrekthed; `advance_since_ts` flytter vandstanden op til den GC-sikre commit-grænse og rydder alle nøgler under grænsen, så samlingens størrelse forbliver begrænset ved langvarige abonnementer.

`poll` placerer `'A'`-rammen i målsessionens kø og vækker derefter den tilhørende Worker Core via `CoreWakeGate` i `WakeMatrix`. En kørende kerne udløser ikke systemkald; kun ved sovegrænsen sker faktisk vækning. `drain_core_frame_li` overdrager alle afventende rammer fra en kerne til Infra Core, som sender dem via mesh. Til sidst ejes `SessionNotifyQueue` af Worker Core selv, som kalder `ready_for_query` for at frigive den.

En sessions rammer sendes kun ved `ReadyForQuery('I')`-grænsen. Ved `T`- eller `E`-grænser fortsætter bufferingen, så notifikationer ikke indsættes midt i en flerlinjet `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Brugsbegrænsninger

- Et indeks og en kanalabonnementssamling ejes af én kerne. Skrivere deler ikke hukommelse; overlevering på tværs af kerner sker via `hio_mesh`.
- Dokumentpositioner bruger `u16`; et enkelt dokument kan repræsentere 16383 tokenpositioner.
- Tokeniseringen normaliserer kun ASCII-versalitet; tokenisereren foretager ikke stemning, og `english`-konfigurationen filtrerer kun stopord.
- Operanderne i en positionsfrasen skal være tokener eller en phrasekæde; når et boolesk deludtryk indgår i `<->`, kan der ikke angives et positionsinterval.
- `NotifyHub` abonnerer på Hub-niveauets vandstand og sikrer ved nøglebaseret duplikatfjernelse, at sene committede transaktioner ikke går tabt; den persisterede log er i sig selv ikke en kø i commit-rækkefølge.
- `drain_core_frame_li` er overleveringspunktet mellem kerner: Rammerne forlader Hub-mappingen og nåer via mesh den Worker, der ejer sessionen.
- GC arbejder med hele tidsintervaller som enhed, og det aktuelle interval ryddes ikke på forhånd.

## Test

`engine/fts/tests/` dækker:

- Snitmængder af hyppige ord på tværs af shards og komprimerede sammenlægninger. Testen starter med at allokere dokumentnumre lige før shard-grænsen og verificerer automatisk sammenlægning, manuel tømmning af inkrementer samt konsistens i resultatmængderne før og efter sammenlægning;
- Phaser med `<->` og afstand `<N>`, gravsten og genopbygning;
- RLS i lempelig/stram kombination, standardafvisning, `42501` for `WITH CHECK`, validering af grene i ON CONFLICT/`MERGE`, `LEAKPROOF`-barrierer, scope for tilstand A og plan-cache-nøgle;
- Duplikatfjernelse af notifikationer, `SAVEPOINT`-rollback, logskrivning ved commit/rollback, isolering af organisationer og databaser, ingen genafspilning af starthistorik, sene committede transaktioner, overlevering af rammer mellem kerner, vækning af sovende kerner, ramme-grænse for `ReadyForQuery('I')`.
