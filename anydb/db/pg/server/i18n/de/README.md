# anydb_pg_server

Zustandsmaschine für PostgreSQL-19-Sitzungen in anydb: Authentifizierung und Anmeldung, Aufteilung von SQL- und Replikationsprotokollen, fünf Timeout-Arten, Parken inaktiver Verbindungen.

## Welches Problem wird gelöst?

`pg/net` ist ausschließlich für den Empfang und die Übertragung von Bytes sowie für den TLS-Handshake zuständig; die Engine stellt lediglich SQL- und Replikationsschnittstellen bereit. Dazwischen fehlt noch eine Protokoll-Zustandsmaschine. Dieses Crate ergänzt genau diese Ebene: Es analysiert `StartupMessage` als Anmeldeanfrage, führt über den Tenant-Routing die SCRAM-SHA-256-Authentifizierung durch und leitet nachfolgende Nachrichten entsprechend ihrer Syntax an `SqlSessionSpi` oder `ReplHandlerSpi` weiter.

Eine Sitzung verbleibt stets auf dem `hio`-Kern, der die Verbindung angenommen hat. Zur Laufzeit gibt es keine kernübergreifenden Sperren, atomaren Zähler oder gemeinsam genutzten Sitzungszustand; für inaktive Verbindungen werden weder Aufgaben noch Timer beibehalten.

## Architektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> Metadaten zu Tenants, Datenbanken und Rollen
      |
      +-- SqlSessionSpi      einfache Abfragen, erweiterte Abfragen, Ausführung und Rollback
      +-- ReplHandlerSpi     replication=database-Befehle und CopyBoth-Streams
```

`Server<S, R, A>` ist über drei generische SPIs parametrisiert: `S` führt SQL aus, `R` verarbeitet Replikation und `A` analysiert Anmeldemetadaten und prüft Verbindungsquoten. `SessionOpenSpi` erstellt nach erfolgreicher Authentifizierung die Instanzen von `S` und `R`.

`Server::stat()` gibt den `ServerStat` des jeweiligen Kerns zurück. Darin bezeichnet `active()` die Anzahl registrierter Sitzungen und `idle()` die Anzahl geparkter Verbindungen; beides sind `Cell`-Zähler, die vom Management-Endpunkt auf demselben Reactor direkt gelesen werden können.

## Sauberes Herunterfahren

Nach einem Treffer von `stop` beendet der Annahmetask seinen Betrieb. `Server::run` führt nacheinander Folgendes aus:

1. Es nimmt jede Verbindung aus der Tabelle der inaktiven Verbindungen, sendet `FATAL 57P01` (`terminating connection due to administrator command`), schließt die Verbindung und gibt den Slot frei;
2. es wartet innerhalb von `ServerCfg::shutdown_grace` (standardmäßig 30 Sekunden), bis aktive Sitzungen ihre Arbeit abgeschlossen haben;
3. nach Ablauf der Wartezeit ruft es bei noch registrierten Sitzungen `CancelRegistry::abort_all` auf, damit die Ausführer ein Rollback durchführen;
4. Sitzungen, die zwischen zwei Frames warten, überwachen ebenfalls Abbruch-Token. Dadurch können Herunterfahren oder Abbrüche Lesevorgänge wecken und zunächst ein Rollback erzwingen. Sitzungen, die weiterhin blockiert sind, werden über den Task-Handle abgebrochen, sodass das Herunterfahren nicht unendlich wartet.

## Verwendung

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Pro Kern einmal instanziieren; CancelCfg ist optional und dient für kernübergreifende CancelRequest.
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
  // Der Listener wird vom Aufrufer mittels net-Konfiguration gebunden; siehe examples und Integrationstests.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` wandelt `Disabled` in „kein Zertifikat, `SSLRequest` antwortet mit `N`" um. Bei `Require` wird die Ablehnung bis zur Startpaketphase hinausgezögert, sodass dem Client `28000` anstelle einer direkten Trennung zurückgegeben werden kann.

## Start und Anmeldung

`StartupMessage` unterstützt `user`, `database`, `options`, `tenant` sowie `replication=database`.

Die Hauptversion muss 3 sein; bei einer Nebenversion über 3.2 wird auf 3.2 zurückgegriffen und zunächst `NegotiateProtocolVersion` gesendet. Unbekannte Startparameter, die mit `_pq_.` beginnen, werden ebenfalls über diese Nachricht zurückgemeldet, sodass der Client erkennen kann, welche Protokollerweiterungen nicht akzeptiert wurden.

Die Herkunft des Tenants wird nach folgender Priorität aufgelöst:

1. `<tenant>.domain` aus TLS SNI;
2. `options -c tenant=...` oder `-c anydb.tenant=...`;
3. zusammengesetzter Rollenname `<role>@<tenant>`;
4. der Standardtenant aus der Konfiguration für Single-Tenant- oder eingebettete Bereitstellungen.

`EngineAuthSpi` gibt zu `(tenant_id, name)` die für den Tenant isolierten Rollen, Datenbanken und Timeout-Obergrenzen zurück. Anschließend wird `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` geprüft; bei Überschreitung wird `53300` zurückgegeben.

Die Authentifizierung erfolgt stets über SCRAM-SHA-256; der Prüfsummen-Substring stammt aus `TenantRole.credential` der Rolle. Ist `rolvaliduntil` der Rolle (`TenantRole.valid_until_us`) abgelaufen, erfolgt ebenfalls eine Ablehnung mit `28P01`. Der Client kann daraus nicht erkennen, ob das Passwort falsch oder die Anmeldedaten abgelaufen sind. Bei Erfolg werden in der Reihenfolge von PG 19 `server_version=19.0`, `server_version_num=190000`, die Kodierung, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` und `is_superuser` gesendet, gefolgt von `BackendKeyData` und dem ersten `ReadyForQuery`.

`SessionIdentity` wird bei der Authentifizierung einmalig geschrieben und als `Rc<SessionIdentity>` zwischen aktiven und geparkten Sitzungen geteilt. Der darin enthaltene Datenbankname ist ein reiner Name und entspricht `pg_database.datname` im Katalog.

## Abfrageprotokoll

Einfache Abfragen werden anhand des Semikolons auf der obersten Ebene aufgeteilt. Dafür wird der Lexer von `anydb_parser` verwendet, sodass Semikolons innerhalb von Anführungszeichen, Dollar-Referenzen, Kommentaren und escapeden Zeichenketten nicht fälschlich als Trennzeichen interpretiert werden. Ein Fehler in einer einzelnen Anweisung stoppt die nachfolgenden Anweisungen.

Erweiterte Abfragen unterstützen `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` und `Sync`. Nach einem Fehler werden Nachrichten bis zum nächsten `Sync` ignoriert; erreicht `Execute` die Grenze `max_row`, wird `PortalSuspended` zurückgegeben.

`SET TRANSACTION SNAPSHOT '<id>'` gibt außerhalb eines Transaktionsblocks `25001` zurück; innerhalb einer Transaktion wird die Anfrage an den Ausführer weitergeleitet, um den Snapshot für den gesamten Cluster zu verknüpfen.

## Aufteilung der Replikation

`replication=database`-Verbindungen werden nicht vollständig an die Replikationsschicht übergeben. Jedes einfache Abfragefragment wird zunächst darauf geprüft, ob es sich um einen Replikationsbefehl handelt: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` usw. gelangen in `ReplHandlerSpi`, während alle übrigen weiterhin als SQL behandelt werden. Dieselbe Verbindung kann nacheinander `BEGIN`, `COPY ... TO STDOUT` und `START_REPLICATION` ausführen, um `CreateSubscription` und tablesync in PG 19 zu unterstützen.

Der von `START_REPLICATION` zurückgegebene Stream wird mit `CopyBothResponse`, `CopyData`, `CopyDone` und `CommandComplete` kodiert, während gleichzeitig vom Abonnenten gesendete `StandbyStatusUpdate`-Nachrichten gelesen werden.

## Timeouts

Alle fünf GUCs werden durch `EffectiveTimeout::resolve(session, tenant, database, role)` berechnet, wobei jede Schicht den kleinsten von null verschiedenen Wert übernimmt. `0` bedeutet lediglich, dass für diese Schicht kein Wert festgelegt wurde; es kann keine Obergrenze einer übergeordneten Schicht deaktivieren. Es gibt keine globale Obergrenze zur Laufzeit.

| GUC | SQLSTATE | Ebene |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, Zeiterfassung nur während des tatsächlichen Wartens auf eine Sperre; bei gleichzeitigem Ablauf mit der Anweisung hat sie Vorrang |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Bei Timeouts, Abbrüchen und Verbindungsunterbrechungen wird zunächst ein `AbortToken` ausgelöst, anschließend wird `abort_and_rollback()` aufgerufen, um pessimistische Sperren und nicht committete Transaktionen freizugeben.

Die Obergrenzen für Mandant, Datenbank und Rolle werden beim Anmelden in das unveränderliche `SessionIdentity` geschrieben; nach jedem `SET` werden sie anhand dieser Obergrenzen neu berechnet. Bereits authentifizierte Verbindungen müssen sich erneut anmelden, um nachträglich gesenkte Metadaten-Obergrenzen zu übernehmen.

Die Sitzung stellt außerdem `anydb.on_conflict_defer_autoid` (Standard: `on`) bereit, das direkt durch `SET`, `SHOW` und `RESET` abgefragt wird.

## Inaktive Verbindungen

Eine Sitzung wird dehydriert, wenn sie sich im Zustand `ReadyForQuery('I')` befindet und sowohl Lese- als auch Schreibpuffer leer sind:

- Der Socket wird zusammen mit dem kompakten `PgIdleSession` im `anydb_net::IdleConnPool` abgelegt. Diese Struktur ist auf maximal 112 Bytes begrenzt; Authentifizierungsinformationen werden mittels `Rc<SessionIdentity>` gemeinsam genutzt, ohne die Identität zu kopieren;
- Abgelegte Verbindungen behalten keine Executor-Aufgaben, Timer oder registrierten Abbrüche mehr; in `IdleCancel` werden lediglich die Abbruchquelle und ein Schlüssel fester Länge gespeichert;
- `GucDelta` und `PrepTable` werden mittels `Box` bei Bedarf gehalten; im tiefen Ruhezustand werden sie in `DehydratedOverlay` serialisiert und bei der Wiederherstellung erneut dekodiert;
- Einmal pro Sekunde wird ein grober Scan durchgeführt, um `idle_session_timeout` auszuführen. Bei Treffer wird die Verbindung wiederhergestellt und `FATAL 57P05` gesendet;
- Sobald die Verbindung wieder lesbar ist, wird sie aus der Sammlung inaktiver Verbindungen entnommen, der Executor erneut geöffnet, GUCs und benannte vorbereitete Anweisungen wiederhergestellt und die Weiterverarbeitung von Nachrichten fortgesetzt. Für den Wiederherstellungs- und Schließvorgang wird weiterhin die `StreamCfg` des Listeners verwendet; auf die Standardkonfiguration wird nicht zurückgegriffen.

Für lokale Sockets gibt es keinen Ablegepfad. Daher wird `ServerCfg.idle_park` für sie automatisch deaktiviert, und die Sitzung bleibt aktiv.

## Abbruch

Aktive Verbindungen speichern in der `CancelRegistry` einen MAC mit fester Länge des Schlüssels. Protokoll 3.0 verwendet einen 4-Byte-Schlüssel, Protokoll 3.2 einen daraus abgeleiteten 16-Byte-Schlüssel; die Prüfungen erfolgen stets in konstanter Zeit.

Inaktive Verbindungen behalten keinen Eintrag in der `CancelRegistry`, sondern lediglich einen Ablegeeintrag mit Abbruchquelle und Schlüssel fester Länge: Nach Eingang einer `CancelRequest` werden Schlüssel anhand von `pid`, `conn_epoch` und Protokollversion neu abgeleitet und verglichen. Der Abbruch wird über `CancelHub` an den zur Verbindung gehörenden Kern weitergeleitet und weckt die wartende Anweisung; abgelegte Verbindungen erhalten bei der nächsten Scanrunde `57014` und werden geschlossen.

## Transportsicherheit

- `Disabled`: Keine Zertifikate; auf `SSLRequest` wird mit `N` geantwortet, Klartext wird akzeptiert.
- `Allow`: Derselbe Listener akzeptiert sowohl Klartext als auch TLS und unterstützt sowohl den für PG 17 direkten TLS-Start mit `0x16` als auch TLS-Offloading im Kernel.
- `Require`: Ein Start mit Klartext führt zu `28000`; bei Mandanten mit `require_tls` wird ebenfalls `28000` zurückgegeben.

SNI wird vom Transport-Integrationsmodul beim Aufruf von `serve_conn` übergeben. Der aktuelle Listener von `pg/net` gibt SNI nicht weiter; Produktions-Endpunkte verwenden den Standardmandanten oder `options`/zusammengesetzte Rollennamen für die Weiterleitung; in Tests kann SNI direkt übergeben werden, um die Priorität zu überschreiben.

## Tests

Die Integrationstests verwenden echte TCP- und TLS-Verbindungen über die Loopback-Schnittstelle und stellen simulierte Executor für drei SPIs bereit:

- Start, plötzliches Eintreffen von Parametern, `user@tenant`, `options`, SNI, SCRAM und `28P01`;
- Abbruch bei Fehlern in mehrzeiligen Anweisungen, vollständige Felder von `ErrorResponse`, Erweiterungsabfragen im Zustand `'E'` und Wiederherstellung mittels `Sync`, `PortalSuspended`;
- Gemischte Ausführung von SQL und Replikationsbefehlen auf derselben Verbindung mit `replication=database`;
- Alle fünf Timeouts, Mandanten-Obergrenzen und das Umgehen von Nullwerten, Schließung durch FATAL;
- Die beiden Pfade für `CancelRequest` – aktiv und abgelegt –, fehlerhafte Schlüssel sowie Protokoll 3.0 und 3.2;
- Ablegen und Wiederherstellen von `IdleTcpSet`, Wiederherstellung von GUCs und vorbereiteten Anweisungen, Serialisierung der tiefen Ruhezustandsseite;
- TLS-Aufrüstung, direkter TLS-Einsatz und `Disabled` mit Antwort `N`.

Ausführung:

```text
cargo nextest run -p anydb_pg_server
```
