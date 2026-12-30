# Online-Cluster

Von der Einzelinstanz zum Online-Cluster – ohne Image-Wechsel oder externe Koordinationskomponenten.

Es genügt, für jeden Host ein [NestedText](https://nestedtext.org/)-Konfigurationsverzeichnis vorzubereiten und unter `/etc/anydb` abzulegen, um ein symmetrisches Hochverfügbarkeits-Cluster mit drei Knoten zu deployen oder die Architektur weiter in eine Speicher-Compute-Trennung zu zerlegen.

In der Produktivumgebung werden zwei Installationswege unterstützt: Herunterladen des Linux-Binary-Pakets über GitHub Releases und Übertragung an systemd, oder direkte Ausführung von Containern mit dem offiziellen Docker-Image.

## Binary-Installation (empfohlen für Bare-Metal in Produktion)

Das folgende Beispiel lädt das Archiv für die jeweilige Architektur von GitHub Releases herunter und prüft die SHA-256-Prüfsumme. Bitte `VERSION` durch die Zielfreigabeversion (z. B. `v0.1.0`) und `ARCH` durch `x86_64` oder `aarch64` ersetzen:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Das Archiv wird einheitlich in das Unterverzeichnis `anydb/` entpackt, um das aktuelle Arbeitsverzeichnis nicht zu verschmutzen. Die interne Struktur ist wie folgt:

- `anydb/anydbd`: Server-Hauptprogramm
- `anydb/anydb`: CLI-Client und Betriebswerkzeuge
- `anydb/conf/`: Standardkonfigurationsverzeichnis für Einzelinstanzen (enthält `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: Vorlage für die systemd-Diensteinheit
- `anydb/LICENSE`: Open-Source-Lizenz

Binary, Konfigurationsverzeichnis und systemd-Diensteinheit in den Systempfad installieren und das Datenverzeichnis anlegen:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

In der Produktion `ANYDB_POSTGRESQL_PASSWORD` über `/etc/default/anydb` oder eine systemd-Override-Datei (`sudo systemctl edit anydb`) setzen, um das Passwort nicht hartkodiert in die Dienstdatei einzubetten; das Admin-Token für den Root-Tenant `adb1` nach der Erstinstallation über `anydb init` abrufen.

Bedeutung und Standardwerte der Konfigurationsfelder finden Sie in [Konfigurationsreferenz](./config.md).

## Port- und Netzwerkplanung

Abgesehen von den externen Ports (`5432`, `9000`, `9187`) belegt der QUIC-Verkehr zwischen den Knoten drei aufeinanderfolgende UDP-Ports ab `peer_listen` (standardmäßig `9200` bis `9202`).

Diese UDP-Ports vor der Bereitstellung im Cluster-Intranet-Firewall freischalten.

`admin_listen` stellt Health-Checks, Monitoring-Metriken und Admin-Interfaces bereit; in der Produktion an eine Intranet- oder Loopback-Adresse binden, um eine direkte Exposition im öffentlichen Internet zu vermeiden.

## Szenario 1: Symmetrisches Hochverfügbarkeits-Cluster mit drei Knoten

Angenommen, drei Intranet-Hosts seien `10.0.0.1` (Knoten 1), `10.0.0.2` (Knoten 2) und `10.0.0.3` (Knoten 3); gemeinsam bilden sie einen dreifachen Witness-Konsens und einen `2+1`-Fehlerkorrigierenden-Code-Objekt-Pool, der einen einzelnen Knotenausfall ohne Datenverlust oder Dienstunterbrechung toleriert.

Auf Knoten 1 das Konfigurationsverzeichnis `./conf` anlegen und die folgenden vier Dateien schreiben:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Auf Knoten 2 und 3 dasselbe Verzeichnis verwenden, dabei lediglich `node_id`, `admin_listen` und `peer_listen` in `node.nt` jeweils auf die Werte für Knoten 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) bzw. Knoten 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`) ändern.

Die drei Hosts starten den Dienst auf eine der folgenden Arten.

Variante A: Bare-Metal-Start über systemd

Konfiguration nach `/etc/anydb` kopieren, das Datenbankpasswort in `/etc/default/anydb` eintragen und dann starten:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Alternativ den Startbefehl direkt im Vordergrund verifizieren:

```sh
anydbd --conf-dir /etc/anydb
```

Variante B: Start als Docker-Container

Auf allen drei Hosts lokale Konfigurations- und Datenverzeichnisse mounten und den Container im Host-Network-Modus starten:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Nachdem alle drei Knoten gestartet sind, den Knoten-Bereitschaftsstatus und den Witness-Konsensstatus überprüfen:

Zuerst die Admin-Credentials aus dem Einweg-Root-Tenant-`adb1`-Token in der Knotenantwort abrufen, dann die folgenden Admin-Interface-Anfragen ausführen.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Schreibt man nun Daten in Port `5432` oder `9000` eines beliebigen Knotens, erfolgt die querknotige Persistenz automatisch über Sharding-Routing und die Objektschicht; auf der Anwendungsebene genügt es, einen herkömmlichen Layer-4-Load-Balancer vorzuschalten, um einen einheitlichen externen Einstiegspunkt bereitzustellen.

## Szenario 2: Aufteilung nach Rollen in ein Storage-Compute-Trennungs-Cluster

Wenn der Business-Durchsatz weiter steigt, können zustandsbehaftete Speicherung und zustandslose Compute-Einstiegspunkte getrennt deployt werden, wobei jede Ebene unabhängig skaliert.

- Unabhängiges zustandsloses Protokoll-Gateway (z. B. Knoten 4 `10.0.0.4`):

  In `node.nt` lokalen Speicher und Konsens deaktivieren, nur die Routenliste auf das Backend-Cluster beibehalten und im Konfigurationsverzeichnis ausschließlich `pg.nt` oder `s3.nt` ablegen.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Unabhängiger asynchroner Compaction-Knoten:

  Auf einem kostengünstigen Host `compact.nt` konfigurieren und `anydbd --roles compact` oder den separaten Daemon `anydb-compactd` ausführen.

  LSM-Merges und Garbage Collection von den Online-Query-Knoten auslagern.

- Bidirectionales TLS über Datenzentren hinweg:

  Wenn Knoten über das öffentliche Internet kommunizieren, müssen in der `tls`-Sektion von `node.nt` die vollständigen Angaben `peer_ca_cert`, `peer_cert` und `peer_key` konfiguriert werden, um bidirektionale Authentifizierung und Verschlüsselung des QUIC-Verkehrs zwischen den Knoten zu aktivieren.

- Direkt schreiben auf rohes NVMe unter Linux:

  Produktive Storage-Knoten können in `nvme_li` von `obj.nt` den Pfad des rohen Blockgeräts deklarieren.

  Beim erstmaligen Initialisieren einer leeren rohen Platte muss die Geräteidentität über `--roles obj --init-raw-cluster <32-stellige hexadezimale Cluster-ID> --init-raw-device <Major:Minor:Bytes>` explizit bestätigt werden, um versehentliches Überschreiben der Systemplatte zu vermeiden.

## Nächste Schritte

- [Initialisierung und Credential-Verwaltung](./init.md): Einheitliche Initialisierung aller Engines über `admin_uds` und `anydb init` auf den Cluster-Knoten.
- [PostgreSQL-Bereitstellung und Berechtigungen](../pg/provision.md): Datenbank verbinden, Multi-Tenant-Ressourcen verwalten, eingebaute Erweiterungen nutzen und Verbräuche abfragen.
- [Objektspeicher-Bereitstellung und Deployment](../storage/provision.md): Zugangskeys abrufen und Objekte über AWS CLI oder SDK lesen und schreiben.
- [Online-Erweiterung und Betrieb des Objektspeichers](../storage/ops.md): Vorabprüfung, Hot-Scaling, gewichtete Verkehrsumleitung und geordnetes Leerziehen.
- [Function-Runtime-Bereitstellung und Deployment](../fn/provision.md): Funktionen deployen, Schlüssel verwalten und Trigger konfigurieren.
- [Konfigurationsreferenz](./config.md): Vollständige Dokumentation aller `.nt`-Konfigurationsdateien und Umgebungsvariablen.
- [Architekturübersicht](../arch/overview.md): Einführung in das Schichtmodell, Multi-Tenant-Governance und die Integration der einzelnen Schichten (siehe [Objektspeicherschicht](../arch/storage.md) und [Relationale-Database-Schicht](../arch/db.md)).
