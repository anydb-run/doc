# anydbd

`anydbd` é o demonio de servizo de anydb: vincula o escoitador de PostgreSQL a `N` núcleos de traballo, cun núcleo Infra independente que aloxa o CDC do catálogo, a GC e a facturación, e que tamén ofrece o endpoint de administración de Prometheus.

Está orientado a escenarios nos que se precisa executar servizos compatibles con PostgreSQL de varias organizacións nunha única máquina ou nun contedor. Cada núcleo de traballo vincúlase ao seu propio escoitador `SO_REUSEPORT`, sen axenda central; cada sesión pertence a un único núcleo.

Na posta en marcha dun clúster real, execútase `server::run_topology`: `anydb::run_topology` crea unha topoloxía de vinculacións `N + 1` (núcleo Infra + núcleos de traballo). Cada núcleo de traballo vincúlase ao seu propio escoitador, e o primeiro núcleo de traballo tamén alberga a interface de xestión.

Cando se activan simultaneamente varias características de motor, o mesmo núcleo de traballo, ademais de vincular o escoitador de PostgreSQL, vincula tamén as portas predeterminadas dos demais motores segundo o descrito no descriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521` e Valkey `6379`). Todos os protocolos comparten o mesmo bucle de eventos `hio`. O tratamento dos protocolos dos motores que non sexan PostgreSQL será incorporado posteriormente polos seus respectivos crates de servizo; a configuración actual encárgase da escucha, do número de núcleos de traballo e do peche elegante.

A característica `pg` activa simultaneamente o servizo Wire e o endpoint de administración; cando só se activan `mariadb`, `oracle` ou `valkey`, `serve` vincula unicamente a porta predeterminada do motor correspondente e o endpoint de administración non está dispoñible. Cada característica pode compilarse de forma independente, sen arrastrar pilas de protocolos alleas.

## Xestión de organizacións e grupos de computación

Unha implementación dedicada pode establecer `ANYDB_VALKEY_PLANE=sys` para habilitar o directorio de organizacións, ou `usage` para habilitar a consulta do consumo da propia organización. Ambas as funcións implémentanse por separado e empregan espazos de claves e credenciais independentes. Ao iniciar o servizo é obrigatorio proporcionar `ANYDB_VALKEY_PASSWORD`. Se non se establece ningún propósito, os escoitadores normais non ofrecen estes comandos. `SELECT` non permite cambiar de propósito. Consulta a [interface de xestión](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) para obter máis detalles.

O estado de desactivación das organizacións gardase no espazo de claves do sistema. Cando o directorio de PostgreSQL e o directorio do sistema están separados, os nodos de traballo subscríbense adicionalmente aos metadatos das organizacións e reanudan a subscrición segundo o seu propio progreso. Valkey reutiliza o fluxo de cambios do sistema. Despois de que se confirme a desactivación, os nodos pechan as conexións antigas só cando reciben a notificación. As contas de xestión e de lectura de consumo implantadas por separado deben revogarse por separado.

O prototipo emprega novos formatos para os rexistros de organizacións e bases de datos. Ao cambiar de versión, utilízase un espazo de claves baleiro e reinicialízanse os grupos de computación e os permisos das contas. O servizo non migra automaticamente os datos antigos.

Estableza simultaneamente `ANYDB_POLICY_SOCKET` e `ANYDB_POLICY_PASSWORD` para que os núcleos de traballo de PostgreSQL e Valkey lean a biblioteca de xestión mediante sockets locais. Primeiro, habilite a conta de só lectura do servizo con `anydb_admin::AdminExt::set_policy_password`. Se falta algunha variable ou está baleira, producirase un erro. Se ningunha das dúas está establecida, utilízase o grupo predeterminado local e o límite de CPU por solicitude é de 1 segundo.

Cada núcleo de traballo aplica un período de almacenamento en caché segundo a organización e os usuarios vinculados. O grupo de só lectura para usuarios non vinculados é 1. A plataforma configura o hash de `group` mediante identificadores numéricos de grupo, e as contas de organización son de só lectura. Na primeira lectura fusionanse as solicitudes concurrentes; se hai acerto na caché, non é necesario agardar pola biblioteca de xestión. Os usuarios activos desencadean unha actualización en segundo plano despois de 2,5 segundos de caché e deben obter un valor novo transcorridos 5 segundos. Os usuarios inactivos non desencadean sondeos.

A lectura por grupo inclúe unha espera en cola de como máximo 2 segundos, que non se contabiliza no CPU do servizo. Se non hai unha política válida, rexeítase a execución e PostgreSQL revoca as transaccións abertas. As solicitudes xa iniciadas continúan co orzamento orixinal. Configurar un grupo non modifica os permisos da biblioteca nin o consumo histórico.

## Engadidos personalizados

`ServerApp` carga por defecto todas as extensións integradas activadas polas características actuais e permite engadir sobre elas extensións personalizadas. Os engadidos sen estado instálanse automaticamente durante a inicialización mediante `with_auto_plugin`, mentres que `with_plugin` só rexistra a extensión e agarda a `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemplo de extensión personalizada")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Os complementos que manteñen estado interno, como `Rc` e `Cell`, deben usar `with_plugin_factory` ou `with_auto_plugin_factory`; o peche da fábrica pásase entre núcleos e a instancia do complemento non require `Send`, senón que se reconstrúe en cada núcleo de traballo:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Para ver un exemplo completo, consulta `examples/custom_plugin.rs`.

As extensións integradas que non sexan necesarias pódense eliminar en `Cargo.toml`, conservando ao mesmo tempo as características do motor que se precisen:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Só se compilan as extensións que se activen entre `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` e `hstore`; as extensións non activadas e as súas dependencias non se inclúen no binario.

## Compilación e execución

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Primeiro inicie PD e TiKV. Especifique o enderezo de PD mediante `--pd-endpoint-li` ou o ficheiro de configuración. O servizo utiliza PD para resolver o espazo de claves e conectarse a TiKV; ao crear o espazo de claves por primeira vez, é necesario habilitar `--auto-create-keyspace`.

Para deter o proceso, usa `SIGTERM` ou `SIGINT`: o servizo deixa de aceptar novas conexións e as conexións inactivas péchanse tras recibir `FATAL 57P01`; as sesións aínda activas agardan como máximo `--shutdown-grace-ms` e, se se supera o tempo límite, revórtanse mediante un token de interrupción e libéranse os recursos.

Os valores `anydb_conn{state="active"|"idle"}` de `/metrics` obtéñense de cada `ServerStat` e reflicten o número actual de sesións e conexións inactivas, non o número de instrucións executadas.

### Compilación para depuración

No espazo de traballo, as compilacións de desenvolvemento e proba de `anydb_srv` activan a optimización de nivel 1 e conservan as asercións de depuración e a expansión de excepcións. Isto reduce a táboa de expansión da pila nas compilacións de protocolo completo e evita superar o rango de desprazamento do formato compacto de expansión de macOS.

Pódese compilar o lado do servidor con `cargo build -p anydb_srv --all-features --bin anydbd` e, a continuación, executar `size -m target/debug/anydbd` para ver o tamaño de `__eh_frame`.

## Liña de comandos

- `--config <PATH>`: le o ficheiro de configuración `.nt`.
- `--keyspace <NAME>`: nome do keyspace da API v2; por defecto é `anydb`.
- `--keyspace-id <24-BIT>`: identificador explícito do keyspace.
- `--auto-create-keyspace <true|false>`: crea o keyspace mediante a API v2 de PD se non existe; por defecto está activado, pero `false` explícito substitúe o valor predeterminado.
- `--worker-core-cnt <N>`: número de núcleos de traballo para SQL; ademais, dispón dun núcleo Infra.
- `--pin-cpu-li <0,2,4>`: lista explícita de CPUs ás que se vinculan os procesos.
- `--default-org-timeout <MS>`: modelo para o período de creación de `CREATE ORG`; o valor predeterminado `0` significa que non hai límite.
- `--tls-mode <disabled|allow|require>`: modo de seguridade da transmisión; `disabled` explícito non se modifica por un par de certificados a `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificado e chave privada do servidor.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: enderezos de escoita para conexións sen cifrar e con TLS independente; ambos poden estar activos ao mesmo tempo.
- `--admin-listen <ADDR>`: enderezo da interface de administración; por defecto é `127.0.0.1:9187`.
- `--pg-port <PORT>`: porto incluído no nome do ficheiro do socket local.
- `--uds-dir <DIR>`: directorio dos sockets locais; se se establece, tamén se escoita en `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: período de gracia para o peche; por defecto é `30000`.
- `--grpc-compression <none|gzip>` e `--grpc-gzip-level`, `--grpc-compress-min-byte` e `--grpc-max-decode-byte`: compresión gRPC de TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` e `--autoid-ttl-ms`: caché de AutoID.
- `--pd-endpoint-li <A,B>`: enderezos de PD separados por comas.

A prioridade establécese fixamente como: liña de comandos > ficheiro `.nt` > valores predeterminados integrados.

## Ficheiro de configuración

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

`autoid.max_entries` e `autoid.max_entry` son ambos compatís e equivalentes.

`default_org_timeout` só afecta ao modelo de creación de `CREATE ORG` cando non se especifica explicitamente un límite; non é un límite estrito durante a execución.

## Escritura por lotes de datos de consumo

`usage.flush_interval_ms` controla o intervalo entre escrituras en segundo plano do consumo en TiKV; o valor predeterminado é de 60 segundos. As consultas comprueban en tempo real o límite de CPU segundo o grupo de computación. Ambas as configuracións son independentes.

A biblioteca de servizo agrega os nanosegundos de CPU dos fíos por número de usuario estable e separa nunha columna os usuarios non identificables. O almacenamento calcúlase a partir do cambio neto local de cada proceso e compróbase cada minuto se o incremento ou decremento alcanza os 128 MB; o saldo restante envíase á hora UTC en punto. O directorio de organizacións e a base de datos dedicada ás consultas de consumo non se conectan á cola de facturación. As estatísticas de diagnóstico que mostra a interface de xestión segundo o rol xa non se escriben na base de datos de facturación.

O mesmo colector fusiona os incrementos de todas as organizacións e comeza a cronometrar tras recibir o primeiro. As consultas continuas non adian o envío. Cando non hai actividade, non se escribe o consumo na base de datos; cada nodo de cada motor actualiza e envía o progreso só á hora en punto. Cando os elementos pendentes de escritura alcanzan a metade da capacidade, cando se solicita unha actualización explícita ou durante un apagado normal, inténtase enviar antes. Cada actualización divídese en bloques segundo o espazo de claves de destino; se falla, reintentase reutilizando o número de lote.

O servizo PostgreSQL dun único bucle de eventos recolle os incrementos cada 10 segundos xunto coa pulsación de vida e comprueba se caducaron. Coa configuración predeterminada, un incremento que acabe de perder a pulsación de vida pode ter que agardar uns 70 segundos antes de comezar a escribirse. Nos servizos multinúcleo, o colector actívase ao recibir un incremento.

Cando se apaga un PostgreSQL multinúcleo, agárdase a que os núcleos de traballo rematen e recóllense os incrementos restantes. Valkey agarda a que o emisor se rexistre antes de que se inicien os escoitadores de servizo e, durante un apagado normal, agarda como máximo 1 segundo para baleirar a cola. Se se supera o tempo límite, aínda se intenta enviar os datos recibidos e mantense o estado de falta de informe. Unha saída anormal do proceso pode facer perder incrementos non enviados. Reducir o intervalo diminúe a xanela de risco durante o funcionamento normal, pero tamén aumenta o número de escrituras.

## Publicación do consumo por base de datos

Un backend de confianza chama a `server::ledger::publish_database` e pasa o almacenamento de consumo do espazo de claves de servizo, a conexión á base de datos de facturación, o acuse de recibo de apertura da base de datos verificado polo directorio e `end_hour`. Cada base de datos é procesada por unha tarefa de publicación seguindo unha orde temporal. As consultas normais non se conectan á base de datos de facturación.

- `end_hour` é a hora límite que non se inclúe nas estatísticas. O acumúlase segundo o mes natural UTC e, o día 1 do mes seguinte ás cero horas, péchase a conta do mes anterior.
- O progreso dos nodos léese automaticamente desde unha instantánea de TiKV do motor de servizo. Os nodos en rexistro, activos e con falta de informe participan na verificación. Se a hora límite da solicitude supera a hora de confirmación do nodo máis lento, rexeítase a publicación. Utilice `TiKvUsageStore::source_progress` para investigar o problema. A programación automática en segundo plano e a reparación de faltas de informe aínda están pendentes de integración.
- Os usuarios predeterminados conservan un valor de cero mesmo cando están inactivos. O consumo non atribuído agrúpase nunha columna correspondente ao usuario 0. O resumo da base de datos completa e os detalles proceden da mesma lectura, polo que non se poden cobrar dúas veces. Se a publicación falla, inténtase primeiro de novo o mesmo lote.

No directorio raíz do repositorio, executa `./app/admin/test.sh --ledger`. Precísase a imaxe de probas de Docker, `valkey-server` e `valkey-cli`. Pódese especificar a ruta do programa mediante `VALKEY_SERVER`. O script inicia instancias temporais de TiKV e Valkey para verificar a reprodución en dous nodos, a capacidade entre meses, a rexeición por omisión de informes e as consultas de so lectura; ao terminar, fai a limpeza. Se se especifica `ANYDB_TEST_PD`, reutilízase un clúster de probas externo e consérvanse nel os datos de proba.

## Comprobación da recollita en segundo plano de Valkey

Executa `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` e compróbase se, tras o reinicio, as tarefas acumuladas se poden liquidar, se se pode continuar inmediatamente unha vez alcanzado o límite en cada rolda e se o escaneo se pode detener cando non hai actividade. Os datos de pequeno alcance elimínanse clave a clave; os de gran alcance poden recollirse de forma agrupada. A proba compróbase a cola de recollita pendente: non se pode estimar o número de tarefas tratadas nin o espazo de almacenamento empregado a partir do número de elimacións en bloques completos.

## Interface de administración

- `GET /healthz`: comprobación de preparación que devolve `ok`.
- `GET /livez`: comprobación de supervivencia que devolve `ok`.
- `GET /metrics`: texto en formato Prometheus que inclúe o número de conexións, a latencia de TSO, o `slow_score` de TiKV, a latencia de CDC, a escriba de facturación, o retroceso de paging/bucket, a análise de bloqueos, os reintentos de Region e a latencia de replicación. O número de conexións e o recuento de solicitudes proceden dos contadores en tempo real dos núcleos de traballo e actualízanse inmediatamente tras a consulta.

Cada conexión da interface de administración procésase nunha tarefa independente; a lectura do cabezal ten un tempo de espera máximo, o número de concorrencia está limitado, e os clientes lentos non bloquean `/metrics`, `/healthz` nin `/livez`.

## Rede e núcleo

O escoitador activa `SO_REUSEPORT` e `TCP_DEFER_ACCEPT`, e configura keep-alive e, na medida do posible, `TCP_USER_TIMEOUT` para as conexións. Depende unicamente da optimización automática dos sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sen acoutar `SO_RCVBUF`, para evitar desactivar a optimización automática da xanela de recepción.
