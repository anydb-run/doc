# anydbd

`anydbd` is the service daemon for anydb: it binds PostgreSQL listeners on `N` worker cores, a separate Infra core handles catalog CDC, GC and billing, and a Prometheus management endpoint is provided at the same time.

Is éard atá i gceist ná seirbhísí comhoibrithe PostgreSQL il-eagraíochta a rith ar aon nód amháin nó laistigh de chontánar. Nascann gach núicléas oibre a aisteachtóra `SO_REUSEPORT` féin, gan scéidealóir láir; baineann gach seisiún le núicléas amháin.

Tosaíonn fíor-chlúster trí `server::run_topology`: cruthaíonn `anydb::run_topology` toipeolú nasc `N + 1` (núicléas Infra + núicléis oibre), nascann gach núicléas oibre a aisteachtóra féin, agus iolraíonn an chéad núicléas oibre an clár bainistíochta freisin.

When multiple engine features are enabled simultaneously, a worker core binds default ports for the remaining engines according to the `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`) in addition to its PostgreSQL listener; all protocols share the same `hio` event loop. Protocol handling for non-PostgreSQL engines will be integrated later by their respective service crates; the current assembly handles listening, worker-core count, and graceful shutdown.

The `pg` feature enables both the Wire service and the management endpoint; when only `mariadb`, `oracle`, or `valkey` is enabled, `serve` binds only the corresponding engine's default port and the management endpoint is unavailable. Each single feature compiles independently without pulling in unrelated protocol stacks.

## Bainistíocht eagraíochtaí agus grúpaí ríomhaireachta

Is féidir le cumasú ar leith `ANYDB_VALKEY_PLANE=sys` a chur chun catalog eagraíochta a oscailt, nó `usage` chun seiceáil úsáide eagraíochta ábhaistigh a oscailt. Cuirtear an dá cheann ar chumasú ar leith, ag baint úsáide as spásanna eochracha neamhspleácha agus creidiúnna. Caithfear `ANYDB_VALKEY_PASSWORD` a chur ar fáil ag an gcumhdáil. Má níl úsáid socraithe, ní chuirtear na horduithe seo ar fáil ag aisteachtóra gnáth. Ní féidir le `SELECT` úsáid a athrú. Féach ar [eangaill bainistíochta](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) chun mionsonraí a fháil.

Sábháiltear stádas díghníomhachtaithe eagraíochta sa spás eochrach córais. Nuair a bhíonn catalog PostgreSQL agus an chatalog córais scartha, liontar núicléis oibre meiteashonraí eagraíochta freisin, agus aisghin siad a n-liointreach de réir a gcód féin. Athúsáidtear sreabhadh athruithe córais ag Valkey. Tar éis díghníomhachtú a chur síos, ní dhúnann núicléis sean-nasctha ach tar éis fógra a fháil. Teastaíonn ceadanna a bhaint ó chuntas bainistíochta ar leith agus ó chuntas léamh úsáide ar leith.

Úsáideann an próitéip formáidta taifeadta nua d'eagraíochtaí agus don bhunachar sonraí. Ag athrú leagan, úsáidtear spás eochrach folamh, agus athchumhdaítear grúpaí ríomhaireachta agus ceadanna cuntas. Ní aistríonn an seirbhís sean-sonraí go huathoibríoch.

Socraigh `ANYDB_POLICY_SOCKET` agus `ANYDB_POLICY_PASSWORD` ag an am céanna chun cead a thabhairt do núicléis oibre PostgreSQL agus Valkey a bhailíonn an bunachar bainistíochta trí shocad áitiúil. Úsáid `anydb_admin::AdminExt::set_policy_password` ar dtúis chun cuntas amharc-díreach ar an seirbhís a bhunú. Gheobhaidh earráid má tá athróg ináiríthe nó folamh. Má tá an dá cheann gan bhrath, úsáidtear an t-ghrúpa áitiúil bhreiséireach, agus is é 1 soicind an teorainn ama CPU do gach ábhar amháin.

Cáiníonn gach núicléas oibre teorainneacha ama de réir eagraíochta agus úsáideoirí nascailte. Grúpa léamh-díreach 1 d'úsáideoirí gan nasc. Socraíonn an platfóm grúpa `group` le huimhir grúpa, agus tá cuntas eagraíochta léamh-díreach. Nascann an chéad léamh ábhair chomhghluaisithe, agus ní gá fanacht leis an mbunachar bainistíochta nuair a bhíonn an cáinín buaillte. Cúisíonn úsáideoir gníomhach athnuachaná cúlchúrsaí tar éis 2.5 soicind a bheith ar an gcáinín, agus caithfear luach nua a fháil tar éis 5 soicind. Ní chosnaíonn úsáideoir folaithe aon phoist.

Cuimsíonn léamh grúpa antriú suas le 2 shoicind, agus ní úsáideann an fanacht CPU gnótha. Meitear rith gan pholasaí bhailí, agus dhísheachmálfonn PostgreSQL an gníomh oscailte. Leanann ábhair tosaithe an bunachar bunaidh. Ní athraíonn socraíocht grúpa ceadanna bunachair ná úsáid eachtraíoch.

## Custom plugins

`ServerApp` loads all built-in extensions enabled by the current features by default, and custom extensions can be layered on top. Stateless plugins are automatically installed at startup by `with_auto_plugin`, whereas `with_plugin` only registers the extension and waits for `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Sampla leathnú custaimithe")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugins that hold in-core state such as `Rc` or `Cell` use `with_plugin_factory` or `with_auto_plugin_factory`; the factory closure is passed across cores, the plugin instances themselves do not require `Send`, and are reconstructed on each worker core:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

See `examples/custom_plugin.rs` for a complete example.

Unneeded built-in extensions can be trimmed in `Cargo.toml` while retaining the required engine features:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Only the extensions you enable from `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, and `hstore` are compiled in; disabled extensions and their dependencies are not included in the binary.

## Build and run

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Tosaigh PD agus TiKV ar dtúis. Sonraigh seoladh PD trí `--pd-endpoint-li` nó comhad socraithe. Réitíonn an tseirbhís spás eochrach trí PD agus nascann sí TiKV; caithfear `--auto-create-keyspace` a chur ar chos ag an gcéad chruthú.

To stop the process, use `SIGTERM` or `SIGINT`: the service stops accepting new connections, idle connections are closed after receiving `FATAL 57P01`, and still-active sessions wait for at most `--shutdown-grace-ms`, after which they are rolled back and reclaimed via an abort token.

The `anydb_conn{state="active"|"idle"}` on `/metrics` is taken from each `ServerStat` and reflects the current number of sessions and parked connections, not statement execution counts.

### Tógáil dífhabhtaithe

Laistigh den spás oibre, cinnítear oibrithe céim-aon don tógáil fhorbartha agus tástála do `anydb_srv`, agus coinnítear ráitis dífhabhtaithe agus leathnú earráide. Ligeann sé seo don tábla leathnaithe staca don tógáil iomlán-chomhshuite laghdú a dhéanamh, ag seachaint trasghabhail raon sleamhnaithe formáid leathnaithe coimpléadaigh macOS.

Is féidir an seirbhéalaí a thógáil le `cargo build -p anydb_srv --all-features --bin anydbd`, ansin `size -m target/debug/anydbd` a rith chun méid `__eh_frame` a fheiceáil.

## Command line

- `--config <PATH>`: reads a `.nt` configuration file.
- `--keyspace <NAME>`: the API v2 keyspace name, default `anydb`.
- `--keyspace-id <24-BIT>`: an explicit keyspace identifier.
- `--auto-create-keyspace <true|false>`: creates the keyspace via PD API v2 if missing; enabled by default, and explicit `false` overrides the default.
- `--worker-core-cnt <N>`: the number of SQL worker cores; there is also 1 Infra core.
- `--pin-cpu-li <0,2,4>`: an explicit CPU pinning list.
- `--default-org-timeout <MS>`: taimpléad tréimhsí cruthaithe do `CREATE ORG`, is é `0` an luach bunaithe a chiallaíonn gan teorainn.
- `--tls-mode <disabled|allow|require>`: the transport security mode; an explicit `disabled` is not rewritten to `allow` by a certificate pair.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: the server certificate and private key.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: plaintext and separate TLS listen addresses; both take effect simultaneously.
- `--admin-listen <ADDR>`: the management endpoint address, default `127.0.0.1:9187`.
- `--pg-port <PORT>`: the port in the local socket filename.
- `--uds-dir <DIR>`: the local socket directory; when set, additionally listens on `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: the shutdown grace period, default `30000`.
- `--grpc-compression <none|gzip>` and `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: comma-separated PD addresses.

Is é an tosaíocht seasta: líne-niomhail > comhad `.nt` > réamhshocruithe ionsuite.

## Comhad cumraíochta

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Tá `autoid.max_entries` agus `autoid.max_entry` in úsáid araon, agus tá siad coibhéiseach.

Níl `default_org_timeout` ach taimpléad tréimhsí cruthaithe nuair nach soláthrófar teorainn sainithe ag `CREATE ORG`; ní teorainn chrua rith-inne é.

## Scriobh úsáide ar bhaisc

Rialaíonn `usage.flush_interval_ms` an t-idirspás cúilchúrsaí chun úsáid a scríobh chuig TiKV, 60 soicind go bunaidh. Déanann seiceáil beo teorainneacha CPU de réir ghrúpa ríomhaireachta. Neamhspleách ar a chéile an dá shocrú.

Suimíonn an bunachar gnótha mionúthaithe CPU na n-úillinní de réir uimhir úsáideoir cobhsaí, agus cuirtear úsáideoirí neamh-aithnithe ar leith. Ríomhtar an stóráil de réir athruithe glana áitiúil gach próisis, agus seiceáiltear gach nóid an bhfuil méadú nó laghdú ag teastáil 128 MB; fanann an fhoirgneamh go dtí slán UTC. Ní bhaineann catalog eagraíochta ná bunachar seiceála úsáide ar leith leis an scip chreasa. Ní scríobhtar staitisticí diagnóiseacha a léirítear de réir ról ar an gclár bainistíochta isteach sa bhunachar creasa arís.

Suimíonn aon aiceoir amháin méadaíochtaí eagraíochtaí éagsúla, agus tosaíonn an t-am tar éis an chéad mhéadaíocht a fháil. Ní chosnaíonn seiceáil leanúnach an cur síos. Ní scríobhtar úsáid bunachair nuair atá folamh, agus ní athnuachnaíonn aon núicléas ar gach innilín ach an cód cur-síos ag slán. Nuair a shroichtear leth toilleach, nuair a dhéantar athnuachaná sainithe, nó nuair a stopaíonn go ginearálta, déantar iarracht luath chun a chur síos. Déantar aon athnuachaná de réir spás eochrach sprioc, agus athúsáidtear uimhir baisc ar fhailiú chun iarracht eile a dhéanamh.

Glacann seirbhís PostgreSQL aonairí-lúibh ábhair mionúthaithe gach 10 soicind leis an gcroíbeart agus seiceálann sé an bhfuil sé iníomhá. Le socrú bunaithe, b'fhéidir go gcaithfeadh mionúthaithe a chaill an croíbeart cur faoi 70 soicind sula n-éireoidh sé a scríobh. Cúisíonn seirbhís ilchroí an t-aiceoir nuair a fhaigheann sé mionúthaithe.

Nuair a stopaíonn PostgreSQL ilchroí, fanann sé le núicléis oibre a chur i gcríoch agus na mionúthaithe atá fágtha a ghlac. Fanann Valkey roimh choinbhriú gnótha le scríobhtha a chur ar an eolaí; ar stop ginearálta, fanann sé suas le soicind amháin chun an tairghe a fhólú. Ar am-sár, déanann sé iarracht fós na sonraí atá faighte a chur síos, agus coinníonn sé stádas míchoinníollaithe. D'fhéadfadh mionúthaithe neamh-churtha a bheith caillte má fheitheoidh an próiseas. Lághdóidh laghdú ar an idirspéis an t-ainbhearta rith-inne, ach méadódh sé líon na scríobhtha.

## Foilsigh úsáid gach bunachair

Glaoch inbhraite cúilchúrsaí `server::ledger::publish_database`, agus cuireann sé stóras úsáide spás eochrach gnótha, nasc ar an mbunachar creasa, deimhniú bunaithe bunachair a bhailíodh ag an gcatalog, agus `end_hour`. Láithreofar gach bunachar ag gníomh a fhoilsímidh de réir na horda ama. Ní nascann seiceáil ghnáth leis an mbunachar creasa.

- Is í `end_hour` an uair chur i láthair a mheas atá lasmuigh den áireamh. Suimíonn de réir mhí nathúrach UTC, agus úsáidtear an chéad lá den mhí eile ag meán oíche chun an mhí roimhe a dhúnadh.
- Léigh cód núicléis ó shnapshót TiKV inneála gnótha go huathoibríoch. Bailíonn núicléis ar an gcóras, gníomhacha agus míchoinníollaithe. Meitear an fhoilsiú má bhíonn an t-am srianta an ábhair níos mó ná am deimhnithe an núicléis is moille. Úsáid `TiKvUsageStore::source_progress` chun a dhífhabhtú. Tá an scéamhú cúilchúrsa uathoibríoch agus ceartú míchoinníollaithe fós le ceangal.
- Coimeádtar luach nialas ar an úsáideoir bunaithe fiú nuair atá sé folamh. Cuirtear úsáid neamh-chomhordaithe mar uimhir úsáideoir nialas ar leith. Tagann suimíocht bunachair iomláin agus mionsonraí ón léamh céanna, agus ní féidir creasáil dhúbailte a dhéanamh. Ar fhailiú an fhoilsithe, déan iarracht ar an mbaisc chéanna ar dtús.

Rith `./app/admin/test.sh --ledger` i bhfearrthús an stórais. Teastaíonn íomhá tástála Docker, `valkey-server` agus `valkey-cli`. Is féidir `VALKEY_SERVER` a úsáid chun bealach an chláir a shonrú. Tosaíonn an script TiKV sealadach agus Valkey, agus déanann sé tástáil ar athsheinm dhá chnó, ar chumhacht thar thrasna mhíonna, ar dhiúltú nuair a bhíonn tuairiscí in easnamh agus ar chuardaigh léite-amháin; glanann sé iad tar éis dó imeacht. Má shonraítear `ANYDB_TEST_PD`, úsáidfar clúster tástála seachtrach arís agus coinneofar na sonraí tástála atá ann.

## Fíorú ar athchúrsáil chúlra Valkey

Rith `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, agus seiceáil an féidir na tascanna carntha a ghlanadh tar éis athshocraithe, an féidir leanúint ar aghaidh láithreach tar éis don teorainn a bheith sáirithe i ngach babhta, agus an féidir an scanadh a stopadh nuair nach bhfuil aon ní le déanamh. Scriostar sonraí ar scála beag eochair ar eochair; is féidir sonraí ar scála mór a chomhtháthú agus a athchúrsáil. Seiceáil an tástáil an scuaine a bheadh le hathchúrsáil: ní féidir líon na dtascanna láimhsithe ná úsáid an stórais a ríomh ón líon uaireanta a scriostar na heagréin iomlána.

## Ceanais bhainistíochta

- `GET /healthz`: seiceáil réidhshocraithe, a thugann `ok` ar ais.
- `GET /livez`: seiceáil maireachtála, a thugann `ok` ar ais.
- `GET /metrics`: téacs Prometheus, lena n-áirítear líon na gceangal, moill TSO, `slow_score` TiKV, moill CDC, scríobh amach táille, cúlú paging/bucket, réiteach ghlac, athiarratais Region agus moill athchóipeála. Tagann líon na gceangal agus líon na n-iarratas ó chuntairí réamhaimseartha na gcroí oibre, agus athraíonn siad láithreach tar éis an cheiste.

Déantar gach ceangal ceannais bhainistíochta a láimhseáil i dtasc neamhspleách; tá srian ama ag baint le léamh ceannairí iarratais, tá uasteorainn le haghaidh comhuaineachta, agus ní chuireann cláintí mall bac ar `/metrics`, `/healthz` nó `/livez`.

## Líonra agus croí

Cuireann an t-éisteachtóir `SO_REUSEPORT` agus `TCP_DEFER_ACCEPT` i bhfeidhm, agus socraíonn sé keep-alive agus `TCP_USER_TIMEOUT` ar bhunbhais saor do na ceangail. Bíonn sé ag brath ar choigeartú uathoibríoch sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` amháin, gan `SO_RCVBUF` a chuingiú, chun coigeartú uathoibríoch fhuinneog a ghlacadh a chosaint ó bheith á mhúchadh.
