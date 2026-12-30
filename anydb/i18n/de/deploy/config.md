# Referenz der Konfigurationsdatei

AnyDB verwendet [NestedText](https://nestedtext.org/) (`.nt`) für die verzeichnisbasierte Konfiguration; alle Felder unterliegen beim Start einer Strict-Mode-Validierung, und Rechtschreibfehler oder unbekannte Felder verweigern den Start unmittelbar.

Die Auflösungspriorität des Konfigurationsverzeichnisses lautet: Kommandozeilenargument `--conf-dir` > Umgebungsvariable `ANYDB_CONF_DIR` > Standardpfad `/etc/anydb`.

Innerhalb des Verzeichnisses ist `node.nt` eine Pflichtdatei; die übrigen `.nt`-Dateien aktivieren die jeweilige Rolle, sobald sie vorhanden sind – alternativ kann im Dateiinhalt explizit `enabled: false` angegeben werden, um sie zu deaktivieren.

## Pflichtdatei: node.nt

`node.nt` definiert die Knotenidentität, die Listen-Adressen, die Kernanzahl, die Transport-Sicherheit, die Konsens-Topologie und die gemeinsamen Laufzeitparameter.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Häufig verwendete Top-Level-Felder:

- `node_id`: Eindeutige Knoten-ID innerhalb des Clusters; `anydbd` verlangt eine nichtnegative Ganzzahl, `anydb-compactd` akzeptiert zusätzlich einen nichtleeren Text.
- `worker_core_cnt`: Anzahl der Arbeitskerne.
- `pin_cpu_li`: Optional, kommagetrennte Liste der zugewiesenen CPU-Kerne (z. B. `"1,2,3,4"`).
- `data_dir`: Lokalverzeichnis für die Ablage von Daten und Metadaten auf Platte.
- `keyspace_prefix`: Gemeinsames logisches Isolation-Präfix für den Schlüsselraum aller Engines.
- `admin_listen`: HTTP-Listenadresse für Verwaltung und Health-Probes; bereitstellt `/livez`, `/healthz`, `/metrics` sowie Verwaltungs-Endpoints. In Produktionsumgebungen wird die Bindung an ein internes oder lokales Interface empfohlen.
- `admin_uds`: Pfad zum lokalen Unix-Socket für Verwaltung (zur Ausführung von Initialisierungs- und Wiederherstellungsbefehlen).
- `node_key`: Pfad zur HMAC-Signatur-Schlüsseldatei des Knotens.
- `uds_dir`: Verzeichnis für lokale Protokoll-Unix-Sockets.
- `peer_listen`: Haupt-Listenadresse für QUIC zwischen den Knoten.
- `peer_listen_li`: Optional, zusätzliche Liste von Zwischenknoten-Listenadressen (Einträge dürfen weder leer noch dupliziert sein).
- `advertise_endpoint_li`: Liste der von diesem Knoten gemeldeten Multi-Plane-Endpunkte (jeder Eintrag unterstützt `addr`, optional `net_class` mit Wert `private` oder `public`, optional `planes` mit `control` / `data` / `bulk` / `all`, optional `nic_group`, optional `weight` (Standard: `100`)); `endpoint_li` ist ein Legacy-Alias – beide dürfen nicht in Konflikt stehen.
- `peer_endpoint_li`: Kommagetrennte Zeichenfolge von Cluster-Peer-Adressen.
- `shutdown_grace_ms`: Wartezeitfenster für die Drain-Phase beim sauberen Abgang in Millisekunden.
- `kv_enabled`: Steuert explizit, ob die KV-Rolle aktiviert wird, sofern `--roles` nicht übergeben wurde.
- `consensus_enabled`: Steuert explizit, ob die Konsens-Rolle aktiviert wird, sofern `--roles` nicht übergeben wurde.
- `kv_peer_li`: Liste der KV-Peer-Adressen für die Routing-Steuerung über Knotengrenzen hinweg.
- `obj_peer_li`: Liste der Objekt-Speicher-Peer-Adressen für die Routing-Steuerung über Knotengrenzen hinweg.

Transport-Sicherheitsfelder `tls` (von den einzelnen Protokollmodulen ererbbar und nach Bedarf überschreibbar):

- `tls.mode`: TLS-Stufe, mögliche Werte `disabled`, `allow` oder `require`; das Top-Level-Feld `tls_mode` ist ein Alias – beide dürfen nicht in Konflikt stehen.
- `tls.cert`: Pfad zur PEM-Zertifikatskettendatei; das Top-Level-Feld `tls_cert` ist ein Alias.
- `tls.key`: Pfad zur PEM-Privatschlüsseldatei; das Top-Level-Feld `tls_key` ist ein Alias.
- `tls.peer_ca_cert`: Pfad zur CA-Datei zur Validierung der Zertifikatskette, verwendet für bidirektionales TLS über QUIC zwischen den Knoten.
- `tls.peer_cert`: Pfad zur Zertifikatskettendatei, die für die Kommunikation mit Peer-Knoten verwendet wird.
- `tls.peer_key`: Pfad zur Privatschlüsseldatei, die für die Kommunikation mit Peer-Knoten verwendet wird.
- Die oben genannten drei `peer_*`-Felder müssen entweder gemeinsam konfiguriert oder gemeinsam weggelassen werden; eine teilweise Belegung oder leere Werte sind nicht zulässig. Wenn öffentlich erreichbare Endpunkte gemeldet werden und Validierung aktiviert ist, sind alle drei Felder Pflichtfelder.

Konsens- und Sharding-Subabschnitt `consensus`:

- `cluster_id`: Global eindeutige, von Null verschiedene Cluster-ID.
- `seed_li`: Liste der Seed-Knoten-Adressen, die beim Clusterstart oder beim Beitritt verwendet werden.
- `witness_li`: Liste der Witness-Knoten-Adressen (`node_id@ip:port` oder `ip:port`).
- `consensus_peer_li`: Liste der Konsens-Mitglieder (`node_id@ip:port`).
- `learner`: Ob der Knoten als nicht-stimmrechtsberechtigter Learner gestartet wird.
- `lease_ttl_ms`: Gültigkeitsdauer der Leader-Lease in Millisekunden.
- `heartbeat_ms`: Abstand der Konsens-Heartbeats in Millisekunden.
- `election_timeout_ms`: Zeitüberschreitung für die Leader-Wahl in Millisekunden.
- `shard_count`: Anzahl der Shards bei der Bootstrap-Initialisierung.
- `init_shard_li`: Liste der Sharnummern, die beim Start explizit von diesem Knoten verwaltet werden.

Weitere optionale Laufzeit-Subabschnitte:

- `storage`: Enthält `data_dir` sowie die kommagetrennte `peer_endpoint_li`.
- `autoid`: Cache-Tuning für Auto-Inkrement-IDs, enthält `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: Persistierung und Retention-Strategie für Metrikdaten, enthält `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objekt-Speicher: obj.nt

Definiert lokale physische NVMe-Pfade, den initialen Erasure-Coded-Speicherpool sowie die Adressen entfernter Objektknoten.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Felder im Einzelnen:

- `enabled`: Ob die Objekt-Speicher-Rolle aktiviert ist; ist die Datei vorhanden, gilt standardmäßig `true`.
- `nvme_li`: Liste lokaler physischer NVMe-Verzeichnisse oder roher Blockgeräte; jeder Eintrag enthält das Pflichtfeld `path` sowie die optionalen Felder `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` und `ec_m` müssen entweder gemeinsam angegeben oder gemeinsam weggelassen werden; bei Weglassen werden die Geometrie-Parameter des ersten Speicherpools übernommen).
- `pool_li`: Liste der initialen Speicherpools; Poolnamen dürfen weder leer noch dupliziert sein. Jeder Eintrag enthält:
  - `name`: Name des Speicherpools.
  - `ec`: Erasure-Coding-Verhältnis `K+M` (`K >= 1`, Einzelknoten-Direktwrite ist `1+0`); standardmäßig wird `K + M <= 32` gefordert.
  - `allow_wide_ec`: Ob Erasure-Coding mit mehr als 32 Shards erlaubt ist (maximal `K + M <= 255`).
  - `stripe_byte`: Byteanzahl der Striping-Einheit, muss größer als `0` sein, Standardwert `65536`.
  - `weight`: Gewicht für das Schreib-Scheduling, muss größer als `0` sein, Standardwert `100`.
  - `tier`: Label für die Speicher-Partitionierung, darf nicht leer sein, Standardwert `standard`.
- `obj_peer_li`: Liste der Adressen zusätzlicher entfernter Object-Storage-Knoten.

## PostgreSQL-Protokoll: pg.nt

Listener für das PostgreSQL-Wire-Protokoll aktivieren.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Feldbeschreibungen:

- `enabled`: Ob das PostgreSQL-Gateway aktiviert ist, Standardwert bei Dateivorhandensein `true`.
- `plain_listen`: TCP-Listener-Adresse im Klartext.
- `tls_listen`: Unabhängige TLS-Listener-Adresse; nach der Konfiguration wird ein gültiger TLS-Modus `allow` oder `require` sowie `cert` und `key` verlangt.
- `uds_dir`: Unix-Socket-Verzeichnis, das das in `node.nt` konfigurierte überschreibt.
- `tls`: Unabhängiger TLS-Überschreibungsabschnitt, erbt die Standard-`tls`-Konfiguration aus `node.nt`.
- `default_org_timeout`: Standard-Oberrand für die Timeout-Dauer von SQL-Anweisungen (Millisekunden).

## S3-Object-Storage-Gateway: s3.nt

HTTP-Gateway für S3-kompatiblen Object Storage aktivieren.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Feldbeschreibungen:

- `enabled`: Ob das S3-Gateway aktiviert ist, Standardwert bei Dateivhandensein `true`.
- `listen`: S3-HTTP-Listener-Adresse (Alias von `plain_listen`, darf bei gleichzeitiger Konfiguration nicht im Widerspruch stehen).
- `plain_listen`: Explizite Klartext-Listener-Adresse.
- `virtual_host_domain_li`: Liste der Domains für den Virtual-Host-Modus, das aktuelle eingebettete Gateway unterstützt maximal 1 nicht leere Domain.

Die folgenden Felder sind in der Konfigurations-Schema-Definition enthalten, werden vom aktuellen eingebetteten S3-Gateway jedoch noch nicht unterstützt; bei nicht leeren Werten wird die Eingabe beim Start abgelehnt: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (Unterelemente umfassen `name`, `pool`, `ec`, `allow_wide_ec`).

## Kompaktifizierung im Hintergrund: compact.nt

Rolle für die zustandslose Hintergrund-LSM-Zusammenführung und Wiederverwertung isolierter Dateien aktivieren.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Feldbeschreibungen:

- `enabled`: Ob die Kompaktifizierungsrolle aktiviert ist, Standardwert bei Dateivorhandensein `true`.
- `work_dir`: Optional, lokales temporäres Verzeichnis für Kompaktifizierung und Sortierung (darf bei Angabe nicht leer sein).
- `poll_ms`: Abfrageintervall für Tasks (Millisekunden), muss größer als `0` sein, Standardwert `1000`.
- `heartbeat_ms`: Heartbeat-Intervall für Leases (Millisekunden), muss größer als `0` sein, Standardwert `2000`.
- `lease_timeout_ms`: Ablaufzeit für Leases (Millisekunden), muss strikt größer als `heartbeat_ms` sein, Standardwert `10000`.
- `gc_grace_ms`: Grace-Period für die sichere Wiederverwendung abgelaufener SST-Dateien (Millisekunden), muss größer als `0` sein, Standardwert `60000`.
- `max_job_cnt`: Maximale Anzahl paralleler Kompaktifizierungs-Tasks pro Runde, muss größer als `0` sein, Standardwert `4`.
- `bottommost_level`: Unterste LSM-Ebene als Kompaktifizierungsziel, muss größer als `0` sein, Standardwert `6`.

## Serverless-Funktions-Runtime: worker.nt

Ressourcen-Guardrails für isolierte Instanzen von Serverless-Funktionen konfigurieren.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Feldbeschreibungen:

- `enabled`: Ob die Funktions-Runtime aktiviert ist, Standardwert bei Dateivorhandensein `true`.
- `max_workers`: Maximale Anzahl paralleler Instanzen pro Kern, muss größer als `0` sein, Standardwert `8`.
- `mem_limit_mb`: Maximale Speicherlimite pro Instanz (MiB), muss größer als `0` sein, Standardwert `64`.
- `timeout_ms`: Maximale Timeout-Dauer pro Ausführung (Millisekunden), muss größer als `0` sein, Standardwert `30000`.

## Geplante Tasks: cron.nt

Parameter für den verteilten Scheduling-Loop für Zeitplanungs-Tasks konfigurieren.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Feldbeschreibungen:

- `enabled`: Ob der Zeitplanungs-Scheduler aktiviert ist, Standardwert bei Dateivorhandensein `true`.
- `tick_ms`: Prüfschrittweite des Scheduling-Loops (Millisekunden), muss größer als `0` sein, Standardwert `1000`.
- `max_concurrent`: Maximale Anzahl der parallel ausgelösten Tasks pro Instanz, muss größer als `0` sein, Standardwert `16`.

## Autoritative Domain-Name-Auflösung: dns.nt

Integrierten UDP/TCP-Dienst für autoritative Domain-Auflösung aktivieren.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Feldbeschreibungen:

- `enabled`: Ob der Domain-Auflösungsdienst aktiviert ist, Standardwert bei Dateivorhandensein `true`.
- `listen_addr`: Listener-IP-Adresse.
- `listen_port`: Listener-Port.
- `max_udp_payload`: Maximale Byteanzahl der UDP-Antwort-Last.
- `rrl_per_sec`: Geschwindigkeitsbegrenzung für Antworten (pro Sekunde).
- `cache_max_byte`: Maximale Cache-Speichergröße (Bytes).
- `soa_mname`: Name des primären SOA-Namensservers.
- `soa_rname`: Domain-Name der SOA-Administrator-E-Mail.
- `soa_serial`: SOA-Serial-Number.
- `soa_refresh`: SOA-Update-Intervall (Sekunden).
- `soa_retry`: SOA-Wiederholungsintervall (Sekunden).
- `soa_expire`: SOA-Ablaufzeit (Sekunden).
- `soa_minimum`: Mindestdauer für den SOA-Negativ-Cache (Sekunden).
- `root_base`: Basis-Präfix für die Root-Domain.

## E-Mail-Dienst: mail.nt

HTTP-Schnittstellen für Inbound-E-Mail-Empfang, Outbound-E-Mail-Versand und Weiterleitung aktivieren.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Feldbeschreibungen:

- `enabled`: Ob der E-Mail-Dienst aktiviert ist, Standardwert bei Dateivorhandensein `true`.
- `hostname`: Extern deklarierteter E-Mail-Hostname.
- `port_li`: Listener-Port, unterstützt eine einzelne Zeichenkette oder eine Zeichenkettenliste (Alias `ports`), jeder Eintrag muss eine gültige Port-Nummer sein.
- `max_msg_byte`: Maximale Byteanzahl pro E-Mail.
- `auth_cache_ttl_ms`: Gültigkeitsdauer des Auth-Cache (Millisekunden).
- `auth_cache_max_byte`: Maximale Größe des Auth-Cache (Bytes).
- `outbound_concurrency`: Maximale Parallelität für Outbound-Zustellungen.
- `tls_cert_path`: Pfad zum TLS-Zertifikat für den E-Mail-Dienst.
- `tls_key_path`: Pfad zum TLS-Privatschlüssel für den E-Mail-Dienst.
- `tls_enabled`: Ob TLS aktiviert ist (boolesche Zeichenkette).
- `mem_budget_byte`: Maximale Speicherlimite (Bytes).
- `max_received_hops`: Maximale Anzahl an `Received`-Hops.
- `strict_dmarc_temp_err`: Legen fest, ob DMARC-Temporärfehler im strikten Modus behandelt werden (Boolesche Zeichenkette).
- `fbl_local_parts`: Liste der lokalen Feedback-Loop-Adressen (unterstützt einzelne Zeichenkette oder Zeichenkettenliste).
- `trusted_fbl_domains`: Liste der vertrauenswürdigen Feedback-Loop-Domains (unterstützt einzelne Zeichenkette oder Zeichenkettenliste).
- `bucket_resource_id`: Ressourcenkennung des zugehörigen Storage-Buckets.
- `forward_http_listen`: Höradresse des HTTP-Forwarding-Dienstes (muss eine gültige Socket-Adresse sein).
- `forward_http_trust_proxy`: Legt fest, ob das HTTP-Forwarding Reverse-Proxy-Header vertraut (Boolesche Zeichenkette).
- `public_base_url`: Öffentliche Basis-URL für den externen Zugriff (muss mit `http://` oder `https://` beginnen).

## Häufig verwendete Umgebungsvariablen

- `ANYDB_CONF_DIR`: Legt den Pfad des Konfigurationsverzeichnisses fest; greift, wenn die Befehlszeilenoption `--conf-dir` nicht übergeben wird. Wird sie nicht gesetzt, wird standardmäßig `/etc/anydb` gelesen.
- `ANYDB_POSTGRESQL_PASSWORD`: Setzt das Standard-Kennwort für den PostgreSQL-Superuser.
- Die Verwaltungs-HTTP-Schnittstelle liest keine statischen Token-Umgebungsvariablen mehr aus; bitte das per `anydb init` oder `anydb recover-root` ausgestellte `adb1`-Token über `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` übergeben.
