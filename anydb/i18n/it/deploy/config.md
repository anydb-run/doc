# Riferimento file di configurazione

AnyDB utilizza una configurazione basata su directory in formato [NestedText](https://nestedtext.org/) (`.nt`); tutti i campi vengono validati in modalità strict all'avvio e qualsiasi errore di ortografia o campo sconosciuto causa il rifiuto immediato dell'avvio.

La priorità di risoluzione della directory di configurazione è: riga di comando `--conf-dir` > variabile di ambiente `ANYDB_CONF_DIR` > percorso predefinito `/etc/anydb`.

All'interno della directory, `node.nt` è un file obbligatorio; gli altri file `.nt` possono essere inseriti secondo le esigenze per abilitare i rispettivi ruoli, oppure è possibile disattivarli scrivendo esplicitamente `enabled: false` nel file.

## Obbligatorio: node.nt

`node.nt` definisce l'identità del nodo, gli indirizzi di ascolto, il numero di core, la sicurezza delle trasmissioni, la topologia del consensus e i parametri di runtime condivisi.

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

Campi comuni a livello superiore:

- `node_id`: identificativo univoco del nodo all'interno del cluster; `anydbd` richiede un intero non negativo, mentre `anydb-compactd` supporta anche testo non vuoto.
- `worker_core_cnt`: numero di core di lavoro.
- `pin_cpu_li`: facoltativo, elenco di binding di core CPU separati da virgola (es. `"1,2,3,4"`).
- `data_dir`: directory locale per il persisting dei dati e dei metadati su disco.
- `keyspace_prefix`: prefisso di isolamento dello spazio dei chiavi logico condiviso da tutti i motori.
- `admin_listen`: indirizzo di ascolto per la gestione e le sonde HTTP; espone `/livez`, `/healthz`, `/metrics` e le interfacce di amministrazione; negli ambienti di produzione si consiglia di vincolare a un indirizzo intranet o localhost.
- `admin_uds`: percorso del socket Unix di amministrazione locale (utilizzato dai comandi di inizializzazione e recovery).
- `node_key`: percorso del file contenente la chiave di firma HMAC del nodo.
- `uds_dir`: directory dei socket Unix di protocollo locale.
- `peer_listen`: indirizzo di ascolto principale QUIC per le comunicazioni inter-nodo.
- `peer_listen_li`: facoltativo, elenco aggiuntivo di indirizzi di ascolto inter-nodo (non deve essere vuoto né contenere duplicati).
- `advertise_endpoint_li`: elenco di endpoint multi-piano annunciati dal nodo; ogni elemento supporta `addr`, `net_class` facoltativa (`private` o `public`), `planes` facoltativa (`control` / `data` / `bulk` / `all`), `nic_group` facoltativa, `weight` facoltativa (valore predefinito `100`); `endpoint_li` è un alias legacy e i due campi non devono essere in conflitto.
- `peer_endpoint_li`: stringa di indirizzi dei peer del cluster separati da virgola.
- `shutdown_grace_ms`: finestra di attesa per lo svuotamento in caso di arresto graceful (millisecondi).
- `kv_enabled`: abilitazione esplicita del ruolo KV quando `--roles` non viene specificato.
- `consensus_enabled`: abilitazione esplicita del ruolo di consensus quando `--roles` non viene specificato.
- `kv_peer_li`: elenco di indirizzi dei peer KV utilizzati per il routing inter-nodo.
- `obj_peer_li`: elenco di indirizzi dei peer object storage utilizzati per il routing inter-nodo.

Campi di sicurezza delle trasmissioni `tls` (ereditabili dai vari moduli di protocollo e sovrapponibili in base alle esigenze):

- `tls.mode`: livello TLS, valori ammessi `disabled`, `allow` o `require`; `tls_mode` a livello superiore è un alias e i due campi non devono essere in conflitto.
- `tls.cert`: percorso del file della catena di certificati PEM; `tls_cert` a livello superiore è un alias.
- `tls.key`: percorso del file della chiave privata PEM; `tls_key` a livello superiore è un alias.
- `tls.peer_ca_cert`: percorso del file CA per la validazione della catena di certificati, utilizzato per il TLS bidirezionale QUIC inter-nodo.
- `tls.peer_cert`: percorso del file della catena di certificati utilizzato per le comunicazioni inter-nodo.
- `tls.peer_key`: percorso del file della chiave privata utilizzato per le comunicazioni inter-nodo.
- I tre campi `peer_*` sopraelencati devono essere configurati tutti insieme oppure omessi tutti insieme; non è consentito specificarne solo alcuni o lasciarli vuoti. In presenza di un endpoint di annuncio raggiungibile da Internet pubblico e con la validazione abilitata, tutti e tre i campi sono obbligatori.

Sotto-sezione di consensus e sharding `consensus`:

- `cluster_id`: identificativo di cluster univoco a livello globale, diverso da zero.
- `seed_li`: elenco di indirizzi dei nodi seed utilizzati all'avvio o all'ingresso nel cluster.
- `witness_li`: elenco di indirizzi dei nodi witness (`node_id@ip:port` o `ip:port`).
- `consensus_peer_li`: elenco dei membri del consensus (`node_id@ip:port`).
- `learner`: avvio del nodo in qualità di learner non votante.
- `lease_ttl_ms`: durata della lease del nodo leader (millisecondi).
- `heartbeat_ms`: intervallo di heartbeat del consensus (millisecondi).
- `election_timeout_ms`: timeout dell'elezione (millisecondi).
- `shard_count`: numero di shard alla bootstrap.
- `init_shard_li`: elenco dei numeri di shard gestiti esplicitamente all'avvio.

Altre sotto-sezioni di runtime facoltative:

- `storage`: contiene `data_dir` e `peer_endpoint_li` separati da virgola.
- `autoid`: tuning della cache degli ID autoincrementati; contiene `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: persisting delle metriche e policy di retention; contiene `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Object storage: obj.nt

Definisce i percorsi NVMe fisici locali, il pool di storage con erasure coding iniziale e gli indirizzi dei nodi object remoti.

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

Descrizione dei campi:

- `enabled`: abilitazione del ruolo object storage; il valore predefinito è `true` quando il file è presente.
- `nvme_li`: elenco di directory NVMe fisiche locali o dispositivi a blocchi raw; ogni elemento contiene `path` obbligatorio e i campi facoltativi `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` ed `ec_m` devono essere specificati insieme o omessi entrambi; in caso di omissione si ereditano i parametri geometrici del primo storage pool).
- `pool_li`: elenco dei pool di storage iniziali; i nomi dei pool non possono essere vuoti né duplicati. Ogni elemento contiene:
  - `name`: nome dello storage pool.
  - `ec`: rapporto di erasure coding `K+M` (`K >= 1`; per la scrittura diretta su singola macchina è `1+0`); per impostazione predefinita si richiede `K + M <= 32`.
  - `allow_wide_ec`: consente rapporti di erasure coding wide con più di 32 shard (massimo `K + M <= 255`).
  - `stripe_byte`: numero di byte dell'unità a strisce, deve essere maggiore di `0`, valore predefinito `65536`.
  - `weight`: peso di pianificazione per le scritture, deve essere maggiore di `0`, valore predefinito `100`.
  - `tier`: etichetta di tiering dello storage, non può essere vuota, valore predefinito `standard`.
- `obj_peer_li`: elenco degli indirizzi aggiuntivi dei nodi remoti di object storage.

## Protocollo PostgreSQL: pg.nt

Attiva l'ascolto del protocollo di rete PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Descrizione dei campi:

- `enabled`: se attivare il gateway PostgreSQL, predefinito `true` quando il file esiste.
- `plain_listen`: indirizzo di ascolto TCP in chiaro.
- `tls_listen`: indirizzo di ascolto TLS indipendente; una volta configurato, richiede che la modalità TLS effettiva sia `allow` o `require` e che siano presenti `cert` e `key`.
- `uds_dir`: directory dei socket Unix, in sovrascrittura rispetto a `node.nt`.
- `tls`: sezione di sovrascrittura TLS indipendente, eredita la configurazione predefinita `tls` da `node.nt`.
- `default_org_timeout`: timeout predefinito massimo per istruzione (millisecondi).

## Gateway object storage S3: s3.nt

Attiva il gateway HTTP per object storage compatibile con S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Descrizione dei campi:

- `enabled`: se attivare il gateway S3, predefinito `true` quando il file esiste.
- `listen`: indirizzo di ascolto HTTP per S3 (alias di `plain_listen`, non devono essere in conflitto se configurati entrambi).
- `plain_listen`: indirizzo di ascolto in chiaro esplicito.
- `virtual_host_domain_li`: elenco di domini per la modalità virtual host; il gateway embeddato attuale supporta al massimo 1 dominio non vuoto.

I seguenti campi sono stati inseriti nella definizione dello schema di configurazione, ma il gateway S3 embeddato attuale non li supporta ancora: al riavvio, se vengono assegnati valori non vuoti, verranno rifiutati: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (i sottoelementi includono `name`, `pool`, `ec`, `allow_wide_ec`).

## Compattazione in background: compact.nt

Attiva il ruolo senza stato per la fusione LSM in background e il recupero dei file orfani.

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

Descrizione dei campi:

- `enabled`: se attivare il ruolo di compattazione, predefinito `true` quando il file esiste.
- `work_dir`: facoltativo, directory temporanea per la fusione e il riordino locale (non può essere vuoto se compilato).
- `poll_ms`: intervallo di polling dei task (millisecondi), deve essere maggiore di `0`, valore predefinito `1000`.
- `heartbeat_ms`: intervallo del heartbeat del lease (millisecondi), deve essere maggiore di `0`, valore predefinito `2000`.
- `lease_timeout_ms`: durata di scadenza del lease (millisecondi), deve essere strettamente maggiore di `heartbeat_ms`, valore predefinito `10000`.
- `gc_grace_ms`: periodo di grazia per il recupero sicuro dei file SST scaduti (millisecondi), deve essere maggiore di `0`, valore predefinito `60000`.
- `max_job_cnt`: numero massimo di task di compattazione concorrenti per round, deve essere maggiore di `0`, valore predefinito `4`.
- `bottommost_level`: livello LSM più basso target della compattazione, deve essere maggiore di `0`, valore predefinito `6`.

## Runtime per funzioni serverless: worker.nt

Configura i guardrail delle risorse per le istanze isolate di funzioni serverless.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Descrizione dei campi:

- `enabled`: se attivare il runtime delle funzioni, predefinito `true` quando il file esiste.
- `max_workers`: numero massimo di istanze concorrenti per core, deve essere maggiore di `0`, valore predefinito `8`.
- `mem_limit_mb`: limite di memoria per istanza (MiB), deve essere maggiore di `0`, valore predefinito `64`.
- `timeout_ms`: timeout massimo per singola esecuzione (millisecondi), deve essere maggiore di `0`, valore predefinito `30000`.

## Task pianificati: cron.nt

Configura i parametri del ciclo di pianificazione dei task distribuiti.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Descrizione dei campi:

- `enabled`: se attivare il pianificatore, predefinito `true` quando il file esiste.
- `tick_ms`: passo di verifica del ciclo di pianificazione (millisecondi), deve essere maggiore di `0`, valore predefinito `1000`.
- `max_concurrent`: numero massimo di task innescati in concorrenza per istanza, deve essere maggiore di `0`, valore predefinito `16`.

## Risoluzione DNS autoritativa: dns.nt

Attiva il servizio interno di risoluzione DNS autoritativa via UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Descrizione dei campi:

- `enabled`: se attivare il servizio di risoluzione dei nomi, predefinito `true` quando il file esiste.
- `listen_addr`: indirizzo IP di ascolto.
- `listen_port`: porta di ascolto.
- `max_udp_payload`: numero massimo di byte del payload di risposta UDP.
- `rrl_per_sec`: limite di velocità delle risposte (per secondo).
- `cache_max_byte`: limite di memoria della cache (byte).
- `soa_mname`: nome del server DNS primario SOA.
- `soa_rname`: dominio dell'indirizzo e-mail del responsabile SOA.
- `soa_serial`: numero di serie SOA.
- `soa_refresh`: intervallo di aggiornamento SOA (secondi).
- `soa_retry`: intervallo di nuovo tentativo SOA (secondi).
- `soa_expire`: tempo di scadenza SOA (secondi).
- `soa_minimum`: tempo di vita minimo della cache negativa SOA (secondi).
- `root_base`: prefisso di riferimento per il dominio radice.

## Servizio di posta: mail.nt

Attiva l'interfaccia HTTP per la ricezione in entrata, l'invio in uscita e l'inoltro.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Descrizione dei campi:

- `enabled`: se attivare il servizio di posta, predefinito `true` quando il file esiste.
- `hostname`: nome host della posta dichiarato verso l'esterno.
- `port_li`: porte di ascolto, supporta una singola stringa o un elenco di stringhe (alias `ports`), ogni elemento deve essere un numero di porta valido.
- `max_msg_byte`: numero massimo di byte per singolo messaggio.
- `auth_cache_ttl_ms`: durata della cache di autenticazione (millisecondi).
- `auth_cache_max_byte`: limite della cache di autenticazione (byte).
- `outbound_concurrency`: numero massimo di consegne in uscita in concorrenza.
- `tls_cert_path`: percorso del certificato TLS per il servizio di posta.
- `tls_key_path`: percorso della chiave privata TLS per il servizio di posta.
- `tls_enabled`: se abilitare TLS (stringa booleana).
- `mem_budget_byte`: limite del budget di memoria (byte).
- `max_received_hops`: limite massimo del numero di hop in `Received`.
- `strict_dmarc_temp_err`：gestione degli errori temporanei DMARC in modalità rigorosa (stringa booleana).
- `fbl_local_parts`：elenco degli indirizzi locali del feedback loop (supporta una singola stringa o un elenco di stringhe).
- `trusted_fbl_domains`：elenco dei domini feedback loop fidati (supporta una singola stringa o un elenco di stringhe).
- `bucket_resource_id`：numero di risorsa del bucket di archiviazione associato.
- `forward_http_listen`：indirizzo di ascolto del servizio di inoltro HTTP (deve essere un indirizzo socket valido).
- `forward_http_trust_proxy`：se il servizio di inoltro HTTP fida delle intestazioni del proxy inverso (stringa booleana).
- `public_base_url`：URL radice di accesso pubblico (deve iniziare con `http://` o `https://`).

## Variabili di ambiente comuni

- `ANYDB_CONF_DIR`：specifica il percorso della directory di configurazione; entra in vigore quando non viene passato `--conf-dir` sulla riga di comando; se non è impostata, per impostazione predefinita legge da `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`：imposta la password del superutente predefinito di PostgreSQL.
- L'interfaccia HTTP di amministrazione non legge più le variabili di ambiente del token statico; utilizzare un token `adb1` emesso da `anydb init` o `anydb recover-root`, passandolo tramite `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
