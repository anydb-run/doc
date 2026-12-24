# anydb_pg_server

Màquina d'estats de les sessions de PostgreSQL 19 d'anydb: autenticació i inici de sessió, desviació dels protocols SQL i de replicació, cinc tipus de temps d'espera exhaurits i estacionament de connexions inactives.

## Quins problemes resol

`pg/net` només gestiona l'intercanvi de bytes i la negociació TLS; l'engine només exposa les interfícies SQL i de replicació; entre ambdues coses falta una capa de màquina d'estats del protocol. Aquest crate cobreix aquest nivell: interpreta `StartupMessage` com a sol·licitud d'autenticació, completa la negociació SCRAM-SHA-256 mitjançant el ruteig per organització i, a continuació, despiga els missatges posteriors per sintaxi cap a `SqlSessionSpi` o `ReplHandlerSpi`.

La sessió roman sempre en el nucli `hio` que ha acceptat la connexió. En temps d'execució no hi ha bloquejos entre nuclis, operacions atòmiques ni estat de sessió compartit; les connexions inactives no conserven ni tasques ni temporitzadors.

## Arquitectura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadades d'organització, base de dades i rol
      |
      +-- SqlSessionSpi      consultes simples, consultes esteses, execució i desfer
      +-- ReplHandlerSpi     comandes replication=database i fluxos CopyBoth
```

`Server<S, R, A>` parametritza tres SPI: `S` executa SQL, `R` gestiona la replicació i `A` analitza les metadades d'inici de sessió i comprova les quotes de connexió. A més, `SessionOpenSpi` crea les instàncies de `S` i `R` després que l'autenticació tingui èxit.

`Server::stat()` retorna el `ServerStat` d'aquest nucli, on `active()` indica el nombre de sessions registrades i `idle()` el nombre de connexions estacionades; tots dos són recomptadors de tipus `Cell` i el component de gestió del mateix reactor els pot llegir directament.

## Aturada elegant

Quan es rep `stop`, la tasca d'acceptació s'acaba i `Server::run` executa aquests passos:

1. extreu cada connexió de la taula d'inactivitat, envia `FATAL 57P01` (`terminating connection due to administrator command`), la tanca i allibera el ressalt;
2. espera, durant `ServerCfg::shutdown_grace` (30 segons per defecte), que les sessions actives acabin;
3. quan s'exhaurix el temps, crida `CancelRegistry::abort_all` a les sessions que encara estiguin registrades perquè els executors desfagin les operacions;
4. les sessions que esperen entre dos fotogrames també escolten el senyal d'interrupció, de manera que l'aturada o la cancel·lació poden despertar la lectura i fer que desfacin primer les operacions; les sessions que continuïn bloquejades són cancel·lades pel gestor de tasques, cosa que garanteix que l'aturada no esperi indefinidament.

## Ús

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Es construeix una vegada per nucli; CancelCfg és opcional i serveix per gestionar CancelRequest entre nuclis.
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
  // El cridant configura i vincula el listener mitjançant net; vegeu examples i les proves d'integració.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` converteix `Disabled` en «sense certificat, amb resposta `N` a `SSLRequest`»; en el cas de `Require`, ajorna el rebuig fins a la fase del paquet d'inici, de manera que es pot retornar `28000` al client en lloc de tallar directament la connexió.

## Inici i inici de sessió

`StartupMessage` accepta `user`, `database`, `options`, `org` i `replication=database`.

La versió principal ha de ser 3; si la versió secundària és superior a 3.2, es redueix a 3.2 i primer s'envia `NegotiateProtocolVersion`. Els paràmetres d'inici desconeguts que comencen per `_pq_.` també es retornen mitjançant aquest missatge, de manera que el client pot determinar quines extensions de protocol no s'han acceptat.

La font de l'organització es resol per prioritat:

1. El `<org>.domain` del SNI TLS;
2. `options -c org=...` o `-c anydb.org=...`;
3. Nom de rol compost `<role>@<org>`;
4. Organització per defecte de la configuració d'organització única o desplegament integrat.

`EngineAuthSpi` retorna per `(org_id, name)` els rols, les bases de dades i els límits de temps aïllats per organització; a continuació, validitza `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` i retorna `53300` en cas d'excediment.

L'autenticació utilitza sempre SCRAM-SHA-256; el verificador prové del `OrgRole.credential` del rol. Si el `rolvaliduntil` del rol (`OrgRole.valid_until_us`) ha caducat, es rebutja igualment amb `28P01`; el client no pot distingir entre un error de contrasenya i credencials caducades. En cas d'èxit, s'envia en l'ordre PG 19: `server_version=19.0`, `server_version_num=190000`, codificació, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` i `is_superuser`, a continuació `BackendKeyData` i el primer `ReadyForQuery`.

`SessionIdentity` s'escriu una sola vegada durant l'autenticació i es comparteix com a `Rc<SessionIdentity>` entre sessions actives i estacionades; el nom de la base de dades que conté és un nom nu, coincident amb `pg_database.datname` al catàleg.

## Protocol de consulta

Les consultes simples es divideixen segons els punts i coma del nivell superior; aquesta divisió utilitza el lèxic de `anydb_parser`, de manera que els punts i coma continguts en citacions, referències amb dòlars, comentaris o cadenes amb escapament no es divideixen per error. Si una instrucció genera un error, s'interrompen les instruccions posteriors.

Les consultes esteses admeten `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` i `Sync`. En cas d'error, s'ignoren els paquets fins a trobar un `Sync`; quan `Execute` arriba a `max_row`, es retorna `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` retorna `25001` fora d'un bloc de transacció i, dins d'una transacció, delega a l'executor l'associació d'un instantani per a tot el clúster.

## Desviació de replicació

Una connexió amb `replication=database` no es trasllada íntegrament a la capa de replicació. Cada fragment de consulta simple es comprova primer per determinar si és un comandament de replicació: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` i altres passen a `ReplHandlerSpi`; la resta continua sent SQL. La mateixa connexió pot executar successivament `BEGIN`, `COPY ... TO STDOUT` i `START_REPLICATION`, adaptant-se a `CreateSubscription` i tablesync de PG 19.

El flux que retorna `START_REPLICATION` es codifica amb `CopyBothResponse`, `CopyData`, `CopyDone` i `CommandComplete`, i alhora es llegeixen els `StandbyStatusUpdate` enviats pel costat de subscripció.

## Temps d'espera

Els cinc GUC es calculen tots mitjançant `EffectiveTimeout::resolve(session, org, database, role)`; cada capa pren el mínim valor no nul. El `0` només indica que aquesta capa no té cap límit establert; no es pot utilitzar per desactivar el límit d'una capa superior. No hi ha cap límit dur global en temps d'execució.

| GUC | SQLSTATE | Nivell |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; només compta el temps durant l'espera real d'un bloqueig i, quan expira al mateix moment que l'instrucció, té prioritat |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Els temps d'espera, les cancel·lacions i les desconnexions activen primer `AbortToken` i després invoquen `abort_and_rollback()` per alliberar els bloquejos pessimistes i les transaccions no confirmades.

Els límits d'organització, base de dades i rol s'escriuen en el `SessionIdentity` immutable en el moment de l'autenticació; després de cada `SET` es resolen de nou contra aquests límits. Una connexió ja autenticada que ha de detectar un abaixament posterior d'un límit de metadades necessita tornar a autenticar-se.

La sessió també exposa `anydb.on_conflict_defer_autoid` (per defecte `on`), que respon directament mitjançant `SET`, `SHOW` i `RESET`.

## Connexions inactives

Una sessió es deshidrata quan rep `ReadyForQuery('I')` i els búfers de lectura i escriptura estan buits:

- el sòcol i un `PgIdleSession` compacte s'aturen dins d'`anydb_net::IdleConnPool`; aquesta estructura té un límit màxim de 112 bytes, i la informació d'autenticació es comparteix mitjançant `Rc<SessionIdentity>` sense copiar la identitat;
- les connexions aturades no conserven tasques d'execució, temporitzadors ni registres d'anul·lació actius; només es conserven a `IdleCancel` l'origen de l'anul·lació i una clau de longitud fixa;
- `GucDelta` i `PrepTable` es mantenen amb `Box` segons calgui; durant l'hibernació profunda, es serialitzen com a `DehydratedOverlay` i es deserialitzen en reprendre's;
- una vegada per segon s'executa un escaneig groser de `idle_session_timeout`; si coincideix, es recupera la connexió i s'envia `FATAL 57P05`;
- quan la connexió torna a ser llegible, es recupera del conjunt d'inactivitat, es reobre l'executor, es restableixen els GUC i els noms de les instruccions preparades, i després es continua processant el paquet. Tant la recuperació com el tancament continuen utilitzant `StreamCfg` del monitor, sense tornar a la configuració predeterminada.

els sòcols locals no tenen cap ruta d'aturada; per tant, `ServerCfg.idle_park` es desactiva automàticament per a ells i les sessions es mantenen actives.

## Cancel·lació

les connexions actives guarden a `CancelRegistry` un MAC de longitud fixa de la clau. El protocol 3.0 utilitza una clau de 4 bytes, mentre que el protocol 3.2 utilitza una clau derivada de 16 bytes; totes les verificacions es fan en temps constant.

les connexions inactives no conserven cap entrada a `CancelRegistry`, sinó només una entrada d'aturada que conté l'origen de l'anul·lació i una clau de longitud fixa: quan arriba un `CancelRequest`, es torna a derivar i comparar segons `pid`, `conn_epoch` i la versió del protocol. La cancel·lació es lliura a través de `CancelHub` al nucli al qual pertany la connexió i desperta l'instrucció que estava esperant; les connexions aturades reben `57014` durant l'escaneig següent i es tanquen.

## Seguretat de la transmissió

- `Disabled`: sense certificat; `SSLRequest` respon amb `N` i s'accepta text en clar.
- `Allow`: el mateix monitor accepta tant text en clar com TLS, i admet l'inici amb `0x16` de TLS directe de PG 17 i la descàrrega de TLS del nucli.
- `Require`: un inici en text pla retorna `28000`; el `require_tls` de l'organització també retorna `28000`.

El SNI el passa la part integradora de transports a `serve_conn`. L'escoltador actual de `pg/net` no exposa el SNI; l'entrada de producció utilitza l'organització per defecte o `options`/nom de rol compost per completar el ruteig; els tests passen el SNI directament per exercir les prioritats.

## Proves

les proves d'integració utilitzen connexions TCP i TLS reals de bucle local i implementen executors simulats per a tres SPI:

- Inici, ráfaga de paràmetres, `user@org`, `options`, SNI, SCRAM i `28P01`;
- parada en cas d'error amb múltiples instruccions, camps complets de `ErrorResponse`, estat d'extensió de consulta `'E'` i recuperació amb `Sync`, així com `PortalSuspended`;
- una mateixa connexió amb `replication=database` combina SQL i comandaments de replicació;
- Els cinc temporitzadors, límits de l'organització i circumvalació de valors nuls, tancament FATAL;
- les dues rutes de `CancelRequest`, activa i aturada, claus errònies, i versions 3.0 i 3.2;
- aturada i recuperació d'`IdleTcpSet`, restabliment dels GUC i de les instruccions preparades, i serialització de la pàgina d'hibernació profunda;
- actualització a TLS, TLS directe i resposta `N` de `Disabled`.

Execució:

```text
cargo nextest run -p anydb_pg_server
```
