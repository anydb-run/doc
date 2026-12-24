# anydbd

'S e `anydbd` an dàimhean-seirbheis airson anydb: nasgairean PostgreSQL air `N` chruith-obair, le crùch-Infra neo-eisimeach a' giùlan catalog CDC, GC is cunntas, agus a' toirt crìoch-admin Prometheus aig an aon àm.

Tha seo air a dhealbhadh airson suidheachaidhean far a bheil feum air seirbheis chòrdail ri PostgreSQL le iomadh eagar-labhairt a ruith air aon mheasgaiche no ann an co-lìon. Tha gach cearcall obrach ceangailte ris an inneal-èisteachd `SO_REUSEPORT` aige fhèin, gun stiùiriche meadhanach; chan eil gach seisean ach a' buntainn ri aon chearcall.

Tha tòisiche cearcall fìor a' dol tro `server::run_topology`: tha `anydb::run_topology` a' togal toparachas ceangail `N + 1` (niùclas Infra + cearcallan obrach), le gach cearcall obrach ceangailte ris an inneal-èisteachd aige fhèin, agus an cearcall obrach ciadach a' còmhdach an taobh riaghlaidh cuideachd.

Nuair a tha feartan iomadh-innle fosgailte aig an aon àm, bidh an aon chrùch-obair, os cionn nasgairean PostgreSQL a ceangal, a' ceangal puirt àbhaisteach airson innleannan eile a-rèir tuairisgeul `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), a h-uile protocal a' roinn an aon lùb-thachartasan `hio`. Tha làimhseachadh prothacal airson innleannan neo-PostgreSQL ga cheangal le na cratean-seirbheis aca fhèin nas fhaide air adhart; tha an cruachadh làithreach a' dèiligeadh ri nasg, àireamh cruith-obair, is sguir dhona.

Bidh feart `pg` a' cur an sàs seirbheis Wire is crìoch-admin; nuair nach eil ach `mariadb`, `oracle`, no `valkey` fosgailte, bidh `serve` a' ceangal port àbhaisteach an innleain fhreagairtich a-mhàin, agus chan eil crìoch-admin ri fhaighinn. Faodar gach feart singilte a chruinneachadh gu neo-eisimeach gun uachdar prothacal neo-cheangailte a tharraing a-steach.

## Riaghladh eagar-labhairt is buidhnean àireamhachaidh

Faodaidh suidheachadh sònraichte `ANYDB_VALKEY_PLANE=sys` a shuidheachadh gus clàr eagar-labhairt a chur an sàs, no `usage` a shuidheachadh gus iarrtasan caitheamh an eagar-labhairt fhèin a chur an sàs. Tha an dà chuid air an suidheachadh gu fa leth, a' cleachdadh spàs-uchd agus dearbhadh on-ghnàthach. Feumaidh `ANYDB_VALKEY_PASSWORD` a bhith ri fhaighinn aig àm tòiseachaidh. Nuair nach eil adhbhar air a shuidheachadh, chan eil an inneal-èisteachd àbhaisteach a' tabhann nan àithnean sin. Cha ghabh `SELECT` adhbhar atharrachadh. Faic [eagrachadh riaghlaidh](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Tha staid chur-dheth eagar-labhairt air a shàbhaladh anns an spàs-uchd siostaim. Nuair a tha clàr PostgreSQL agus clàr siostaim air an sgaradh, bidh cearcallan obrach a' sgrìobhadh dàta-mheata eagar-labhairt a bharrachd, a' cur an sàs a rèir an t-sreath fhèin. Bidh Valkey a' dèanamh ath-ghnàthachadh sruth atharrachaidh an t-siostaim. Às deidh cur-dheth a bhith air a chur, chan eil gach cearcall a' dùnadh ceanglaichean seann ach nuair a gheibh iad tuairmeas. Feumaidh cunntasan riaghlaidh agus cunntasan leughaidh caitheamh a tha air an suidheachadh gu fa leth dearbhadh a tharraing a-mach.

Bidh an t-seòrsach a' cleachdadh fòramat ùr airson teachdairean eagar-labhairt is dàta-bhastaid. Nuair a thathas a' tionndadh dreach, cleachd spàs-uchd falamh, agus ath-thòisich buidhnean àireamhachaidh agus ceadan cunntas. Chan eil a' sheirbheis a' gluasad dàta seann gu fèin-ghnàthach.

Suidhich `ANYDB_POLICY_SOCKET` agus `ANYDB_POLICY_PASSWORD` aig an aon àm, gus leigeil le cearcallan obrach PostgreSQL agus Valkey a leughadh dàta-bhastaid riaghlaidh tro shocaid àiteach. Dèan `anydb_admin::AdminExt::set_policy_password` an toiseach gus cunntas leughadh-a-mhàin a chur an sàs. Mura bheil aon de na caochladairean ann no nach eil luach aige, thèid mearachd a shealltainn. Nuair nach eil an dà chuid air an suidheachadh, cleachd a' bhuidheon turs' àbhaisteach àiteach, agus is e 1 diog an t-uaire-cheangail CPU airson aon iarrtas.

Bidh gach cearcall obrach a' sàbhaladh cuinglaidhean uaire a rèir eagar-labhairt is luchd-cleachdaidh ceangailte. Bidh luchd-cleachdaidh gun cheangal a' leughadh buidheon 1 a-mhàin. Bidh an t-àrd-ùrlar a' cleachdadh àireamh bhuidheon gus a' bhuilg `group` a shuidheachadh; tha cunntasan eagar-labhairt a leughadh a-mhàin. Aig a' chiad leughadh, thathar a' cur nan iarrtasan co-ionann ri chèile; nuair a thig buailleadh sa bhaids, chan fheum an dàta-bhastaid riaghlaidh a bhith an dòchas. Bidh luchd-cleachdaidh gnìomhach a' togail ùrachadh cùil-fhoss airson 2.5 diogan nuair a tha an baids lom, agus feumaidh luach ùr a bhith ri fhaighinn nuair a tha e lom airson 5 diogan. Chan eil luchd-cleachdaidh sgaoilte a' togail cearcallachaidh.

Bidh leughadh bhuidhne a' toirt a-steach cùlaig le bhith a' feadhainn suas ri 2 diog; chan eil an t-uirme a' cunntadh don CPU gnìomhachais. Nuair nach eil poileasaidh dligheach ann, thathar a' dhiùltadh cinneasachadh, agus nì PostgreSQL tilleadh air gnothaichean fosgaidhe. Bidh iarrtasan a tha air tòiseachadh a' leantainn air a' bhuidseat thùsail. Chan eil buidhnean suidhichte a' cur eadar-ghnàthachadh ceadan dàta-bhastaid no caitheamh eachdraidh.

## Leacain gnàthaichte

Tha `ServerApp` a' laadhadh gach leudachadh stèidhichte a tha fosgailte leis an fheart làithreach, agus faodaidh e leacain gnàthaichte a chruachadh oirre. Bidh leacain gun stàth air an stàladh fèin-ghluasach aig toiseach le `with_auto_plugin`, fad 's a tha `with_plugin` a' clàradh an leudachaidh a-mhàin agus a' feitheamh ri `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Eisimpleir leudachaidh gnàthaichte")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Bidh leacain a' cumail `Rc`, `Cell` no stàth eile taobh a-staigh a' chruich a' cleachdadh `with_plugin_factory` no `with_auto_plugin_factory`; tha an dàrrach factoir air a chur air adhart thar cruith, chan eil feum air `Send` airson an eisimpleir leacan fhèin, ath-thogail le gach crùch-obair:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Faic `examples/custom_plugin.rs` airson eisimpleir iomlan.

Faodaidh leudachaidhean stèidhichte nach eil a dhìth a bhith air an gearradh ann an `Cargo.toml`, a' cumail feartan innle a dh'fheumar:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Bidh na feartan `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` a tha fosgailte a' ciallachadh gun tèid iad a-mhàin a chruinneachadh; chan eil leudachaidhean dùinte is an urraidhean aca a' dol a-steach don bhit-iomair.

## Cruinneachadh is ruith

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Tòisich PD agus TiKV an toiseach. Seall seòladh PD tro `--pd-endpoint-li` no faidhle-rèitichte. Bidh a' sheirbheis a' fuasgladh spàs-uchd tro PD agus a' ceangal ri TiKV; nuair a tha spàs-uchd air a chruthachadh a' chiad uair, feumaidh `--auto-create-keyspace` a bhith air a chur an sàs.

Bidh stad an phròiseis a' cleachdadh `SIGTERM` no `SIGINT`: bidh a' bhuaidh a' stad ghabhail ceanglaichean ùra, gheibh ceanglaichean suaitheadh `FATAL 57P01` agus bidh iad a' dùnadh; bidh seiseanan fhathast gnìomhach a' feitheamh suas gu `--shutdown-grace-ms`, an dèidh cuing theid an ticean stadach a thilleadh air ais agus a ghlanadh.

Tha `anydb_conn{state="active"|"idle"}` bho `/metrics` air a ghabhail bho gach `ServerStat`, a' nochdadh àireamhan seiseanan làithreach is ceanglaichean suaitheadh, chan ann àireamhachd caitheamh seunasan.

### Tògail deuchainn

Ann an a' mhargaid-obrach, tha togalaan leasachaidh is deuchainn `anydb_srv` a' cleachdadh optachaidh ìre-aon, a' cumail sgrìobhainnean deuchainn is sgaoileadh neo-chunntach. Tha seo a' lughdachadh clàr sgaoilidh stacad airson togalach a' phròtacail iomlan, a' seachnadh a dhol thairis air raon sgaoilidh foirm chumhada macOS.

Faodaidh `cargo build -p anydb_srv --all-features --bin anydbd` a chleachdadh gus an taobh seirbheis a thogail, an uairs `size -m target/debug/anydbd` a runn gus meud `__eh_frame` fhaicinn.

## Loidhne-òrdugh

- `--config <PATH>`: Bidh e a' leughadh faill-rèiteachaidh `.nt`.
- `--keyspace <NAME>`: Ainm keyspace API v2, àbhaist `anydb`.
- `--keyspace-id <24-BIT>`: Sònrachadh keyspace soilleir.
- `--auto-create-keyspace <true|false>`: Cruthaich tro PD API v2 nuair a tha keyspace a dhìth, fosgailte gu àbhaisteach; `false` soilleir a' còmhdach an àbhaist.
- `--worker-core-cnt <N>`: Àireamh cruith-obair SQL; a-rò 1 crùch-Infra.
- `--pin-cpu-li <0,2,4>`: Liosta ceangail CPU soilleir.
- `--default-org-timeout <MS>`: clàr-ama cruthachaidh `CREATE ORG`, is e `0` a' chuingil àbhaisteach a chiallach gun chuingil.
- `--tls-mode <disabled|allow|require>`: Dòigh tèarainteachd còmhdhail; chan eil `disabled` soilleir ga ath-sgrìobhadh gu `allow` le paidhir dhìreachan.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Dìreach agus euchar fhuar a' bhuaidh.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Seòladairean nasg tèaraint is TLS eadar-dhealaichte; bidh an dà ann an gnìomh aig an aon àm.
- `--admin-listen <ADDR>`: Seòladh crìoch-admin, àbhaist `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port ann am faill-ainm a' phròcaid ionadail.
- `--uds-dir <DIR>`: Earbal a' phròcaid ionadail; nuair a tha stèidhichte, bidh e nasgadh air `.s.PGSQL.<port>` cuideachd.
- `--shutdown-grace-ms <MS>`: Ùine gràis dhùnadh, àbhaist `30000`.
- `--grpc-compression <none|gzip>` is `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: Co-mhiotachd gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: Prìomh-shrù AutoID.
- `--pd-endpoint-li <A,B>`: Seòladairean PD air an sgaradh le comma.

Tha an t-òrdugh-cumhachd stèidhichte: loidhne-àithne > faidhle `.nt` > roghainn àbhaisteach togte.

## Faidhle-rèiteachaidh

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

Tha `autoid.max_entries` is `autoid.max_entry` an dà chuid rim faighinn, agus tha iad co-ionann.

Tha `default_org_timeout` a' toir buaidh air clàr-ama cruthachaidh `CREATE ORG` nuair nach eil ciallachd a' toirt seachad cuingil gu soilleir, chan e cuingil chruaidh ùine ruith.

## Sgrìobhadh caitheamh gu buidhean

Bidh `usage.flush_interval_ms` a' smachd fad eadar sgrìobhadh caitheamh gu TiKV anns a' chùil-fhos, 60 diogan gu àbhaisteach. Bidh lèirmhinnean a' sgrùdadh cuingil CPU a rèir bhuidhean àireamhachaidh ann am beag-fhiosrachadh. Tha an dà sheata-rèitichte neo-ghnàthach.

Bidh dàta-bhastaid gnìomhachais a' cruinneachadh na nan diog CPU threid a rèir àireamhan neart-cunntas; thathar a' cur luchd-cleachdaidh nach urrainn an aithneachadh air an aonar. Tha stòradh air a àireamhachadh a rèir atharrachadh glan àiteach gach pròiseas, le sgrùdadh gach mionaid a bheil an t-atharrachadh air ruighinn 128 MB; thathar a' feitheamh ris an uaire-àirne UTC airson an còrr a chur. Chan eil clàr eagar-labhairt no dàta-bhastaid sònraichte airson lèirmhinn caitheamh a' buntainn ris an t-sreath chosgais. Chan eil staitistig dhearbhadh a tha air an sealltainn a rèir dhàimh riaghlaidh a' sgrìobhadh don dàta-bhastaid chosgais a-rèir.

Bidh an aon cruinniche a' cur nan crìochan eadar eagar-labhairtean ri chèile, a' tòiseachadh a' tomhas uaire nuair a gheibh e a' chiad cheàrr. Chan eil lèirmhinn leanail a' cur eaird air cur. Nuair a tha e sgaoilte, chan eil caitheamh dàta-bhastaid air a sgrìobhadh; bidh gach nòd de gach inneal a' ùrachadh siostar-cur aig uaire-àirne a-mhàin. Nuair a bhios earrannan ri sgrìobhadh a' ruighinn leth còrr, ath-ùrachadh soilleir no stad àbhaisteach, thathar a' feuchd air cur ro-làimh. Bidh ath-ùrachadh aon uair air a roinn ann am blocaichean a rèir spàs-uchd targaid; às deidh fàilligeadh, thathar a' dèanamh ath-ghnàthachadh àireamh buidhean gus atharrachadh.

Bidh seirbheis PostgreSQL aon-chearcall-tachartais a' cruinneachadh crìochan aig gach 10 diog le buille-chridhe agus a' sgrùdadh a bheil e mu thì. Ann an suidheachadh àbhaisteach, dh'fhaodadh crìoch a chaill buille-chridh a dh'fheumas feitheamh timheall 70 diog mus tòisich sgrìobhadh. Bidh seirbheisean iomadh-chearcall a' deighinn an cruinniche nuair a gheibh iad crìoch.

Nuair a tha PostgreSQL iomadh-chearcall a' stad, bidh e a' feitheamh air cearcallan obrach a chrìochnachadh agus crìochan fann a ghlacadh. Bidh Valkey a' feitheamh air cunntasan sgrìobhaidh a chlàradh mus tòisich an inneal-èisteachd gnìomhachais; aig àm stad àbhaisteach, is e 1 diog an t-àirde a bhios e a' feitheamh air an t-sreath a bhith a' falamhachadh. Ma dh'fhaighear an t-uaire, bidh e a' feuchd air an dàta fhaighinn fhathast a chur, agus bidh staid caill-fiosrachaidh air a chumail. Faodaidh falbh neo-chunntach pròiseas a dh'fhaodadh crìochan nach eil air an cur a chall. Bidh fad eadar sgrìobhaidhean a bhith nas giorra a' lughdachadh uinneag chunnart rè obair àbhaisteach, ach bidh e a' meudachadh àireamh sgrìobhaidhean cuideachd.

## Dìreach caitheamh gach dàta-bhastaid

Bidh cùil-fhos dearbhadh a' gairm `server::ledger::publish_database`, a' seachdadh stòras caitheamh spàs-uchd gnìomhachais, ceangal ri dàta-bhastaid chosgais, dearbhadh fosgailteadh dàta-bhastaid air a dhearbhadh tro chlàr, agus `end_hour`. Bidh aon tasg-obrachaidh a' pròiseas gach dàta-bhastaid ann an òrdugh ùine. Chan eil lèirmhinn àbhaisteach a' ceangal ri dàta-bhastaid chosgais.

- Tha `end_hour` na uair chuingil nach eil air a chunntadh san àireamhachd. Bidh cruinneachadh a rèir mhìos nàdarra UTC; is e an aon-dhìon aig 00:00 UTC a' chiad latha a' mhìos a leanas airson cunntasan a' mhìos a dh'fhalbh a dhùnadh.
- Bidh siostar nòd a' leughadh bho ghhlèin TiKV inneal gnìomhachais gu fèin-ghnàthach. Bidh nòdan ann an clàradh, gnìomhach, agus caill-fiosrachaidh uile a' gabhail pàirt ann an dearbhadh. Ma tha an uair chuingil an iarrtais a' dol thairis air ùine dhearbhadh an nòd as slaodaiche, thathar a' dhiùltadh an ùrachadh. Cleachd `TiKvUsageStore::source_progress` gus sgrùdadh a dhèanamh. Tha seòladh fèin-ghnàthach cùil-fhoss agus ath-thasgadh caill-fiosrachaidh fhathast ri ceangal.
- Bidh cunntas àbhaisteach a' cumail luach nialas ged a tha e sgaoilte. Tha caitheamh neo-ghnàthach air a chur air aonaran le àireamh neart-cunntas nialas. Bidh cruinneachadh iomlan a' dàta-bhastaidh agus mion-fhiosrachadh a' tighinn bhon aon leughadh; chan eil e comasach cunntas a dhùbladh. Ma dh'fhailligidh an ùrachadh, dèan atharrachadh air a' bhuidhean a' chiad uair.

Ruth `./app/admin/test.sh --ledger` aig freumh a' stòir. Feumar ìomhaigh-deuchainn Docker, `valkey-server` is `valkey-cli`. Faodaidh `VALKEY_SERVER` a chleachdadh gus slighe a' phrògrama a mhìneachadh. Tòisichidh an sgriobt TiKV is Valkey eanach, nì i dearbhadh air ath-rèith dà-nòd, comas eadar-mhìosan, dhiùltadh giorbhachd is iarrtasan leugh-a-mhàin, agus glanadh an dèidh fàgail. Ma mhìnichear `ANYDB_TEST_PD`, chleachdar cluster-deuchainn taobh a-muigh a-rithist is cumar dàta-deuchainn ann.

## Dearbhaich cruithinn cùlaide Valkey

Ruth `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, seall an urrainn tasgan a' chùl-bharrach a ghlanadh an dèidh ath-thòiseachadh, an urrainn leantainn sa bhad an dèidh don uachdar a bhith air a ruighinn gach turas, agus an urrainn sganadh a stad nuair a tha e in-nis. Sguabaidh dàta raon beag euchd fa euchd; faodar dàta raon mòr a chur ri chèile airson cruithinn. Nì an deuchainn dearbhadh air loidhne-cruithinn an sàs; chan urrainn àireamh nan tasgan a chaidh a phròiseasadh no caitheamh-stòraidh a dhealramh bho àireamh nam murtan slàn a chaidh a sguabadh.

## Buill-ràinig rianachd

- `GET /healthz`: sgrùdadh deiseil, a' tilleadh `ok`.
- `GET /livez`: sgrùdadh beòthachd, a' tilleadh `ok`.
- `GET /metrics`: teacsa Prometheus, a' gabhail a-steach àireamh nan ceanglaichean, dàil TSO, `slow_score` TiKV, dàil CDC, sgrìobhadh cìsean a-mach, tilleadh gu paging/bucket, mìneachadh glasaidhean, ath-dheuchdainnean Region is dàil co-shìnte. Tha àireamh nan ceanglaichean is cunntasan iarrtasan a' tighinn bho chunntairean fìor-ùine nan nòdan-obrach, agus atharraichidh iad sa bhad às dèidh iarrtais.

Tha gach ceangal ris an bh-uill-ràinig rianachd air a làimhseachadh ann am pròiseas fa leth; tha crìoch-ùine ann airson ceann an iarrtais a leughadh, tha uachdar ann airson an àireamh de chonnarraich, agus cha chuir luchd-ceangail slaodach bacadh air `/metrics`, `/healthz` no `/livez`.

## Lìonra is eintinn

Tha an lorgaire a' comasachadh `SO_REUSEPORT` is `TCP_DEFER_ACCEPT`, agus a' suidheachadh keep-alive is `TCP_USER_TIMEOUT` a rèir a' chùis airson ceanglaichean. Chan eil e ach an urra ri rèiteachadh fèin-obrachail sysctl air `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, gun `SO_RCVBUF` a chuingealachadh, gus dùnadh rèiteachadh fèin-obrachail na h-uinneige-gabhail a sheachnadh.
