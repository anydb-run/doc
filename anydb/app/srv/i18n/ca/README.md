# anydbd

`anydbd` és el dimoni de servei d'anydb: vincula els oients de PostgreSQL a `N` nuclis de treball, delega a un nucli Infra independent el CDC del catàleg, la neteja (GC) i la facturació, i ofereix alhora l'endpoint de gestió de Prometheus.

Està orientat a escenaris en què cal executar serveis compatibles amb PostgreSQL per a múltiples organitzacions en una màquina única o en un contenidor. Cada nucli de treball es vincula al seu propi oient amb `SO_REUSEPORT`, sense cap programador central; cada sessió pertany a un únic nucli.

En un clúster real, l'arrencada segueix `server::run_topology`: `anydb::run_topology` estableix una topologia de vinculació de `N + 1` (nucli Infra + nuclis de treball), on cada nucli de treball es vincula al seu propi oient i el primer nucli de treball també gestiona el punt d'accés d'administració.

Quan s'activen simultàniament diverses funcionalitats de motor, a més de vincular l'oient de PostgreSQL, el mateix nucli de treball vincula els ports predeterminats dels altres motors segons el descriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521` i Valkey `6379`); tots els protocols comparteixen el mateix bucle d'esdeveniments `hio`. El processament dels protocols dels motors que no siguin PostgreSQL queda a càrrec posteriorment dels crates de servei corresponents; la configuració actual gestiona els oients, el nombre de nuclis de treball i l'apagada elegant.

La funcionalitat `pg` activa simultàniament el servei Wire i l'endpoint de gestió; quan només s'activen `mariadb`, `oracle` o `valkey`, `serve` només vincula el port predeterminat del motor corresponent i l'endpoint de gestió no està disponible. Cada funcionalitat es pot compilar de manera independent, sense dependre d'altres piles de protocols.

## Gestió d'organitzacions i grups de computació

En un desplegament dedicat, es pot establir `ANYDB_VALKEY_PLANE=sys` per habilitar el directori d'organitzacions, o bé `usage` per habilitar la consulta del consum de la pròpia organització. Ambdues funcions es despleguen per separat i utilitzen espais de claus i credencials independents. Durant l'arrencada cal proporcionar `ANYDB_VALKEY_PASSWORD`. Si no s'estableix cap ús, els oients normals no ofereixen aquests comandaments. `SELECT` no permet canviar d'ús. Vegeu [Interfície d'administració](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) per a més detalls.

L'estat de desactivació d'una organització es guarda a l'espai de claus del sistema. Quan els directoris de PostgreSQL i del sistema estan separats, els nodes de treball se subscriuen addicionalment als metadades de les organitzacions i reestableixen la subscripció segons el seu propi ritme. Valkey reutilitza el flux de canvis del sistema. Un cop s'envia la desactivació, cada node tanca les connexions antigues només quan rep l'avís. Els comptes d'administració i de lectura de consum desplegats per separat han de veure revocats els privilegis per separat.

El prototip utilitza nous formats per als registres d'organitzacions i bases de dades. En canviar de versió, s'utilitza un espai de claus buit i es reinicialitzen els grups de computació i els permisos dels comptes. El servei no migra automàticament les dades antigues.

Si s'estableixen simultàniament `ANYDB_POLICY_SOCKET` i `ANYDB_POLICY_PASSWORD`, els nuclis de treball de PostgreSQL i Valkey poden llegir la biblioteca d'administració mitjançant un socket local. Primer, activeu el compte de només lectura del servei amb `anydb_admin::AdminExt::set_policy_password`. Si falta alguna variable o està buida, es produeix un error. Si cap de les dues està configurada, s'utilitza el grup predeterminat local i el límit de CPU per sol·licitud és d'1 segon.

Cada nucli de treball aplica un període d'emmagatzematge en memòria cau segons l'organització i els usuaris vinculats. Els usuaris sense vinculació pertanyen al grup de només lectura 1. La plataforma configura el hash `group` mitjançant números de grup; els comptes d'organització són de només lectura. En la primera lectura, es fusionen les sol·licituds concurrents i, si hi ha coincidència a la memòria cau, no cal esperar la biblioteca d'administració. En els usuaris actius, un refresc en segon pla es desencadena després de 2,5 segons d'emmagatzematge i, al cap de 5 segons, cal obtenir obligatòriament un valor nou. Els usuaris inactius no desencadenen cap sondeig.

La lectura de grups inclou una espera en cua de màxim 2 segons, que no es compta dins del CPU de servei. Si no hi ha cap política vàlida, s'impedeix l'execució i PostgreSQL revoca les transaccions obertes. Les sol·licituds ja iniciades continuen utilitzant el pressupost original. Configurar un grup no modifica els permisos de la biblioteca ni el consum històric.

## Plugins personalitzats

`ServerApp` carrega per defecte totes les extensions integrades activades per les funcionalitats actuals i permet afegir-hi extensions personalitzades. Els plugins sense estat s'instal·len automàticament durant l'inici mitjançant `with_auto_plugin`, mentre que `with_plugin` només registra l'extensió i espera a `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemple d'extensió personalitzada")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Per als plugins que mantenen estat intern al nucli mitjançant `Rc`, `Cell` o mecanismes similars, s'utilitzen `with_plugin_factory` o `with_auto_plugin_factory`. El tancament de la fàbrica es transmet entre nuclis i la instància del plugin no necessita implementar `Send`, ja que es reconstrueix a cada nucli de treball:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Vegeu `examples/custom_plugin.rs` per a un exemple complet.

Les extensions integrades que no calguin es poden suprimir a `Cargo.toml`, mantenint alhora les funcionalitats de motor necessàries:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Només es compilen les extensions que s'activen entre `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` i `hstore`; les extensions no activades ni les seves dependències no s'inclouen al binari.

## Construcció i execució

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Primer, inicieu PD i TiKV. Especifiqueu l'adreça de PD mitjançant `--pd-endpoint-li` o el fitxer de configuració. El servei resol l'espai de claus a través de PD i es connecta a TiKV; durant la creació inicial de l'espai de claus cal activar `--auto-create-keyspace`.

Per aturar el procés, utilitzeu `SIGTERM` o `SIGINT`: el servei deixa d'acceptar connexions noves i les connexions inactives es tanquen després de rebre `FATAL 57P01`; les sessions encara actives esperen com a màxim `--shutdown-grace-ms` i, si s'excedeix el termini, es revoquen mitjançant un token d'interrompció i es recuperen els recursos.

`anydb_conn{state="active"|"idle"}` a `/metrics` s'obté de cada `ServerStat` i reflecteix el nombre actual de sessions i connexions inactives, no pas el comptador d'execució d'instruccions.

### Compilació per a depuració

Dins de l'entorn de treball, les compilacions de desenvolupament i prova d'`anydb_srv` activen l'optimització de nivell 1 i conserven les assercions de depuració i l'expansió d'excepcions. Això redueix la taula d'expansió de la pila de les compilacions amb tot el protocol i evita superar el rang de desplaçament del format compacte d'expansió de macOS.

Podeu compilar el servidor amb `cargo build -p anydb_srv --all-features --bin anydbd` i, tot seguit, executar `size -m target/debug/anydbd` per veure la mida de `__eh_frame`.

## Línia d'ordres

- `--config <PATH>`: llegeix el fitxer de configuració `.nt`.
- `--keyspace <NAME>`: nom del keyspace de l'API v2; per defecte, `anydb`.
- `--keyspace-id <24-BIT>`: identificador explícit del keyspace.
- `--auto-create-keyspace <true|false>`: crea el keyspace mitjançant l'API v2 de PD si no existeix; per defecte està activat, però `false` explícit substitueix el valor predeterminat.
- `--worker-core-cnt <N>`: nombre de nuclis de treball per a SQL; a més, hi ha 1 nucli Infra.
- `--pin-cpu-li <0,2,4>`: llista explícita de CPU a les quals vincular-se.
- `--default-org-timeout <MS>`: plantilla del període de creació per a `CREATE ORG`; el valor predeterminat `0` indica que no hi ha límit.
- `--tls-mode <disabled|allow|require>`: mode de seguretat de la transmissió; `disabled` explícit no es transforma en `allow` per cap parella de certificats.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificat i clau privada del servidor.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adreces d'escolta per a trànsit en clar i TLS independent; totes dues poden estar actives alhora.
- `--admin-listen <ADDR>`: adreça de l'endpoint de gestió; per defecte, `127.0.0.1:9187`.
- `--pg-port <PORT>`: port inclòs en el nom del fitxer de sòcol local.
- `--uds-dir <DIR>`: directori dels sòcols locals; si s'estableix, també s'escolta `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: període de gràcia per a l'apagada; per defecte, `30000`.
- `--grpc-compression <none|gzip>` i `--grpc-gzip-level`, `--grpc-compress-min-byte` i `--grpc-max-decode-byte`: compressió gRPC de TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` i `--autoid-ttl-ms`: memòria cau d'AutoID.
- `--pd-endpoint-li <A,B>`: adreces de PD separades per comes.

La prioritat es fixa com: línia d'ordres > fitxer `.nt` > valor predeterminat integrat.

## Fitxer de configuració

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

`autoid.max_entries` i `autoid.max_entry` són equivalents i es poden utilitzar indistintament.

`default_org_timeout` només afecta la plantilla del període de creació quan `CREATE ORG` no especifica explícitament un límit; no és un límit estricte durant l'execució.

## Escriptura massiva de consum

`usage.flush_interval_ms` controla l'interval entre escriptures en segon pla del consum a TiKV; el valor predeterminat és de 60 segons. Les consultes comproven en temps real el límit de CPU segons el grup de computació. Ambdues configuracions són independents.

La biblioteca de servei agrega els nanosegons de CPU dels fils per nombre d'usuaris estables i separa en una columna els usuaris no identificables. L'emmagatzematge es calcula a partir de la variació neta local de cada procés; cada minut es comprova si l'increment o la disminució ha arribat als 128 MB, i el saldo restant s'envia a les hores exactes UTC. El directori d'organitzacions i la base de dades dedicada a les consultes de consum no es connecten a la cua de facturació. Les estadístiques de diagnòstic que el punt d'accés d'administració mostra segons el rol ja no s'escriuen a la base de dades de facturació.

El mateix col·lector fusiona els increments de totes les organitzacions i comença a cronometrar després de rebre el primer. Les consultes contínues no ajornen l'enviament. Quan no hi ha activitat, no s'escriu el consum a la base de dades; cada node de cada motor actualitza i envia el progrés només a l'inici de cada hora. Quan els elements pendents arriben a la meitat de la capacitat, durant una actualització explícita o en un tancament normal, s'intenta enviar-los abans d'hora. Cada actualització es divideix en blocs segons l'espai de claus de destinació i, si falla, es torna a intentar reutilitzant el número de lot.

El servei PostgreSQL d'un únic bucle d'esdeveniments recull els increments cada 10 segons juntament amb els missatges de manteniment i comprova si han expirat. Amb la configuració predeterminada, un increment que hagi perdut justament el manteniment pot haver d'esperar uns 70 segons abans que comenci a escriure's. En un servei multinucli, el col·lector es desperta quan rep un increment.

Quan s'apaga un PostgreSQL multinucli, s'espera que els nuclis de treball acabin i rebin els increments restants. Valkey espera que els emissors es registrin abans que comencin els oients de servei i, en un tancament normal, espera com a màxim 1 segon per buidar la cua. Si s'excedeix el temps d'espera, tot i així s'intenta enviar les dades rebudes i es manté l'estat d'informació absent. Una sortida anòmal del procés pot fer perdre els increments no enviats. Reduir l'interval disminueix la finestra de risc durant el funcionament normal, però també augmenta el nombre d'escriptures.

## Publicació del consum per base de dades

Un backend de confiança crida `server::ledger::publish_database` i li passa l'emmagatzematge de consum de l'espai de claus de servei, la connexió a la base de dades de facturació, el comprovant d'obertura de la base de dades validat pel directori i `end_hour`. Cada base de dades és processada per una única tasca de publicació en ordre cronològic. Les consultes normals no es connecten a la base de dades de facturació.

- `end_hour` és l'última hora inclosa en l'estadística. El consum s'acumula segons el mes natural UTC i, a les zero hores del primer dia del mes següent, es tanca el compte del mes anterior.
- El progrés dels nodes es llegeix automàticament a partir d'una instantània de TiKV del motor de servei. Tant els nodes en registre com els actius i els que no han informat participen en la verificació. Si l'hora límit de la sol·licitud supera l'hora de confirmació del node més lent, la publicació es rebutja. Utilitzeu `TiKvUsageStore::source_progress` per investigar-ho. La programació automàtica en segon pla i la reparació d'informacions absents encara s'han d'integrar.
- Fins i tot els usuaris inactius conserven un valor zero. El consum no atribuït apareix en una columna separada amb el número d'usuari zero. L'agregació de tota la base de dades i els detalls provenen de la mateixa lectura, de manera que no es poden cobrar dues vegades. Si la publicació falla, primer es torna a intentar el mateix lot.

Executeu `./app/admin/test.sh --ledger` al directori arrel del repositori. Calen la imatge de prova de Docker, `valkey-server` i `valkey-cli`. Podeu utilitzar `VALKEY_SERVER` per especificar la ruta del programa. L'script inicia instàncies temporals de TiKV i Valkey, comprova la retransmissió entre dos nodes, la capacitat entre mesos, el rebuig d'informes absents i les consultes de només lectura, i neteja els recursos en sortir. Si especifiqueu `ANYDB_TEST_PD`, es reutilitzarà un clúster de proves extern i es conservaran les dades de prova que hi conté.

## Comprovació de la recollida en segon pla de Valkey

Executeu `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` per comprovar si, després d'un reinici, es poden buidar les tasques acumulades, si després de cada ronda que assoleix el límit es pot reprendre immediatament i si l'escaneig s'atura quan no hi ha activitat. Les dades d'abast reduït s'eliminen clau per clau, mentre que les dades d'abast ampli es poden recollir de manera agrupada. Les proves revisen la cua d'elements pendents de recollida: no es pot deduir el nombre de tasques processades ni l'espai d'emmagatzematge utilitzat a partir del nombre de vegades que no s'ha pogut eliminar un segment sencer.

## Interfície d'administració

- `GET /healthz`: comprovació de preparat; retorna `ok`.
- `GET /livez`: comprovació de supervivència; retorna `ok`.
- `GET /metrics`: dades en format text de Prometheus, que inclouen el nombre de connexions, la latència de TSO, el `slow_score` de TiKV, la latència de CDC, la descarrega de facturació, el retrocés de paging/bucket, la resolució de bloquejos, els reintentos de Region i la latència de replicació. El nombre de connexions i els comptadors de sol·licituds provenen de comptadors en temps real dels nuclis de treball i canvien immediatament després de la consulta.

Cada connexió a l'interfície d'administració es processa en una tasca independent. La lectura dels caps de sol·licitud té un límit de temps i el nombre de connexions simultànies està limitat; els clients lents no bloquegen `/metrics`, `/healthz` ni `/livez`.

## Xarxa i nucli

El receptor activa `SO_REUSEPORT` i `TCP_DEFER_ACCEPT` i configura keep-alive i un `TCP_USER_TIMEOUT` de la millor manera possible per connexió. Només depèn de l'ajust automàtic pels sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sense forçar `SO_RCVBUF`, per evitar desactivar l'ajust automàtic de la finestra de recepció.
