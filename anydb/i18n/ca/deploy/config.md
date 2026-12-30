# Referència del fitxer de configuració

AnyDB utilitza una configuració per directori en format [NestedText](https://nestedtext.org/) (`.nt`); tots els camps se validen en mode estricte en l'arrencada, i qualsevol error d'ortografia o camp desconegut provoca el rebuig directe de l'arrencada.

La prioritat de resolució del directori de configuració és: línia d'ordres `--conf-dir` > variable d'entorn `ANYDB_CONF_DIR` > ruta per defecte `/etc/anydb`.

El fitxer `node.nt` dins del directori és obligatori; els altres fitxers `.nt` s'activen simplement col·locant-los al directori segons la necessitat, o bé es pot escriure `enabled: false` explícitament al fitxer per desactivar-los.

## Obligatori: node.nt

`node.nt` defineix la identitat del node, les adreces d'escolta, el nombre de nuclis, la seguretat de transferència, la topologia de consens i els paràmetres compartits de temps d'execució.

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

Camps de nivell superior habituals:

- `node_id`: identificador únic del node dins el clúster; `anydbd` requereix un enter no negatiu, i `anydb-compactd` també admet text no buit.
- `worker_core_cnt`: nombre de nuclis de treball.
- `pin_cpu_li`: opcional, llista de nuclis de CPU assignats separats per comes (p. ex., `"1,2,3,4"`).
- `data_dir`: directori local on es persisteixen les dades i els metadades a disc.
- `keyspace_prefix`: prefix d'aïllament de l'espai de claus lògic compartit entre els diferents engines.
- `admin_listen`: adreça d'escolta HTTP per a la gestió i les sondes, que exposa `/livez`, `/healthz`, `/metrics` i les interfícies de gestió; es recomana vincular una adreça de xarxa interna o local en entorns de producció.
- `admin_uds`: ruta del socket Unix local per a la gestió (utilitzat per a ordres d'inicialització i recuperació).
- `node_key`: ruta del fitxer de clau de signatura HMAC del node.
- `uds_dir`: directori de sockets Unix locals per al protocol.
- `peer_listen`: adreça principal d'escolta QUIC entre nodes.
- `peer_listen_li`: opcional, llista d'adresses d'escolta addicionals entre nodes (no pot ser buida ni contenir duplicats).
- `advertise_endpoint_li`: llista de punts d'accés de múltiples plans que aquest node anuncia a l'exterior (cada element admet `addr`, `net_class` opcional amb valor `private` o `public`, `planes` opcional amb valor `control` / `data` / `bulk` / `all`, `nic_group` opcional, i `weight` opcional amb valor per defecte `100`); `endpoint_li` és un alias de versions anteriors, i ambdós no poden entrar en conflicte.
- `peer_endpoint_li`: cadena d'adresses de nodes parella del clúster separades per comes.
- `shutdown_grace_ms`: finestra d'espera per a l'evacuació en aturada elegant (mil·lisegons).
- `kv_enabled`: controla explícitament si s'activa el rol KV quan no s'ha especificat `--roles`.
- `consensus_enabled`: controla explícitament si s'activa el rol de consens quan no s'ha especificat `--roles`.
- `kv_peer_li`: llista d'adresses de nodes parella KV per a l'encaminament entre nodes.
- `obj_peer_li`: llista d'adresses de nodes parella d'emmagatzematge d'objectes per a l'encaminament entre nodes.

Camps de seguretat de transferència `tls` (que poden ser heretats per cada mòdul de protocol i sobreescrits segons la necessitat):

- `tls.mode`: nivell TLS, amb valors `disabled`, `allow` o `require`; `tls_mode` al nivell superior és un alias, i ambdós no poden entrar en conflicte.
- `tls.cert`: ruta del fitxer de cadena de certificats PEM; `tls_cert` al nivell superior és un alias.
- `tls.key`: ruta del fitxer de clau privada PEM; `tls_key` al nivell superior és un alias.
- `tls.peer_ca_cert`: ruta del fitxer CA per a la validació de la cadena de certificats, utilitzat per al TLS bidireccional QUIC entre nodes.
- `tls.peer_cert`: ruta del fitxer de cadena de certificats utilitzat per a la comunicació entre aquests nodes.
- `tls.peer_key`: ruta del fitxer de clau privada utilitzat per a la comunicació entre aquests nodes.
- Els tres camps `peer_*` esmentats anteriorment s'han de configurar o ometre tots alhora; està prohibit configurar només alguns camps o deixar-los en blanc. Quan existeix un punt d'accés anunciat accessible des d'Internet i la validació està activada, els tres camps són obligatoris.

Subsecció de consens i fragmentació `consensus`:

- `cluster_id`: identificador global únic i no nul del clúster.
- `seed_li`: llista d'adresses de nodes semilla utilitzats en l'arrencada o la incorporació al clúster.
- `witness_li`: llista d'adresses de nodes testimoni (`node_id@ip:port` o `ip:port`).
- `consensus_peer_li`: llista de membres del consens (`node_id@ip:port`).
- `learner`: si s'arrencar com a aprenent no vinent.
- `lease_ttl_ms`: durada de la llicència del node principal (mil·lisegons).
- `heartbeat_ms`: interval de bats de cor del consens (mil·lisegons).
- `election_timeout_ms`: temps d'expiració de l'elecció (mil·lisegons).
- `shard_count`: nombre de fragments en la inicialització inicial.
- `init_shard_li`: llista de números de fragments que es gestionen explícitament en l'arrencada.

Altres subseccions opcionals de temps d'execució:

- `storage`: inclou `data_dir` i `peer_endpoint_li` separat per comes.
- `autoid`: optimització de la memòria cau de nombres autogenerats; inclou `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: persistència de mesuraments a disc i política de retenció; inclou `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Emmagatzematge d'objectes: obj.nt

Defineix les rutes físiques NVMe locals, els pools d'emmagatzematge inicials de codi d'esborrament i les adresses dels nodes d'objectes remots.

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

Descripció dels camps:

- `enabled`: si s'activa el rol d'emmagatzematge d'objectes; quan el fitxer existeix, el valor per defecte és `true`.
- `nvme_li`: llista de directoris NVMe físics locals o dispositius de blocs nus; cada element inclou `path` obligatori, i els camps opcionals `io_budget_cost`, `ec_k` i `ec_m` (`ec_k` i `ec_m` s'han d'omplir en parella o ometre's simultàniament; quan s'ometen, s'hereten els paràmetres geomètrics del primer pool d'emmagatzematge).
- `pool_li`: llista de pools d'emmagatzematge inicials; els noms dels pools no poden ser buits ni duplicats; cada element inclou:
  - `name`: nom del pool d'emmagatzematge.
  - `ec`: proporció de codi d'esborrament `K+M` (`K >= 1`, escriptura directa en un sol node és `1+0`); per defecte, `K + M <= 32`.
  - `allow_wide_ec`: si s'admeten proporcions amples de codi d'esborrament amb més de 32 fragments (màxim `K + M <= 255`).
  - `stripe_byte`: nombre de bytes de la unitat de franja; ha de ser major que `0`, per defecte `65536`.
  - `weight`: pes d'ordenació d'escriptura; ha de ser major que `0`, per defecte `100`.
  - `tier`: etiqueta de capa d'emmagatzematge; no pot ser buida, per defecte `standard`.
- `obj_peer_li`: llista d'adreces de nodes d'emmagatzematge d'objectes remots addicionals.

## Protocol PostgreSQL: pg.nt

Habilita l'escolta del protocol wire de PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Descripció dels camps:

- `enabled`: si s'habilita la porta de PostgreSQL; per defecte `true` quan el fitxer existeix.
- `plain_listen`: adreça d'escolta TCP en text pla.
- `tls_listen`: adreça d'escolta TLS independent; un cop configurat, requereix que el mode TLS vàlid sigui `allow` o `require` i que es disposi de `cert` i `key`.
- `uds_dir`: directori de socets Unix que substitueix el de `node.nt`.
- `tls`: secció de substitució TLS independent; hereta la configuració per defecte de `tls` de `node.nt`.
- `default_org_timeout`: límit de temps d'expiració per defecte de l'enunciat (mil·lisegons).

## Porta d'emmagatzematge d'objectes S3: s3.nt

Habilita la porta HTTP d'emmagatzematge d'objectes compatible amb S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Descripció dels camps:

- `enabled`: si s'habilita la porta S3; per defecte `true` quan el fitxer existeix.
- `listen`: adreça d'escolta HTTP de S3 (sinònim de `plain_listen`; no pot haver-hi conflictes si es configuren simultàniament).
- `plain_listen`: adreça d'escolta explícita en text pla.
- `virtual_host_domain_li`: llista de noms de domini en mode d'amfitrió virtual; la porta integrada actual admet com a màxim 1 domini no buit.

Els següents camps s'han inclòs a la definició del model de configuració, però la porta S3 integrada actual no els admet encara; si s'omple un valor no buit en arrencada, se'ls refusarà: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subcamps incloent-hi `name`, `pool`, `ec`, `allow_wide_ec`).

## Compacció en segon pla: compact.nt

Habilita el rol sense estat d'unió LSM en segon pla i recuperació de fitxers òrfens.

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

Descripció dels camps:

- `enabled`: si s'habilita el rol de compacció; per defecte `true` quan el fitxer existeix.
- `work_dir`: opcional; directori temporal local d'ordenació de subcompacció (si s'omple, no pot ser buit).
- `poll_ms`: interval de sondeig de tasques (mil·lisegons); ha de ser major que `0`, per defecte `1000`.
- `heartbeat_ms`: interval de bat de cor de l'arrendament (mil·lisegons); ha de ser major que `0`, per defecte `2000`.
- `lease_timeout_ms`: temps d'expiració de l'arrendament (mil·lisegons); ha de ser estrictament major que `heartbeat_ms`, per defecte `10000`.
- `gc_grace_ms`: període de gràcia per a la recuperació segura de fitxers SST caducats (mil·lisegons); ha de ser major que `0`, per defecte `60000`.
- `max_job_cnt`: nombre màxim de tasques de compacció simultànies per cicle; ha de ser major que `0`, per defecte `4`.
- `bottommost_level`: nivell LSM més baix com a objectiu de la compacció; ha de ser major que `0`, per defecte `6`.

## Entorn d'execució de funcions sense servidor: worker.nt

Configura els guardails de recursos de les instàncies aïllades de funcions sense servidor.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Descripció dels camps:

- `enabled`: si s'habilita l'entorn d'execució de funcions; per defecte `true` quan el fitxer existeix.
- `max_workers`: nombre màxim d'instàncies simultànies per nucli; ha de ser major que `0`, per defecte `8`.
- `mem_limit_mb`: límit de memòria per instància (MiB); ha de ser major que `0`, per defecte `64`.
- `timeout_ms`: límit de temps d'expiració per execució individual (mil·lisegons); ha de ser major que `0`, per defecte `30000`.

## Tasques programades: cron.nt

Configura els paràmetres del cicle de programació de tasques programades distribuïdes.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Descripció dels camps:

- `enabled`: si s'habilita el planificador programat; per defecte `true` quan el fitxer existeix.
- `tick_ms`: pas de comprovació del cicle de programació (mil·lisegons); ha de ser major que `0`, per defecte `1000`.
- `max_concurrent`: nombre màxim de tasques activades simultàniament per instància; ha de ser major que `0`, per defecte `16`.

## Resolució de dominis autoritària: dns.nt

Habilita el servei integrat de resolució de dominis autoritària per UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Descripció dels camps:

- `enabled`: si s'habilita el servei de resolució de dominis; per defecte `true` quan el fitxer existeix.
- `listen_addr`: adreça IP d'escolta.
- `listen_port`: port d'escolta.
- `max_udp_payload`: nombre màxim de bytes de la càrrega de resposta UDP.
- `rrl_per_sec`: limitació de velocitat de les respostes (per segon).
- `cache_max_byte`: límit de memòria de la memòria cau (bytes).
- `soa_mname`: nom del servidor de noms principal SOA.
- `soa_rname`: nom de domini de la bústia de l'administrador SOA.
- `soa_serial`: número de sèrie SOA.
- `soa_refresh`: interval d'actualització SOA (segons).
- `soa_retry`: interval de reinici SOA (segons).
- `soa_expire`: temps d'expiració SOA (segons).
- `soa_minimum`: temps de vida mínim de la memòria cau negativa SOA (segons).
- `root_base`: prefix de referència del domini arrel.

## Servei de correu: mail.nt

Habilita la recepció de correu entrant, l'enviament de correu sortint i la interfície HTTP de reenviament.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Descripció dels camps:

- `enabled`: si s'habilita el servei de correu; per defecte `true` quan el fitxer existeix.
- `hostname`: nom d'amfitxió del correu proclamat externament.
- `port_li`: port o ports d'escolta; accepta un sol text o una llista de textos (sinònim `ports`); cada element ha de ser un número de port vàlid.
- `max_msg_byte`: nombre màxim de bytes per missatge.
- `auth_cache_ttl_ms`: vigència de la memòria cau d'autenticació (mil·lisegons).
- `auth_cache_max_byte`: límit de la memòria cau d'autenticació (bytes).
- `outbound_concurrency`: nombre màxim de lliuraments simultanis en sortida.
- `tls_cert_path`: ruta del certificat TLS del servei de correu.
- `tls_key_path`: ruta de la clau privada TLS del servei de correu.
- `tls_enabled`: si s'habilita TLS (cadena booleana).
- `mem_budget_byte`: límit pressupostat de memòria (bytes).
- `max_received_hops`: límit màxim de salts `Received`.
- `strict_dmarc_temp_err`：Si s'aplica el mode estricte per als errors temporals de DMARC (cadena booleana).
- `fbl_local_parts`：Llista d'adresses locals de bucle de retroalimentació (admet una única cadena o una llista de cadenes).
- `trusted_fbl_domains`：Llista de dominis de bucle de retroalimentació de confiança (admet una única cadena o una llista de cadenes).
- `bucket_resource_id`：Identificador de recursos del dipòsit associat.
- `forward_http_listen`：Adressa d'escolta del servei de reenviament HTTP (ha de ser una adreça de socket vàlida).
- `forward_http_trust_proxy`：Si el reenviament HTTP confia en les capçaleres de proxy invers (cadena booleana).
- `public_base_url`：URL d'arrel per a l'accés extern (ha de començar per `http://` o `https://`).

## Variables d'entorn habituals

- `ANYDB_CONF_DIR`：Especifica el camí del directori de configuració; té efecte quan no s'ha passat `--conf-dir` a la línia d'ordres, i si no es configura, es llegeix per defecte de `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`：Estableix la contrasenya del superusuari de PostgreSQL per defecte.
- La interfície HTTP d'administració ja no llegeix la variable d'entorn de token estàtic; utilitzeu el token `adb1` emès per `anydb init` o `anydb recover-root`, passant-lo mitjançant `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
