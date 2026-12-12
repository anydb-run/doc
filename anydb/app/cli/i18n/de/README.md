# anydb_cli

`anydb` ist der einheitliche CLI-Einstiegspunkt für anydb: sowohl ein interaktiver PostgreSQL-v3-Client in reinem Rust als auch ein All-in-One-Verwaltungswerkzeug für Tenant, Datenbank, Rolle, Replikation und Abrechnung. Der Binärname lautet `anydb`, der Crate-Name `anydb_cli`. Bewusst ohne Abhängigkeit von `app/embed`, damit parallel mit der eingebetteten Engine gebaut werden kann.

Die Protokollebene übernimmt direkt das Framing und die TLS-Übertragung aus [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) sowie die Startpakete, SCRAM-SHA-256, `RowDescription`- und `DataRow`-Codierung aus [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- und Inspektionsbefehle laufen über die PD HTTP API v2 – ein TiKV-Client-Runtime wird nicht benötigt.

## Merkmale

- Single-Core-`hio`-Runtime: Verbindungen, TLS und PD-HTTP-Anfragen werden auf dem aktuellen Kern abgearbeitet – kein threadübergreifender gemeinsamer Zustand.
- `clap_args` übernimmt die CLI-Parsung und unterstützt automatisch `--version` / `--help`; jeder Subkommando hat eine eigene Hilfeseite.
- `serde_nt` liest NestedText-Konfigurationen; die Priorität ist festgelegt als: CLI > Umgebungsvariablen > `.nt` > Standardwerte.
- Die Authentifizierung unterstützt Cleartext, MD5 und SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` und `--no-tls` steuern die Transportverschlüsselung; `--no-tls` hat höchste Priorität.
- Ergebnisse werden einheitlich als ausgerichtete Tabelle, CSV oder JSON ausgegeben; in JSON behalten Integer, Float und Boolean ihren nativen Typ, der Rest wird als String ausgegeben.
- Wenn der Server `42501` zurückgibt, beendet sich der Prozess mit nicht-null-Code und gibt einen handlungsorientierten HINWEIS aus.

## Build und Ausführung

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Sie können es auch direkt ausführen:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale Optionen

| Option | Beschreibung |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-Adresse, Standard: `127.0.0.1` |
| `--port <PORT>` | Port, Standard: `5432` |
| `--user <USER>` | Anmelde-Rolle, kann als `role@tenant` angegeben werden |
| `--password <PASSWORD>` | Passwort; wird bei weggelassenem Wert `PGPASSWORD` gelesen |
| `--database <DATABASE>` | Zieldatenbank |
| `--tenant <TENANT>` | Sitzungstenant; hat Vorrang vor dem Tenant in `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Keyspace-Präfix der API v2, Standard: `anydb` |
| `--pd <PD>` | PD-HTTP-Adresse, Standard: `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Erzwingt Klartext, ignoriert `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, Standard: `table` |
| `--config <PATH>` | Liest die `.nt`-Konfigurationsdatei |

Ein explizit angegebener `--keyspace-prefix` wird als Startparameter `keyspace` an anydbd übermittelt und steht gleichzeitig den Unterbefehlen `keyspace` / `doctor` für den Zugriff auf die PD API v2 zur Verfügung.

Die Anmelde-Routierung richtet sich nach `pg/server`:

1. `--tenant` wird über den Startparameter `tenant` sowie `options=-c tenant=...` übergeben.
2. `--user role@tenant` übergibt den zusammengesetzten Rollennamen direkt an den Server zur Auflösung.
3. TLS SNI verwendet `--host`; werden Zertifikate gemäß der Konvention `<tenant>.domain` überschrieben, ermittelt der Server den Tenant anhand des am weitesten links stehenden Labels.

## Konfigurationsdatei

Beispiel für eine NestedText-Konfiguration:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` wird nur dann als Fallback für `statement_timeout` herangezogen, wenn bei `tenant create` / `tenant set-timeout` kein Timeout-Parameter explizit angegeben wurde. Die CLI setzt keine globale Obergrenze; die endgültige Begrenzung ergibt sich aus dem kleinsten nicht-null-Wert der vier Ebenen Tenant, Datenbank, Rolle und Sitzung.

## Unterbefehle

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kann mehrfach angegeben werden. Im interaktiven Modus beendet `;` eine Anweisung; `\q`, `quit` und `exit` beenden die Sitzung. `RowDescription` und `DataRow` werden direkt von der Protokollebene geparst; im Tabellenmodus werden die Zeilen gesammelt, um die Spaltenbreiten zu berechnen. CSV / JSON werden ebenfalls unterstützt.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` führt standardmäßig nur den Load-Vorgang aus; fehlt der Keyspace, wird mit `--auto-create` ein `POST /pd/api/v2/keyspaces` angefordert. `state` liefert bei einem Zustand, der nicht `ENABLED` ist, einen von null verschiedenen Exit-Code.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` führt in der aktuellen Sitzung `SET anydb.tenant` aus; nach dem Beenden des Prozesses wird die Einstellung nicht aufrechterhalten. In nachfolgenden Befehlen muss `--tenant acme` explizit übergeben werden.

Timeout-Parameter unterstützen die Suffixe `ms`, `s`, `m`, `h`, `d` und erzeugen `CREATE TENANT ... WITH (...)` oder `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Überschreitet `SET` die Obergrenze des aktuellen Tenants oder setzt die Obergrenze innerhalb des Tenants auf `0`, gibt der Server `42501` zurück. Die CLI zeigt den Fehler unverändert an und empfiehlt, den Wert zu senken oder den `TenantAdmin` zu kontaktieren. Mit `RESET` übernehmen die untergeordneten Ebenen wieder die Obergrenze des Tenants.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollen werden in `SYS_META_ROLE` (physikalische Tabelle 14) gespeichert und nach Tenant isoliert; Rollen mit demselben Namen sind in anderen Tenants nicht sichtbar. Auch `--conn-limit` und die Timeout-Obergrenzen unterliegen der Obergrenze des Tenants.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` führt Keyset-Pagination gemäß `ORDER BY <pk>` durch (`WHERE (pk...) > (last_pk...)`), berechnet zeilenweise und streamend einen deterministischen 256-Bit-XOF-Hash (`ihash`) bei O(1)-Speicherverbrauch. Jeder Block vergleicht Zeilenanzahl und Hash; bei der ersten Abweichung wird die Anzahl der bereits verifizierten Zeilen ausgegeben und ein nicht-null Exit-Code zurückgegeben. `--sslmode` / `--no-tls` wirkt sich auf beide Seiten gleichzeitig aus.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Lesezugriffe auf `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` und `pg_billing_usage_daily`. `export` wechselt automatisch auf CSV, wenn das globale Format `table` ist; mit `--format json` kann JSON exportiert werden.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Prüft nacheinander die PD-Version, den API-v2-KeySpace-Status, die Region-Anzahl, die Store-Liste (inkl. `slow_score`, sofern von PD bereitgestellt) sowie die Klartext-Konnektivität und die `SSLRequest`-Antwort am PostgreSQL-Port. Gibt einen nicht-null Exit-Code zurück, wenn die Erkennung von PD, TiKV (Region-Anzahl oder Store-Status) oder PostgreSQL fehlschlägt oder wenn der KeySpace fehlt, nicht aktiviert ist, ein Store offline ist, ein Tombstone vorliegt oder `slow_score` den Wert 1 überschreitet – die vollständigen Diagnoseergebnisse werden dennoch ausgegeben.

## TLS-Hinweise

- `disable`: sendet ausschließlich ein Klartext-`StartupMessage`.
- `allow`: sendet zunächst ein Klartext-`StartupMessage`; lehnt der Server ab (z. B. `28000`), wird neu verbunden und per `SSLRequest` auf TLS umgestellt. Konsistent mit libpq.
- `prefer`: sendet zunächst `SSLRequest`; akzeptiert der Server, wird auf TLS umgestellt, andernfalls (Ablehnung oder Handshake-Fehlschlag) auf Klartext zurückgefallen.
- `require`: TLS-Upgrade ist zwingend, Zertifikate werden jedoch nicht validiert (Semantik identisch mit libpq).
- `verify-ca`: validiert die Zertifikatskette, aber nicht den Hostnamen; `verify-full`: validiert Zertifikatskette und Hostnamen. Wurzelzertifikate werden zuerst aus `SSL_CERT_FILE` gelesen; andernfalls werden gängige System-Bundles (Pfade für Debian, RHEL, Alpine usw.) nacheinander abgefragt, als letztes Fallback dient das Verzeichnis `SSL_CERT_DIR`.

## Bekannte Einschränkungen

- `repl slot-status` gibt die rohe LSN von `pg_replication_slots` aus; die End-to-End-Latenz von `pgoutput` und der TiKV-`ResolvedTs` erfordern eine direkte Verbindung zur TiKV/CDC-Laufzeit – diese CLI stellt eine solche Verbindung nicht her.
- `doctor` meldet PD, KeySpace, Gesamt-Region-Anzahl, Store-Gesundheit (inkl. von PD offengelegtem `slow_score`) und PG-Port-Erreichbarkeit; die Region-Verteilung und Hotspots je Tabelle erfordern zusätzliche PD-Statistik-Schnittstellen.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testabdeckung:

- `clap_args`-Parsing, `serde_nt`-Konfigurationspriorität, `--sslmode` / `--no-tls` sowie Formatierung des `role@tenant`-Ziels.
- SQL-Generierung, Laufzeit-Parsing, JSON/CSV-Formatierung und Hash-Blocklogik.
- Leichtgewichtiges Mock-PG-Wire-Responder auf Basis eines `pg/net`-Listeners: Klartext- und SCRAM-SHA-256-Authentifizierung, `shell -c`, `billing current`, wörtliche DDL-Prüfung für `tenant create` sowie `42501`-Durchreichung.
- `sslmode=allow` stellt nach Ablehnung des Klartexts mit `28000` neu auf TLS um; die Verbindung bleibt nach einem Fehler in `hash_page` wiederverwendbar.
- Simuliert PD- und PG-Endpunkte und verifiziert, dass `doctor` bei offline bzw. hoch belasteten Stores, fehlender Region-Anzahl oder abgelehntem erforderlichen TLS einen nicht-null Exit-Code zurückgibt.
