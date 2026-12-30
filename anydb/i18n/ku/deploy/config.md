# Referansa mîhengnameyê

AnyDB mîhengên peldankî bi [NestedText](https://nestedtext.org/) (`.nt`) bi kar tîne; hemû qad di dema destpêkirinê de bi awayekî hişk tên kontrolkirin, û xeletiyên nivîsînê an qadên nenas destpêkirinê rasterast red dikin.

Pêşengiya xwendina peldanka mîhengê wiha ye: `--conf-dir` a xeta fermanê > guherbara hawîrdorê `ANYDB_CONF_DIR` > rêya standard `/etc/anydb`.

Di peldankê de `node.nt` fîleyeke mecbûrî ye; fîleyên din ên `.nt` li gorî pêdiviyê têne danîn da ku rolên têkildar çalak bikin, an jî di fîleyê de bi eşkereyî `enabled: false` binivîsin da ku wan bigirin.

## Mecbûrî: node.nt

`node.nt` nasnameya girêkê, navnîşana guhdarîkirinê, hejmara navikên pêvajoyê, ewlehiya veguhastinê, topolojiya hevpeymaniyê û parametreyên hevpar ên dema xebitandinê diyar dike.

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

Qadên gelemperî yên asta jorîn:

- `node_id`: nasnameya yekta ya girêkê di hundirê komê de; `anydbd` hejmareke ne-negatîf dixwaze, lê `anydb-compactd` herwiha metna nevala jî piştgirî dike.
- `worker_core_cnt`: hejmara navikên kar.
- `pin_cpu_li`: vebijarkî, lîsteya navikên CPU-yê yên bi koma ve girêdayî, bi koma veqetandî (mînak `"1,2,3,4"`).
- `data_dir`: peldanka herêmî ya daneyan û metadaneyan.
- `keyspace_prefix`: pêşgirê veqetîner ê fezaya kilîdên mentiqî ku hemû motoran bi hevpar bi kar tînin.
- `admin_listen`: navnîşana guhdarîkirinê ya rêveberî û sondkirinê ya HTTP, ku `/livez`, `/healthz`, `/metrics` û navgînên rêveberiyê peyda dike; di hawîrdora hilberînê de tê pêşniyarkirin ku ev li ser tora hundirîn an navnîşana makîneyê were girêdan.
- `admin_uds`: rêya soketa Unixê ya rêveberiya herêmî (ji bo fermanên destpêkirin û vegerandinê tê bikaranîn).
- `node_key`: rêya fîleya mifteya îmzeya HMAC ya girêkê.
- `uds_dir`: peldanka soketên Unixê yên protokola herêmî.
- `peer_listen`: navnîşana sereke ya guhdarîkirinê ya QUIC di navbera girêkan de.
- `peer_listen_li`: vebijarkî, lîsteya navnîşanên zêde yên guhdarîkirinê di navbera girêkan de (nabe vala be an dubare be).
- `advertise_endpoint_li`: lîsteya xalên dawiya pir-erdî yên ku ev girêk ji derve re ragihîne (her yek `addr`-ê, `net_class`-a vebijarkî bi nirxên `private` an `public`, `planes`-a vebijarkî bi nirxên `control` / `data` / `bulk` / `all`, `nic_group`-a vebijarkî û `weight`-a vebijarkî bi nirxa standard `100` piştgirî dike); `endpoint_li` navê kevn e û ev her du nabe ku bi hev re nakok bin.
- `peer_endpoint_li`: rêzeya navnîşanên girêkên din ên komê, bi koma veqetandî.
- `shutdown_grace_ms`: dema bendê ya valakirina rêkûpêk di dema girtinê de (mîlîçirqe).
- `kv_enabled`: dema `--roles` neyê şandin, bi eşkereyî kontrol dike ka rola KV tê çalak kirin an na.
- `consensus_enabled`: dema `--roles` neyê şandin, bi eşkereyî kontrol dike ka rola hevpeymaniyê tê çalak kirin an na.
- `kv_peer_li`: lîsteya navnîşanên aliyên KV yên ji bo rêçêkirina di navbera girêkan de.
- `obj_peer_li`: lîsteya navnîşanên aliyên depokirina objeyan yên ji bo rêçêkirina di navbera girêkan de.

Qadên ewlehiya veguhastinê `tls` (dikarin ji aliyê modûlên cuda yên protokolê ve bên mîrasgirtin û li gorî pêdiviyê bên guhertin):

- `tls.mode`: asta TLS, bi nirxên `disabled`, `allow` an `require`; `tls_mode` ya asta jorîn navê wê yê alternatîf e û ev her du nabe ku bi hev re nakok bin.
- `tls.cert`: rêya fîleya zincîra sertîfîkayê ya PEM; `tls_cert` ya asta jorîn navê wê yê alternatîf e.
- `tls.key`: rêya fîleya mifteya taybet a PEM; `tls_key` ya asta jorîn navê wê yê alternatîf e.
- `tls.peer_ca_cert`: rêya fîleya CA ya ji bo kontrolkirina zincîra sertîfîkayan, ji bo TLS-a dualî ya QUIC di navbera girêkan de tê bikaranîn.
- `tls.peer_cert`: rêya fîleya zincîra sertîfîkayê ya ku ev girêk ji bo ragihandina di navbera xwe de bi kar tîne.
- `tls.peer_key`: rêya fîleya mifteya taybet a ku ev girêk ji bo ragihandina di navbera xwe de bi kar tîne.
- Ev her sê qadên `peer_*` divê an hemû bi hev re bên mîhengkirin an jî hemû bên valahîkirin; mîhengkirina tenê hin qadan an valahîhiştina wan qedexe ye. Dema xalên dawiya ragihandî yên ji tora giştî têne gihîştin hebin û kontrolkirin were çalak kirin, her sê jî mecbûrî ne.

Beşa hevpeymanî û parçeyan `consensus`:

- `cluster_id`: nasnameya ne-sifir û yekta ya komê li seranserê pergalê.
- `seed_li`: lîsteya navnîşanên girêkên tohumê yên ji bo destpêkirin an tevlîbûna komê tê bikaranîn.
- `witness_li`: lîsteya navnîşanên girêkên şahid (bi şêwaza `node_id@ip:port` an `ip:port`).
- `consensus_peer_li`: lîsteya endamên hevpeymaniyê (bi şêwaza `node_id@ip:port`).
- `learner`: diyar dike ka girêk wek xwendekarek bê dengê destpê bike an na.
- `lease_ttl_ms`: dema derbasbûna kirêya girêka sereke (mîlîçirqe).
- `heartbeat_ms`: navbera dilşadkirinên hevpeymaniyê (mîlîçirqe).
- `election_timeout_ms`: dema derbasbûna hilbijartinê (mîlîçirqe).
- `shard_count`: hejmara parçeyan di dema destpêkirina destpêkê de.
- `init_shard_li`: lîsteya hejmarên parçeyan yên ku di dema destpêkirinê de bi eşkereyî tên birêvebirin.

Beşên din ên vebijarkî yên dema xebitandinê:

- `storage`: `data_dir` û lîsteya `peer_endpoint_li` ya bi koma veqetandî dihewîne.
- `autoid`: başkirina pêşbirkên hejmarên xweber, ku `max_entry`, `min_step`, `max_step`, `max_step_i32` û `ttl_ms` dihewîne.
- `usage`: stratejiyên tomarkirina daneyên bikaranînê û parastina wan, ku `flush_interval_ms`, `hourly_retention_day` û `daily_retention_month` dihewîne.

## Depokirina objeyan: obj.nt

Rêyên fizîkî yên NVMe-yê yên herêmî, depoya destpêkê ya kodên sererastkirina xeletiyê û navnîşanên girêkên objeyan ên dûr diyar dike.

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

Şiroveya qadan:

- `enabled`: diyar dike ka rola depokirina objeyan tê çalak kirin an na; dema fîle hebe, nirxa standard `true` ye.
- `nvme_li`: lîsteya peldankên NVMe-yê yên fizîkî an amûrên blokî yên herêmî; her yek `path`-a mecbûrî û `io_budget_cost`, `ec_k` û `ec_m`-ên vebijarkî dihewîne (`ec_k` û `ec_m` divê bi cotan bên nivîsandin an jî her du bên valahîkirin; dema bên valahîkirin, parametreyên geometrîk ên depoya yekem tên mîrasgirtin).
- `pool_li`: lîsteya depoyên destpêkê; navên depoyan nabe vala an dubare bin, û her yek evan dihewîne:
  - `name`: navê depoyê.
  - `ec`: rêjeya kodên sererastkirina xeletiyê ya `K+M` (`K >= 1`; ji bo nivîsandina rasterast a li ser yek makîneyê `1+0` e); bi standardê `K + M <= 32` tê xwestin.
  - `allow_wide_ec`: diyar dike ka kodên sererastkirina xeletiyê yên bi rêjeyên fireh, ku ji 32 parçeyan derbas dibin, tên destûrdayîn an na (nirxa herî bilind `K + M <= 255` e).
  - `stripe_byte`: Hejmara bytên yekîna stripe, divê ji `0` mezintir be, bi awayekî berdest `65536` e.
  - `weight`: Giraniya rêvebirina nivîsandinê, divê ji `0` mezintir be, bi awayekî berdest `100` e.
  - `tier`: Nîşana qatbûna depokirinê, nabe vala be, bi awayekî berdest `standard` e.
- `obj_peer_li`: Lîsteya navnîşanên qonaxên depoyên objektî yên dûr ê zêde.

## Protokolê PostgreSQL: pg.nt

Guhdarîkirina protokola xeta PostgreSQL çalak dike.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Rêberiya qadan:

- `enabled`: Ma girtoka PostgreSQL çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `plain_listen`: Navnîşana guhdarîkirina TCP ya saf.
- `tls_listen`: Navnîşana guhdarîkirina TLS a serbixwe; piştî veastinê, moda TLS ya derbasdar divê `allow` an `require` be û `cert` û `key` hebin.
- `uds_dir`: Rêza sokaletê Unix a ji bo `node.nt` yê şûnde.
- `tls`: Beşa şûndeya serbixwe ya TLS, ya ji mîhengbûna berdest a `tls` ya `node.nt` tevrûyî dike.
- `default_org_timeout`: Sînorê dem-derbasbûna berdest a gotinê (mîlîsanîye).

## Girtoka depoya objektî S3: s3.nt

Girtoka HTTP ya depoya objektî ya bi hevgirtî S3 çalak dike.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Rêberiya qadan:

- `enabled`: Ma girtoka S3 çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `listen`: Navnîşana guhdarîkirina S3 HTTP (wek navê din ê `plain_listen`, dema her du hatine veastin nabe li hev xwepêkin).
- `plain_listen`: Navnîşana guhdarîkirina saf a diyarkirî.
- `virtual_host_domain_li`: Lîsteya navgiranên modê xizinkarê vîrtûel; girtoka nûvekirî ya niha herî zêde 1 navgira ne-vala piştgirî dike.

Qadên jêrîn di pîvana mîhengbûnê de hatine nivîsandin, lê girtoka nûvekirî ya S3 ya niha hîn piştgirî nade; dema destpêkirinê heke nirxek ne-vala were nivîsandin dê were radestkirin: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (perçeyên xweş `name`, `pool`, `ec`, `allow_wide_ec` dihewîne).

## Pêkhewandina paşxanê: compact.nt

Rola tevlêbûna LSM a paşxanê ya bê rewş û veterandina pelên tenêketî çalak dike.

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

Rêberiya qadan:

- `enabled`: Ma roleke pêkhewandinê çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `work_dir`: Hêja, rêza demkî ya rêzkirina pêkhewandina bingehîn a herêmî (dema were nivîsandin nabe vala be).
- `poll_ms`: Navbera lêgerîna kar (mîlîsanîye), divê ji `0` mezintir be, bi awayekî berdest `1000` e.
- `heartbeat_ms`: Navbera dilê kirayê (mîlîsanîye), divê ji `0` mezintir be, bi awayekî berdest `2000` e.
- `lease_timeout_ms`: Dema derbasbûna kirayê (mîlîsanîye), divê bi qasî ji `heartbeat_ms` mezintir be, bi awayekî berdest `10000` e.
- `gc_grace_ms`: Dema qencdariya veterandina ewle a SST yên derbasbûyî (mîlîsanîye), divê ji `0` mezintir be, bi awayekî berdest `60000` e.
- `max_job_cnt`: Hejmara herî zêde ya karên pêkhewandina hemdem di xalekê de, divê ji `0` mezintir be, bi awayekî berdest `4` e.
- `bottommost_level`: Qata herî jêrîn a LSM ya armancê pêkhewandinê, divê ji `0` mezintir be, bi awayekî berdest `6` e.

## Karûbarê fonksiyonên bê-server: worker.nt

Mîhengbûna sînorên çavkaniyên mînakên ji veqetandî yên fonksiyonên bê-server.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Rêberiya qadan:

- `enabled`: Ma karûbarê fonksiyonan çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `max_workers`: Hejmara herî zêde ya mînakên hemdem li ser her çekirkek, divê ji `0` mezintir be, bi awayekî berdest `8` e.
- `mem_limit_mb`: Sînorê jêrîn bîranîna her mînakê (MiB), divê ji `0` mezintir be, bi awayekî berdest `64` e.
- `timeout_ms`: Sînorê dem-derbasbûna yekeyekê (mîlîsanîye), divê ji `0` mezintir be, bi awayekî berdest `30000` e.

## Karên demsazî: cron.nt

Mîhengbûna parametreyên xalê rêvebirina karên demsazî yên belavbûyî.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Rêberiya qadan:

- `enabled`: Ma rêvebera demsazî çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `tick_ms`: Pêlê lêgerîna xalê rêvebirinê (mîlîsanîye), divê ji `0` mezintir be, bi awayekî berdest `1000` e.
- `max_concurrent`: Hejmara herî zêde ya karên destpêkera hemdem li ser her mînakê, divê ji `0` mezintir be, bi awayekî berdest `16` e.

## Bêhnivîsa navgira awtorîte: dns.nt

Xizmeta navînî ya bêhnivîsa navgira awtorîte ya UDP/TCP çalak dike.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Rêberiya qadan:

- `enabled`: Ma xizmeta bêhnivîsa navgira çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `listen_addr`: Navnîşana IP ya guhdarîkirinê.
- `listen_port`: Baskulê guhdarîkirinê.
- `max_udp_payload`: Hejmara herî zêde ya bytên barkê bersiva UDP.
- `rrl_per_sec`: Sînorê leza bersivan (di çirkeyekê de).
- `cache_max_byte`: Sînorê jêrîn bîranîna cache (byt).
- `soa_mname`: Navê xizinkara sereke ê navgira SOA.
- `soa_rname`: Navgira posta elektornîk a rêveberê SOA.
- `soa_serial`: Hejmara rêza SOA.
- `soa_refresh`: Navbera nûvekirina SOA (çirke).
- `soa_retry`: Navbera dubarekirina SOA (çirke).
- `soa_expire`: Dema derbasbûna SOA (çirke).
- `soa_minimum`: Dema herî kurt a jiyana cache a neyînî ya SOA (çirke).
- `root_base`: Pêşgoxa bingehîn a herêma kok.

## Xizmeta posteyê: mail.nt

Rûbera HTTP ya werzîna navxweyî, nûvekirina derve û veguherandinê çalak dike.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Rêberiya qadan:

- `enabled`: Ma xizmeta posteyê çalak e an na; dema heye, bi awayekî berdest `true` ye.
- `hostname`: Navê mêzbanê posteyê yê ji bo derve.
- `port_li`: Baskulên guhdarîkirinê, piştgiriya kîlanekê yek an lîsteya kîlanan dike (navê din `ports` e), her yek divê hejmara baskulê derbasdar be.
- `max_msg_byte`: Hejmara herî zêde ya bytên pirtorekê.
- `auth_cache_ttl_ms`: Dema derbasdariya cache a nasnameyê (mîlîsanîye).
- `auth_cache_max_byte`: Sînorê jêrîn cache a nasnameyê (byt).
- `outbound_concurrency`: Hejmara herî zêde ya berevajî ya belavkirina derve.
- `tls_cert_path`: Rêya babetê TLS a xizmeta posteyê.
- `tls_key_path`: Rêya kilitê veşartî ya TLS a xizmeta posteyê.
- `tls_enabled`: Ma TLS çalak e an na (kîla bûlan).
- `mem_budget_byte`: Sînorê budceya bîranînê (byt).
- `max_received_hops`: Sînorê herî zêde ya hejmara gavan ê `Received`.
- `strict_dmarc_temp_err`: Ma hewlên demkî yên DMARC bi moda hişk tên mehdankirin an na (rêze boolî).
- `fbl_local_parts`: Lîsteya adreseên herêmî yên xelela paşvegerdanê (destûra yekeke an lîsteya rêzeya).
- `trusted_fbl_domains`: Lîsteya navên herêmên bawerkirî yên xelela paşvegerdanê (destûra yekeke an lîsteya rêzeya).
- `bucket_resource_id`: Hejmara çavkaniya bi koteka depokirinê ve girêdayî.
- `forward_http_listen`: Adreseya guhedarî ya xizmeta vebûna HTTP (divê bibe adreseya soketê ya derbasdar).
- `forward_http_trust_proxy`: Ma vebûna HTTP sereyên proxy ya berevajî bawer dike an na (rêze boolî).
- `public_base_url`: URL-ya bingehîn a derve (divê bi `http://` an `https://` dest pê bike).

## Guherbarên herêmî yên gelemperî

- `ANYDB_CONF_DIR`: Rêya xaloka mîhengê diyar dike; dema `--conf-dir` ya serhêl nayê danîn bandorê dike; dema nayê sazkirin, bingehîn ji `/etc/anydb` tê xwendin.
- `ANYDB_POSTGRESQL_PASSWORD`: Şîfreya superkarêbûna PostgreSQL ya bingehîn saz dike.
- Rûbana HTTP ya rêveberiyê niha guherbara herêmî ya tokerê statîk naxwîne; ji kerema xwe tokerên `adb1` yên bi `anydb init` an `anydb recover-root` îmze kirî bi kar bînin, bi rêya `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` tên ragihandin.
