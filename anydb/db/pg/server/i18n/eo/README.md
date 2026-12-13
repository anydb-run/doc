# anydb_pg_server

Statoŝanĝa maŝino de sesioj en PostgreSQL 19 de anydb: aŭtentika ensaluto, disigo de SQL- kaj repordaj protokoloj, kvin specoj de tempolimoj, senmovigo de senaktivaj konektoj.

## Kiun problemon ĝi solvas

`pg/net` respondecas nur pri sendado kaj ricevado de bajtoj kaj la TLS-manosako; la motoro elmontras nur SQL- kaj repordajn interfacojn, kaj inter ili ankoraŭ mankas tavolo de protokola statoŝanĝa maŝino. Ĉi tiu crate kompletigas ĝin: ĝi parsas `StartupMessage` en ensalutpeton, plenumas SCRAM-SHA-256-aŭtentigon per lokantaŭa direktado, kaj poste asignas la sekvajn mesaĝojn laŭ sintakso al `SqlSessionSpi` aŭ `ReplHandlerSpi`.

Sesio ĉiam restas sur la `hio`-kerno, kiu akceptis la konekton. Dum funkciado ne ekzistas interkernaj ŝlosiloj, atomaj nombroj aŭ kundividataj sesiaj statoj; senaktivaj konektoj eĉ ne konservas taskojn aŭ tempigilojn.

## Arkitekturo

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadatumoj pri lokantoj, databazoj kaj roloj
      |
      +-- SqlSessionSpi      simplaj demandoj, vastigitaj demandoj, plenumado kaj revokado
      +-- ReplHandlerSpi     komandoj replication=database kaj CopyBoth-fluoj
```

`Server<S, R, A>` havas tri ĝeneralojn de SPI-oj: `S` plenumas SQL, `R` traktas repordon, kaj `A` parsas ensalutajn metadatumojn kaj kontrolas la konektajn kvotojn. Krome `SessionOpenSpi` kreas ekzemplerojn de `S` kaj `R` post sukcesa aŭtentigo.

`Server::stat()` redonas la `ServerStat` de ĉi tiu kerno, kie `active()` estas la nombro de registritaj sesioj kaj `idle()` la nombro de senmovigitaj konektoj; ambaŭ estas nombroj en `Cell`, kiujn la administranta fino sur la sama reactor povas rekte legi.

## Eleganta haltigo

Post kiam `stop` trafas, la akcepta tasko eliras, kaj `Server::run` sinsekve:

1. elprenas ĉiun konekton el la tabelo de senaktivaj konektoj, sendas `FATAL 57P01` (`terminating connection due to administrator command`), poste fermas ĝin kaj liberigas la fendon;
2. atendas dum `ServerCfg::shutdown_grace` (defaŭlte 30 sekundoj), ke aktivaj sesioj finu;
3. post la tempolimo alvokas `CancelRegistry::abort_all` por la ankoraŭ registritaj sesioj, tiel ke la plenumilo revoku;
4. sesioj, kiuj atendas inter du kadroj, ankaŭ aŭskultas haltigan signalon; tial haltigo aŭ nuligo povas veki la legadon kaj unue provoki revokon; sesioj, kiuj restas blokigitaj, estas poste nuligitaj per taskmanĝilo, por certigi ke haltigo ne atendu senlime.

## Uzo

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstruu unufoje por ĉiu kerno; CancelCfg estas opcia kaj servas por interkernaj CancelRequest.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // La vokanto ligas la aŭskultilon per net-konfiguro; vidu examples kaj la integrajn testojn.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` transformas `Disabled` en "neniu atestilo, `SSLRequest` respondas per `N`", kaj prokrastas la rifuzon de `Require` ĝis la komenca pakaĵo, tiel ke oni povas redoni `28000` al la kliento anstataŭ rekte rompi la konekton.

## Komencigo kaj ensaluto

`StartupMessage` subtenas `user`, `database`, `options`, `tenant` kaj `replication=database`.

La ĉefa versio devas esti 3; se la subversio estas pli alta ol 3.2, ĝi retroiras al 3.2 kaj unue sendas `NegotiateProtocolVersion`. Nekonataj komencaj parametroj komenciĝantaj per `_pq_.` ankaŭ estas raportitaj per tiu mesaĝo, tiel ke la kliento povas determini, kiuj protokolextendoj ne estis akceptitaj.

La fonto de la lokanto estas parsata laŭ ĉi tiu prioritato:

1. `<tenant>.domain` el TLS SNI;
2. `options -c tenant=...` aŭ `-c anydb.tenant=...`;
3. kompozita rolnomo `<role>@<tenant>`;
4. la defaŭlta lokanto de unu-lokanta aŭ enkonstruita deplojo.

`EngineAuthSpi` redonas la lokantizolitajn rolon, databazon kaj tempolimojn laŭ `(tenant_id, name)`; poste ĝi kontrolas `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` kaj, se la limo estas superita, redonas `53300`.

Aŭtentigo ĉiam uzas SCRAM-SHA-256, kaj la kontrolvaloro devenas de `TenantRole.credential` de la rolo. Se `rolvaliduntil` de la rolo (`TenantRole.valid_until_us`) jam pasis, ankaŭ okazas rifuzo per `28P01`; la kliento ne povas laŭ tio distingi inter malĝusta pasvorto kaj eksvalidiĝinta identigilo. Post sukceso, laŭ la sinsekvo de PG 19, ĝi sendas `server_version=19.0`, `server_version_num=190000`, la kodadon, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` kaj `is_superuser`, poste `BackendKeyData` kaj la unuan `ReadyForQuery`.

`SessionIdentity` estas skribita unufoje dum aŭtentigo kaj kundividata per `Rc<SessionIdentity>` inter aktivaj kaj senmovigitaj sesioj; la nomo de la databazo en ĝi estas nuda nomo, kongrua kun `pg_database.datname` en la katalogo.

## Demanda protokolo

Simplaj demandoj estas dividitaj laŭ la supranivela poentosemo per la leksikiga ilo de `anydb_parser`; tial poentosemoj en kotoj, dolaraj referencoj, komentoj kaj eskapitaj ĉenoj ne estas erare dividitaj. Eraro en unu instrukcio tuj haltigas la sekvajn instrukciojn.

Vastigitaj demandoj subtenas `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` kaj `Sync`. Post eraro, mesaĝoj estas ignorataj ĝis `Sync`; kiam `Execute` atingas `max_row`, ĝi redonas `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` redonas `25001` ekster transakcia bloko, kaj ene de transakcio transdonas ĝin al la plenumilo por ligi la tutklustaran momentbildon.

## Repordoka direktado

Konekto kun `replication=database` ne estas tute transdonata al la reprodukta tavolo. Ĉiu simpla demanda fragmento unue estas kontrolata, ĉu ĝi estas reprodukta komando: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` kaj similaj eniras `ReplHandlerSpi`, la ceteraj restas SQL. La sama konekto povas sinsekve plenumi `BEGIN`, `COPY ... TO STDOUT` kaj `START_REPLICATION`, adaptiĝante al `CreateSubscription` kaj tablesync de PG 19.

La fluo redonita de `START_REPLICATION` estas kodita per `CopyBothResponse`, `CopyData`, `CopyDone` kaj `CommandComplete`, samtemale legante `StandbyStatusUpdate` sendita de la abonanta flanko.

## Tempolimoj

Ĉiuj kvin GUC-oj estas kalkulataj per `EffectiveTimeout::resolve(session, tenant, database, role)`, ĉiu nivelo prenas la plej malgrandan nenulan valoron. `0` nur signifas, ke tiu nivelo ne estas agordita, kaj ne povas malŝalti la supran limon; ne ekzistas ĝenerala rigida maksimumo dum funkciado.

| GUC | SQLSTATE | Nivelo |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, nur dum efektiva atendado de seruro estas mezurita; kiam ĝi kaj la instrukcio atingas la limon samtempe, ĝi havas antaŭecon |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Tempolimo, nuligo kaj interrompo ĉiuj unue aktivigas `AbortToken`, poste vokas `abort_and_rollback()` por liberigi pesimismajn serurojn kaj nekomititajn transakciojn.

La supraj limoj de enloĝanto, datumbazo kaj rolo estas skribataj dum ensaluto en la neŝanĝeblan `SessionIdentity`; post ĉiu `SET` ili estas denove kalkulataj laŭ tiuj limoj. Atestita konekto devus reensaluti por rimarki postan malaltigon de la metadatuma limo.

La sesio ankaŭ elmontras `anydb.on_conflict_defer_autoid` (defaŭlte `on`), pri kiu `SET`, `SHOW` kaj `RESET` rekte respondas.

## Senaktivaj konektoj

La sesio senhidriĝas kiam ĝi estas en `ReadyForQuery('I')` kaj la legaj kaj skribaj buferoj estas malplenaj:

- La soketo kaj la kompakta `PgIdleSession` estas parkitaj en `anydb_net::IdleConnPool`; tiu strukturo havas maksimumon de 112 bajtoj, atestaj informoj estas kundividataj per `Rc<SessionIdentity>` sen kopii la identecon;
- Parkita konekto ne konservigas taskojn de la plenumilo, tempigilojn nek aktivan nuligan registron; en `IdleCancel` konserviĝas nur la nuliga fonto kaj konstantlonga ŝlosilo;
- `GucDelta` kaj `PrepTable` estas tenataj per `Box` laŭbezone; dum profunda dormado ili estas serialigitaj kiel `DehydratedOverlay` kaj malkoditaj denove dum restarigo;
- Unufoje ĉiusekunde, kruda skanado plenumas `idle_session_timeout`; se trafite, la konekto estas reakirita kaj sendas `FATAL 57P05`;
- Kiam la konekto denove fariĝas legebla, ĝi estas prenita el la senaktiva kolekto, la plenumilo estas remalfermita, la GUC-oj kaj nomitaj antaŭpreparitaj instrukcioj estas restarigitaj, kaj poste la mesaĝoj estas plu prilaborataj. La reakira kaj fermaj vojoj uzas la `StreamCfg` de la aŭskultilo kaj ne plu revenas al la defaŭlta agordo.

Loka soketo ne havas parkvojon, do `ServerCfg.idle_park` estas aŭtomate malŝaltita por ĝi, kaj la sesio restas aktiva.

## Nuligo

Aktiva konekto konservigas en `CancelRegistry` konstantlongan MAC-on de la ŝlosilo. Protokolo 3.0 uzas 4-bajtan ŝlosilon, kaj protokolo 3.2 uzas el ĝi derivitan 16-bajtan ŝlosilon; ĉiuj kontroladoj okazas en konstanta tempo.

Senaktiva konekto ne konservigas eniron en `CancelRegistry`, sed nur parkitan eniron kun la nuliga fonto kaj konstantlonga ŝlosilo: kiam `CancelRequest` alvenas, la ŝlosilo estas denove derivita kaj komparita laŭ `pid`, `conn_epoch` kaj protokola versio. La nuligo estas liverita per `CancelHub` al la kerno apartenanta al la konekto, vekante la atendantan instrukcion; parkita konekto ricevas `57014` dum la sekva skanado kaj fermiĝas.

## Transsenda sekureco

- `Disabled`: sen atestilo; `SSLRequest` respondas per `N` kaj klara teksto estas akceptata.
- `Allow`: la sama aŭskultilo akceptas kaj klaran tekston kaj TLS, subtenante la `0x16`-komencan signon de rekta TLS en PG 17 kaj TLS-malkargadon per la kernoj.
- `Require`: komenco per klara teksto respondas per `28000`; ankaŭ `require_tls` de enloĝanto respondas per `28000`.

SNI estas transdonata de la transsenda integrita komponanto dum `serve_conn`. La nuna aŭskultilo de `pg/net` ne elmontras SNI; en produktaj enirejoj la defaŭlta enloĝanto aŭ `options`/kompozita rolnomo estas uzata por kompletigi la rutadon; dum testado SNI estas rekte transdonata por superregi la prioritaton.

## Testado

Integraj testoj uzas verajn retrokonektajn TCP- kaj TLS-konektojn kaj efektivigas simulajn plenumilojn por tri SPI-oj:

- lanĉo, subita alveno de parametroj, `user@tenant`, `options`, SNI, SCRAM kaj `28P01`;
- ĉesigo pro eraro dum pluraj instrukcioj, plenaj kampoj de `ErrorResponse`, etendita demando en stato `'E'` kaj restarigo per `Sync`, `PortalSuspended`;
- miksaĵo de SQL kaj reproduktaj komandoj sur la sama konekto kun `replication=database`;
- la kvin tempolimoj, la supraj limoj de enloĝantoj, preterigo de nulaj valoroj kaj fermo per FATAL;
- la aktiva kaj parka vojoj de `CancelRequest`, malĝustaj ŝlosiloj, kaj versioj 3.0 kaj 3.2;
- parko/reakiro per `IdleTcpSet`, restarigo de GUC-oj kaj antaŭpreparitaj instrukcioj, kaj serialigo de profunda dormada paĝo;
- TLS-ĝisdatigo, rekta TLS kaj `Disabled` respondanta per `N`.

Ekzekuto:

```text
cargo nextest run -p anydb_pg_server
```
