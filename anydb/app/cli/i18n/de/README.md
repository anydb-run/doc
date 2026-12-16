# anydb_cli

`anydb` ist der einheitliche Befehlszeilen-Eingabepunkt für anydb: Er dient sowohl als reiner Rust-Interaktiv-Client für PostgreSQL v3 als auch als zentrales Verwaltungstool für Organisationen, Datenbanken, Rollen, Replikation und Abrechnung. Die Binary heißt `anydb`, das Crate heißt `anydb_cli`, und es verzichtet bewusst auf eine Abhängigkeit von `app/embed`, damit es parallel mit der eingebetteten Engine gebaut werden kann.

Die Protokollebene wiederverwendet die Framing- und TLS-Transportmechanismen aus [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) sowie das Kodierungs- und Dekodierungsverfahren für Startpakete, SCRAM-SHA-256, `RowDescription` und `DataRow` aus [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- und Health-Check-Befehle werden über die PD HTTP API v2 abgerufen und erfordern kein Starten der TiKV-Client-Laufzeitumgebung.

## Funktionen

- Die Einkern-`hio`-Laufzeitumgebung verarbeitet Verbindungen, TLS und PD-HTTP-Anfragen ausschließlich auf dem aktuellen Kern, ohne gemeinsame Zustände zwischen Threads.
- `clap_args` übernimmt das Parsen der Befehlszeilenargumente und unterstützt automatisch `--version` / `--help`; jeder Subbefehl verfügt über eine eigene dedizierte Hilfeseite.
- `serde_nt` liest NestedText-Konfigurationen; die Priorität ist festgelegt als Befehlszeile > Umgebungsvariablen > `.nt` > Standardwerte.
- Die Authentifizierung unterstützt Klartext, MD5 und SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` und `--no-tls` steuern die Transportsicherheit; `--no-tls` hat die höchste Priorität.
- Ergebnisse werden einheitlich als ausgerichtete Tabellen, CSV oder JSON ausgegeben; in JSON behalten Ganzzahlen, Gleitkommazahlen und boolesche Werte ihren nativen Typ, während alle anderen Werte als Strings ausgegeben werden.
- Wenn der Server `42501` zurückgibt, wird der Prozess mit einem von null verschiedenen Exit-Code beendet und ein handlungsorientierter HINT ausgegeben.

## Bauen und Ausführen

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
| `--host <HOST>` | PostgreSQL / anydbd-Adresse, Standardwert `127.0.0.1` |
| `--port <PORT>` | Port, Standardwert `5432` |
| `--user <USER>` | Anmelde-Rolle, die als `role@org` angegeben werden kann |
| `--password <PASSWORD>` | Passwort; wenn nicht angegeben, wird `PGPASSWORD` gelesen |
| `--database <DATABASE>` | Ziel-Datenbank |
| `--org <ORG>` | Sitzungs-Organisation; hat Vorrang vor der Organisation in `role@org` |
| `--keyspace-prefix <PREFIX>` | Keyspace-Präfix für API v2, Standardwert `anydb` |
| `--pd <PD>` | PD-HTTP-Adresse, Standardwert `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Erzwingt Klartext, wobei `sslmode` ignoriert wird |
| `--format <FORMAT>` | `table`, `json`, `csv`; Standard: `table` |
| `--config <PATH>` | Liest eine `.nt`-Konfigurationsdatei |

Ein explizit angegebenes `--keyspace-prefix` wird an anydbd als Startparameter `keyspace` übergeben und gleichzeitig von den Unterkommandos `keyspace` / `doctor` zum Zugriff auf die PD API v2 verwendet.

Die Anmelde-Routing-Logik ist an `pg/server` ausgerichtet:

1. `--org` wird über den Startparameter `org` und `options=-c org=...` übergeben.
2. `--user role@org` übergibt den zusammengesetzten Rollennamen direkt an den Server zur Auflösung.
3. TLS SNI verwendet `--host`; wenn ein Zertifikat die Konvention `<org>.domain` überschreibt, löst der Server die Org aus dem am weitesten links stehenden Label auf.

## Konfigurationsdateien

Beispiel für eine NestedText-Konfiguration:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` dient nur dann als Fallback für `statement_timeout`, wenn keine Timeout-Parameter explizit in `org create` / `org set-timeout` angegeben sind. Die CLI erzwingt keine globale Obergrenze; die effektive Grenze ist der kleinste von null verschiedene Wert über die Ebenen Org, Datenbank, Rolle und Sitzung hinweg.

## Unterkommandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ist wiederholbar. Im interaktiven Modus enden Anweisungen mit `;`, und `\q`, `quit` oder `exit` beenden die Sitzung. `RowDescription` und `DataRow` werden direkt von der Protokollebene geparst; der Tabellenmodus sammelt Zeilen, um Spaltenbreiten zu berechnen; CSV / JSON werden ebenfalls unterstützt.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` führt standardmäßig einen reinen Ladevorgang durch; falls der Keyspace fehlt, fügen Sie `--auto-create` hinzu, um eine `POST /pd/api/v2/keyspaces`-Anfrage zu senden. `state` gibt einen von null verschiedenen Exit-Code zurück, wenn der Zustand nicht `ENABLED` ist.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` führt `SET anydb.org` in der aktuellen Sitzung aus und bleibt nach dem Beenden des Prozesses nicht bestehen; nachfolgende Befehle sollten `--org acme` explizit übergeben.

Timeout-Parameter unterstützen die Suffixe `ms`, `s`, `m`, `h` und `d` und erzeugen `CREATE ORG ... WITH (...)` oder `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wenn `SET` die aktuelle Org-Obergrenze überschreitet oder eine org-interne Obergrenze auf `0` setzt, gibt der Server `42501` zurück; die CLI zeigt den Wert unverändert an und empfiehlt, den Wert zu senken oder den `OrgAdmin` zu kontaktieren. `RESET` bewirkt, dass die untergeordnete Ebene die Org-Obergrenze erneut erbt.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollen werden in `SYS_META_ROLE` (physische Tabelle 14) gespeichert und sind pro Org isoliert; eine Rolle mit demselben Namen ist in anderen Orgs unsichtbar. `--conn-limit` und Timeout-Obergrenzen sind ebenfalls durch die Org-Obergrenze begrenzt.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` führt eine Keyset-Pagination mittels `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) durch und berechnet einen 256-Bit-deterministischen XOF-Hash (`ihash`) zeilenweise streamingmäßig mit O(1)-Speicherbedarf. Jeder Block vergleicht Zeilenanzahl und Hash; bei der ersten Diskrepanz wird die Anzahl der verifizierten Zeilen ausgegeben und es wird ein von Null verschiedener Exit-Code zurückgegeben. `--sslmode` / `--no-tls` gelten für beide Enden gleichzeitig.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Schreibgeschützte Abfragen gegen `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` und `pg_billing_usage_daily`. `export` fällt automatisch auf CSV zurück, wenn das globale Format `table` ist; verwenden Sie `--format json`, um als JSON zu exportieren.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Überprüft nacheinander die PD-Version, den Keyspace-Status der API v2, die Anzahl der Regionen, die Store-Liste (einschließlich `slow_score`, sofern von PD bereitgestellt) sowie die Klartext-Konnektivität und die `SSLRequest`-Antwort auf dem PostgreSQL-Port. Ein von null abweichender Exit-Code wird zurückgegeben, wenn die Prüfungen für PD, TiKV (Regionenanzahl oder Store-Status) oder PostgreSQL fehlschlagen, wenn ein Keyspace fehlt oder deaktiviert ist, ein Store offline oder tombstoned ist oder `slow_score` den Wert 1 überschreitet; die vollständige Diagnoseausgabe wird dennoch erzeugt.

## Hinweise zu TLS

- `disable`: Sendet ausschließlich eine Klartext-`StartupMessage`.
- `allow`: Sendet zunächst eine Klartext-`StartupMessage`; lehnt der Server diese ab (z. B. mit `28000`), wird die Verbindung neu aufgebaut und über `SSLRequest` auf TLS umgestellt. Entspricht dem Verhalten von libpq.
- `prefer`: Sendet zunächst `SSLRequest`; wird die Anfrage vom Server akzeptiert, erfolgt das Upgrade auf TLS, bei Ablehnung oder fehlgeschlagenem Handshake wird auf Klartext zurückgefallen.
- `require`: Ein TLS-Upgrade ist zwingend erforderlich, das Zertifikat wird jedoch nicht validiert (entspricht der Semantik von libpq).
- `verify-ca`: Validiert die Zertifikatskette, nicht aber den Hostnamen; `verify-full`: validiert sowohl die Kette als auch den Hostnamen. Das Stammzertifikat wird zunächst aus `SSL_CERT_FILE` geladen; andernfalls werden gängige System-Zertifikatsbündel (Debian, RHEL, Alpine und weitere Pfade) nacheinander geprüft, wobei als letzte Option das Verzeichnis `SSL_CERT_DIR` herangezogen wird.

## Bekannte Einschränkungen

- `repl slot-status` gibt die rohe LSN aus `pg_replication_slots` aus; die End-to-End-Latenz für `pgoutput` und TiKV `ResolvedTs` erfordert eine direkte Verbindung zur TiKV/CDC-Laufzeitumgebung, die diese CLI nicht herstellt.
- `doctor` meldet den Status von PD, den Keyspace, die Gesamtzahl der Regionen, die Store-Gesundheit (einschließlich des von PD bereitgestellten `slow_score`) sowie die Erreichbarkeit des PG-Ports; die Region-Verteilung pro Tabelle und die Erkennung von Hotspots erfordern zusätzliche PD-Statistik-Schnittstellen.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testabdeckung:

- `clap_args`-Parsing, Priorität der `serde_nt`-Konfiguration, `--sslmode` / `--no-tls` sowie die Formatierung von `role@org`-Zielen.
- SQL-Generierung, Dauer-Parsing, JSON/CSV-Formatierung und Logik zum Aufteilen in Hash-Chunks.
- Ein leichtgewichtiger, auf einem `pg/net`-Listener basierender Mock-PG-Wire-Responder: Klartext- und SCRAM-SHA-256-Authentifizierung, `shell -c`, DDL-Durchlaufvalidierung von `billing current` und `org create` sowie Weiterleitung von `42501`.
- `sslmode=allow` stellt nach einer Ablehnung des Klartexts mit `28000` die Verbindung neu her und wechselt zu TLS; die Verbindung bleibt auch nach einem `hash_page`-Fehler wiederverwendbar.
- Simuliert PD- und PG-Endpunkte, um zu überprüfen, ob `doctor` einen von Null verschiedenen Exit-Code zurückgibt, wenn ein Store offline oder überlastet ist, die Region-Anzahl fehlt oder das erforderliche TLS abgelehnt wird.
