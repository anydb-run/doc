# anydb_pg_server

Máquina de estados de sesiones de PostgreSQL 19 en anydb: autenticación e inicio de sesión, enrutamiento de protocolos SQL y de replicación, cinco tipos de expiración de tiempo de espera, suspensión de conexiones inactivas.

## Qué problema resuelve

`pg/net` solo se encarga de enviar y recibir bytes y del handshake TLS; el motor solo expone interfaces de SQL y replicación, y entre ambos falta una capa de máquina de estados de protocolo. Este crate completa esa capa: analiza `StartupMessage` para convertirlo en una solicitud de inicio de sesión, completa la autenticación SCRAM-SHA-256 tras el enrutamiento por organización y, a continuación, distribuye los mensajes posteriores a `SqlSessionSpi` o `ReplHandlerSpi` según su sintaxis.

La sesión permanece siempre en el núcleo `hio` que aceptó la conexión. En tiempo de ejecución no hay bloqueos entre núcleos, variables atómicas ni estado de sesión compartido; las conexiones inactivas no conservan ni tareas ni temporizadores.

## Arquitectura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadatos de organización, base de datos y rol
      |
      +-- SqlSessionSpi      consultas simples, consultas extendidas, ejecución y reversión
      +-- ReplHandlerSpi     comandos replication=database y flujos CopyBoth
```

`Server<S, R, A>` es genérico en tres SPI: `S` ejecuta SQL, `R` gestiona la replicación y `A` interpreta los metadatos de inicio de sesión y valida las cuotas de conexión. Además, `SessionOpenSpi` crea las instancias de `S` y `R` una vez completada la autenticación.

`Server::stat()` devuelve el `ServerStat` del núcleo actual, donde `active()` es el número de sesiones registradas e `idle()` es el número de conexiones suspendidas; ambos son contadores de tipo `Cell` que el componente de administración del mismo reactor puede leer directamente.

## Apagado elegante

Al recibir `stop`, la tarea de aceptación finaliza y `Server::run` procede en el siguiente orden:

1. extrae cada conexión de la tabla de inactivas, envía `FATAL 57P01` (`terminating connection due to administrator command`), cierra y libera la ranura;
2. espera a que las sesiones activas finalicen dentro del plazo `ServerCfg::shutdown_grace` (30 s por defecto);
3. al agotarse el plazo, llama a `CancelRegistry::abort_all` para las sesiones que sigan registradas, de modo que los ejecutores realicen la reversión;
4. cuando una sesión espera entre dos fotogramas también escucha la señal de interrupción, por lo que el apagado o la cancelación puede despertar la lectura y provocar primero la reversión; las sesiones que sigan bloqueadas se cancelan mediante el manejador de tareas, garantizando que el apagado no espere indefinidamente.

## Uso

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Se construye una vez por núcleo; CancelCfg es opcional y sirve para CancelRequest entre núcleos.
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
  // El llamador configura y enlaza el listener mediante net; véanse examples y las pruebas de integración.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` convierte `Disabled` en «sin certificado, con respuesta `N` a `SSLRequest`»; en el caso de `Require`, pospone el rechazo hasta la fase del paquete de inicio, de modo que se pueda devolver `28000` al cliente en lugar de cerrar la conexión directamente.

## Inicio y registro de sesión

`StartupMessage` admite `user`, `database`, `options`, `org` y `replication=database`.

La versión principal debe ser 3; si la versión secundaria supera 3.2, se degrada a 3.2 y primero se envía `NegotiateProtocolVersion`. Los parámetros de inicio desconocidos que empiecen por `_pq_.` también se devuelven mediante este mensaje, de modo que el cliente pueda determinar qué extensiones de protocolo no se aceptaron.

El origen de la organización se analiza según esta prioridad:

1. `<org>.domain` del SNI de TLS;
2. `options -c org=...` o `-c anydb.org=...`;
3. nombre de rol compuesto `<role>@<org>`;
4. organización predeterminada de una implementación de una sola organización o embebida.

`EngineAuthSpi` devuelve, mediante `(org_id, name)`, los roles, las bases de datos y los límites de tiempo de espera aislados por organización; a continuación, comprueba `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` y, si se excede, devuelve `53300`.

La autenticación siempre utiliza SCRAM-SHA-256 y el verificador procede de `OrgRole.credential` del rol. Si el `rolvaliduntil` del rol (`OrgRole.valid_until_us`) ya ha expirado, también se deniega con `28P01`; el cliente no puede distinguir entre una contraseña incorrecta y unas credenciales caducadas. Tras el éxito, se envían, en el orden de PG 19, `server_version=19.0`, `server_version_num=190000`, la codificación, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` e `is_superuser`; después, se envían `BackendKeyData` y el primer `ReadyForQuery`.

`SessionIdentity` se escribe una sola vez durante la autenticación y se comparte entre sesiones activas y suspendidas mediante `Rc<SessionIdentity>`; el nombre de base de datos que contiene es un nombre sin calificar, coincidente con `pg_database.datname` en el catálogo.

## Protocolo de consultas

Las consultas simples se dividen según los puntos y coma del nivel superior utilizando el analizador léxico de `anydb_parser`; por tanto, los puntos y coma dentro de comillas, referencias con signo de dólar, comentarios o cadenas con escape no se dividen erróneamente. Un error en una instrucción detiene el procesamiento del resto.

Las consultas extendidas admiten `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` y `Sync`. Tras un error, se ignoran los mensajes hasta encontrar `Sync`; si `Execute` alcanza `max_row`, se devuelve `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` devuelve `25001` fuera de un bloque de transacción y, dentro de uno, se delega en el ejecutor para que la asocie a una instantánea de todo el clúster.

## Enrutamiento de replicación

La conexión `replication=database` no se transfiere por completo a la capa de replicación. Cada fragmento de consulta simple se evalúa primero para determinar si es un comando de replicación: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION`, etc., entran en `ReplHandlerSpi`; el resto sigue siendo SQL. La misma conexión puede ejecutar `BEGIN`, `COPY ... TO STDOUT` y `START_REPLICATION` de forma secuencial, adaptándose a `CreateSubscription` y tablesync de PG 19.

El flujo devuelto por `START_REPLICATION` se codifica con `CopyBothResponse`, `CopyData`, `CopyDone` y `CommandComplete`, y simultáneamente se leen los `StandbyStatusUpdate` enviados por el suscriptor.

## Tiempo de espera

Los cinco GUC se calculan mediante `EffectiveTimeout::resolve(session, org, database, role)`, tomando en cada capa el valor mínimo no nulo. `0` solo indica que esa capa no está configurada y no puede desactivar el límite de una capa superior; no existe un límite máximo global en tiempo de ejecución.

| GUC | SQLSTATE | Nivel |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; solo se cronometra durante la espera real de un bloqueo y tiene prioridad si expira simultáneamente con la sentencia |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

El agotamiento del tiempo, la cancelación y la desconexión activan primero `AbortToken` y luego llaman a `abort_and_rollback()` para liberar los bloqueos pesimistas y las transacciones no confirmadas.

Los límites de organización, base de datos y rol se escriben en un `SessionIdentity` inmutable durante el inicio de sesión; tras cada `SET`, se vuelven a calcular conforme a dichos límites. Una conexión ya autenticada debe volver a iniciar sesión para percibir una reducción posterior de los límites de metadatos.

La sesión también expone `anydb.on_conflict_defer_autoid` (por defecto `on`), respondido directamente por `SET`, `SHOW` y `RESET`.

## Conexiones inactivas

Una sesión se deshidrata cuando está en `ReadyForQuery('I')` y los búferes de lectura y escritura están vacíos:

- el socket y un `PgIdleSession` compacto se aparcan en `anydb_net::IdleConnPool`; esta estructura tiene un límite de 112 bytes, y la información de autenticación se comparte mediante `Rc<SessionIdentity>` sin copiar la identidad;
- las conexiones aparcadas no conservan tareas del ejecutor, temporizadores ni registros de cancelación activos; solo conservan en `IdleCancel` el origen de la interrupción y una clave de longitud fija;
- `GucDelta` y `PrepTable` se mantienen bajo demanda mediante `Box`; durante la suspensión profunda se serializan en `DehydratedOverlay` y se decodifican al reanudarse;
- una vez por segundo se realiza un barrido aproximado para ejecutar `idle_session_timeout`; si hay coincidencia, se recupera la conexión y se envía `FATAL 57P05`;
- cuando la conexión vuelve a ser legible, se recupera del conjunto de inactivas, se reabre el ejecutor, se restauran los GUC y las sentencias preparadas con nombre, y se continúa procesando los mensajes. Las rutas de recuperación y cierre reutilizan `StreamCfg` del escuchador, sin volver a la configuración predeterminada.

los sockets locales no tienen ruta de estacionamiento, por lo que `ServerCfg.idle_park` se desactiva automáticamente para ellos y la sesión permanece activa.

## Cancelación

las conexiones activas guardan en `CancelRegistry` un MAC de longitud fija de la clave. El protocolo 3.0 utiliza una clave de 4 bytes y el protocolo 3.2 una clave derivada de 16 bytes; todas las verificaciones se realizan en tiempo constante.

las conexiones inactivas no conservan entradas en `CancelRegistry`, sino solo una entrada aparcada que contiene el origen de la interrupción y una clave de longitud fija: cuando llega un `CancelRequest`, se vuelve a derivar y comparar según `pid`, `conn_epoch` y la versión del protocolo. La cancelación se entrega a través de `CancelHub` al núcleo al que pertenece la conexión, despertando la sentencia en espera; las conexiones aparcadas reciben `57014` en el siguiente barrido y se cierran.

## Seguridad de la transmisión

- `Disabled`: sin certificado; `SSLRequest` responde `N` y se acepta texto plano.
- `Allow`: el mismo escuchador acepta tanto texto plano como TLS, compatible con el inicio `0x16` de TLS directo de PG 17 y la descarga de TLS del kernel.
- `Require`: el inicio en texto plano devuelve `28000`; `require_tls` de la organización también devuelve `28000`.

El SNI lo transmite el componente que integra la capa de transporte durante `serve_conn`. El listener actual de `pg/net` no expone el SNI; en producción, el punto de entrada utiliza la organización predeterminada o `options`/nombres de rol compuestos para completar el enrutamiento; en las pruebas, se transmite directamente el SNI para sobrescribir la prioridad.

## Pruebas

las pruebas de integración utilizan conexiones TCP y TLS reales de bucle de retorno, e implementan ejecutores simulados para tres SPI:

- inicio, ráfagas de parámetros, `user@org`, `options`, SNI, SCRAM y `28P01`;
- detención ante error en múltiples sentencias, campos completos de `ErrorResponse`, estado `'E'` de consulta extendida y recuperación con `Sync`, `PortalSuspended`;
- mezcla de SQL y comandos de replicación en la misma conexión con `replication=database`;
- cinco tiempos de espera, límites de organización y omisión de valores nulos, cierre con FATAL;
- las dos rutas de `CancelRequest`, activa y aparcada, clave errónea, 3.0 y 3.2;
- estacionamiento/recuperación de `IdleTcpSet`, restauración de GUC y sentencias preparadas, serialización de la página de suspensión profunda;
- actualización a TLS, TLS directo y respuesta `N` con `Disabled`.

Ejecutar:

```text
cargo nextest run -p anydb_pg_server
```
