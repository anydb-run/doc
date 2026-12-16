# anydb_pg_repl

Dhálú loighciúil dhéthreoch idir PostgreSQL 19 caighdeánach agus TiKV.

Tionónn an treo amach CDC TiKV i `pgoutput` v1–v4; is féidir le cóip PostgreSQL 19 gan aon athrú `CREATE SUBSCRIPTION` a rith in aghaidh `anydb` go díreach.

Íobhnaíonn an treo isteach príomhaí caighdeánach, coinníonn colúin TOAST neamh-athraithe, agus luaiseann gach scríobh chun cosc a chur ar an gCDC amach scríbhní a chur ar ais go dtí an príomhaí.

## Amach

Maipíonn `LsnTsoCodec` ama-commit TiKV go trí shuíomh PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Cruthaíonn an mhaipíocht oirdiúl iomlán thar na 59 bit íochtaracha den TSO. Ag tosú, diaightaíonn `assert_commit_ts` amaigh atá lasmuigh den fhuinneog.

Ní mhaireann `PrimaryKeepalive.wal_end` thar `(min_unflushed_commit_ts - 1) << 1`; ní aithníonn léana riamh gnothachais nach seachadta fós don chóip.

Achoisíonn `ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, agus `START_REPLICATION ... LOGICAL`. Suiteáiltear `systemid` mar `hash64(pd_cluster_id, keyspace_id)`, gan aon aitheantas PD a nochtadh.

Nasctar na roghanna `streaming`, `two_phase`, agus `messages` ar `START_REPLICATION` leagan as uimh mar atá isteach i `StreamSetup` agus an sruth scaipeála. Éilíonn `streaming` ar `proto_version` ≥ 2; éilíonn `two_phase` ar ≥ 3 agus go raibh `two_phase` cumasaithe ag cruthú an sloc; má ní, fanntar earráid phrótacail.

Scriostaer stád an sloc i `SYS_REPL_SLOT`; méadaíonn eipoc an leasa go monatónach. Is scríbhní comparáidí agus cuí isteach atá ag faghdú, aitheanta, agus scaoileadh ar fad in aghaidh an rón a léitear roimhe, mar sin ní féidir le dhá oibrí an céanna eipoc a bhuann ag an am céanna; faigheann oibrí seasta `LeaseFenced` agus ní oscríobhfaidh sé suíomh aithinithe cheana. Gairíonn gach `StandbyStatusUpdate` `SetGCBarrier` PD le `confirmed_commit_ts - 1` chun barráire GC a shuiteáil, a aithnítear leis an réamhthéarma teagaispeach `anydb_ks{id}_slot_{id}`.

Glasaíonn `SYS_REPL_SNAPSHOT` taifid leibhéal an chlúir de `SNAPSHOT 'export' | 'use' | 'nothing'`, ionas gur féidir leis an oibrí `tablesync` ar aon chúinn an `snapshot_ts` céanna a léamh. Nuair a esportáiltear snapshot, cláraítear pointe sábháilte seirbhís PD freisin chun cosc a chur ar an `COPY` tosaigh a bheith á shgaradh ag GC sula gcríochnaíonn sé.

## Fráma

Iarmhíonn `ResolvedHeap` sruthanna sonraí le heimeachtaí `SYS_META_OBJ` / `SYS_DDL_JOB` ina seicheamh aonair in ord `(commit_ts, start_ts)`.

- Soláirfidh `TRUNCATE` Mhóid A `Truncate ('T')` ag a dháta-uaire sábháilte féin, i dteannta na mbits roghnaigh `CASCADE` agus `RESTART IDENTITY` den abairt, cláraíonn scóipanna sinsearacha éirithe, agus léimníonn an eochair scrionta-anamhainnithe do `old_scope_id`.
- Cuirfidh cineálacha forleabha (`i8..u128`, `vector`) `Type ('Y')` sula n-aitheortar iad ag an gcéad `Relation ('R')`.
- Socróidh `Relation` comhartha eochair phríomha `0x01` amháin; soláthrófar `NOT NULL` agus luachanna réamhshocraithe ag catalog an chóipe.
- Déanfar cuardach ar `OldValue` caillte fuartha ag `commit_ts - 1`; má bhíonn sé in easiarth go fóin, eascraíonn earráid—ní chuirtear nuashonruithe i bhfeidhm mar chur isteach.
- Iolraíonn taifid scata v4 24 bhyte d'`abort_lsn` / `abort_time`.
- Soláirtear trantais líne ar líne; scealann an ceo sábhála idir na línte, agus buafairíonn aon shruth 64 MiB ar a bharr (`ReplConfig::max_buffer_len`).

## Isteach

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

Glacann `SslMode` le `disable`, `allow`, `prefer`, `require`, `verify-ca`, agus `verify-full`.

Rinneann `PgReplSubscriber` go seicheamhach `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, an `COPY` tosaigh, agus `START_REPLICATION ... (origin 'none', proto_version '4')`. Tabhaíonn `applied_lsn` an suíomh sábháilte inbhuanaithe deiridh, is féidir leis an gcaighnéadach é a shábháil agus a chur chuig `resume_from` i ndiaidh athnasc.

Cuirfidh `InboundState` na teachtaireachtaí fháighte i bhfeidhm ar `InboundSink`. Cláraíonn `Origin` an suíomh foinse uachtarach is déanaí agus tógtar; tógtar `Message` gan aon athrú ar an staid; osclaíonn `BeginPrepare` trantais dá-éagsa, agus ceannachas do `InboundSink::prepare` ag `Prepare`. Nuair a bhíonn colún `'u'` á bhfáil, léitear an líne reatha ón TiKV ar dtús agus scríobhtar an luach bunaidh ar ais—ní scríobhtar é mar `NULL` riamh.

Faigheann an ceanglaigh inbhuanaithe `session_replication_role = replica` freisin; brúnn an t-inneach gach trantais le `REPL_INBOUND_SOURCE = 1`, a chruthaíonn, i gcomhtháthú leis an `filter_loop` amach, sraith nialas dhá-ghníomhach.

## Comhartha cúil

Is é `ReplBackend` an aon ghealltanas stórála. Cinneann an ceathrú suímh é le cleanta spás eochrach, caché cataloig, agus cleanta PD; tá `pg/repl` faoi `pg/server` agus braitheann sé ar `pg/spi` amháin.

Cuireann `PgReplService` `ReplHandlerSpi` i bhfeidhm. Coinníonn an taobh freastalaí an nasc, agus meascann sé agus ródálann sé orduithe SQL agus atáirgthe de réir riachtanas `tablesync` i PostgreSQL 19.

## Teorainneacha

- Diúltaigh d’orduithe atáirgthe fhisiciúla (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Diúltaítear do `DELETE` ar tháblaí a bhfuil `REPLICA IDENTITY NOTHING` orthu: ní féidir le `pgoutput` an eochairthupla a sholáthar.
- Déanann `prefer` iarracht ar TLS ar dtús agus ní théann sé i dtuilleamaí gnáththéacs ach amháin nuair a dhiúltaíonn an freastalaí don uasghrádú; déanann `allow` iarracht ar ghnáththéacs ar dtús agus déanann sé athiarracht le TLS nuair a dhiúltaíonn an freastalaí don ghnáththéacs. Ní dhéantar athiarracht i gcás teipeanna fíordheimhnithe.
- Tá an t-inneall scartha ón gcúlchóras; baineann tástáil ó cheann go ceann ar oiriúntóir TiKV le coimeádán PostgreSQL 19 leis an sraith imlonnaithe agus comhtháthaithe.
