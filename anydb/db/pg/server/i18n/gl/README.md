# anydb_pg_server

Máquina de estados de sesións PostgreSQL 19 de anydb: autenticación e inicio de sesión, desvío dos protocolos SQL e de replicación, cinco tipos de expiración e suspensión de conexións inactivas.

## Que problema resolve

`pg/net` só se encarga de enviar e recibir bytes e do aperto de mans TLS; o motor só expón interfaces SQL e de replicación, e entre ambos aínda falta unha capa de máquina de estados de protocolo. Este crate completa esa capa: analiza `StartupMessage` como unha solicitude de inicio de sesión, completa a autenticación SCRAM-SHA-256 mediante o enrutamento por inquilino e, a continuación, distribúe os paquetes posteriores segundo a súa sintaxe a `SqlSessionSpi` ou `ReplHandlerSpi`.

A sesión permanece sempre no núcleo `hio` que aceptou a conexión. En tempo de execución non hai bloqueos entre núcleos, contadores atómicos nin estado de sesión compartido; as conexións inactivas non conservan nin tarefas nin temporizadores.

## Arquitectura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadatos de inquilino, base de datos e rol
      |
      +-- SqlSessionSpi      consultas sinxelas, consultas estendidas, execución e reversión
      +-- ReplHandlerSpi     comandos replication=database e fluxos CopyBoth
```

`Server<S, R, A>` parametriza tres SPI: `S` executa SQL, `R` procesa a replicación e `A` analiza os metadatos de inicio de sesión e verifica a cota de conexións. Ademais, `SessionOpenSpi` crea as instancias de `S` e `R` tras completar a autenticación.

`Server::stat()` devolve o `ServerStat` deste núcleo, no que `active()` indica o número de sesións rexistradas e `idle()` o de conexións suspendidas; ambos son contadores `Cell` que o extremo de xestión do mesmo reactor pode ler directamente.

## Apagado elegante

Ao recibir `stop`, a tarefa de aceptación sae e `Server::run` executa o seguinte en orde:

1. Toma cada conexión da táboa de inactivas, envía `FATAL 57P01` (`terminating connection due to administrator command`) e pecha a conexión e libera a praza;
2. Agarda, durante `ServerCfg::shutdown_grace` (30 segundos por defecto), a que as sesións activas rematen;
3. Transcorrido o tempo, chama a `CancelRegistry::abort_all` para as sesións que aínda estean rexistradas, facendo que o executor reverta;
4. As sesións que agarden entre dous fotogramas tamén vixian o token de cancelación, polo que o apagado ou a cancelación poden espertar a lectura e revertir primeiro; as sesións que sigan bloqueadas cancelanse mediante o manexador de tarefas, garantindo que o apagado non agarde indefinidamente.

## Uso

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Créase unha vez por núcleo; CancelCfg é opcional e úsase para CancelRequest entre núcleos.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // O listener vincúlao o chamador mediante a configuración de net; véxanse examples e as probas de integración.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` converte `Disabled` en «sen certificado, `SSLRequest` responde `N`» e adía a rexeición de `Require` ata a fase do paquete de inicio, o que permite devolver `28000` ao cliente en lugar de cortar a conexión directamente.

## Arranque e autenticación

`StartupMessage` admite `user`, `database`, `options`, `tenant` e `replication=database`.

A versión principal debe ser 3; se a versión secundaria é superior a 3.2, redúcese a 3.2 e envíase primeiro `NegotiateProtocolVersion`. Os parámetros de inicio descoñecidos que comecen por `_pq_.` tamén se comunican mediante esta mensaxe, permitindo ao cliente determinar que extensións de protocolo non foron aceptadas.

A fonte do inquilino analízase segundo esta prioridade:

1. `<tenant>.domain` no SNI de TLS;
2. `options -c tenant=...` ou `-c anydb.tenant=...`;
3. O nome de rol composto `<role>@<tenant>`;
4. O inquilino predeterminado da configuración de implementación dun só inquilino ou incrustada.

`EngineAuthSpi` devolve, segundo `(tenant_id, name)`, o rol illado por inquilino, a base de datos e o límite máximo de expiración; a continuación verifica `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` e, se se supera, devolve `53300`.

A autenticación usa sempre SCRAM-SHA-256, e o verificador obtense de `TenantRole.credential` do rol. Se `rolvaliduntil` do rol (`TenantRole.valid_until_us`) xa expirou, tamén se rexeita con `28P01`; o cliente non pode distinguir entre unha contrasinal incorrecta e unhas credenciais caducadas. Tras o éxito, envíanse segundo a orde de PG 19 `server_version=19.0`, `server_version_num=190000`, a codificación, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` e `is_superuser`; despois envíanse `BackendKeyData` e o primeiro `ReadyForQuery`.

`SessionIdentity` escríbese unha única vez durante a autenticación e compártese como `Rc<SessionIdentity>` entre as sesións activas e as suspendidas; o nome da base de datos que contén é un nome sen prefixo, igual que `pg_database.datname` no directorio.

## Protocolo de consultas

As consultas sinxelas divídense segundo os puntos e comas de nivel superior usando o analizador léxico de `anydb_parser`; por iso, os puntos e comas dentro de comas, referencias de cifrón, comentarios ou cadeas con escape non se dividen erroneamente. Se unha instrución falla, detense o resto.

As consultas estendidas admiten `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` e `Sync`. Tras un erro, ignoranse os paquetes ata `Sync`; se `Execute` alcanza `max_row`, devólvese `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` devolve `25001` fóra dun bloque de transaccións e, dentro dunha, encárgalle ao executor que asocie a instantánea a todo o clúster.

## Desvío de replicación

A conexión `replication=database` non se transfere enteira á capa de replicación. Cada fragmento de consulta simple comproba antes se é un comando de replicación: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` e outros entran en `ReplHandlerSpi`; o resto segue sendo SQL. A mesma conexión pode executar sucesivamente `BEGIN`, `COPY ... TO STDOUT` e `START_REPLICATION`, para adaptarse a `CreateSubscription` e tablesync de PG 19.

O fluxo devolto por `START_REPLICATION` codifícase mediante `CopyBothResponse`, `CopyData`, `CopyDone` e `CommandComplete`, e ao mesmo tempo lense `StandbyStatusUpdate` enviado polo lado da subscrición.

## Tempo de espera esgotado

Os cinco GUC calcúlanse todos mediante `EffectiveTimeout::resolve(session, tenant, database, role)`; cada capa toma o valor mínimo distinto de cero. `0` só indica que esa capa non está configurada; non se pode desactivar o límite dunha capa superior; non hai un límite máximo global en tempo de execución.

| GUC | SQLSTATE | Nivel |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; só se cronometra durante a espera real por un bloqueo e, cando expira ao mesmo tempo que a instrución, ten prioridade |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

O tempo de espera esgotado, a cancelación e a desconexión activan primeiro `AbortToken` e despois chaman a `abort_and_rollback()` para liberar os bloqueos pesimistas e as transaccións non confirmadas.

Os límites superiores do inquilino, da base de datos e do rol escríbense no `SessionIdentity` inmutable durante o inicio de sesión; despois de cada `SET`, vólvense calcular segundo eses límites. Unha conexión xa autenticada debe volver iniciar sesión para detectar unha redución posterior dos límites dos metadatos.

A sesión tamén expón `anydb.on_conflict_defer_autoid` (por defecto `on`), ao que `SET`, `SHOW` e `RESET` responden directamente.

## Conexións inactivas

A sesión deshidrátase cando está en `ReadyForQuery('I')` e os búferes de lectura e escritura están baleiros:

- O socket e a compacta `PgIdleSession` gardanse en `anydb_net::IdleConnPool`; esta estrutura ten un límite de 112 bytes, e a información de autenticación compártese mediante `Rc<SessionIdentity>`, sen copiar a identidade;
- As conexións gardadas non conservan tarefas do executor, temporizadores nin rexistros de cancelación activos; só conservan en `IdleCancel` a orixe da interrupción e unha clave de tamaño fixo;
- `GucDelta` e `PrepTable` consérvanse mediante `Box` segundo a necesidade; durante a hibernación profunda serialízanse en `DehydratedOverlay` e descodifícanse ao reanudarse;
- Unha vez por segundo realízase unha varredura groseira para executar `idle_session_timeout`; cando hai coincidencia, recupérase a conexión e envíase `FATAL 57P05`;
- Cando a conexión volve ser lexible, recupérase do conxunto de inactivas, reabrese o executor, restáuranse os GUC e as sentenzas preparadas con nome, e continúa o procesamento dos paquetes. Tanto a ruta de recuperación como a de peche seguen usando `StreamCfg` do oínte, sen volver á configuración predeterminada.

Os sockets locais non teñen unha ruta de gardado, polo que `ServerCfg.idle_park` desactívase automaticamente para eles e a sesión permanece activa.

## Cancelación

As conexións activas gardan no `CancelRegistry` o MAC de tamaño fixo da clave. O protocolo 3.0 usa unha clave de 4 bytes; o protocolo 3.2 usa unha clave derivada de 16 bytes; todas as comprobacións realízanse en tempo constante.

As conexións inactivas non conservan entradas en `CancelRegistry`, senón só unha entrada gardada coa orixe da interrupción e unha clave de tamaño fixo: cando chega un `CancelRequest`, vólvese derivar e comparar segundo `pid`, `conn_epoch` e a versión do protocolo. A cancelación envíase mediante `CancelHub` ao núcleo ao que pertence a conexión, espertando a instrución en espera; as conexións gardadas reciben `57014` na seguinte varredura e péchanse.

## Seguridade da transmisión

- `Disabled`: sen certificado; `SSLRequest` responde con `N` e permítese o texto claro.
- `Allow`: o mesmo oínte acepta simultaneamente texto claro e TLS, admitindo tanto o inicio con `0x16` de TLS directo de PG 17 como a descarga de TLS no kernel.
- `Require`: o inicio con texto claro devolve `28000`; `require_tls` do inquilino tamén devolve `28000`.

O SNI transmíteo a capa de integración da transmisión durante `serve_conn`. O oínte actual de `pg/net` non expón o SNI; os puntos de entrada de produción usan o inquilino predeterminado ou `options`/o nome composto do rol para o enrutamento; nas probas, o SNI introdúcese directamente para sobrescribir a prioridade.

## Probas

As probas de integración usan conexións TCP e TLS reais de bucle de retorno, e implementan executores simulados para tres SPI:

- inicio, chegada repentina de parámetros, `user@tenant`, `options`, SNI, SCRAM e `28P01`;
- paralización ante erros en múltiples instrucións, campos completos de `ErrorResponse`, estado de consulta estendida `'E'` e recuperación mediante `Sync`, `PortalSuspended`;
- `replication=database` con mestura de SQL e comandos de replicación na mesma conexión;
- os cinco tempos de espera esgotados, os límites do inquilino, o contorno de valores nulos e o peche mediante FATAL;
- as dúas rutas de `CancelRequest` (activa e gardada), clave errónea, versións 3.0 e 3.2;
- gardado e recuperación de `IdleTcpSet`, restauración de GUC e sentenzas preparadas, e serialización da páxina de hibernación profunda;
- actualización a TLS, TLS directo e resposta `N` con `Disabled`.

Execución:

```text
cargo nextest run -p anydb_pg_server
```
