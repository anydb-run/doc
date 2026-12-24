# anydbd

`anydbd` ni daemon ya huduma ya anydb: hufunga wasikilizaji wa PostgreSQL kwenye viini `N` vya kazi, huku kiini kipekee cha Infra kikishughulikia CDC ya katalogi, GC na utozaji, na pia hutoa mwisho wa usimamizi wa Prometheus.

Inalenga hali ambazo huduma zinazolingana na PostgreSQL za mashirika mengi zinahitaji kufanywa kwenye mashine moja au ndani ya kontena. Kila kiini cha kazi hushikamana na kipokezi chake cha `SO_REUSEPORT`, bila upangaji wa kati; kila kikao huwa cha kiini kimoja tu.

Uanzishaji wa klabu halisi hutegemea `server::run_topology`: `anydb::run_topology` huunda topolojia ya uunganishaji wa `N + 1` (kiini cha Infra + viini vya kazi), kila kiini cha kazi hushikamana na kipokezi chake, na kiini cha kazi cha kwanza pia husambaza upande wa usimamizi.

Wakati vipengele kadhaa vya injini vinapowashwa kwa pamoja, kiini kilekile cha kazi, mbali na kufunga msikilizaji wa PostgreSQL, pia hufunga bandari chaguomsingi za injini zilizobaki kulingana na maelezo ya `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), na protokoli zote hushiriki mzunguko mmoja wa matukio wa `hio`. Usindikaji wa protokoli wa injini zisizo za PostgreSQL utaunganishwa baadaye na crate zao za huduma; usanidi wa sasa unahusika na kusikiliza, idadi ya viini vya kazi na kuzimwa kwa utaratibu.

Kipengele cha `pg` huwasha huduma ya Wire na mwisho wa usimamizi kwa pamoja; wakati `mariadb`, `oracle` au `valkey` pekee inapowashwa, `serve` hufunga tu bandari chaguomsingi ya injini husika, na mwisho wa usimamizi haupatikani. Kila kipengele kimoja kinaweza kujengwa kivyake bila kuvuta safu za protokoli zisizohusika.

## Usimamizi wa mashirika na vikundi vya ukokotoaji

Uwekaji maalumu unaweza kuweka `ANYDB_VALKEY_PLANE=sys` kufungua orodha ya mashirika, au kuweka `usage` kufungua uchunguzi wa matumizi ya shirika hilo. Viwili hufungwa kando, vikitumia nafasi huru za ufunguo na taarifa za uthibitisho. Wakati wa kuanzisha, `ANYDB_VALKEY_PASSWORD` lazima itolewe. Ikiwa matumizi hayajawekwa, kipokezi cha kawaida hakutoi amri hizi. `SELECT` haiwezi kubadilisha matumizi. Angalia [Kiolesura cha Usimamizi](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) kwa maelezo zaidi.

Hali ya kuzimwa kwa shirika huhifadhiwa katika nafasi ya mfumo ya ufunguo. Wakati orodha ya PostgreSQL na orodha ya mfumo zimegawanywa, nodi za kazi huzitumikia pia metadeta ya mashirika na kurejesha usajili kulingana na maendeleo yao. Valkey hutumia upya mtiririko wa mabadiliko ya mfumo. Baada ya kuthibitisha kuzima, kila nodi huzima muunganisho wa zamani tu baada ya kupokea taarifa. Akaunti za usimamizi na akaunti za kusoma matumizi zilizowekwa kando zinahitaji kuondolewa mamlaka zao kwa tofauti.

Kielelezo hutumia muundo mpya wa rekodi za mashirika na hifadhidata. Wakati wa kubadilisha toleo, tumia nafasi tupu ya ufunguo, kuanzisha upya vikundi vya ukokotoaji na mamlaka za akaunti. Huduma haihamishi data ya zamani kiotomatiki.

Weka `ANYDB_POLICY_SOCKET` na `ANYDB_POLICY_PASSWORD` kwa wakati mmoja, ili viini vya kazi vya PostgreSQL na Valkey viweze kusoma maktaba ya usimamizi kupitia soketi ya ndani. Kwanza tumia `anydb_admin::AdminExt::set_policy_password` kufungua akaunti ya huduma ya kusoma tu. Ikiwa kigezo kimoja hakipo au ni tupu, hitilafu itatokea. Ikiwa vyote viwili havijawekwa, kundi la kawaida la ndani litatumika, na kikomo cha muda wa CPU kwa ombi kimoja ni sekunde 1.

Kila kiini cha kazi huchuja kikomo cha muda kulingana na shirika na mtumiaji aliyoshikamana. Watumiaji wasioshikamana hupata kundi la kusoma tu namba 1. Jukwaa husanidi hashi ya `group` kwa namba za kikundi; akaunti za mashirika huwa za kusoma tu. Somo la kwanza hulinganisha maombi yanayofika kwa wakati mmoja; iwapo data ipo kwenye kasha, hakuna haja ya kusubiri maktaba ya usimamizi. Watumiaji walioko hufanya sasisho la nyuma baada ya kasha kufikia sekunde 2.5, na baada ya sekunde 5 lazima wapatie thamani mpya. Watumiaji wasiokuwa na shughuli hawazindui upimaji mara kwa mara.

Soma la kikundi hujumuisha kusubiri foleni kwa zaidi ya sekunde 2; muda huo hauhesabiwi katika CPU ya biashara. Ikiwa sera halali haiipo, utekelezaji hukataliwa; PostgreSQL hurejesha shughuli zilizofunguliwa. Maombi yaliyotangulia kuanza yanaendelea kutumia bajeti ya awali. Kusanidi kikundi hakubadili mamlaka za maktaba wala matumizi ya zamani.

## Program-jalizi maalum

`ServerApp` chaguomsingi hupakia viendosheji vyote vya ndani vilivyowashwa na vipengele vya sasa, na inaweza kuongeza viendosheji maalum. Program-jalizi zisizo na hali hufungwa kiotomatiki wakati wa kuanzisha kwa `with_auto_plugin`, ilhali `with_plugin` husajili tu kiendosheji na kusubiri `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Mfano wa kiendosheji maalum")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Program-jalizi zenye hali ya ndani ya kiini, kama vile `Rc` na `Cell`, hutumia `with_plugin_factory` au `with_auto_plugin_factory`; kloza ya kiwanda hupitishwa kati ya viini, mfano wa program-jalizi wenyewe hauhitaji `Send`, na huundwa upya na kila kiini cha kazi:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Mfano kamili upo kwenye `examples/custom_plugin.rs`.

Viendosheji vya ndani visivyohitajika vinaweza kuondolewa kwenye `Cargo.toml`, huku vipengele vya injini vinavyohitajika vikidumishwa:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Kati ya `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` na `hstore`, ni vile tu vilivyowashwa hujumuishwa kwenye ujenzi; viendosheji visivyowashwa pamoja na utegemezi wake havitawekwa kwenye faili ya binary.

## Kujenga na kuendesha

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Kwanza uanzishe PD na TiKV. Eleza anwani ya PD kwa kutumia `--pd-endpoint-li` au faili ya usanidi. Huduma hutumia PD kutafsiri nafasi ya ufunguo na kuunganisha na TiKV; wakati wa kuunda nafasi ya ufunguo kwa mara ya kwanza, `--auto-create-keyspace` lazima iwekwe.

Kusimamisha mchakato, tumia `SIGTERM` au `SIGINT`: huduma huacha kupokea miunganisho mipya, na miunganisho isiyo na shughuli hufungwa baada ya kupokea `FATAL 57P01`; vikao bado vilivyo hai husubiri kwa muda usiozidi `--shutdown-grace-ms`, kisha muda unapopita hufanywa rollback na rasilimali zake kurejeshwa kwa kutumia tokeni ya kusitisha.

Kipimo `anydb_conn{state="active"|"idle"}` cha `/metrics` hupatikana kutoka kwa kila `ServerStat`, na kinaonyesha idadi ya vikao vya sasa na miunganisho iliyosimamishwa, si idadi ya utekelezaji wa sentensi.

### Ujenzi wa uchunguzi

Ndani ya eneo la kazi, ujenzi wa maendeleo na majaribio wa `anydb_srv` hufungua uboreshaji wa kiwango cha kwanza, huku ukidumisha uthibitisho wa uchunguzi na ufunguzi wa hitilafu. Hii hupunguza jedwali la ufunguzi wa steaki katika ujenzi wa itifaki nzima, na kuepuka kuzidi kikomo cha ofseti cha muundo wa ufunguzi uliopakwa wa macOS.

Unaweza kutumia `cargo build -p anydb_srv --all-features --bin anydbd` kujenga seva, kisha utekeleze `size -m target/debug/anydbd` kuangalia ukubwa wa `__eh_frame`.

## Mstari wa amri

- `--config <PATH>`: Husoma faili ya usanidi ya `.nt`.
- `--keyspace <NAME>`: Jina la keyspace la API v2; chaguomsingi ni `anydb`.
- `--keyspace-id <24-BIT>`: Kitambulishi cha keyspace kilichobainishwa waziwazi.
- `--auto-create-keyspace <true|false>`: Keyspace inapokosekana, huundwa kupitia PD API v2; imewashwa chaguomsingi, na `false` iliyobainishwa waziwazi hubatilisha thamani ya chaguomsingi.
- `--worker-core-cnt <N>`: Idadi ya viini vya kazi vya SQL; kuna kiini 1 cha ziada cha Infra.
- `--pin-cpu-li <0,2,4>`: Orodha ya miunganisho ya CPU iliyobainishwa waziwazi.
- `--default-org-timeout <MS>`: Kiolezo cha kipindi cha uundaji cha `CREATE ORG`; thamani ya kawaida `0` ina maana hakuna kikomo.
- `--tls-mode <disabled|allow|require>`: Hali ya usalama wa usafirishaji; `disabled` iliyobainishwa waziwazi haitabadilishwa kuwa `allow` na jozi ya cheti.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Cheti na ufunguo binafsi wa seva.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Anwani za kusikiliza kwa maandishi wazi na kwa TLS tofauti; zote mbili hutumika kwa wakati mmoja.
- `--admin-listen <ADDR>`: Anwani ya mwisho wa usimamizi; chaguomsingi ni `127.0.0.1:9187`.
- `--pg-port <PORT>`: Bandari katika jina la faili la soketi ya ndani.
- `--uds-dir <DIR>`: Saraka ya soketi za ndani; ikibainishwa, pia husikiliza `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Muda wa msamaha wa kuzima; chaguomsingi ni `30000`.
- `--grpc-compression <none|gzip>` pamoja na `--grpc-gzip-level`, `--grpc-compress-min-byte` na `--grpc-max-decode-byte`: Ubanaji wa gRPC wa TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` na `--autoid-ttl-ms`: Kache ya AutoID.
- `--pd-endpoint-li <A,B>`: Anwani za PD zilizotenganishwa kwa koma.

Kipaumbele kimeimbizwa kuwa: mstari wa amri > faili `.nt` > chaguo-msingi cha ndani.

## Faili ya Usanidi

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

`autoid.max_entries` na `autoid.max_entry` zote zinapatikana, na zina maana sawa.

`default_org_timeout` huathiri tu kiolezo cha kipindi cha uundaji cha `CREATE ORG` wakati kikomo hakijatolewa wazi; si kikomo kali cha wakati wa uendeshaji.

## Uandikishaji wa jumla wa matumizi

`usage.flush_interval_ms` hudhibiti muda kati wa uandikishaji wa matumizi kwenye TiKV na seva ya nyuma; thamani ya kawaida ni sekunde 60. Uchunguzi huhakikisha kikomo cha muda wa CPU kwa wakati halisi kulingana na kikundi cha ukokotoaji. Vigezo hivi viwili ni huru.

Hifadhidata ya biashara hujumlisha nanosekundo za CPU za nyuzi kulingana na namba thabiti ya mtumiaji; watumiaji wasioweza kutambulika huwekwa katika safu tofauti. Uhifadhi huhesabiwa kulingana na mabadiliko halisi ya ndani ya kila mchakato; kila dakika huhakikiwa kama ongezeko au upungufu umefikia MB 128, na salio linasubiri hadi saa nzima ya UTC ili kuwasilishwa. Orodha ya mashirika na hifadhidata maalumu za uchunguzi wa matumizi hazihusishwi na foleni ya utoaji wa bili. Takwimu za utambuzi zinazoonyeshwa upande wa usimamizi kulingana na majukumu haziondolewi tena kwenye hifadhidata ya utoaji wa bili.

Kolektari moja hulinganisha ongezeko la mashirika mbalimbali na kuanza kupima muda baada ya kupokea rekodi ya kwanza. Uchunguzi endelevu haucheleweshi uwasilishaji. Ikiwa hakuna shughuli, matumizi ya hifadhidata hayandikishwi; kila nodi ya injini kila moja haisasisha maendeleo ya utoaji tu wakati wa saa nzima. Iwapo vipande vya kusubiri vimefikia nusu ya uwezo, sasisho wazi, au uzimaji wa kawaida, jaribio la utoaji mapema hufanywa. Sasisho moja hugawanywa vipande kulingana na nafasi ya ufunguo inayolengwa; iwapo linashindwa, namba ya kundi hutumika upya kwa kujaribu tena.

Huduma ya PostgreSQL yenye mzunguko mmoja wa matukio hokusanya ongezeko kila sekunde 10 pamoja na kipigo cha moyo na kuhakikisha kama muda umepita. Chini ya usanidi wa kawaida, ongezeko lililopita kipigo cha moyo karibu linaweza kulindwa sekunde 70 hadi kuanza kuandikishwa. Huduma zenye viini vingi huamsha kolektari mara tu zinapopokea ongezeko.

Wakati wa kuzima PostgreSQL yenye viini vingi, huduma husubiri viini vya kazi vikamilishe kazi na kupokea ongezeko lililobaki. Valkey husubiri sehemu ya uandikishaji isajiliwe kabla ya kuanza kuisikiliza biashara; wakati wa kuzima kwa kawaida, husubiri kwa zaidi ya sekunde 1 ili kutupisha foleni. Iwapo muda utapita, bado itajaribu kuwasilisha data iliyopokelewa na kudumisha hali ya ripoti iliyokosa. Kutoka kwa mchakato kwa sababu ya hitilafu kunaweza kupoteza ongezeko lisilotolewa. Kupunguza muda kati kunaweza kupunguza dirisha la hatari wakati wa uendeshaji wa kawaida, lakini pia huongeza idadi ya uandikishaji.

## Uchapishaji wa matumizi ya kila hifadhidata

Seva ya nyuma yenye kuaminika huita `server::ledger::publish_database`, ikiingiza hifadhidata ya matumizi ya nafasi ya ufunguo ya biashara, muunganisho wa hifadhidata ya utoaji wa bili, risasi ya ufunguzi wa hifadhidata iliyothibitishwa na orodha, pamoja na `end_hour`. Kila hifadhidata hudhumishiwa na kazi moja ya uchapishaji kwa mpangilio wa wakati. Uchunguzi wa kawaida hauunganishwi na hifadhidata ya utoaji wa bili.

- `end_hour` ni saa ya mwisho isiyohesabiwa katika takwimu. Matumizi huhesabiwa kwa mwezi kamili wa UTC; saa sifuri ya siku ya kwanza ya mwezi unaofuata hutumiwa kufunga hesabu ya mwezi uliopita.
- Maendeleo ya nodi hurekodiwa kiotomatiki kutoka kwenye picha ya TiKV ya injini ya biashara. Nodi zilizo katika hatua ya usajili, zilizoamilishwa na zilizokosa ripoti zote hushiriki katika ukaguzi. Iwapo muda wa mwisho wa ombi unazidi muda wa uthibitisho wa nodi polepole zaidi, uchapishaji hukataliwa. Tumia `TiKvUsageStore::source_progress` kufanya uchunguzi. Mpangilio wa nyuma na ukarabati wa ripoti zilizokosa bado yataunganishwa.
- Hata watumiaji wasiokuwa na shughuli hudumisha thamani ya sifuri. Matumizi yasiyohusishwa na mtumiaji yoyote huwekwa katika safu ya namba ya mtumiaji sifuri. Ujumlishaji wa hifadhidata nzima na maelezo ya kina hutokana na somo moja; kuhesabu mara mbili hakuruhusiwi. Iwapo uchapishaji unashindwa, jaribu tena kundi hilo kwanza.

Katika direktori kuu ya ghala, zindua `./app/admin/test.sh --ledger`. Inahitaji taswira ya majaribio ya Docker, `valkey-server` na `valkey-cli`. Unaweza kutumia `VALKEY_SERVER` kubainisha njia ya programu. Skripti huanzisha TiKV na Valkey za muda, kuthibitisha upya wa nodi mbili, uwezo wa kuvuka mwezi, kukataliwa kwa ripoti zisizopatikana na maombi ya usomaji tu, kisha huaondoa kila kitu baada ya kumalizika. Ukichagua `ANYDB_TEST_PD`, itatumia tena kundi la nje la majaribio na kuhifadhi data ya majaribio iliyomo humo.

## Kuthibitisha uondoaji wa nyuma wa Valkey

Zindua `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, kisha angalia kama kazi zilizosongamana zinaweza kufumanywa baada ya kuanzishwa upya, kama mzunguo unaweza kuendelea mara moja baada ya kufikia kikomo, na kama uchunguzi unaweza kusimama wakati wa utulivu. Data ya kiwango kidogo hufutwa kila ufunguo kwa ufunguo, huku data ya kiwango kikubwa ikaweza kuunganishwa na kuondolewa. Jaribio linahakiki safu ya kazi zinazotarajiwa kuondolewa; idadi ya kazi zilizoshughulikiwa au matumizi ya hifadhi haiwezi kukadiriwa kutokana na idadi ya mara ambazo sehemu nzima hufutwa.

## Sehemu ya Usimamizi

- `GET /healthz`: ukaguzi wa uko tayari, hurudisha `ok`.
- `GET /livez`: ukaguzi wa uhai, hurudisha `ok`.
- `GET /metrics`: maandishi ya Prometheus, yakiwa na idadi ya viungo, ucheleweshaji wa TSO, `slow_score` ya TiKV, ucheleweshaji wa CDC, uandikishaji wa malipo, kurudi nyuma kwa paging/bucket, utatuzi wa funguo, jaribio upya la Region na ucheleweshaji wa nakala. Idadi ya viungo na idadi ya maombi hutokana na vikadirio vya wakati halisi vya viini vya kazi, na hubadilika mara moja baada ya uchunguzi.

Kila muunganisho wa sehemu ya usimamizi hushughulikiwa katika kazi tofauti; kichwa cha maombi ya kusoma kina muda wa kutarajiwa, na idadi ya maombi yanayofanywa kwa wakati mmoja ina kikomo. Wateja wa polepole hawazuii `/metrics`, `/healthz` au `/livez`.

## Mtandao na Kernel

Kikisikilizi hiiwezesha `SO_REUSEPORT` na `TCP_DEFER_ACCEPT`, na huweka keep-alive pamoja na `TCP_USER_TIMEOUT` ya juhudi za juu zaidi kwa viungo. Inategemea tu urekebishaji wa kiotomatiki wa sysctl wa `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, haikwami `SO_RCVBUF`, na hivyo kuepuka kuzima urekebishaji wa kiotomatiki wa dirisha la kupokea.
