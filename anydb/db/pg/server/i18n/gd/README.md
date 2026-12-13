# anydb_pg_server

Meatach-staid chonaltraidh PostgreSQL 19 anydb: logadh a-steach le dearbhadh, roinneadh eadar protaganail SQL agus co-phàirteachaidh, còig seòrsaichean de chur-amach, agus cur an sàbhailteachd cheanglaichean neo-ghnìomhach.

## Dè an duilgheadas a dh'fhuasglas e?

Chan eil `pg/net` ach an urra ri bhith a' cur is a' gabhail bhithichean agus ri làmh-chuimseachadh TLS; chan eil an einnsean ach eadar-aghaidhean SQL agus co-phàirteachaidh a' nochdadh, agus tha aon chòmhdach protaganail a dhìth eadar an dà chuid. Tha an crate seo a' cur an còmhdach sin ris: bidh e ag aithris `StartupMessage` mar iarrtas logaidh a-steach, a' crìochnachadh dearbhaidh SCRAM-SHA-256 tro stiùireadh an teanta, agus an uair sin a' cur na teachdaireachdan a leanas a rèir gramaidig gu `SqlSessionSpi` no `ReplHandlerSpi`.

Bidh an conaltradh an-còmhnaidh air an nì `hio` a ghabh ris a' cheangal. Ann an ùine-riochdachaidh, chan eil glas thar-nì, tomhas atamach no staid chonaltraidh cho-roinnte ann; cha chum ceanglaichean neo-ghnìomhach fiù 's gnìomh no tùsaire.

## Arsiteactar

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> meata-dàta teanta, stòr-dàta agus dreuchd
      |
      +-- SqlSessionSpi      ceistean sìmplidh, ceistean leudaichte, cur an gnìomh agus tilleadh air ais
      +-- ReplHandlerSpi     òrdughan replication=database agus sruthan CopyBoth
```

Tha `Server<S, R, A>` a' gabhail trì SPI mar ghinealaichean: nì `S` SQL a dhèanamh, làimhsichidh `R` co-phàirteachadh, agus mìnichidh `A` meata-dàta logaidh a-steach agus dearbhaichidh e còt ceangail. Cruthaicheas `SessionOpenSpi` earrannan de `S` agus `R` às dèidh dearbhaidh soirbheachail.

Tha `Server::stat()` a' tilleadh `ServerStat` airson an nì seo; tha `active()` a' sealltainn àireamh nan conaltradhan clàraichte agus `idle()` àireamh nan ceanglaichean air an cur an sàbhailteachd. Tha an dà chuid nan cunntasan `Cell`, agus faodaidh an t-eadar-aghaidh riaghlaidh air an aon reactor an leughadh gu dìreach.

## Stad grinn

Nuair a bhuaidheas `stop`, fàgas an gnìomh gabhail a-mach; bidh `Server::run` a' dèanamh na leanas a rèir òrdugh:

1. Thèid gach ceangal à clàr nan ceanglaichean neo-ghnìomhach a thogail, thèid `FATAL 57P01` (`terminating connection due to administrator command`) a chur, an uair sin dùnadh is sgaoileadh an t-sloc;
2. Thèid feitheamh, taobh a-staigh `ServerCfg::shutdown_grace` (30 diog mar àbhaist), gus am bi na conaltradhan gnìomhach air crìochnachadh;
3. Ma dh'fhalbh an t-àm, gluaisidh e `CancelRegistry::abort_all` air na conaltradhan a tha fhathast clàraichte, gus am bi an einnsean a' tilleadh air ais;
4. Nuair a bhios conaltradh a' feitheamh eadar dà fhrèam, bidh e cuideachd a' coimhead airson gealltan stad; mar sin, faodaidh stad no cur às an conaltradh a thogail bho leughadh agus tilleadh air ais an toiseach; thèid na conaltradhan a tha fhathast glaiste a chur às tro làimhseadair a' ghnìomh, gus nach fàs an stad gun chrìoch.

## Cleachdadh

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Cruthaich aon turas airson gach nì; faodar CancelCfg fhàgail às, airson CancelRequest thar-nì.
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
  // Bidh an neach-gabhail air a cheangal leis an neach-gairm tro chumhachan net; faic examples agus deuchainnean co-aonachaidh.
  let _ = (server, listener, open);
}
```

Tha `ServerCfg::listener_cfg` a' tionndadh `Disabled` gu "gun teisteanas, agus `SSLRequest` a' tilleadh `N`"; thèil e diùltadh `Require` air fhàgail gus ìre a' phacaid tòiseachaidh, gus am faodar `28000` a chur chun an neach-dèiligidh seach dìreach a' bhriseadh a' cheangail.

## Tòiseachadh agus logadh a-steach

Tha `StartupMessage` a' toirt taic do `user`, `database`, `options`, `tenant` agus `replication=database`.

Feumaidh am prìomh dhìrichead 3 a bhith; ma tha an fo-dhìrichead nas àirde na 3.2, thèid tilleadh gu 3.2 agus thèid `NegotiateProtocolVersion` a chur an toiseach. Thèid paramadairean tòiseachaidh neo-aithnichte a thòisicheas le `_pq_.` a chur air ais tron teachdaireachd seo cuideachd, agus faodaidh an neach-dèiligidh co-dhùnadh dè na leudachaidhean protaganail nach deach gabhail riutha.

Thèid tùs an teanta a mhìneachadh a rèir òrdugh prìomhachais:

1. `<tenant>.domain` bho SNI TLS;
2. `options -c tenant=...` no `-c anydb.tenant=...`;
3. ainm dreuchd cho-dhèanta `<role>@<tenant>`;
4. an teant àbhaisteach airson suidheachadh aon-theanta no stàladh amalaichte.

Tha `EngineAuthSpi` a' tilleadh dreuchd, stòr-dàta agus crìochan cur-amach air an sgaradh don teant a rèir `(tenant_id, name)`; an uair sin thèid `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` a dhearbhadh, agus ma thèid a' chòta a dhol thairis thèid `53300` a chur air ais.

Tha SCRAM-SHA-256 stèidhichte airson dearbhaidh, agus thèil an fho-dhearbhadh a ghabhail bho `TenantRole.credential` na dreuchd. Ma tha `rolvaliduntil` na dreuchd (`TenantRole.valid_until_us`) air a dhol seachad, thèil diùltadh le `28P01` cuideachd; chan urrainn don neach-dèiligidh eadar-dhealachadh a dhèanamh eadar facal-faire ceàrr agus teisteanas air a dh'fhalbh. Ma shoirbhicheas, thèid `server_version=19.0`, `server_version_num=190000`, an còdadh, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` agus `is_superuser` a chur a rèir òrdugh PG 19, agus an uair sin `BackendKeyData` agus a' chiad `ReadyForQuery`.

Thèid `SessionIdentity` a sgrìobhadh aon turas aig àm dearbhaidh, agus thèid a cho-roinn mar `Rc<SessionIdentity>` eadar conaltradhan gnìomhach agus ceanglaichean air an cur an sàbhailteachd; chan eil ainm an stòr-dàta ann ach mar ainm lom, co-ionann ri `pg_database.datname` san leabharlann.

## Protaganail cheistean

Thèid ceistean sìmplidh a roinn a rèir phuingean-muìrrir aig an ìre as àirde; cleachdaidh an roinneadh facal-bhreithneachaidh `anydb_parser`, agus mar sin cha tèil puingean-muìrrir ann an òr, iomraidhean dolar, beachdan no sreathan le tar-sgrìobhadh a roinn gu mearachdach. Ma thèid mearachd ann an aon abairt, thèid stad a chur air na h-abairtean a leanas.

Tha ceistean leudaichte a' toirt taic do `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` agus `Sync`. Ma thèid mearachd, thèil teachdaireachdan a leigeil seachad gus an ruigear `Sync`; ma ruigeas `Execute` `max_row`, thèid `PortalSuspended` a chur air ais.

Ma thèid `SET TRANSACTION SNAPSHOT '<id>'` a chleachdadh taobh a-muigh bloca iomairt, thèid `25001` a chur air ais; taobh a-staigh iomairt, thèil a thoirt don einnsean cur an gnìomh gus an snapshot a cheangal ris an cruinneachadh gu lèir.

## Roinneadh co-phàirteachaidh

Chan tèid chanailt `replication=database` a thoirt seachad don ìre ath-dhèanamh mar as tràth. Airson gach pìos ceist shìmplidh, thèid an toiseach a dhearbhadh an e àithne ath-dhèanamh a th' ann: thèid `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` is eile a chur gu `ReplHandlerSpi`, agus cumaidh a h-uile càil eile air a bhith na SQL. Faodaidh an aon chanailt `BEGIN`, `COPY ... TO STDOUT` agus `START_REPLICATION` a chur an gnìomh ann an òrdugh, gus `CreateSubscription` agus tablesync ann am PG 19 a choileanadh.

Tha an t-sruth a thilleas `START_REPLICATION` air a chòdachadh le `CopyBothResponse`, `CopyData`, `CopyDone` agus `CommandComplete`, agus aig an aon àm ag leughadh `StandbyStatusUpdate` bho thaobh na fo-sgrìobhaidh.

## Crìoch-ùine

Thèid na còig GUC uile a àireamhachadh le `EffectiveTimeout::resolve(session, tenant, database, role)`, gach ìre a' gabhail a' luach as lugha nach eil neoni. Chan eil `0` a' ciallachadh ach gun deach an ìre sin a shuidheachadh; chan urrainn dhi crìoch àrd na h-ìre os a cionn a chur dheth; chan eil crìoch chruinneil chruaidh ann airson ùine-riochdachaidh.

| GUC | SQLSTATE | Ìre |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; chan eil an t-àm a' cunntadh ach rè fìor fheitheamh airson glas; nuair a ruigeas e a chrìoch aig an aon àm ris an statement, 's e seo a thèid a thaghadh an toiseach |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Ma thig crìoch-ùine, cuir-a-mach no briseadh, thèid `AbortToken` a thionndadh an toiseach, agus an uair sin thèid `abort_and_rollback()` a ghairm gus glasaidhean pessimisteach agus gnothaichean gun a bhith air an comharrachadh a leigeil ma sgaoil.

Tha crìochan àrda nan sealbhadairean, nan stòran-dàta agus nan dreuchdan air an sgrìobhadh gu `SessionIdentity` neo-atharraichte aig àm-logaidh; an dèidh gach `SET`, thèid an àireamhachadh a-rithist a rèir nan crìochan àrda sin. Feumaidh chanailtean air an dearbhadh crìochan àrda mèta-dàta a thèid a lùghdachadh an dèidh sin fhaicinn, agus mar sin feumaidh iad logadh a-steach a-rithist.

Tha an seisean cuideachd a' nochdadh `anydb.on_conflict_defer_autoid` (bho thùs `on`), agus thèid a fhreagairt gu dìreach le `SET`, `SHOW` no `RESET`.

## Chanailtean fosgailte gun ghnìomh

Thèid an seisean a dhèanamh dehidreatach nuair a tha e ann an `ReadyForQuery('I')` agus nuair a tha na buifearan leughaidh is sgrìobhaidh falamh:

- Thèid an socket agus `PgIdleSession` teann a chur dhan `anydb_net::IdleConnPool`; chan eil an structar seo nas motha na 112 bhait, agus thèid fiosrachadh dearbhaidh a cho-roinn le `Rc<SessionIdentity>` gun an dearbh-aithne a chopaigeadh;
- Chan eil chanailtean air an cur an sàbhailteachd a' cumail gnìomhan an t-suidheachaidh, tiomair no clàran-cuir-a-mach gnìomhach; chan eil iad a' cumail ach tùs an toirt gu crìch agus iuchair le fad seasmhach ann an `IdleCancel`;
- `GucDelta` agus `PrepTable` air an cumail le `Box` nuair a bhios feum air; rè cadal domhainn, thèid an sèirialachadh gu `DehydratedOverlay` agus an de-chòdachadh nuair a thèid an ath-bheothachadh;
- Uair san diog, thèid sgrùdadh garbh a dhèanamh airson `idle_session_timeout`; ma thèil freagairt a lorg, thèid an chanailt a thoirt air ais agus `FATAL 57P05` a chur;
- Nuair a bhios an chanailt so-leughaidh a-rithist, thèid a thoirt air ais bhon chruinneachadh fosgailte gun ghnìomh, an t-suidheachadh a chur air bhog a-rithist, na GUC agus na h-ainmean-stiùiridh ro-ullichte ath-nuadhachadh, agus an uair sin leantainn air adhart leis na puist. Bidh slighean an toirt air ais agus an dùnaidh a' leantainn `StreamCfg` an èisteachd, gun tilleadh gu rèiteachadh bunaiteach.

Chan eil slighe stòraidh ann airson socket ionadail; mar sin, thèid `ServerCfg.idle_park` a chur dheth gu fèin-obrachail air a shon, agus cumaidh an seisean air a bhith gnìomhach.

## Cuir-a-mach

Tha chanailtean gnìomhach a' cumail MAC le fad seasmhach airson an iuchair ann an `CancelRegistry`. Ann am pròtacal 3.0, thèid iuchair 4 bhait a chleachdadh; ann am pròtacal 3.2, thèid iuchair 16 bhait a chruthachadh bho iuchair thùsail, agus thèid an dearbhadh uile a dhèanamh ann an ùine chunbhalach.

Chan eil chanailtean fosgailte gun ghnìomh earrann `CancelRegistry` a chumail; chan eil iad a' cumail ach earrann stòraidh a tha a' gabhail a-steach tùs an toirt gu crìch agus iuchair le fad seasmhach: nuair a ruigeas `CancelRequest`, thèid an iuchair ath-chruthachadh agus a choimeas a rèir `pid`, `conn_epoch` agus dreach a' phròtacail. Thèid an cuireadh a-mach a lìbhrigeadh tro `CancelHub` chun a' chridhe ris a bheil an chanailt a' buntainn, agus thèid an statement a bha a' feitheamh a thogail; nuair a thèid an sgrùdadh a-rithist, gheibh an chanailt air an cur an sàbhailteachd `57014` agus thèid a dùnadh.

## Sàbhailteachd ceadachaidh

- `Disabled`: gun teisteanas; nuair a gheibhear `SSLRequest`, thèid `N` a thilleadh agus thèid teacsa fosgailte gabhail ris.
- `Allow`: gabhaidh an aon èisteachd ris an dà chuid teacsa fosgailte agus TLS; tha seo a' toirt taic do thòiseachadh `0x16` TLS dìreach ann am PG 17 agus do dhì-ùrlarachadh TLS aig ìre an einnsean.
- `Require`: ma thèid tòiseachadh le teacsa fosgailte, thèid `28000` a thilleadh; ma tha `require_tls` air a shuidheachadh airson an sealbhadair, thèid `28000` a thilleadh cuideachd.

Thèid SNI a thoirt a-steach le taobh an t-siostaim ceadachaidh aig àm `serve_conn`. Chan eil an t-èisteachd `pg/net` an-dràsta a' nochdadh SNI; ann an àrainneachd riochdachaidh, thèid an sealbhadair bunaiteach no ainm dreuchd cho-dhèanta `options` a chleachdadh airson ruitheadh; ann an deuchainnean, thèid SNI a thoirt a-steach gu dìreach gus na h-òrdughan-àirde a chur an àite.

## Deuchainnean

Tha na deuchainnean co-aonaidh a' cleachdadh chanailtean TCP agus TLS fìor air cearcall-loidhne, agus tha iad a' cur an gnìomh suidheachaidhean samhlachail airson trì SPI:

- Tòiseachadh, brùthadh tobann paramadairean, `user@tenant`, `options`, SNI, SCRAM agus `28P01`;
- Mì-fhulangas aig iomadh statement a' cur stad air an t-sreath, gach raon `ErrorResponse` gu h-iomlan, staid `'E'` ceist leudaichte agus ath-bheothachadh `Sync`, `PortalSuspended`;
- `replication=database` a' measgachadh SQL agus àithnichean ath-dhèanamh air an aon chanailt;
- Còig crìochan-ùine, crìochan àrda nan sealbhadairean agus seachnadh luach neoni, dùnadh le FATAL;
- An dà shlighe airson `CancelRequest`—gnìomhach agus air an cur an sàbhailteachd—iuchairean mearachdach, 3.0 agus 3.2;
- Stòradh agus toirt air ais `IdleTcpSet`, ath-nuadhachadh GUC agus nan ainmean-stiùiridh ro-ullichte, sèirialachadh duilleag cadail dhomhainn;
- Àrdachadh TLS, TLS dìreach agus `Disabled` a' tilleadh `N`.

Reachd:

```text
cargo nextest run -p anydb_pg_server
```
