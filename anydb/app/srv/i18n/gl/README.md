# anydbd

`anydbd` é o demonio de servizo de anydb: vincula o escoitador de PostgreSQL a `N` núcleos de traballo, cun núcleo Infra independente que aloxa o CDC do catálogo, a GC e a facturación, e que tamén ofrece o endpoint de administración de Prometheus.

Está orientado a escenarios nos que se precisa executar servizos compatibles con PostgreSQL multiinquilino nunha única máquina ou contedor. Cada núcleo de traballo vincula o seu propio escoitador con `SO_REUSEPORT`, sen axenda central; cada sesión pertence a un único núcleo.

Na posta en marcha dun clúster real, execútase `server::run_topology`: `anydb::run_topology` crea unha topoloxía de vinculación de `N + 1` núcleos (Infra + traballo). Cada núcleo de traballo vincula o seu propio escoitador, e o primeiro núcleo de traballo aloxa tamén o endpoint de administración. A configuración `--mock` segue empregando `serve` de un único fío, para ser accedida directamente en probas deterministas.

Cando se activan simultaneamente varias características de motor, o mesmo núcleo de traballo, ademais de vincular o escoitador de PostgreSQL, vincula tamén as portas predeterminadas dos demais motores segundo o descrito no descriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521` e Valkey `6379`). Todos os protocolos comparten o mesmo bucle de eventos `hio`. O tratamento dos protocolos dos motores que non sexan PostgreSQL será incorporado posteriormente polos seus respectivos crates de servizo; a configuración actual encárgase da escucha, do número de núcleos de traballo e do peche elegante.

A característica `pg` activa simultaneamente o servizo Wire e o endpoint de administración; cando só se activan `mariadb`, `oracle` ou `valkey`, `serve` vincula unicamente a porta predeterminada do motor correspondente e o endpoint de administración non está dispoñible. Cada característica pode compilarse de forma independente, sen arrastrar pilas de protocolos alleas.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` utiliza un clúster determinista dentro do proceso, axeitado para o desenvolvemento e as probas de integración. Se non se indica este parámetro, léese `--pd-endpoint-li` e, mediante PD, análizase o keyspace, descóbrese o almacén e establécese un cliente real de TiKV.

Para deter o proceso, usa `SIGTERM` ou `SIGINT`: o servizo deixa de aceptar novas conexións e as conexións inactivas péchanse tras recibir `FATAL 57P01`; as sesións aínda activas agardan como máximo `--shutdown-grace-ms` e, se se supera o tempo límite, revórtanse mediante un token de interrupción e libéranse os recursos.

Os valores `anydb_conn{state="active"|"idle"}` de `/metrics` obtéñense de cada `ServerStat` e reflicten o número actual de sesións e conexións inactivas, non o número de instrucións executadas.

## Liña de comandos

- `--config <PATH>`: le o ficheiro de configuración `.nt`.
- `--keyspace <NAME>`: nome do keyspace da API v2; por defecto é `anydb`.
- `--keyspace-id <24-BIT>`: identificador explícito do keyspace.
- `--auto-create-keyspace <true|false>`: crea o keyspace mediante a API v2 de PD se non existe; por defecto está activado, pero `false` explícito substitúe o valor predeterminado.
- `--worker-core-cnt <N>`: número de núcleos de traballo para SQL; ademais, dispón dun núcleo Infra.
- `--pin-cpu-li <0,2,4>`: lista explícita de CPUs ás que se vinculan os procesos.
- `--default-tenant-timeout <MS>`: modelo de tempo de espera para a creación mediante `CREATE TENANT`; `0` por defecto indica que non hai límite.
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
- `--mock`: utiliza un clúster determinista dentro do proceso.

A prioridade establécese fixamente como: liña de comandos > ficheiro `.nt` > valores predeterminados integrados.

## Ficheiro de configuración

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` e `autoid.max_entry` son ambos compatís e equivalentes.

`default_tenant_timeout` só afecta á plantilla do período de creación cando `CREATE TENANT` non especifica explicitamente un límite; non é un límite máximo estrito durante a execución.

## Interface de administración

- `GET /healthz`: comprobación de preparación que devolve `ok`.
- `GET /livez`: comprobación de supervivencia que devolve `ok`.
- `GET /metrics`: texto en formato Prometheus que inclúe o número de conexións, a latencia de TSO, o `slow_score` de TiKV, a latencia de CDC, a escriba de facturación, o retroceso de paging/bucket, a análise de bloqueos, os reintentos de Region e a latencia de replicación. O número de conexións e o recuento de solicitudes proceden dos contadores en tempo real dos núcleos de traballo e actualízanse inmediatamente tras a consulta.

Cada conexión da interface de administración procésase nunha tarefa independente; a lectura do cabezal ten un tempo de espera máximo, o número de concorrencia está limitado, e os clientes lentos non bloquean `/metrics`, `/healthz` nin `/livez`.

## Rede e núcleo

O escoitador activa `SO_REUSEPORT` e `TCP_DEFER_ACCEPT`, e configura keep-alive e, na medida do posible, `TCP_USER_TIMEOUT` para as conexións. Depende unicamente da optimización automática dos sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sen acoutar `SO_RCVBUF`, para evitar desactivar a optimización automática da xanela de recepción.
