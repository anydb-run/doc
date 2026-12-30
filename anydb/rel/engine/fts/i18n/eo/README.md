# anydb_fts

La tri sekundaj kapabloj de anydb: plenteksta serĉado, vicniveca sekureco kaj klustraj eventaj sciigoj.

La tri subsistemoj estas reciproke sendependaj kaj ĉiuj projektitaj laŭ unukerna posedo: sesioj, planbuferoj kaj konservaj priratoj ne estas kundividataj inter fadenaroj; inter kernoj mesaĝoj estas transdonataj nur per `hio_mesh`.

## Plenteksta serĉado

`TsVector` konservas leksikorde ordigitajn vorterojn, poziciojn kaj pezojn; `TsQuery` subtenas `&`, `|`, `!` kaj poziciajn frazojn per `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

La angla agordo forigas stopvortojn, sed la pozicia komputado daŭras normale, do la distanco de frazoj tra stopvortoj kongruas kun PostgreSQL. La dividigo en vortojn faras nur minuskligon de ASCII; plurbaĉaj signoj restas senŝanĝitaj.

La inversa indekso ne metas tutan afiŝliston en unu ŝlosilon. Ĉiuj vicoj kundividas la prefikson `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` permesas al ne-SQL-motoroj anstataŭigi ĝin per la logika prefikso `v{org}{db}V{ver}`:

- `\x00 || vortero || \x01 || u48 fragmento`: komprimita fragmento, kies valoro estas `roaring::RoaringBitmap`; ĉiu fragmento enhavas maksimume `2^16` dokumentajn ofsetojn.
- `\x02 || doc_id`: kompakta vico de dokumento al prirato; `\x03 || tipo || prirato`: prirato al dokumentnumero.
- `\x04 || vortero || \x01 || doc_id`: enreta skriba plialtigo de `+1` / `-1`.
- `\x06 || doc_id`: kompleta `tsvector`, legata nur por frazaj aŭ precizaj ordigaj kontroloj.
- `\x07 || doc_id`: BM25-statistika vico, kiu kodas la dokumentlongon kaj la frekvencojn de ĉiu vortero, do ordigo ne bezonas relegi la kompletan vektoron.

Dokumentnumeroj estas asignataj per la `GinDoc`-sekvenco de `anydb_autoid`; restartigoj, forigoj kaj komprimado neniam malantaŭigas ilin.

Por buleaj esprimoj, la sistemo unue kompilas la demandon al sufiĉa programo kaj poste plenumas ĝin iterate, sen krei envulkitajn future-ojn por ĉiu nodo. `Not` skanas la dokumentajn vicojn per fluanta komplemento anstataŭ unue materialigi ĉiujn dokumentojn; negativaj elementoj de `And` estas rekte subtrahataj el la rezultoj de la antaŭaj elementoj. Fraza kaj pezita negado ankoraŭ bezonas precizan kontrolon laŭ pozicio aŭ pezo, do la tuta kandidataro estas konservata kaj malvastigata per reveno al la tablo. Tiu reveno legas vektorojn kaj priratojn paĝe laŭ `SCAN_PAGE`, do larĝaj demandoj ne tenas ĉiujn vektorojn samtempe en memoro.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

En produktada medio, `TiKvGinStore` ligas `GinStore` al la aktuala `SqlTxn`; ĉiu legado- aŭ skribmetodo unue kontrolas kaj aplikas la `TimeoutBudget` de la vokanto, kaj eksvalidigita buĝeto returnas `Error::Timeout` antaŭ ol sendi amaspetojn. La cetera implemento de `GinStore` povas esti uzata por enmeto kaj testado.

## Vicniveca sekureco

`RlsPolicy` respondas al unu vico en `pg_policy`. `RlsPlanner::compile` kompilas `RlsRequest` al `using`, `check`, sekureca barilo kaj ŝlosilo por la planbufero.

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

La kombinaĵoreguloj kongruas kun PostgreSQL: `PERMISSIVE`-politikoj unue faras `OR`, `RESTRICTIVE`-politikoj poste faras `AND`, kaj inter la du grupoj validas `AND`. Se nenia aplikebla permesema politiko ekzistas, la aliro estas defaŭlte rifuzata. Malplena `role_li` de politiko signifas `PUBLIC`.

`WITH CHECK` ampleksas `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` kaj `COPY FROM`. Se ĝisdatiga instrukcio ne indikas `WITH CHECK`, ĝi revenas al `USING`. Malsukcesa kontrolado returnas `Error::RlsViolation` kun SQLSTATE `42501`; la erara raporto indikas la unuan politikon, kiu vere kontribuis al la `WITH CHECK`-esprimo, kaj ne politikon, kiu partoprenis nur en `USING` aŭ estis uzata nur por `SELECT`.

La `LEAKPROOF`-barilo dividas la politikan predikaton en du partojn:

- `barrier.pushdown` enhavas nur leakproof-ekspresiojn kaj povas esti sekure puŝita malsupren al la konservilo aŭ indekso;
- `barrier.local` enhavas la ceterajn ekspresiojn kaj devas esti taksita super la barilo.

Uzant-provizitaj ne-leakproof-kondiĉoj neniam estas plenumataj antaŭ la politika predikato; `1 / (secret - 10)` ne povas vidi la vicojn kaŝitajn de la politiko. `AND` estas dividata elemente; se iu `OR`-branĉo estas ne-leakproof, la tuta `OR` restas loka.


La ŝlosilo de la planbufero `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` enhavas la validan rolon post analizo de la sekureca kunteksto de la rigardo kaj la reĝimo-A-sferon firmigitan en la predikaton. Rigardoj kun `SECURITY DEFINER` kongruigas politikojn laŭ la posedanta rolo kaj eksplicite portas la `bypass_rls`/`is_owner`-flagojn de la posedanto per `SecurityMode::definer`; tial eĉ vokanto kun `BYPASSRLS` aŭ la identeco de la tabloposedanto ne povas altigi la permesojn de tiu funkcio; `SECURITY INVOKER` uzas la proprajn flagojn de la vokanto.

Unu instrukcio `INSERT ... ON CONFLICT DO UPDATE` aŭ `MERGE` povas sekvi plurajn branĉojn. `RlsPlan::branch_check_li` kaj `branch_using_li` konservas apartajn predikatojn por ĉiu ago; `enforce_branch` kaj `visible_branch` kontrolas nur la branĉon efektive plenumitan, dum `enforce` konservas la konservativan `AND` de ĉiuj branĉoj.

`FilterPlan::barrier` indikas, ĉu post kunigo de la politika predikato kaj la uzanta kondiĉo ankoraŭ necesas barilo; eĉ se ĉiuj politikoj estas leakproof, ĉi tiu flago restas vera, se la uzanta kondiĉo ne estas leakproof.

## Klustraj sciigoj

`NotifyBuffer` provizore konservas `NOTIFY`-mesaĝojn ene de transakcio:

- La ŝarĝo estas limigita je 8000 bajtoj, kaj la kanalonomo je 63 bajtoj;
- En la sama transakcio, duplikataj `(kanalo, ŝarĝo)`-paroj estas forigitaj;
- `SAVEPOINT` registras la profundon; `RELEASE` kunigas la sciigojn de pli interna tavolo kun tiuj de la patra tavolo, dum `ROLLBACK TO` forigas nur la internajn tavolojn;
- Nur kiam la alvokanto faras `COMMIT`, `commit_buffer` skribas la vivtenan sciigon en la `MutationOverlay` de la sama transakcio.

La ŝlosilo de `SYS_NOTIFY_LOG` estas:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Ĉiuj skanadoj kaj GC komenciĝas ĉe la prefikso `(org_id, database_id)` kaj ne estas videblaj inter organizaĵoj. Tempobareloj estas dividitaj laŭ TSO en fizikaj milisekundoj po 60 sekundoj; GC forigas nur kompletajn barelojn kaj ne tuŝas la nunan barelon.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Dum konstruado, `NotifyHub` ricevas la startan `now_tso` kaj ekabonas ekde tiu tempomarko, sen retradici pli fruan historion. Ĉiu `poll` denove skanas ekde tiu akvonivelo kaj forigas duoblaĵojn laŭ la konservitaj ŝlosiloj: la ŝlosiloj estas ordigitaj laŭ `start_ts`, sed transakcioj fariĝas videblaj laŭ iliaj submetordoj. Se oni uzus la ŝlosilan ordon por la akvonivelo, longaj transakcioj submetitaj malfrue estus senlime preterlasataj. La duoblaĵforiga kolekto estas la prezo por ĉi tiu ĝusteco; `advance_since_ts` antaŭenigas la akvonivelon ĝis la GC-sekura submetlimo kaj forigas ĉiujn ŝlosilojn sub ĝi, tiel ke la kolekto restas limgranda dum longdaŭra abono.

`poll` metas la kadron `'A'` en la vicon de la celata sesio kaj per la `CoreWakeGate` de `WakeMatrix` vekiĝigas la respondan Laboran Kernon; funkcianta kerno ne faras sisteman vokon, kaj vekiĝo vere okazas nur ĉe la rando de dormado. `drain_core_frame_li` transdonas ĉiujn atendantajn kadrojn de unu kerno al la Infra-Kerno, kiu sendas ilin per la reto; fine `SessionNotifyQueue` estas tenata mem de la Labora Kerno, kiu liberigas ĝin per `ready_for_query`.

Kadroj de ĉiu sesio estas sendataj nur ĉe la rando de `ReadyForQuery('I')`. Ĉe randoj `T` aŭ `E` ili restas en bufero, do sciigoj ne estas enmetitaj inter pluraj `DataRow`-linioj.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Uzaj kondiĉoj

- Unu indekso kaj unu kolekto de kanalo-abonoj apartenas al unu kerno; verkantoj ne kunhavas memoron, kaj interkerna liverado okazas per `hio_mesh`.
- Dokumentaj pozicioj uzas `u16`, kio ebligas indiki 16383 tokenajn poziciojn en unu dokumento.
- La tokenigo nur kunigas majusklojn kaj minusklojn de ASCII; la tokenigilo ne faras radikigon, kaj la agordo `english` nur filtras stopvortojn.
- La operandoj de pozicia frazo devas esti tokenoj aŭ frazĉenoj; kiam buleaj subesprimoj partoprenas en `<->`, ili ne povas doni pozician intervalon.
- `NotifyHub` abonas laŭ la akvonivelo de la tuta Hub kaj per ŝlosila duoblaĵforigo certigas, ke malfrue submetitaj transakcioj ne perdiĝu; la konservita logaro mem ne estas vico laŭ submetordo.
- `drain_core_frame_li` estas la interkerna transdona punkto: kadroj forlasas la Hub-mapadon kaj per la reto atingas la Laboran Kernon posedantan la koncernan sesion.
- GC operacias je unuoj de plenaj tempobareloj, kaj la nuna barelo ne estas antaŭtempe purigata.

## Testado

`engine/fts/tests/` kovras:

- Intersekco de ofte aperantaj vortoj trans fragmentoj kaj kompremta kunigo. Testoj asignu dokumentajn numerojn ekde antaŭ fragmenta limo, por verifi aŭtomatan kunigon, manan malplenigon de kreskaĵoj kaj kongruon de trafitaj aŭgoj antaŭ kaj post kunigo;
- Frazo `<->` kaj distanco `<N>`, tomboŝtonoj kaj rekonstruo;
- Kombinoj de malstreĉa/streĉa RLS, defaŭlta rifuzo, `42501` de `WITH CHECK`, branĉa kontrolo de ON CONFLICT/`MERGE`, `LEAKPROOF`-barilo, agordoskopo de Reĝimo A kaj plan-kasĉa ŝlosilo;
- Forigo de dubloj el notifoj, revenigo de `SAVEPOINT`, skribo de registroj por komito/revenigo, izolado de organizoj kaj databazoj, ne-revido de starta historio, malfrue komitataj transakcioj, inter-nukla kadra transdono, vekiĝo de dormantaj nukoj, kadrolimo de `ReadyForQuery('I')`.
