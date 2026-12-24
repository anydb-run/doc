# anydb_pg_server

Makîneya rewşê ya danûstandina PostgreSQL 19 a anydb: têketina bi pejirandinê, veqetandina protokolên SQL û replîkasyonê, pênc cure demderbasbûn û rawestandina girêdanên vala.

## Çi pirsgirêkê çareser dike

`pg/net` tenê berpirsiyarê şandin û wergirtina bytean û destpêkirina desthevanîya TLS ye; motor tenê navgînên SQL û replîkasyonê eşkere dike; di navbera her du de hîn qatek makîneya rewşa protokola kêm e. Ev crate vê qatê temam dike: ew `StartupMessage` wekî daxwaza têketinê şîfr dike, bi rêya rêçkirina rêxistinê piştrastkirina SCRAM-SHA-256 pêk tîne, û paşê peyamên li pey hev li gorî rêzimanê ji bo `SqlSessionSpi` an `ReplHandlerSpi` belav dike.

Danûstandin her tim li ser heman navika `hio` ya ku girêdanê qebûl kiriye dimîne. Di dema xebatê de ne kilîta di navbera navikan de heye, ne jî hejmarên atomî an rewşa danûstandinê ya hevpar; ji bo girêdanên vala ne peywir û ne jî demjimêr tên parastin.

## Mîmarî

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadayayên rêxistin, bingehdana û rolan
      |
      +-- SqlSessionSpi      lêpirsînên hêsan, lêpirsînên berfireh, pêkanîn û vegerandin
      +-- ReplHandlerSpi     fermanên replication=database û herikîna CopyBoth
```

`Server<S, R, A>` li ser sê SPI-yên giştî ye: `S` SQL pêk tîne, `R` replîkasyonê derdixe pêş, û `A` metadataya têketinê şîrove dike û sînorê girêdanan kontrol dike. Herwiha `SessionOpenSpi` piştî pejirandinê nimûneyên `S` û `R` diafirîne.

`Server::stat()` `ServerStat`-a vê navikê vedigere; tê de `active()` hejmara danûstandinên qeydkirî ye û `idle()` hejmara girêdanên rawestiyayî ye. Her du jî hejmarên `Cell` in û aliyê rêveberiyê yê li ser heman reactorê dikare wan rasterast bixwîne.

## Rawestandina nerm

Piştî ku `stop` tê girtin û peywira qebûlê derdikeve, `Server::run` bi rêzê van gavên jêrîn pêk tîne:

1. Her girêdanek ji tabloya vala derdixe, `FATAL 57P01` (`terminating connection due to administrator command`) dişîne, paşê girêdanê digire û slotê vala dike;
2. Di nav `ServerCfg::shutdown_grace`-ê de (bi awayê bingehîn 30 saniye) li bendê dimîne ku danûstandinên çalak xebatên xwe biqedînin;
3. Piştî demderbasbûnê, ji bo danûstandinên ku hîn jî qeydkirî ne `CancelRegistry::abort_all` bang dike da ku pêkîner vegerandinê pêk bînin;
4. Dema danûstandin di navbera du çarçoveyan de li bendê ne, ew jî nîşana betalkirinê dişopînin; ji ber vê yekê rawestandin an betalkirin dikare xwendinê hişyar bike û pêşî vegerandinê pêk bîne. Danûstandinên ku hîn jî bloke ne, paşê bi handle-a peywirê tên betalkirin, da ku rawestandin bêdawî li bendê nemîne.

## Bikaranîn

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Her navik carekê tê avakirin; CancelCfg îhtîyarî ye û ji bo CancelRequest di navbera navikan de tê bikaranîn.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener ji aliyê bangker ve bi mîhengkirina net tê girêdan; ji bo mînak û ceribandinên entegre binêre.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` `Disabled` vediguherîne "bê sertîfîka, û ji bo `SSLRequest` bersiva `N`"; redkirina `Require` jî heta qonaxa pakêta destpêkê dereng dixe, da ku ji bo xerîdar `28000` bê vegerandin û girêdan rasterast neyê qutkirin.

## Destpêkirin û têketin

`StartupMessage` piştgirî dide `user`, `database`, `options`, `org` û `replication=database`.

Divê guhertoya sereke 3 be; heke guhertoya alî ji 3.2 bilindtir be, ew vedigere 3.2 û pêşî `NegotiateProtocolVersion` dişîne. Parametreyên destpêkê yên nenas ên bi `_pq_.` dest pê dikin jî bi heman peyamê tên vegerandin, da ku xerîdar bizane kîjan berfirehkirinên protokolê nehatine pejirandin.

Çavkaniyên rêxistinê li gorî pêşengiyê tên şîfrekirin:

1. `<org>.domain` a TLS SNI-yê;
2. `options -c org=...` an `-c anydb.org=...`;
3. navê rola pêkhatî `<role>@<org>`;
4. rêxistina standard a veavakirina rêxistinek tenê an embedkirî.

`EngineAuthSpi` li gorî `(org_id, name)` rola, bingehdana û sînorê dema bendê yên ji hev veqetandî yên rêxistinê vedigere; paşê `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` kontrol dike, û heke zêde be `53300` vedigere.

Piştrastkirin her tim SCRAM-SHA-256 bi kar tîne; koda kontrolê ji `OrgRole.credential` a rola tê. Heke `rolvaliduntil` a rola (`OrgRole.valid_until_us`) derbas bûbe, bi `28P01` tê redkirin; klijent nikare bi vê yekê di navbera şîfrayê xelet û derbasbûna kredîyalan de cudahiyê bike. Piştî serkeftinê, li gorî rêza PG 19, `server_version=19.0`, `server_version_num=190000`, kodkirin, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` û `is_superuser` tên şandin; paşê `BackendKeyData` û `ReadyForQuery` ya yekem tê şandin.

`SessionIdentity` di dema pejirandinê de tenê carekê tê nivîsandin û bi `Rc<SessionIdentity>` di navbera danûstandinên çalak û rawestiyayî de tê parvekirin; navê bingeha daneyan tê de tenê navê sade ye û bi `pg_database.datname`-a di peldanka daneyan de yek e.

## Protokolê lêpirsînê

Lêpirsînên hêsan li gorî xalxalên asta herî bilind tên parçekirin; ji bo vê parçekirinê leksîkvanê `anydb_parser` tê bikaranîn, ji ber vê yekê xalxal di nav nîşanên gotinê, referansên dolarî, şîroveyan û rêzikên veşartî de bi xeletî nayên parçekirin. Heke yek daxwaz xelet be, hemû daxwazên li pey wê tên rawestandin.

Lêpirsînên berfireh piştgirî dide `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` û `Sync`. Piştî xeletiyê, peyamên heta `Sync` tên paşguhkirin; heke `Execute` bigihîje `max_row`, `PortalSuspended` tê vegerandin.

`SET TRANSACTION SNAPSHOT '<id>'` derveyî bloka tranzaksiyonê `25001` vedigere; di hundirê tranzaksiyonê de jî tê radestkirin pêkîner da ku snapshot-a tevahiya klasterê pê ve were girêdan.

## Veqetandina replîkasyonê

`replication=database` girêdan bi tevahî nayê radestkirina qata replîkasyonê. Her parçeya pirsê hêsan pêşî tê kontrolkirin ka emrê replîkasyonê ye an na: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` û hwd. dikevin `ReplHandlerSpi`; yên din hîn jî SQL in. Heman girêdan dikare bi rêzê `BEGIN`, `COPY ... TO STDOUT` û `START_REPLICATION` pêk bîne; ev ji `CreateSubscription` û tablesync-a PG 19 re lihevhatî ye.

Herikîna ku `START_REPLICATION` vedigere li gorî `CopyBothResponse`, `CopyData`, `CopyDone` û `CommandComplete` kodkirî ye; di heman demê de `StandbyStatusUpdate`-a ji aliyê lîstika aboniya ve tên xwendin.

## Dema derengmayînê

Pênc GUC hemû bi `EffectiveTimeout::resolve(session, org, database, role)` tên hesabkirin; di her qatê de nirxa herî biçûk a ne-sifir tê hilbijartin. `0` tenê nîşan dide ku di wê qatê de tiştek nayê danîn; nikare sînorê qata jorîn bigire. Di asta giştî ya dema xebitandinê de sînorek hişk tune ye.

| GUC | SQLSTATE | Ast |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tenê di dema rastîn a bendewariya kilîdê de dem tê hesabkirin; dema bi statement re di heman demê de biqedînin, ew pêşengiyê |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Dema derengmayînê, betalkirin û qutbûn hemû pêşî `AbortToken` çalak dikin, paşê `abort_and_rollback()` tê gazîkirin da ku kilîdên pesimîst û transaksiyonên nehatine pejirandin rizgar bikin.

Sînorên rêxistin, bingehdana û rolan di dema têketinê de tên nivîsandin di `SessionIdentity` ya neguherbar de; piştî her `SET`-ê ew li gorî van sînoran ji nû ve tên hesabkirin. Girêdanên piştrastkirî ji bo hîskirina sînorên metadayayê yên piştî kêmkirinê hewce ne ku ji nû ve têkevin.

Session herwiha `anydb.on_conflict_defer_autoid` (bi default `on`) eşkere dike; `SET`, `SHOW` û `RESET` rasterast bersiva wê didin.

## Girêdanên vala

Session dema ku di `ReadyForQuery('I')` de ye û tamponên xwendin û nivîsandinê vala ne, ji rewşa çalak derdikeve:

- Socket û `PgIdleSession`-a kompakt bi hev re di `anydb_net::IdleConnPool` de tên parkirin; sînorê vê strukturê 112 byte e, agahiyên pejirandinê bi `Rc<SessionIdentity>` tên parvekirin û nasname nayê kopîkirin;
- Girêdanên parkkirinê peywirên exekûtor, demjimêr an jî registerkirina betalkirina çalak nahêlin; tenê di `IdleCancel`-ê de çavkaniya betalkirinê û mifteyeke bi dirêjahiya sabît tên parastin;
- `GucDelta` û `PrepTable` bi `Box` li gorî pêdiviyê tên ragirtin; di xewna kûr de wekî `DehydratedOverlay` tên serialîzekirin û di dema vegerandinê de ji nû ve tên dekodekirin;
- Her saniyeyê carekê skaneke giştî `idle_session_timeout` pêk tîne; piştî ku tê dîtin, girêdan ji nû ve tê vegerandin û `FATAL 57P05` tê şandin;
- Dema ku girêdan dîsa dikare were xwendin, ew ji koma vala tê vegerandin, exekûtor ji nû ve tê vekirin, GUC û nameyên amadekiriya navdar tên vegerandin, paşê pêvajoya peyaman berdewam dike. Rêçên vegerandinê û girtinê `StreamCfg`-a listenerê bi kar tînin û êdî vegerandina mîhengên default nakevin.

Socketên herêmî rêça parkirinê nînin; ji ber vê yekê `ServerCfg.idle_park` ji bo wan bi xweber tê girtin û session çalak dimîne.

## Betalkirin

Girêdanên çalak di `CancelRegistry`-ê de MAC-a bi dirêjahiya sabît a mifteyê diparêzin. Protokol 3.0 mifteyeke 4-byte bi kar tîne, protokol 3.2 mifteyeke 16-byte ya ji wê derketî bi kar tîne; hemû kontrol di dema sabît de tên kirin.

Girêdanên vala hêmanên `CancelRegistry` nahêlin; tenê hêmaneke parkkirinê ya bi çavkaniya betalkirinê û mifteyeke bi dirêjahiya sabît diparêzin: piştî ku `CancelRequest` digihîje, li gorî `pid`, `conn_epoch` û guhertoya protokolê ji nû ve tê derxistin û berawirdkirin. Betalkirin bi `CancelHub` tê şandin nav core-a girêdanê û statement-a di bendewariyê de radizîne; girêdanên parkkirinê di skana din de `57014` werdigirin û tên girtin.

## Ewlekariya veguhastinê

- `Disabled`: sertîfîka tune ye, `SSLRequest` bi `N` bersiv dide û nivîsa sade qebûl dike.
- `Allow`: heman listener hem nivîsa sade hem jî TLS qebûl dike; destûr dide destpêka `0x16` ya TLS-a rasterast a PG 17 û rakirina TLS-a navokê.
- `Require`: destpêkirina bi nivîsa sade `28000` vedigere; `require_tls` a rêxistinê jî `28000` vedigere.

SNI ji aliyê aliyê entegrekirina veguhastinê ve di dema `serve_conn` de tê şandin. Guhêrkerê `pg/net` ê niha SNI eşkere nake; deriyê hilberînê rêxistina standard an `options`/navê rola pêkhatî bi kar tîne da ku rêçêkirinê biqedîne; di ceribandinan de SNI rasterast tê şandin da ku pêşengiyê biguhezîne.

## Ceribandin

Ceribandinên entegre girêdanên rastîn ên TCP û TLS ên loopback bi kar tînin û exekûtorên simulasyonê yên sê SPI-an pêk tînin:

- destpêkirin, guhertinên ji nişka ve yên parametreyan, `user@org`, `options`, SNI, SCRAM û `28P01`;
- rawestandina bi çend statementan di dema xeletiyê de, hemû qadên `ErrorResponse`, rewşa pirsên berfirehkirî ya `'E'` û vegerandina bi `Sync`, `PortalSuspended`;
- `replication=database` hevkariya SQL û emrên replîkasyonê li ser heman girêdanê;
- pênc demên bendê, sînorên rêxistinê û derbasbûna nirxên sifir, girtina FATAL;
- du rêçên `CancelRequest` ên çalak û parkkirin, mifteyên xelet, 3.0 û 3.2;
- parkirin/vegerandina `IdleTcpSet`, vegerandina GUC û nameyên amadekiriya navdar, serialîzekirina rûpelê xewna kûr;
- bilindkirina TLS, TLS-a rasterast û `Disabled` ku bi `N` bersiv dide.

Rêxistin:

```text
cargo nextest run -p anydb_pg_server
```
