# anydb_fts

Dei tre sekundære evnane til anydb: fulltekstsøking, radnivåsikkerheit og klusternotifikasjonar.

Dei tre delsystema står fritt av kvarandre og er alle utforma med éin-kjern-eigarskap: økter, planskjeboka og lagringshandtak blir ikkje delte mellom trådar, og mellom kjernar blir meldingar berre overførte via `hio_mesh`.

## Fulltekstsøking

`TsVector` lagrar token, posisjonar og vektar sorterte etter ordbokrekkjefølgje; `TsQuery` støttar `&`, `|`, `!` og posisjonsfrasar med `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Den engelske konfigurasjonen kastar bort stoppord, men posisjonsteljinga held fram som normalt, slik at avstanden i frasar som går over stoppord er den same som i PostgreSQL. Tokeniseringa gjer berre ASCII-omforming til små bokstavar; fleirbyte-teikn blir haldne att i opphavleg byteform.

Inverterte indeksar legg ikkje ei heil posting list i éin nøkkel. Alle radar deler prefikset `t{phys}_i{idx}{scope}`, og `ShardedGin::with_prefix` gjev ikkje-SQL-motorar moglegheit til å byte til det logiske prefikset `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48-deling`: komprimert deling, der verdien er `roaring::RoaringBitmap`, med inntil `2^16` dokumentoffsetar per deling.
- `\x02 || doc_id`: kompakt rad frå dokument til handtak; `\x03 || type || handtak`: handtak til dokumentnummer.
- `\x04 || token || \x01 || doc_id`: `+1` / `-1`-inkrement for skrift på linje.
- `\x06 || doc_id`: fullstendig `tsvector`, som berre blir lese ved presisjonskontroll av frasar eller sortering.
- `\x07 || doc_id`: BM25-statistikkrad som kodar dokumentlengd og termfrekvensen for kvart token, slik at sorteringa ikkje treng å lese om den fullstendige vektoren.

Dokumentnummer blir tildelte av `GinDoc`-sekvensen i `anydb_autoid`, og verken omstart, sletting eller komprimering tilbakestiller dei.

Bølsk vurdering kompilerer først spørgselen til eit postfiksprogram og køyrer det deretter iterativt, utan å opprette pakka futures for kvar node. `Not` skannar dokumentradar med strøymande komplement og materialiserer ikkje lenger alle dokumenta; negative ledd i `And` blir trekte direkte frå resultatet til føregåande ledd. Negasjon av frasar og vektet negasjon krev framleis presisjonskontroll etter posisjon eller vekt, og held difor att heile kandidatsettet, som blir avgrensa ved tabelltilbakehenting. Tilbakehentinga les vektorar og handtak sidevis etter `SCAN_PAGE`, slik at breie spørgsjalder ikkje held alle vektorane i minnet samstundes.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

I produksjonsmiljø bind `TiKvGinStore` `GinStore` til den gjeldande `SqlTxn`. Kvar lese- og skrivemetode kontrollerer først og nyttar `TimeoutBudget` til kallaren; eit utgått budsjett gjev `Error::Timeout` før batchforespurnader blir sendt. Resten av implementasjonen av `GinStore` kan nyttast til innleiring og testing.

## Radnivåsikkerheit

`RlsPolicy` svarar til éi rad i `pg_policy`. `RlsPlanner::compile` kompilerer ein `RlsRequest` til `using`, `check`, ein sikkerheitsbarriere og ein nøkkel for planskjeboka.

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

Kombinasjonsreglane er dei same som i PostgreSQL: `PERMISSIVE`-retningslinjer blir først kombinerte med `OR`, `RESTRICTIVE`-retningslinjer med `AND`, og dei to gruppene blir kombinerte med `AND`. Dersom ingen egna liberale retningslinje finst, blir tilgangen avvist som standard. Eit tomt `role_li` i ei retningslinje tyder `PUBLIC`.

`WITH CHECK` omfattar `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` og `COPY FROM`. Dersom ei oppdateringssetning ikkje har `WITH CHECK`, blir `USING` brukt i staden. Vurderingsfeil gjev `Error::RlsViolation` med SQLSTATE `42501`; feilmeldinga viser den første retningslinja som faktisk bidrog med eit `WITH CHECK`-uttrykk, ikkje retningslinjer som berre deltok i `USING` eller berre blei brukte til `SELECT`.

`LEAKPROOF`-barrieren deler retningslinjepredikaten i to delar:

- `barrier.pushdown` inneheld berre leakproof-uttrykk og kan trygt pressast ned til lagringa eller indeksen;
- `barrier.local` inneheld dei resterande uttrykka og må vurderast over barrieren.

Ikkje-leakproof-vilkår som brukaren oppgjev, blir aldri køyrde før retningslinjepredikaten. `1 / (secret - 10)` kan ikkje sjå radar som er skjulte av retningslinja. `AND` blir delt opp ledd for ledd; dersom eitt av ledda i `OR` er ikkje-leakproof, blir heile `OR`-uttrykket verande lokalt.


Planskjebokenøkkelen `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` inneheld den gyldige rolla etter at sikkerheitskonteksten til visinga er løyst, i tillegg til modus A-området som er fastlåst i predikaten. Visingar med `SECURITY DEFINER` samsvarar med retningslinjer ut frå eigarrolla og fører uttrykksvis med seg eigaren sine `bypass_rls`/`is_owner`-flagg via `SecurityMode::definer`, slik at heller ikkje ein kallar med `BYPASSRLS` eller tabelleigarskap kan opphøye rettane til funksjonen; `SECURITY INVOKER` nyttar flagga til sjølve kallaren.

`INSERT ... ON CONFLICT DO UPDATE` og `MERGE` kan gå gjennom fleire greiner i éi setning. `RlsPlan::branch_check_li` og `branch_using_li` held kvar handling med eige uavhengig predikat; `enforce_branch` og `visible_branch` kontrollerer berre den greina som faktisk blir køyrd, medan `enforce` held att ein konservativ `AND` over alle greiner.

`FilterPlan::barrier` viser om det framleis trengst ein barriere etter at retningslinjepredikaten og brukarvilkåra er slått saman. Sjølv om alle retningslinjene er leakproof, er dette flagget sant dersom brukarvilkåra ikkje er leakproof.

## Klusternotifikasjonar

`NotifyBuffer` lagrar midlertidig `NOTIFY` innanfor ein transaksjon:

- Maks storleik på nyttelasten er 8000 byte, og kanalenamn kan inntil 63 byte;
- `(kanal, nyttelast)` blir fjerna duplikat frå i same transaksjon;
- `SAVEPOINT` registrerer djupna, `RELEASE` slår saman notifikasjonar frå det indre nivået med det ytre nivået, medan `ROLLBACK TO` berre kastar notifikasjonar frå det indre nivået;
- Berre når kallaren utfører `COMMIT`, skriv `commit_buffer` livenessvarsel til `MutationOverlay` i den same transaksjonen.

Nøklene til `SYS_NOTIFY_LOG` er:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Alle skanningar og GC startar med prefikset `(org_id, database_id)` og er ikkje synlege på tvers av organisasjonar. Tidsbøttene blir delte i 60-sekundintervall basert på fysiske TSO-millisekundar, og GC slettar berre heile bøtter utan å røre den aktuelle bøtta.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` tek imot starttidspunktet `now_tso` ved konstruksjon og abonnerer frå dette tidsstempellet utan å spele inn tidlegare historikk. Kvar `poll`-kall skannar på nytt frå vassnivået og fjernar duplikat basert på permanentlagra nøklar: Nøklane blir sorterte etter `start_ts`, men transaksjonar blir synlege i innsendingsrekkefølgje. Dersom nøkkelfølgja blir brukt som vassnivå, vil langvarige transaksjonar som blir sende inn seinare, bli hoppa over permanent. Duplikatsettet er prisen for denne korrektheita; `advance_since_ts` flyttar vassnivået fram til den trygge innsendingsgrensa for GC og ryddar alle nøklar under grensa, slik at settet held seg avgrensa ved langvarig abonnement.

`poll` legg `'A'`-ramma i køen for målsetjinga og vekkjer deretter den tilhøyrande Worker Core gjennom `CoreWakeGate` i `WakeMatrix`. Ein Core som køyrer, genererer ikkje systemkall; berre ved overgangen til sovemodus vekkjer han faktisk. `drain_core_frame_li` overleverer alle uteståande rammar frå ein Core til Infra Core, som sender dei gjennom mesh; til slutt blir `SessionNotifyQueue` halden av Worker Core sjølv, som kallar `ready_for_query` for å frigjere han.

Rammar for kvar setjing blir sende berre ved grensa til `ReadyForQuery('I')`. `T`- eller `E`-grenser blir framleis bufrerte, slik at varsel ikkje blir sette inn midt i fleirradar `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Bruksavgrensingar

- Eit indeks og eitt kanal-abonnementsett eigast av éin Core. Skribentar deler ikkje minne; levering på tvers av Core-ar skjer gjennom `hio_mesh`.
- Dokumentposisjonar bruker `u16`, og eitt dokument kan representere 16383 tokenposisjonar.
- Tokenisering berre slåar saman ASCII-versaler og småbokstavar; tokeniseraren utfører ikkje stumaving, og `english`-konfigurasjonen filtrerer berre bort stooord.
- Operanda for posisjonsfrasar må vere token eller ei lenkje av frasar; booleske deluttrykk som inngår i `<->` kan ikkje oppgje eit posisjonsintervall.
- `NotifyHub` abonnerer ut frå vassnivået på Hub-nivå og sikrar gjennom nøkkelduplikatfjerning at seint innsende transaksjonar ikkje går tapt; den permanentlagra loggen er i seg sjølv ikkje ei kø i innsendingsrekkefølgje.
- `drain_core_frame_li` er overleveringspunktet mellom Core-ar: Rammar forlèt Hub-mappinga og kjem gjennom mesh fram til Worker-en som eig setjinga.
- GC arbeider i heile tidsbøtter, og den aktuelle bøtta blir ikkje rydda på førehand.

## Testar

`engine/fts/tests/` dekkjer:

- Snittmengder og komprimerte samanslåingar av ord med høg frekvens på tvers av shardar. Testen byrjar å tildele dokumentnummer før shard-grensa og verifiserer automatisk samanslåing, manuell tøming av inkrement og at treffmengdene er konsistente før og etter samanslåing;
- Frasar med `<->` og avstand `<N>`, gravstøtter og gjenoppbygging;
- Kombinasjonar av RLS i løs og streng modus, standard avslåing, `42501` for `WITH CHECK`, greinsjekking for ON CONFLICT/`MERGE`, `LEAKPROOF`-sperringar, rekkjevidda til mønster A og nøklar for planbufring;
- Duplikatfjerning av varsel, tilbakeslåing med `SAVEPOINT`, skriving av loggar ved innsending/tilbakeslåing, isolering av organisasjonar og databasar, ikkje-spel inn tidlegare historikk ved start, seint innsende transaksjonar, overlevering av rammar mellom Core-ar, vekking av sovande Core-ar og rammeavgrensingar for `ReadyForQuery('I')`.
