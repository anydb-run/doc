# anydbd

Ang `anydbd` ay ang service daemon ng anydb: sa `N` na worker core, ibinabound nito ang PostgreSQL listener; ang isang hiwalay na Infra core naman ang humahawak ng catalog CDC, GC, at billing, at sabay nito ay nag-o-offer ng Prometheus management endpoint.

Para ito sa mga sitwasyong kailangang magpatakbo ng maraming serbisyong tugma sa PostgreSQL para sa iba't ibang organisasyon sa iisang makina o container. Bawat work core ay naka-bind sa sarili nitong `SO_REUSEPORT` listener, walang sentral na tagapag-schedule; bawat session ay kabilang lamang sa iisang core.

Ang aktwal na pag-start ng cluster ay dadaan sa `server::run_topology`: itatatag ng `anydb::run_topology` ang `N + 1` binding topology (Infra core + mga work core). Bawat work core ay naka-bind sa sarili nitong listener, at ang unang work core ay sabay ding hahawak sa management endpoint.

Kapag sabay-sabay na in-enable ang maraming engine feature, bukod sa pag-bind ng PostgreSQL listener, magbabound din ang parehong worker core ng default port para sa iba pang engine ayon sa `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Lahat ng protocol ay magbabahagi ng iisang `hio` event loop. Ang protocol handling para sa mga non-PostgreSQL engine ay isasaksak sa susunod ng kani-kanilang service crate; sa kasalukuyang assembly, ang responsibilidad ay nasa listening, bilang ng worker core, at graceful shutdown.

Ang `pg` feature ay sabay na nag-e-enable ng Wire service at management endpoint; kapag `mariadb`, `oracle`, o `valkey` lang ang in-enable, i-bi-bind lang ng `serve` ang default port ng kaukulang engine at hindi magiging available ang management endpoint. Bawat single feature ay maaaring mag-compile nang hiwalay nang hindi kumukuha ng mga hindi kaugnay na protocol stack.

## Pamamahala ng Organisasyon at mga Compute Group

Sa isang dedikadong deployment, maaaring itakda ang `ANYDB_VALKEY_PLANE=sys` para buksan ang organisasyon directory, o itakda sa `usage` para buksan ang pagtatanong sa paggamit ng sariling organisasyon. Magkaibang deployment ang dalawa at gumagamit ng magkaibang key space at credentials. Kailangang magbigay ng `ANYDB_VALKEY_PASSWORD` sa pag-startup. Kapag hindi itinakda ang anumang gamit, ang ordinaryong listener ay hindi magbibigay ng mga command na ito. Hindi maaaring palitan ng `SELECT` ang gamit. Tingnan ang [Management Interface](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) para sa mga detalye.

Ang status ng pag-disable ng organisasyon ay naka-store sa system key space. Kapag magkaiba ang PostgreSQL directory at system directory, ang mga work node ay mag-a-subscribe pa rin sa organisasyon metadata at ibabalik ang subscription ayon sa kani-kanilang progreso. Ginagamit muli ng Valkey ang system change stream. Pagkatapos maisumite ang pag-disable, isasara ng bawat node ang lumang koneksyon kapag nakatanggap ng abiso. Kailangang tanggalin nang hiwalay ang mga pribilehiyo ng management account at read account para sa paggamit na naka-deploy nang hiwalay.

Gumagamit ang prototype ng bagong format para sa mga talaan ng organisasyon at database. Sa pagpapalit ng bersyon, gagamitin ang walang-lamang key space at muling i-initialize ang mga compute group at mga pahintulot ng account. Hindi awtomatikong ililipat ng serbisyo ang lumang data.

Itakda nang sabay ang `ANYDB_POLICY_SOCKET` at `ANYDB_POLICY_PASSWORD` para mabasa ng mga work core ng PostgreSQL at Valkey ang management library gamit ang local socket. Una, gamitin ang `anydb_admin::AdminExt::set_policy_password` para i-activate ang read-only service account. Magkakaroon ng error kung kulang o walang laman ang alinmang variable. Kapag parehong hindi itinakda, gagamitin ang lokal na default group, at ang CPU time limit para sa bawat request ay 1 segundo.

Bawat work core ay nag-cache ng time limits ayon sa organisasyon at mga naka-bind na user. Ang mga user na hindi naka-bind ay papasok sa read-only group 1. Ginagamit ng platform ang numeric group number para i-configure ang `group` hash, at read-only ang mga organisasyon account. Sa unang pagbasa, pinagsasama ang mga concurrent request; kapag cache hit, hindi na kailangang maghintay sa management library. Ang mga active user ay mag-trigger ng background refresh pagkatapos maaging 2.5 segundo ang cache, at kailangang kumuha ng bagong value pagkatapos ng 5 segundo. Hindi mag-trigger ng polling ang mga idle user.

Kasama sa pagbasa ng group ang paghihintay sa queue na hanggang 2 segundo; hindi binibigyan ng business CPU ang oras ng paghihintay. Kung walang valid na policy, tatanggihan ang execution at iro-rollback ng PostgreSQL ang bukas na transaction. Ang mga nagsimula nang request ay mananatili sa orihinal na budget. Ang pag-configure ng group ay hindi magpapalit sa mga pahintulot ng library o sa nakaraang paggamit.

## Mga custom na plugin

Sa default, i-lo-load ng `ServerApp` ang lahat ng built-in extension na in-enable ng kasalukuyang feature, at maaari ring magdagdag ng custom extension rito. Ang stateless plugin ay awtomatikong i-install ng `with_auto_plugin` sa startup; ang `with_plugin` naman ay magrerehistro lang ng extension at maghihintay sa `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Halimbawa ng custom na extension")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Para sa mga plugin na may estado sa loob ng core tulad ng `Rc` o `Cell`, gamitin ang `with_plugin_factory` o `with_auto_plugin_factory`. Ang factory closure ay ipinapasa sa pagitan ng mga core, at hindi kailangang maging `Send` ang mismong plugin instance dahil muling bubuuin ito ng bawat worker core:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Tingnan ang `examples/custom_plugin.rs` para sa kumpletong halimbawa.

Ang mga hindi kailangang built-in extension ay maaaring alisin sa `Cargo.toml`, habang pinapanatili ang mga kinakailangang engine feature:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Anong mga feature mula sa `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, at `hstore` na in-enable, iyon lamang ang maaaring ma-compile; ang mga hindi in-enable na extension at ang mga dependency nito ay hindi maisasama sa binary.

## Pag-build at pagpapatakbo

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Una, i-start ang PD at TiKV. Tukuyin ang address ng PD gamit ang `--pd-endpoint-li` o sa configuration file. Ko-parse ng serbisyo ang key space sa pamamagitan ng PD at kokonekta sa TiKV. Sa unang paglikha ng key space, kailangang i-enable ang `--auto-create-keyspace`.

Para patahimik ang proseso, gamitin ang `SIGTERM` o `SIGINT`: hihinto ang serbisyo sa pagtanggap ng mga bagong koneksyon, at ang mga idle na koneksyon ay makakatanggap ng `FATAL 57P01` bago isara; ang mga aktibong session ay maghihintay nang hanggang `--shutdown-grace-ms`, at pagkatapos ng timeout ay i-roll back at ire-recycle gamit ang cancellation token.

Ang `anydb_conn{state="active"|"idle"}` sa `/metrics` ay kinukuha mula sa bawat `ServerStat` at ipinapakita ang kasalukuyang bilang ng session at mga nakapark na koneksyon, hindi ang bilang ng mga naisagawang statement.

### Debug Build

Sa loob ng workspace, ang development at test build ng `anydb_srv` ay may naka-enable na first-level optimization na pinapanatili ang mga debug assertion at exception unwinding. Sa ganito, mababawasan ang stack unwind table ng full-protocol build at maiwasan ang pagsusulpot sa offset range ng macOS compact unwind format.

Maaaring i-build ang server gamit ang `cargo build -p anydb_srv --all-features --bin anydbd`, at pagkatapos ay patakbuhin ang `size -m target/debug/anydbd` para tingnan ang laki ng `__eh_frame`.

## Mga command-line option

- `--config <PATH>`: Basahin ang `.nt` configuration file.
- `--keyspace <NAME>`: Pangalan ng keyspace para sa API v2; default ay `anydb`.
- `--keyspace-id <24-BIT>`: Tahasang keyspace identifier.
- `--auto-create-keyspace <true|false>`: Kung wala ang keyspace, gagawin ito gamit ang PD API v2; naka-on sa default; kung tahasang itakda sa `false`, papalitan nito ang default.
- `--worker-core-cnt <N>`: Bilang ng SQL worker core; mayroon ding 1 na Infra core.
- `--pin-cpu-li <0,2,4>`: Tahasang listahan ng CPU binding.
- `--default-org-timeout <MS>`: template para sa creation period ng `CREATE ORG`; ang default na `0` ay nangangahulugang walang limitasyon.
- `--tls-mode <disabled|allow|require>`: Transport security mode; kung tahasang itakda sa `disabled`, hindi ito babaguhin ng certificate pair tungo sa `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Server certificate at private key.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Plain-text at hiwalay na TLS listen address; parehong epektibo kung parehong itinakda.
- `--admin-listen <ADDR>`: Address ng management endpoint; default ay `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port sa pangalan ng local socket file.
- `--uds-dir <DIR>`: Directory para sa local socket; kapag itinakda, magli-listen din sa `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Grace period para sa shutdown; default ay `30000`.
- `--grpc-compression <none|gzip>` at `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: Mga address ng PD na pinaghihiwalay ng kuwit.

Ang priyoridad ay nakasulat: command line > `.nt` file > built-in na default.

## Configuration file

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

Parehong magagamit ang `autoid.max_entries` at `autoid.max_entry`, at magkatumbas ang dalawa.

Ang `default_org_timeout` ay nakakaapekto lamang sa creation-period template kapag hindi hayagang binigyan ng limitasyon ang `CREATE ORG`; hindi ito ang hard limit sa panahon ng runtime.

## Batch Usage Write

Kinokontrol ng `usage.flush_interval_ms` ang pagitan ng pagsulat ng paggamit sa TiKV sa background, na may default na 60 segundo. Sinusuri ng mga query ang CPU time limit ayon sa compute group sa real time. Magkahiwalay ang dalawang itong configuration.

Pinagsasama-sama ng business library ang CPU nanoseconds ng mga thread ayon sa stable na user number; ang mga user na hindi makilala ay inilalagay sa hiwalay na entry. Kinakalkula ang storage batay sa lokal na net change ng bawat proseso; sinusuri kada minuto kung umabot na sa 128 MB ang pagtaas o pagbaba, at ipinagpapaliban ang natitirang bahagi hanggang sa oras na mag-UTC hour para masumite. Hindi nakakonekta sa billing queue ang organisasyon directory at ang dedicated library para sa pagtatanong ng paggamit. Ang mga diagnostic statistic na ipinapakita ng management endpoint ayon sa role ay hindi na isinusulat sa billing library.

Pinagsasama-sama ng iisang collector ang mga increment mula sa iba't ibang organisasyon at nagsisimulang mag-timer pagkatapos matanggap ang unang entry. Hindi ipagpapaliban ng mga tuloy-tuloy na query ang submission. Kapag idle, hindi nagsusulat ng database usage; ang bawat node ng bawat engine ay nag-a-update ng submission progress tuwing oras na. Kapag umabot sa kalahati ng kapasidad ang mga entry na hihintayin ang pagsulat, kapag may explicit flush, o kapag normal na shutdown, susubukang masumite nang maaga. Ang bawat flush ay hinahati ayon sa target key space; kung mabigo, muli itong susubukan gamit ang parehong batch number.

Ang isang PostgreSQL service na may single event loop ay kumukuha ng mga increment at sinusuri kung expired na kada 10 segundo kasabay ng heartbeat. Sa default na configuration, ang isang increment na kalalampasan lamang ng heartbeat ay maaaring maghintay ng humigit-kumulang 70 segundo bago magsimulang maisulat. Sa isang multi-core service, ginigising ang collector kapag nakatanggap ng increment.

Kapag pinapatay ang multi-core PostgreSQL, hihintayin nito na makumpleto ng mga work core ang gawain at matanggap ang natitirang mga increment. Hihintayin naman ng Valkey na mag-register ang write side bago magsimula ang business listener; sa normal na shutdown, maghihintay ito nang hanggang 1 segundo para maubos ang queue. Kung mag-timeout, susubukan pa ring isumite ang mga natanggap na data at pananatilihin ang missing-report status. Ang abnormal na pag-exit ng proseso ay maaaring mawalan ng mga hindi pa naisusumiteng increment. Ang pag-ikli ng interval ay makakabawas ng risk window sa ilalim ng normal na operasyon ngunit magpapataas din ng bilang ng mga pagsulat.

## Pag-publish ng Usage para sa Bawat Database

Ang isang trusted background process ay tumatawag sa `server::ledger::publish_database` na may kasamang usage storage para sa business key space, koneksyon sa billing library, resibo ng pagbubukas ng database na napatunayan na ng directory, at `end_hour`. Ang bawat database ay pinoproseso ng iisang publishing task ayon sa pagkakasunod-sunod ng oras. Hindi kumokonekta ang ordinaryong query sa billing library.

- Ang `end_hour` ay ang cutoff hour na hindi kasama sa statistics. Kinakalkula batay sa natural na buwan ng UTC; ang alas-00:00 ng unang araw ng susunod na buwan ay ginagamit para sa closing ng nakaraang buwan.
- Awtomatikong binabasa ang node progress mula sa TiKV snapshot ng business engine. Ang mga naka-register, aktibo, at missing-report na node ay lahat kasama sa reconciliation. Kung ang deadline ng request ay lampas na sa confirmation time ng pinakamabagal na node, tatanggihan ang pag-publish. Gamitin ang `TiKvUsageStore::source_progress` para mag-troubleshoot. Hindi pa nakakonekta ang automated background scheduling at missing-report remediation.
- Kahit idle, pinapanatili ng mga default user ang zero value. Ang hindi naitalang paggamit ay inilalagay sa hiwalay na entry bilang user number zero. Ang summary ng buong library at mga detail ay nagmumula sa iisang pagbasa; hindi maaaring mag-double billing. Kapag nabigo ang pag-publish, susubukan muna ang parehong batch.

Sa root directory ng repository, patakbuhin ang `./app/admin/test.sh --ledger`. Kinakailangan ang Docker test image, `valkey-server`, at `valkey-cli`. Maaaring tukuyin ang path ng programa gamit ang `VALKEY_SERVER`. Maglulunsad ang script ng pansamantalang TiKV at Valkey para i-verify ang dual-node replay, inter-month capacity, pagtanggi sa kulang na report, at read-only query; lilinisin nito ang lahat pagkatapos ng pag-exit. Kung itinakda ang `ANYDB_TEST_PD`, gagamitin muli ang panlabas na test cluster at pananatilihin ang test data nito.

## I-verify ang background reclaim ng Valkey

Patakbuhin ang `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, suriin kung maaaring maubos ang mga naipong task pagkatapos ng restart, kung agad na makapagpapatuloy ang bawat round matapos maabot ang limitasyon, at kung hihinto sa pag-scan kapag idle. Ang maliliit na data set ay buburahin nang isa-isa ang bawat key; ang malalaking data set ay maaaring pagsamahin para sa reclaim. I-verify sa test ang queue ng mga task na aasahan na ma-reclaim; hindi maaaring tantyahin ang bilang ng mga natapos na task o ang storage usage batay sa bilang ng beses na nabura ang isang buong segment.

## Management endpoint

- `GET /healthz`: readiness check, nagbabalik ng `ok`.
- `GET /livez`: liveness check, nagbabalik ng `ok`.
- `GET /metrics`: Prometheus na text format, kabilang ang bilang ng koneksyon, TSO latency, `slow_score` ng TiKV, CDC latency, billing flush, paging/bucket fallback, lock resolution, Region retry, at replication latency. Ang bilang ng koneksyon at request count ay galing sa real-time counter ng mga worker core, at agad itong magbabago pagkatapos ng query.

Bawat koneksyon sa management endpoint ay pinoproseso sa hiwalay na task. May timeout ang pagbasa ng request header, may limitasyon ang bilang ng concurrent connections, at hindi haharangan ng mabagal na client ang `/metrics`, `/healthz`, o `/livez`.

## Network at kernel

Pinapagana ng listener ang `SO_REUSEPORT` at `TCP_DEFER_ACCEPT`, at itinakda ang keep-alive at best-effort na `TCP_USER_TIMEOUT` para sa mga koneksyon. Umaasa lamang ito sa awtomatikong pag-tune ng sysctl para sa `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, hindi kinukulong ang `SO_RCVBUF`, at iniiwasan ang pag-disable ng receive window auto-tuning.
