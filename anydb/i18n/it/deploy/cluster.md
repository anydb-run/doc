# Cluster in produzione

Passare da un singolo nodo a un cluster in produzione senza dover sostituire l'immagine né introdurre componenti di coordinamento esterni.

Basta preparare per ciascun host una directory di configurazione [NestedText](https://nestedtext.org/) e collocarla in `/etc/anydb` per distribuire un cluster HA simmetrico a tre nodi, oppure suddividerlo ulteriormente per ruolo in un'architettura con separazione tra storage e computazione.

L'ambiente in produzione supporta due metodi di installazione: scaricare il pacchetto binario Linux da GitHub Releases e affidarne l'esecuzione a systemd, oppure eseguire direttamente un container dall'immagine Docker ufficiale.

## Installazione del binario (consigliata per bare metal in produzione)

L'esempio seguente scarica da GitHub Releases l'archivio compresso per l'architettura corrispondente e ne verifica il digest SHA-256. Sostituire `VERSION` con il numero di versione di rilascio desiderato (ad es. `v0.1.0`) e `ARCH` con `x86_64` o `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

L'archivio viene estratto nella sottodirectory `anydb/` per non inquinare la directory di lavoro corrente. Struttura interna:

- `anydb/anydbd`: programma principale del server
- `anydb/anydb`: client CLI e strumenti di operations
- `anydb/conf/`: directory di configurazione predefinita per singolo nodo (contiene `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: modello di unità di servizio systemd
- `anydb/LICENSE`: licenza open source

Installare i binari, la directory di configurazione e l'unità di servizio systemd nei percorsi di sistema e creare la directory dei dati:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

In ambienti di produzione, impostare `ANYDB_POSTGRESQL_PASSWORD` tramite `/etc/default/anydb` oppure un file di override systemd (`sudo systemctl edit anydb`), evitando di codificare in chiaro la password nel file di unità; il token di amministrazione del tenant radice `adb1` va recuperato tramite `anydb init` dopo il primo deployment.

Per il significato e i valori predefiniti dei campi di ogni file di configurazione, consultare [Riferimento file di configurazione](./config.md).

## Pianificazione di porte e rete

Oltre alle porte esterne (`5432`, `9000`, `9187`), la comunicazione QUIC tra nodi occupa tre porte UDP consecutive a partire da `peer_listen` (di default `9200`–`9202`).

Prima del deployment, autorizzare nel firewall di rete interna del cluster questo insieme di porte UDP.

`admin_listen` espone health check, metriche di monitoraggio e interfaccia di amministrazione: negli ambienti di produzione, legarlo a un indirizzo di rete interna o localhost per non esporlo direttamente a Internet.

## Scenario 1: cluster HA simmetrico a tre nodi

Si assumano tre host di rete interna con indirizzi `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2), `10.0.0.3` (nodo 3): insieme costituiscono un pool di oggetti a tre repliche con consenso witness e codice di erasure `2+1`, tollerando il guasto di un singolo nodo senza perdita di dati né interruzione del servizio.

Sul nodo 1, creare la directory di configurazione `./conf` e scrivere i seguenti quattro file:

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

Sui nodi 2 e 3, utilizzare la medesima directory modificando in `node.nt` i valori di `node_id`, `admin_listen` e `peer_listen` rispettivamente in `2`, `10.0.0.2:9187`, `10.0.0.2:9200` per il nodo 2 e `3`, `10.0.0.3:9187`, `10.0.0.3:9200` per il nodo 3.

Avviare il servizio sui tre host con uno dei seguenti metodi.

Metodo A: avvio su bare metal via systemd

Copiare la configurazione in `/etc/anydb`, inserire la credenziale del database in `/etc/default/anydb` e avviare:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

È possibile verificare direttamente in foreground il comando di avvio:

```sh
anydbd --conf-dir /etc/anydb
```

Metodo B: avvio in container Docker

Su ciascuno dei tre host, montare le directory locali di configurazione e dati e avviare il container in modalità host networking:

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

Dopo l'avvio di tutti e tre i nodi, verificare lo stato di readiness dei nodi e lo stato del consenso witness:

Estrarre innanzitutto le credenziali di amministrazione dal token one-shot del tenant radice `adb1` nella risposta del nodo, quindi eseguire le seguenti query sull'interfaccia di amministrazione.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

A questo punto, ogni scrittura verso la porta `5432` o `9000` di un nodo qualsiasi viene automaticamente persistita su più nodi tramite il routing dei shard e lo strato object; sul lato applicativo è sufficiente predisporre un normale load balancer di livello 4 come ingresso unificato.

## Scenario 2: cluster con separazione storage/computazione per ruolo

Quando il throughput continua a crescere, è possibile separare il deployment dello storage stateful dall'ingresso di computazione stateless, consentendo il dimensionamento indipendente di ciascun layer.

- Gateway di protocollo stateless indipendente (ad es. nodo 4, `10.0.0.4`):

  In `node.nt` disabilitare lo storage locale e il consenso, conservando solo l'elenco di routing verso il cluster backend, e nella directory di configurazione posizionare esclusivamente `pg.nt` oppure `s3.nt`.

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

- Nodo di compattazione asincrona indipendente:

  Su un host a basso costo, configurare `compact.nt` ed eseguire `anydbd --roles compact` oppure il daemon autonomo `anydb-compactd`.

  Spostare la fusione LSM e la garbage collection dai nodi di query online.

- Rinforzo TLS bidirezionale tra datacenter:

  Quando i nodi comunicano tramite Internet, è obbligatorio configurare nella sezione `tls` di `node.nt` i campi completi `peer_ca_cert`, `peer_cert` e `peer_key` per abilitare l'autenticazione e la cifratura QUIC bidirezionali tra i nodi.

- Scrittura diretta su NVMe raw in Linux:

  I nodi di storage in produzione possono dichiarare in `nvme_li` di `obj.nt` il percorso del dispositivo a blocchi raw.

  Per la prima inizializzazione di un disco raw vuoto, è necessario approvare esplicitamente l'identità del dispositivo tramite `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, al fine di evitare scritture accidentali sul disco di sistema.

## Passi successivi

- [Inizializzazione e gestione delle credenziali](./init.md): completare l'inizializzazione unificata di tutti gli engine sui nodi del cluster tramite `admin_uds` e `anydb init`.
- [Provisioning e permessi PostgreSQL](../pg/provision.md): connettersi al database, gestire le risorse multi-organizzazione, utilizzare le estensioni integrate e consultare il consumo.
- [Provisioning e deployment dello storage oggetti](../storage/provision.md): ottenere le chiavi di accesso e leggere/scrivere gli oggetti tramite AWS CLI o SDK.
- [Espansione online e operations dello storage oggetti](../storage/ops.md): pre-check, hot scaling, instradamento ponderato e drain elegante.
- [Provisioning e deployment del runtime di funzioni](../fn/provision.md): distribuire funzioni, gestire le chiavi e configurare i trigger.
- [Riferimento file di configurazione](./config.md): consultare la documentazione completa di tutti i file di configurazione `.nt` e delle variabili d'ambiente.
- [Panoramica dell'architettura](../arch/overview.md): comprendere il design a livelli, la governance multitenant e le modalità di integrazione tra i vari livelli (per dettagli su [Layer di storage degli oggetti](../arch/storage.md) e [Layer di database relazionale](../arch/db.md)).
