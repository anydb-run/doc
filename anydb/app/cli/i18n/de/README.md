# anydb_cli

`anydb` ist der einheitliche Kommandozeilen-Einstiegspunkt für anydb: Es ist sowohl ein reiner Rust-Interaktiv-Client für PostgreSQL v3 als auch ein umfassendes Betriebstool für Organisationen, Datenbanken, Rollen, Replikation und Abrechnung. Die Binärdatei trägt den Namen `anydb`, das Crate den Namen `anydb_cli`; Abhängigkeiten von `app/embed` werden bewusst vermieden, damit eine parallele Erstellung mit der eingebetteten Engine möglich ist.

Die Protokollschicht verwendet direkt das Frame-Format und den TLS-Transport aus [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) sowie die Kodierung und Dekodierung von Startpaketen, SCRAM-SHA-256, `RowDescription` und `DataRow` aus [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- und Gesundheitsprüfungsbefehle werden über die PD HTTP API v2 aufgerufen, ohne dass der TiKV-Client-Laufzeitbetrieb gestartet werden muss.

## Funktionsmerkmale

- Unter der Single-Core-`hio`-Laufzeit werden Verbindungen, TLS und PD-HTTP-Anfragen alle auf dem aktuellen Kern verarbeitet; zwischen den Threads werden keine Zustände geteilt.
- `clap_args` übernimmt die Kommandozeilenanalyse und unterstützt die automatische Bereitstellung von `--version` / `--help`; jeder Unterbefehl verfügt über eine eigene Hilfeseite.
- `serde_nt` wird zum Lesen von NestedText-Konfigurationen verwendet; die Prioritätsreihenfolge ist fest: Kommandozeile > Umgebungsvariablen > `.nt`-Datei > Standardwerte.
- Die Authentifizierung unterstützt Klartext, MD5 sowie SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` und `--no-tls` steuern die Sicherheit der Übertragung; `--no-tls` hat dabei die höchste Priorität.
- Ergebnisse werden einheitlich als ausgerichtete Tabelle, CSV oder JSON ausgegeben; in JSON behalten Ganzzahlen, Gleitkommazahlen und boolesche Werte ihren nativen Typ, alle übrigen Werte werden als Zeichenketten ausgegeben.
- Gibt der Server `42501` zurück, beendet der Prozess sich mit einem von Null verschiedenen Exit-Code und gibt einen handlungsorientierten HINT-Hinweis aus.

## Bauen und Ausführen

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Sie können auch direkt Folgendes ausführen:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale Optionen

| Option | Beschreibung |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-Adresse, Standardwert `127.0.0.1` |
| `--port <PORT>` | Port, Standardwert `5432` |
| `--user <USER>` | Anmelde-Rolle, kann im Format `role@org` angegeben werden |
| `--password <PASSWORD>` | Passwort; wenn nicht angegeben, wird `PGPASSWORD` gelesen |
| `--database <DATABASE>` | Ziel-Datenbank |
| `--org <ORG>` | Sitzungsorganization; hat Vorrang vor der Organisation in `role@org` |
| `--keyspace-prefix <PREFIX>` | Keyspace-Präfix für API v2, Standard: `anydb` |
| `--pd <PD>` | PD-HTTP-Adresse, Standardwert `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Erzwingt Übertragung im Klartext und ignoriert `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; Standard: `table` |
| `--config <PATH>` | Liest eine `.nt`-Konfigurationsdatei |

Ein explizit angegebenes `--keyspace-prefix` wird als Startparameter `keyspace` an anydbd übergeben und von den Unterbefehlen `keyspace` / `doctor` für den Zugriff auf die PD-API v2 verwendet.

Das Login-Routing entspricht dem von `pg/server`:

1. `--org` wird über den Startparameter `org` sowie `options=-c org=...` übergeben.
2. `--user role@org` übergibt den zusammengesetzten Rollennamen direkt an den Server zur Auflösung.
3. TLS SNI verwendet `--host`; wenn das Zertifikat die Konvention `<org>.domain` abdeckt, extrahiert der Server die Organisation aus dem linkssten Label.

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

`default_org_timeout` dient nur als Ausweichwert für `statement_timeout`, wenn in `org create` / `org set-timeout` kein Timeout-Parameter explizit angegeben wird. Die CLI legt keine globale Obergrenze fest; die tatsächlich geltende Begrenzung ist der kleinste Nicht-Null-Wert auf den Ebenen Organisation, Datenbank, Rolle und Sitzung.

## Unterkommandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kann mehrfach verwendet werden. Im interaktiven Modus enden Anweisungen mit `;`; `\q`, `quit` oder `exit` beenden die Sitzung. `RowDescription` und `DataRow` werden direkt auf Protokollebene geparst; der Tabellenmodus sammelt Zeilen zur Berechnung der Spaltenbreiten; die Formate CSV / JSON werden ebenfalls unterstützt.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` führt standardmäßig nur den Ladevorgang aus. Falls der Keyspace nicht existiert, kann `--auto-create` hinzugefügt werden, um eine `POST /pd/api/v2/keyspaces`-Anfrage zu senden. Wenn der Status nicht `ENABLED` ist, gibt `state` einen von null verschiedenen Exit-Code zurück.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` führt in der aktuellen Sitzung `SET anydb.org` aus; diese Einstellung wird jedoch nach Beendigung des Prozesses nicht beibehalten. Nachfolgende Befehle sollten `--org acme` explizit übergeben.

Timeout-Parameter unterstützen die Suffixe `ms`, `s`, `m`, `h` und `d` und erzeugen `CREATE ORG ... WITH (...)` oder `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wenn `SET` die Obergrenze der aktuellen Organisation überschreitet oder die interne Obergrenze der Organisation auf `0` gesetzt wird, gibt der Server `42501` zurück. Die CLI zeigt den Fehler unverändert an und empfiehlt, den Wert zu senken oder den `OrgAdmin` zu kontaktieren. `RESET` lässt untergeordnete Ebenen die Organisationsgrenze wieder vererben.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollen werden in `SYS_META_ROLE` (physische Tabelle 14) gespeichert und nach Organisation isoliert; Rollen mit demselben Namen sind in anderen Organisationen nicht sichtbar. `--conn-limit` und die Timeout-Obergrenzen unterliegen ebenfalls der Organisationsgrenze.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` führt die Keyset-Paginierung über `ORDER BY <pk>` (d. h. `WHERE (pk...) > (last_pk...)`) durch und berechnet zeilenweise in O(1) Speicher einen deterministischen 256-Bit-XOF-Hash (`ihash`). Jeder Block vergleicht die Zeilenanzahl und den Hashwert; beim ersten festgestellten Unterschied wird die Anzahl der verifizierten Zeilen ausgegeben und ein von null verschiedener Exit-Code zurückgegeben. `--sslmode` / `--no-tls` werden auf beiden Enden angewendet.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Leseabfragen für `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` und `pg_billing_usage_daily`. Wenn das globale Format auf `table` gesetzt ist, fällt `export` automatisch auf CSV zurück; mit `--format json` kann als JSON exportiert werden.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Prüft nacheinander die PD-Version, den Zustand des Key-Spaces der API v2, die Regionsanzahl, die Store-Liste (einschließlich `slow_score`, falls von PD bereitgestellt) sowie die Klartextverbindung am PostgreSQL-Port und die `SSLRequest`-Antwort. Schlägt die Erkennung von PD, TiKV (Regionsanzahl oder Store-Status) oder PostgreSQL fehl, fehlt der Key-Space oder ist er deaktiviert, sind Stores offline oder tombstoned, oder liegt `slow_score` über 1, gibt das Programm einen nicht-null-Exit-Code zurück; die vollständige Diagnoseausgabe wird dennoch erzeugt.

## Hinweise zu TLS

- `disable`: Es wird ausschließlich eine Klartext-`StartupMessage` gesendet.
- `allow`: Zuerst wird eine Klartext-`StartupMessage` gesendet; lehnt der Server dies ab (z. B. mit `28000`), wird die Verbindung neu aufgebaut und über `SSLRequest` auf TLS hochgestuft. Das Verhalten entspricht libpq.
- `prefer`: Zuerst wird `SSLRequest` gesendet; akzeptiert der Server, wird auf TLS hochgestuft, andernfalls (Ablehnung oder fehlgeschlagener Handshake) wird auf Klartext zurückgefallen.
- `require`: Ein TLS-Upgrade ist erforderlich, Zertifikate werden jedoch nicht geprüft (semantisch identisch mit libpq).
- `verify-ca`: Die Zertifikatkette wird überprüft, der Hostname jedoch nicht; `verify-full`: Zertifikatkette und Hostname werden beide überprüft. Zuerst werden Stammzertifikate aus `SSL_CERT_FILE` geladen; falls nicht gefunden, werden nacheinander gängige Systemzertifikatspeicher (Debian, RHEL, Alpine und weitere Pfade) versucht, bis schließlich auf das Verzeichnis `SSL_CERT_DIR` zurückgegriffen wird.

## Bekannte Einschränkungen

- `repl slot-status` gibt das Roh-LSN aus `pg_replication_slots` aus; die End-to-End-Latenz von `pgoutput` und TiKV-`ResolvedTs` erfordert eine direkte Verbindung zur TiKV/CDC-Laufzeitumgebung, die diese CLI nicht herstellt.
- `doctor` meldet PD, Key-Space, Regionsgesamtzahl, Store-Gesundheit (einschließlich `slow_score` von PD) sowie die Erreichbarkeit des PG-Ports. Die tabellenspezifische Regionsverteilung und Hotspot-Erkennung erfordern zusätzliche PD-Statistik-Schnittstellen.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testabdeckung:

- `clap_args`-Parsing, Konfigurationspriorität von `serde_nt`, `--sslmode` / `--no-tls` sowie das Ziel-Format `role@org`.
- SQL-Generierung, Parsing von Zeitspannen, JSON/CSV-Formatierung und Hash-Chunking-Logik.
- Leichtgewichtiger PG-Wire-Simulations-Responder auf Basis des `pg/net`-Listeners: Unterstützt Klartext- und SCRAM-SHA-256-Authentifizierung, `shell -c`, `billing current`, DDL-Durchreichung für `org create` sowie das Durchreichen von `42501`.
- `sslmode=allow`: Nach Ablehnung der Klartextverbindung mit dem Fehler `28000` wird eine neue Verbindung aufgebaut und auf TLS hochgestuft; selbst bei einem `hash_page`-Fehler bleibt die Verbindung wiederverwendbar.
- PD- und PG-Endpunkte werden simuliert, um zu prüfen, ob `doctor` einen nicht-null-Exit-Code zurückgibt, wenn Stores offline oder überlastet sind, die Regionsanzahl fehlt oder das erforderliche TLS abgelehnt wird.
