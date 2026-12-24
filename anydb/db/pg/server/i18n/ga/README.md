# anydb_pg_server

Meicníocht staid chomhrá PostgreSQL 19 in anydb: logáil isteach fíordheimhnithe, roinnt prótacail SQL agus cóipeála, cúig chineál teirmeach, agus stóráil nascanna neamhghníomhacha.

## Cad é an fhadhb atá á réiteach?

Níl `pg/net` ach ag seoladh agus ag fáil bheidí, agus ag láimhseáil lámhdhreapadh TLS; níl an t-inneall ach ag nochtadh comhéadain SQL agus cóipeála, agus tá meicníocht stádais prótacail eile in easnamh idir an dá cheann. Cuireann

Fanann an comhrá i gcónaí ar an gcroí `hio` a ghlac an nasc. Níl glasanna tras-chroí, tomhais adamhacha ná staid chomhrá chomhroinnte ag an am rite; ní choinníonn nasc neamhghníomhach fiú tasc ná taimhreas.

## Ailtireacht

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> meiteashonraí eagra, sonraíochta agus ról
      |
      +-- SqlSessionSpi      fiosrúcháin shimplí, fiosrúcháin leathnaithe, cur chun feidhme agus cúltarraingt
      +-- ReplHandlerSpi     orduithe replication=database agus sruth CopyBoth
```

Tá `Server<S, R, A>` tréithrithe le trí SPI ghinearálaithe: déanann `S` SQL a chur chun feidhme, déanann `R` cóipeáil a láimhseáil, agus déanann `A` sonraí mheithe logála isteach a anailísiú agus ceadanna nasc a sheiceáil. Cruthaíonn `SessionOpenSpi` samhlacha `S` agus `R` tar éis an fíordheimhnithe a bheith rathúil.

Tarraingíonn `Server::stat()` `ServerStat` don chroí seo; is é `active()` líon na gcomhráite cláraithe agus is é `idle()` líon na nasc stóráilte. Is comhairimh `Cell` iad an dá cheann, agus féadann an córas bainistíochta ar an reactor céanna iad a léamh go díreach.

## Stad galánta

Nuair a bhuaileann `stop` an tasc, téann sé as gníomh; déanann `Server::run` na céimeanna seo a leanas:

1. Glactar gach nasc ón tábla neamhghníomhach, seoltar `FATAL 57P01` (`terminating connection due to administrator command`), agus dúntar agus scaoiltear na sliotáin;
2. Fanann sé ar feadh `ServerCfg::shutdown_grace` (30 soicind mar rogha) go gcuirfidh comhráite ghníomhacha deireadh lena ngníomhaíochtaí;
3. Tar éis an teirmeach, glactar le `CancelRegistry::abort_all` ar na comhráite atá fós cláraithe, ionas go ndéanfaidh na feidhmíonnaithe cúltarraingt;
4. Agus na comhráite ag fanacht idir dhá fhráma, éistíonn siad freisin le comharthaí stoptha; dá bhrí sin, is féidir le stad nó le cancel na léitheoireachta a dhúiseacht agus cúltarraingt a dhéanamh ar dtús. Má fhanann comhrá fós blocáilte, cancelaítear é trí láimhseálaí an tasc, rud a chinntíonn nach bhfanfaidh an stad ag fanacht go deo.

## Úsáid

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Cruthaítear é uair amháin in aghaidh an chroí; tá CancelCfg roghnach, agus úsáidtear é chun CancelRequest a phasadh idir croíthe.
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
  // Is é an glaoiteoir a bhaineann an `listener` le net trí chumraíocht; féach `examples` agus na tástálacha comhtháite.
  let _ = (server, listener, open);
}
```

De réir `ServerCfg::listener_cfg`, déantar `Disabled` a thiontú ina "gan teastas, agus `N` mar fhreagra ar `SSLRequest`"; agus le `Require`, cuireann sé an diúltú ar fionraí go dtí céim an phaca tosaithe, ionas gur féidir `28000` a sheoladh chuig an gcliant seachas an nasc a bhriseadh láithreach.

## Tús agus logáil isteach

Tacaíonn `StartupMessage` le `user`, `database`, `options`, `org` agus `replication=database`.

Caithfear an príomhleagan a bheith 3; má tá an fo-leagan níos airde ná 3.2, téann sé ar ais go 3.2 agus seolann sé `NegotiateProtocolVersion` ar dtús. Freagraítear do pharaiméadair tosaithe anaithnide a thosaíonn le `_pq_.` tríd an mbealach céanna, agus úsáideann an cliant an freagra chun a fháil amach cé na leathnúcháin prótacail nár glacadh.

Réitítear foinseacha an eagra de réir príorithe:

1. `<org>.domain` de SNI TLS;
2. `options -c org=...` nó `-c anydb.org=...`;
3. Ainm ról ilchodaithe `<role>@<org>`;
4. Eagra réamhshocaithe ar shocrú suiteacháin aon-eagra nó ionchorpaithe.

A fhilleann `EngineAuthSpi` róil, sonraí

Deimhníonn SCRAM-SHA-256 go seasmhach; tagann an fhreastalaí ó `OrgRole.credential` na ról. Nuair a bhfuil `rolvaliduntil` an ról (`OrgRole.valid_until_us`) istigh de réim, diúltaítear freisin leis an gcod `28P01`, agus ní féidir leis an gcliant idirdhealú idir earráid fhocail fóin agus creideantais istigh de réim. Tar éis rathúcháin, seoltaítear de réir ord PG 19: `server_version=19.0`, `server_version_num=190000`, an chodáil, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` agus `is_superuser`, ansin `BackendKeyData` agus an chéad `ReadyForQuery`.

Scríobhtar `SessionIdentity` uair amháin le linn an fhíordheimhnithe, agus roinntear é mar `Rc<SessionIdentity>` idir comhráite ghníomhacha agus comhráite stóráilte; is ainm lom é ainm an bhunachair sonraí ann, agus tá sé comhsheasmhach le `pg_database.datname` sa chatalóg.

## Prótacal fiosrúcháin

Deighiltear fiosrúcháin shimplí ag na puntacha barrleibhéil; úsáidtear an focalóir `anydb_parser` don deighilt, mar sin ní dhéantar puntacha laistigh de chomharthaí, tagairtí dollar, nó stringeanna aistrithe a dheighilt de thaisme. Má tharlaíonn earráid i gceann amháin, stopfar na haithriseoirí ina dhiaidh sin.

Tacaíonn fiosrúcháin leathnaithe le `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` agus `Sync`. Tar éis earráide, déantar neamhaird na bpacain go dtí `Sync`; má shroicheann `Execute` `max_row`, seoltar `PortalSuspended`.

Seolann `SET TRANSACTION SNAPSHOT '<id>'` `25001` lasmuigh de bhloc thrasaction; laistigh de thrasaction, seoltar é chuig an bhfeidhmíonn chun snapshót an chomhcheantair iomláin a nascadh.

## Roinnt cóipeála

Ní ghloactar an ceangal `replication=database` go hiomlán don tsraith athrá. Déantar gach píosa ceiste shimplí a mheas ar dtús: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` agus eile a théann isteach in `ReplHandlerSpi`; fanann an chuid eile mar SQL. Féadfaidh an ceangal céanna `BEGIN`, `COPY ... TO STDOUT` agus `START_REPLICATION` a rith as a chéile, chun `CreateSubscription` agus tablesync in PG 19 a oiriúnú.

Déantar an sruth a thugtar ar ais ag `START_REPLICATION` a chódú mar `CopyBothResponse`, `CopyData`, `CopyDone` agus `CommandComplete`, agus léitear ag an am céanna `StandbyStatusUpdate` a sheolann an t-fo-scríobhneoir.

## Teorainn ama

Ríomhtar na cúig GUC uile le `EffectiveTimeout::resolve(session, org, database, role)`; tógtar an luach neamhnialasach is lú ag gach céim. Ciallaíonn `0` amháin nach bhfuil an céim sin suite; ní féidir srian uachtair na gcéimeanna uachtair a dhíchumasú leis. Níl bonn teagmhas uileghnáthaigh ag rith ann.

| GUC | SQLSTATE | Leibhéal |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, ní dhéantar an t-am a ríomh ach le linn fanacht i ndáiríre le haghaidh glas, tugtar tosaíocht dó nuair a théann sé in éag ag an am céanna leis an ráiteas |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Spreagtar `AbortToken` ar dtús i gcás teorainn ama, scriosadh nó briseadh, ansin glactar le `abort_and_rollback()` chun glasanna pesimisteacha agus trasdornacha neamhchomhlíonta a scaoileadh.

Scriostar sriantacha na heagraíochta, den bhunachar agus den ról i `SessionIdentity` neamhathraithe ag an nuachaint; réitítear iad arís de réir na sriantach sin tar éis gach `SET`. Le ceangal deimhnithe a bhrath ar laghdú srian meiteashonraí ina dhiaidh sin, is gá athnuachaint.

Tugann an seisiún `anydb.on_conflict_defer_autoid` (réamhshocraithe ar `on`) ar fáil freisin; freagraíonn `SET`, `SHOW` agus `RESET` air go díreach.

## Ceangail shuaimhnithe

Dehidrítear an seisiún nuair atá sé in `ReadyForQuery('I')` agus nuair atá na buiféir léite/scríofa folamh:

- Cuirtear an socket agus an `PgIdleSession` dlúth isteach in `anydb_net::IdleConnPool` le chéile; níl an struchtúr seo níos mó ná 112 bait, roinntear an fhaisnéis fíordheimhnithe le `Rc<SessionIdentity>`, ní chóipeáiltear an t-aitheantas;
- Ní choinníonn ceangal stóráilte tascanna feidhmitheora, taiméirí ná clárúcháin scriosadha gníomhacha, ní choinnítear in `IdleCancel` ach an foinse scriosaidh agus an eochair fhadseasta;
- Coinnítear `GucDelta` agus `PrepTable` de réir riachtanais le `Box`; i gcodladh domhain, srialtar iad mar `DehydratedOverlay` agus dhíchódáiltear iad arís nuair a athbhunaítear iad;
- Ritear scanadh garbh uair sa soicind chun `idle_session_timeout` a chur i bhfeidhm; má ghearrtar, aisghabhtar an ceangal arís agus seoltar `FATAL 57P05`;
- Nuair a bheidh an ceangal in léamh arís, tugtar ar ais é ón gcnuasach suaimhnithe, osclaítear an feidhmitheoir arís, athbhunaitear GUC agus ráitis réamhullmhaithe ainmnithe, agus ansin leanfar ar aghaidh ag próiseáil na bpacáistí. Leanann na bealaigh aisghabhála agus dúnta `StreamCfg` an éisteora; ní fhilleann siad ar an gcumraíocht réamhshocraithe.

Níl bealach stórála ag socket áitiúil, agus dá bhrí sin déantar `ServerCfg.idle_park` a dhíchumasú go huathoibríoch dó; fanann an seisiún gníomhach.

## Scriosadh

Coinníonn ceangal gníomhach MAC fhadseasta na heochrach in `CancelRegistry`. Úsáideann prótacal 3.0 eochair 4 bhait, agus úsáideann prótacal 3.2 eochair 16 bhait a dhíorthaítear uaidh; déantar an fíricheartú ar fad in am tairiseach.

Ní choinníonn ceangal suaimhnithe eintreasa in `CancelRegistry`; ní choinnítear ach eintreas stóráilte ina bhfuil an foinse scriosaidh agus an eochair fhadseasta: nuair a thagann `CancelRequest`, dhíorthaítear arís é agus déantar comparáid bunaithe ar `pid`, `conn_epoch` agus leagan an phrotacail. Seoltar an scriosadh trí `CancelHub` chuig an gcroí leis a bhaineann an ceangal, agus caistear an ráiteas atá ag fanacht; faigheann an ceangal stóráilte `57014` ag an gcéad scanadh eile agus déantar é a dhúnadh.

## Sábháilteacht iompair

- `Disabled`: gan deimhniúchán, freagraíonn `SSLRequest` le `N`, glactar le téacs soiléir.
- `Allow`: glactar le téacs soiléir agus TLS ag an éisteoir céanna ag an am céanna; tacaítear le tosú `0x16` do TLS díreach in PG 17 agus le dí-ualach TLS an chroíleagain.
- `Require`: tugann tosú in ábhar plainge `28000`; tugann `require_tls` na heagraíochta `28000` freisin.

Iompraítear SNI ag an bpáirtí cuirte isteach trédheachta ag an bpointe `serve_conn`. Ní nochtann an éisteach reatha i `pg/net` SNI; úsáideann an t-ionradh táirgthe an eagraíocht bhonn nó ainm ról chomhshuite / `options` chun rúitíocht a chríochnú; in tástálacha, cuirtear SNI isteach go díreach chun ordtogh sa tionscnamh.

## Tástálacha

Úsáideann tástálacha comhtháite ceangail TCP agus TLS fíor ar an gceangal cúlaithe, agus ceadaítear feidhmitheoirí ionsamhlaithe don trí SPI:

- Tosú, spurt paraiméad, `user@org`, `options`, SNI, SCRAM agus `28P01`;
- stopadh ráiteas ilghníomhaigh ar earráid, réimsí iomlána `ErrorResponse`, stádas `'E'` ceisteanna leathnaithe agus aisghabháil `Sync`, `PortalSuspended`;
- `replication=database` ag meascadh SQL agus orduithe athrá ar an gceangal céanna;
- Cúig ama-folaithe, sriantacha eagraíochta agus seanluath nialasach, dúnmhach FATAL;
- na bealaigh ghníomhach agus stóráilte do `CancelRequest`, eochair mhícheart, 3.0 agus 3.2;
- stóráil/aisghabháil `IdleTcpSet`, athbhunú GUC agus ráitis réamhullmhaithe, srialú leathanach an chodlaidh dhomhain;
- ardú TLS, TLS díreach agus `Disabled` ag freagairt le `N`.

Ag rith:

```text
cargo nextest run -p anydb_pg_server
```
