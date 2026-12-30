# Konfigurazio-fitxategien erreferentzia

AnyDBk [NestedText](https://nestedtext.org/)（`.nt`）direktorio-egituradun konfigurazioa erabiltzen dio；eremu guztiek abiaraztean modu zorrotzeko egiaztapena jasaten dute，eta ortografia-akatsak edo ezagutzen ez diren eremuak aurkitzen direnean，abiarazpena zuzenean ukatzen da.

Konfigurazio-direktorioen deskonposizio-lehentasuna honako hau da：komando-lerroko `--conf-dir` > `ANYDB_CONF_DIR` ingurune-aldagaia > `/etc/anydb` bide lehenetsia.

Direktorioan `node.nt` nahitaezko fitxategia da；gainerako `.nt` fitxategiak behar direnean gehitu daitezke dagokien rola aktibatzeko，edo fitxategian `enabled: false` idatzi daiteke desaktibatzeko.

## Nahitaezkoa：node.nt

`node.nt` fitxategiak nodoaren identitatea，entzuteko helbidea，nukleo kopurua，transmisio-segurtasuna，adostasun-topologia eta partekatutako exekuzio-ingurunearen parametroak definitzen ditu.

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

Goi-mailako eremu ohikoak：

- `node_id`：klusterrako nodo-identifikatzaile bakarra；`anydbd`-k zenbaki oso ez-negatiboa eskatzen du，eta `anydb-compactd`-k testu ez-hutsa ere onartzen du.
- `worker_core_cnt`：lan-nukleo kopurua.
- `pin_cpu_li`：aukerakoa，koma bidez bereizitako CPU nukleoen lotze-zerrenda（adibidez，`"1,2,3,4"`）.
- `data_dir`：datu eta metadatu lokalen diskoan gordetzeko direktorioa.
- `keyspace_prefix`：motor guztiek partekatutako giltza-espazio logikoaren isolamendu-prefijoa.
- `admin_listen`：HTTP kudeaketa- eta proba-entzuteko helbidea；`/livez`、`/healthz`、`/metrics` eta kudeaketa-interfazeak eskaintzen ditu；produzio-inguruneetan，sarrera pribatuko edo lokalko helbideari lotzea gomendatzen da.
- `admin_uds`：tokiko kudeaketarako Unix soketaren bidea（abiarazte- eta berreskuratze-agintzetan erabiltzen da）.
- `node_key`：nodoaren HMAC sinadura-giltzaren fitxategi-bidea.
- `uds_dir`：tokiko protokolorako Unix soketen direktorioa.
- `peer_listen`：nodoen arteko QUIC entzuteko helbide nagusia.
- `peer_listen_li`：aukerakoa，nodoen arteko entzuteko helbide gehigarrien zerrenda（ezin da hutsik edo errepikatuta egon）.
- `advertise_endpoint_li`：nodo honek kanpora iragartzen dituen plano anitzeko amaiera-puntuen zerrenda（bakoitzak `addr` onartzen du，eta aukeran `net_class`（`private` edo `public`），`planes`（`control` / `data` / `bulk` / `all`），`nic_group` eta `weight`（lehenetsia `100`）adieraz ditzake）；`endpoint_li` bertsio zaharreko sinonimoa da，biak ezin dira gatazkan egon.
- `peer_endpoint_li`：klusterrako beste nodoen helbideen koma bidez bereizitako katua.
- `shutdown_grace_ms`：itzalpen leuneko itxaronaldi-leihotxea（milisegundo）.
- `kv_enabled`：`--roles` transmititu ez bada，KV rola aktibatu ala ez argi kontrolatzen du.
- `consensus_enabled`：`--roles` transmititu ez bada，adostasun-rola aktibatu ala ez argi kontrolatzen du.
- `kv_peer_li`：nodoen arteko rutean erabiltzen diren KV amaiera-puntuen zerrenda.
- `obj_peer_li`：nodoen arteko rutean erabiltzen diren objektu-biltegiratzearen amaiera-puntuen zerrenda.

Transmisio-segurtasuneko `tls` eremua（protokolo-modulu bakoitzak heredatu eta behar direnean gainidatz dezake）：

- `tls.mode`：TLS maila；balioak `disabled`、`allow` edo `require` dira；goi-mailako `tls_mode` sinonimoa da，biak ezin dira gatazkan egon.
- `tls.cert`：PEM ziurtagiri-katearen fitxategi-bidea；goi-mailako `tls_cert` sinonimoa da.
- `tls.key`：PEM giltza pribatuaren fitxategi-bidea；goi-mailako `tls_key` sinonimoa da.
- `tls.peer_ca_cert`：ziurtagiri-katea egiaztatzeko CA fitxategiaren bidea，nodoen arteko QUIC TLS bi noranzkorako erabiltzen da.
- `tls.peer_cert`：nodoen arteko komunikazioetan erabiltzen den ziurtagiri-katearen fitxategi-bidea.
- `tls.peer_key`：nodoen arteko komunikazioetan erabiltzen den giltza pribatuaren fitxategi-bidea.
- Goiko hiru `peer_*` eremuetako guztiak batera konfiguratu edo batera utzi behar dira；eremu batzuk bakarrik konfiguratzea edo hutsik uztea ez da onartzen；kanpoko sarera iristeko iragarritako amaiera-puntu bat badago eta egiaztapena aktibatuta badago，hiruak nahitaezkoak dira.

Adostasunaren eta zatietarako `consensus` azpiatala：

- `cluster_id`：mundu mailako bakarra eta ez-nuluko kluster-identifikatzailea.
- `seed_li`：klusterra abiaraztean edo hura sartzeko erabiltzen diren hasierako nodoen helbideen zerrenda.
- `witness_li`：lekuko-nodoen helbideen zerrenda（`node_id@ip:port` edo `ip:port`）.
- `consensus_peer_li`：adostasuneko kideen zerrenda（`node_id@ip:port`）.
- `learner`：boto-aholkurik gabeko ikasle gisa abiarazi ala ez.
- `lease_ttl_ms`：nodo nagusiaren arrendamenduaren bizi-iraupena（milisegundo）.
- `heartbeat_ms`：adostasuneko bihotz-taupaden tartea（milisegundo）.
- `election_timeout_ms`：hauteskunde-denbora-muga（milisegundo）.
- `shard_count`：hasierako konfigurazioan sortutako zati kopurua.
- `init_shard_li`：abiaraztean argi kudeatzen diren zati-zenbakien zerrenda.

Beste exekuzio-ingurunearen azpiatal aukerak：

- `storage`：`data_dir` eta koma bidez bereizitako `peer_endpoint_li` barne hartzen ditu.
- `autoid`：autohanditze-zenbakiaren cacheari buruzko doikuntzak；`max_entry`、`min_step`、`max_step`、`max_step_i32` eta `ttl_ms` barne hartzen ditu.
- `usage`：neurketa-datuak diskoan gordetzeko eta mantentzeko politika；`flush_interval_ms`、`hourly_retention_day` eta `daily_retention_month` barne hartzen ditu.

## Objektu-biltegiratzea：obj.nt

Tokiko NVMe bide fisikoa，hasierako gabeketa-eta-zuzentzeko kodearen biltegiratze-pilota eta urruneko objektu-nodoen helbideak definitzen ditu.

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

Eremuen azalpenak：

- `enabled`：objektu-biltegiratze-rola aktibatu ala ez；fitxategia badago，balioa `true` da lehenetsita.
- `nvme_li`：tokiko NVMe direktorioen edo bloke-gailu biluzien zerrenda；bakoitzak nahitaezko `path` du，eta aukeran `io_budget_cost`、`ec_k` eta `ec_m`（`ec_k` eta `ec_m` pareka bete edo batera utzi behar dira；utzita geratuz gero，lehen biltegiratze-pilaren parametro geometrikoak heredatzen dira）.
- `pool_li`：hasierako biltegiratze-piloen zerrenda；izenak ezin dira hutsik edo errepikatuta egon，eta bakoitzak honako hauek ditu：
  - `name`：biltegiratze-pilaren izena.
  - `ec`：gabeketa-eta-zuzentzeko kodearen proportzioa，`K+M`（`K >= 1`；maka bakarreko zuzeneko idazketarako，`1+0`）；lehenetsitako muga `K + M <= 32` da.
  - `allow_wide_ec`：32 zatitik gorako proportzio zabaleko gabeketa-eta-zuzentzeko kodea onartu ala ez（guztira，`K + M <= 255`）.
  - `stripe_byte`: Traka unitateko byte kopurua, `0` baino handiagoa izan behar du, lehenetsia `65536`.
  - `weight`: Idazketa eskedapen-pentsua, `0` baino handiagoa izan behar du, lehenetsia `100`.
  - `tier`: Biltegiratze mailako etiketa, ezin da hutsik egon, lehenetsia `standard`.
- `obj_peer_li`: Objetu biltegiratze nodo urrun gehigarrien helbide zerrenda.

## PostgreSQL protokoloa: pg.nt

PostgreSQL wire protokoilo entzunezkoa aktibatu.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Eremu deskribapenak:

- `enabled`: PostgreSQL ateak aktibatuta dagoen edo ez; fitxategia dagoenean lehenetsia `true`.
- `plain_listen`: Argi-tekstuko TCP entzunezko helbidea.
- `tls_listen`: TLS entzunezko helbide independentea; konfiguratuta dagoenean, indarrean dagoen TLS modua `allow` edo `require` izan behar du, eta `cert` eta `key` izan behar ditu.
- `uds_dir`: `node.nt`-ko Unix socket direktorioa gaindi egiten duena.
- `tls`: TLS gaindi-sekzio independentea, `node.nt`-tik `tls` lehenetsi konfigurazioa jasotzen duena.
- `default_org_timeout`: Idazmenaren lehenetsi denbora-muga goia (milisegundotan).

## S3 objetu biltegiratze ateak: s3.nt

S3 konpatibilea den objetu biltegiratze HTTP ateak aktibatu.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Eremu deskribapenak:

- `enabled`: S3 ateak aktibatuta dagoen edo ez; fitxategia dagoenean lehenetsia `true`.
- `listen`: S3 HTTP entzunezko helbidea (`plain_listen`-ren sinonimoa; biak aldi berean konfiguratuta daudenean ezin dute kontraesarri).
- `plain_listen`: Esplizituki argi-tekstuko entzunezko helbidea.
- `virtual_host_domain_li`: Bereizitako ostatu moduko domeinu zerrenda; uneko murgildutako ateak gehienez 1 domeinu ez-huts onartzen du.

Hurrengo eremuak konfigurazio-eskemaren definizioan sartu dira, baina uneko murgildutako S3 ateak oraindik ez ditue onartzen; abiaraztean balio ez-hutsak bete badaitez baztertuko dira: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (azpielemetuak `name`, `pool`, `ec`, `allow_wide_ec` barne hartzen ditu).

## Atzealdeko compactazioa: compact.nt

Egoera gabeko atzealdeko LSM elkartze eta utzitako fitxategi berreskuratze rolak aktibatu.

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

Eremu deskribapenak:

- `enabled`: Compactazio rolak aktibatuta dagoen edo ez; fitxategia dagoenean lehenetsia `true`.
- `work_dir`: Aukerakoa; lokal mailako azpico compactazio ordenaketa aldi baterako direktorioa (betetzen bada ezin da hutsik egon).
- `poll_ms`: Lanen polling tartea (milisegundotan), `0` baino handiagoa izan behar du, lehenetsia `1000`.
- `heartbeat_ms`: Maileuaren bihotz-untziketa tartea (milisegundotan), `0` baino handiagoa izan behar du, lehenetsia `2000`.
- `lease_timeout_ms`: Maileuaren itun amaiera (milisegundotan), `heartbeat_ms` baino zorrotz handiagoa izan behar du, lehenetsia `10000`.
- `gc_grace_ms`: Ituna amaitutako SST fitxategien seguru berreskuratze grazia aldia (milisegundotan), `0` baino handiagoa izan behar du, lehenetsia `60000`.
- `max_job_cnt`: Birka bateko maximo paralelo compactazio lan kopurua, `0` baino handiagoa izan behar du, lehenetsia `4`.
- `bottommost_level`: Compactazio helburuko azkeneko LSM maila, `0` baino handiagoa izan behar du, lehenetsia `6`.

## Serverik gabeko funzioen exekuziorakoitza: worker.nt

Serverik gabeko funzioen isolatu instantzien baliabide harresiak konfiguratu.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Eremu deskribapenak:

- `enabled`: Funtzioen exekuziorakoitza aktibatuta dagoen edo ez; fitxategia dagoenean lehenetsia `true`.
- `max_workers`: Nuklo bakoitzeko maximo paralelo instantzia kopurua, `0` baino handiagoa izan behar du, lehenetsia `8`.
- `mem_limit_mb`: Instantzia bakoitzeko memoriaren muga goia (MiB), `0` baino handiagoa izan behar du, lehenetsia `64`.
- `timeout_ms`: exekuzio bakarreko denbora-muga (milisegundo), `0` baino handiagoa izan behar du, lehenetsia `30000`.

## Programatutako zereginak: cron.nt

Banatutako zeregin programatuen planifikazio-begiztaren parametroak konfiguratzen ditu.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Eremuen deskribapena:

- `enabled`: programatutako planifikatzailea gaituta dagoen ala ez; fitxategia badago, lehenetsia `true` da.
- `tick_ms`: planifikazio-begiztaren egiaztatze-pausoa (milisegundo), `0` baino handiagoa izan behar du, lehenetsia `1000`.
- `max_concurrent`: instantzia bakarreko aldi bereko zeregin-abiarazte kopuru maximoa, `0` baino handiagoa izan behar du, lehenetsia `16`.

## Domeinu-izenaren ebazpen autoritarioa: dns.nt

Barneko UDP/TCP domeinu-izenaren ebazpen autoritarioaren zerbitzua gaitzen du.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Eremuen deskribapena:

- `enabled`: domeinu-izenaren ebazpen-zerbitzua gaituta dagoen ala ez; fitxategia badago, lehenetsia `true` da.
- `listen_addr`: entzuten duen IP helbidea.
- `listen_port`: entzuten duen portua.
- `max_udp_payload`: UDP erantzunaren karga-byte kopuru maximoa.
- `rrl_per_sec`: erantzunen tasa-muga (segundoko).
- `cache_max_byte`: katxe-memoriaren muga (byte).
- `soa_mname`: SOA domeinu-zerbitzari nagusiaren izena.
- `soa_rname`: SOA administratzailearen posta-elektronikoaren domeinua.
- `soa_serial`: SOA serie-zenbakia.
- `soa_refresh`: SOA berrizketa-tarte (segundo).
- `soa_retry`: SOA saio-tarte (segundo).
- `soa_expire`: SOA iraungitze-denbora (segundo).
- `soa_minimum`: SOA cache negatiboaren bizitza-denbora minimoa (segundo).
- `root_base`: Oinarrizko eremuaren oinarrizko aurrezfixua.

## Posta zerbitzua: mail.nt

Sartu-posta jasotzea, irteera-posta bidaltzea eta irdizkatzeko HTTP interfazea gaitu.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Eremu-azaldura:

- `enabled`: Posta zerbitzua gaitu edo ez; fitxategia dagoenean `true` da lehenetsia.
- `hostname`: Kanpoan adierazitako posta ostalari-izena.
- `port_li`: entzuzeko portua; kate bakarra edo kate-zerrenda onartzen du (alias gisa `ports`), baina bakoitza portu-zenbaki baliozkoa izan behar du.
- `max_msg_byte`: mezu bakoitzeko byte gehienezko kopurua.
- `auth_cache_ttl_ms`: autifikazio-cachearen baliotasun-matxura (milisegundotan).
- `auth_cache_max_byte`: autifikazio-cachearen muga (byteetan).
- `outbound_concurrency`: igorleko bidalketako konpetzio-kopuru handiena.
- `tls_cert_path`: posta-zerbitzariaren TLS ziurtagiriaren bidea.
- `tls_key_path`: posta-zerbitzariaren TLS gako pribatuaren bidea.
- `tls_enabled`: TLS aktibatuta dagoen ala ez (booleoko kate).
- `mem_budget_byte`: memoria aurrekontuaren muga (byteetan).
- `max_received_hops`: `Received` saltoko muga handiena.
- `strict_dmarc_temp_err`: DMARC errore tenporalak modu zorrotean tratatzen diren edo ez (kate booleanoa).
- `fbl_local_parts`: feedback loop-en tokiko helbideen zerrenda (kate bakarra edo kate-zerrenda onartzen du).
- `trusted_fbl_domains`: fidagarriak diren feedback loop-en domeinuen zerrenda (kate bakarra edo kate-zerrenda onartzen du).
- `bucket_resource_id`: lotutako bucketaren baliabide-zenbakia.
- `forward_http_listen`: HTTP birbidaltze-zerbitzuaren entzute-helbidea (socket helbide balioduna izan behar du).
- `forward_http_trust_proxy`: HTTP birbidaltzeak alderantzizko proxyaren goiburuak fidatzen dituen edo ez (kate booleanoa).
- `public_base_url`: kanpoko sarbiderako URL erroa (`http://` edo `https://`-rekin hasi behar du).

## Ohiko ingurune-aldagaiak

- `ANYDB_CONF_DIR`: konfigurazio-direktorioaren bidea zehazten du; komando-lerroan `--conf-dir` pasatzen ez denean aplikatzen da, eta ezarri ezean, lehenespenez `/etc/anydb` irakurtzen du.
- `ANYDB_POSTGRESQL_PASSWORD`: PostgreSQL supererabiltzailearen lehenespenezko pasahitza ezartzen du.
- Kudeaketarako HTTP interfazeak ez du jada token estatikoko ingurune-aldagairik irakurtzen; erabili `anydb init` edo `anydb recover-root` komanduek jaulkitako `adb1` tokena, eta bidali `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` bidez.
