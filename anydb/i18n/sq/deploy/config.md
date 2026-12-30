# Referenca e skedarëve të konfigurimit

AnyDB përdor [NestedText](https://nestedtext.org/) (`.nt`) si konfigurim sipas strukturës së hartës; të gjitha fushat verifikohen në modalitet të rreptë në momentin e nisjes, gabimet e shkrimit ose fushat e panjohura çojnë në refuzim të drejtpërdrejtë të nisjes.

Prioriteti i zgjidhjes së hartës së konfigurimit është: `--conf-dir` nga rreshtari i urdhrave > ndryshuesi i mjedisit `ANYDB_CONF_DIR` > rruga e paracaktuara `/etc/anydb`.

Brenda hartës, `node.nt` është skedar i detyrueshëm; skedarët e tjerë `.nt` vendosen sipas nevojës për të aktivizuar rolin përkatues, ose mund të shënohet eksplicitisht `enabled: false` për ta çaktivizuar.

## I detyrueshëm: node.nt

`node.nt` përcakton identitetin e nyjes, adresat e dëgjimit, numrin e bazeve, siguria e transportit, topologjinë e konsensusit dhe parametrat e përbashkët të kohës së ekzekutimit.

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

Fushat e përdorura shpesh në nivelin kryesor:

- `node_id`: identifikues unik i nyjes brenda klasterit; `anydbd` kërkon numër të palos, `anydb-compactd` mbështet gjithashtu tekst jo-bosh.
- `worker_core_cnt`: numri i bazeve punëtorë.
- `pin_cpu_li`: opsionale, listë lidhjeje bazash CPU të ndarë me virgjele (p.sh. `"1,2,3,4"`).
- `data_dir`: harta lokale për shkruarjen në disk të të dhënave dhe metadatenë.
- `keyspace_prefix`: parafigura e përbashkët e izolimit të hapësirës logjike të çelësve midis motorëve.
- `admin_listen`: adresa e dëgjimit për menaxhimin dhe sondimet HTTP, ofron `/livez`, `/healthz`, `/metrics` dhe ndërfaqen e menaxhimit; në mjedise prodhimi rekomandohet lidhja me adresë të brendshme ose lokale.
- `admin_uds`: rruga eUnix socket-it lokal për administrim (përdoret për komandat e inicializimit dhe rikuperimit).
- `node_key`: rruga e skedarit të çelësit HMAC për nënshkrime të nyjes.
- `uds_dir`: harta eUnix socket-eve lokale të protokollit.
- `peer_listen`: adresa kryesore e dëgjimit QUIC midis nyjeve.
- `peer_listen_li`: opsionale, listë e shtesë adresash dëgjimi midis nyjeve (nuk lejohet bosh ose e përsëritur).
- `advertise_endpoint_li`: listë endpoint-eve të shpallura jashtë për këtë nyje, me shumë plane (çdo element mbështet `addr`, opsional `net_class` me vlerë `private` ose `public`, opsional `planes` me vlerë `control` / `data` / `bulk` / `all`, opsional `nic_group`, opsional `weight` me paracaktim `100`); `endpoint_li` është alias i versionit të vjetër, të dyja nuk mund të jenë në kundërshtim.
- `peer_endpoint_li`: varg adresash partnerësh klasteri të ndarë me virgjele.
- `shutdown_grace_ms`: dritare pritjeje për zbrazje të mirëfillët (militë).
- `kv_enabled`: kontroll eksplicit i aktivizimit të rolit KV kur `--roles` nuk kalohet.
- `consensus_enabled`: kontroll eksplicit i aktivizimit të rolit të konsensusit kur `--roles` nuk kalohet.
- `kv_peer_li`: listë adresash partnerësh KV për rrugëzim midis nyjeve.
- `obj_peer_li`: listë adresash partnerësh ruajtjeje objektesh për rrugëzim midis nyjeve.

Fushat e sigurisë së transportit `tls` (mund të trashëgohet nga modulet e protokolleve të ndryshme dhe të mbulohet sipas nevojës):

- `tls.mode`: niveli i TLS, vlerat `disabled`, `allow` ose `require`; `tls_mode` në nivelin kryesor është alias, të dyja nuk mund të jenë në kundërshtim.
- `tls.cert`: rruga e skedarit të zinxhirit të çertifikatave PEM; `tls_cert` në nivelin kryesor është alias.
- `tls.key`: rruga e skedarit të çelësit privat PEM; `tls_key` në nivelin kryesor është alias.
- `tls.peer_ca_cert`: rruga e skedarit CA për verifikimin e zinxhirit të çertifikatave, përdoret për TLS dydrejor QUIC midis nyjeve.
- `tls.peer_cert`: rruga e skedarit të zinxhirit të çertifikatave përdorur për komunikimin midis nyjeve.
- `tls.peer_key`: rruga e skedarit të çelësit privat përdorur për komunikimin midis nyjeve.
- Të tria fushat `peer_*` më sipër duhet të konfigurohen bashkë ose të lëshohen bashkë, nuk lejohet konfigurimi i vetëm i disa fushash ose lënia bosh; kur ekziston endpoint i shpallur i arritshëm nga interneti publik dhe verifikimi është aktiv, të tria janë të detyrueshme.

Nëntësektori i konsensusit dhe copave `consensus`:

- `cluster_id`: identifikues global jo-zero unik i klasterit.
- `seed_li`: listë adresash nyjeve-seed përdorur gjatë nisjes ose anëtarësimit në klaster.
- `witness_li`: listë adresash nyjeve dëshmuese (`node_id@ip:port` ose `ip:port`).
- `consensus_peer_li`: listë anëtarësh të konsensusit (`node_id@ip:port`).
- `learner`: a nis me status të mësuesit jo-votues.
- `lease_ttl_ms`: vlefshmëria e qirasë së nyjes kryesore (militë).
- `heartbeat_ms`: intervali i pulsit të konsensusit (militë).
- `election_timeout_ms`: koha e shpërfilljes së zgjedhjeve (militë).
- `shard_count`: numri i copave gjatë inicializimit fillestar.
- `init_shard_li`: listë numrash copash që përcillen eksplicitisht në nisje.

Nëntësektore opsionale të tjera kohorë:

- `storage`: përfshin `data_dir` dhe `peer_endpoint_li` të ndarë me virgjele.
- `autoid`: optimizim i keshit të numrave rritës, përfshin `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: shkruarje e matjeve në disk dhe politika ruajtjeje, përfshin `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Ruajtje objektesh: obj.nt

Përcakton rrugët fizike lokale NVMe, hapësirat fillestare të kodeve të korrigimit dhe adresat e nyjeve të objekteve të largëta.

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

Përshkrimi i fushave:

- `enabled`: nëse roli i ruajtjes së objekteve është aktiv, parazgjedhja është `true` kur skedari ekziston.
- `nvme_li`: listë hartash fizike lokale NVMe ose pajisje bllokuarë të lira, çdo element përmban `path` të detyrueshëm, si dhe opsionale `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` dhe `ec_m` duhet të plotësohen bashkë ose të lëshohen bashkë; kur lëshohen, trashëgojnë parametrat gjeometrikë të hapësirës së parë të ruajtjes).
- `pool_li`: listë hapësirash fillestare ruajtjeje, emri i hapësirës nuk mund të jetë bosh ose i përsëritur, çdo element përmban:
  - `name`: emri i hapësirës së ruajtjes.
  - `ec`: raporti i kodit të korrigimit `K+M` (`K >= 1`, shkruarje e drejtpërdrejtë me një makineri është `1+0`); parazgjedhja kërkon `K + M <= 32`.
  - `allow_wide_ec`: nëse lejohet raport i gjerë i kodit të korrigimit me më shumë se 32 copa (maksimumi `K + M <= 255`).
  - `stripe_byte`: Numri i bajteve për njësinë e shiritit, duhet të jetë më i madh se `0`, paragonishëm `65536`.
  - `weight`: Pesha e planifikimit të shkruarjes, duhet të jetë më i madh se `0`, paragonishëm `100`.
  - `tier`: Etiketa e shtresës së ruajtjes, nuk mund të jetë bosh, paragonishëm `standard`.
- `obj_peer_li`: Listë adresash shtesë të njësoreve të ruajtjes së objekteve në largësi.

## Protokolli PostgreSQL: pg.nt

Aktivizo dëgjimin e protokollit të linjës PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Përshkrime fushash:

- `enabled`: A të aktivizohet porta e PostgreSQL, nëse skedari ekziston, paragonishëm `true`.
- `plain_listen`: Adresa e dëgjimit TCP në tekst të pastër.
- `tls_listen`: Adresa e pavarur e dëgjimit TLS; pas përcaktimit, kërkon mënyrë TLS të vlefshme `allow` ose `require` dhe prani të `cert` dhe `key`.
- `uds_dir`: Mbulon drejtorinë e sokutë Unix nga `node.nt`.
- `tls`: Segment mbulesës i pavarur TLS, trashëguar nga përcaktimet paragonshore të `tls` në `node.nt`.
- `default_org_timeout`: Kufiri paragonishëm i kohëzvarritjes së deklarimit (milisekonda).

## Porta e ruajtjes së objekteve S3: s3.nt

Aktivizo porta HTTP të përshtatshme me S3 për ruajtjen e objekteve.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Përshkrime fushash:

- `enabled`: A të aktivizohet porta e S3, nëse skedari ekziston, paragonishëm `true`.
- `listen`: Adresa e dëgjimit HTTP S3 (emër tjetër me `plain_listen`, nuk mund të kenë konflikt kur të dyja të jenë të përcaktuara).
- `plain_listen`: Adresa eksplicite e dëgjimit në tekst të pastër.
- `virtual_host_domain_li`: Listë emrash domaini në mënyrën e pritësit virtual, porta e brendshme aktuale mbështet maksimum 1 emër domaini jo-bosh.

Fushat e mëposhtme janë të shënuara në përcaktimin e modelit të konfigurimit, por porta e brendshme S3 aktualisht nuk i mbështet; nëse plotësohen vlera jo-bosh gjatë nismës, do të refuzohen: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (nën-fushat përfshijnë `name`, `pool`, `ec`, `allow_wide_ec`).

## Kompaktimi në sfond: compact.nt

Aktivizo rol pa gjendje për bashkimin LSM në sfond dhe rikuperimin e skedarëve të vetmuar.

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

Përshkrime fushash:

- `enabled`: A të aktivizohet roli i kompaktimit, nëse skedari ekziston, paragonishëm `true`.
- `work_dir`: Opsionale, drejtori kohore lokale e renditjes së nën-kompaktimit (nuk mund të jetë bosh kur plotësohet).
- `poll_ms`: Intervali i pyetjes periodike të detyrave (milisekonda), duhet të jetë më i madh se `0`, paragonishëm `1000`.
- `heartbeat_ms`: Intervali i pulsit të qirasë (milisekonda), duhet të jetë më i madh se `0`, paragonishëm `2000`.
- `lease_timeout_ms`: Koha e mbarimit të qirasë (milisekonda), duhet të jetë rreptorisht më e madhe se `heartbeat_ms`, paragonishëm `10000`.
- `gc_grace_ms`: Periudha e mirënjohjes për rikuperim të sigurt të SST të mbaruara (milisekonda), duhet të jetë më e madhe se `0`, paragonishëm `60000`.
- `max_job_cnt`: Numri maksimal i detyrave konkurrente të kompaktimit për raund të vetëm, duhet të jetë më i madh se `0`, paragonishëm `4`.
- `bottommost_level`: Niveli i poshtëm i LSM si synim i kompaktimit, duhet të jetë më i madh se `0`, paragonishëm `6`.

## Koha ekzekutimi i funksioneve pa shërbyes: worker.nt

Përcakto kufizimet e burimeve për instancat e izoluara të funksioneve pa shërbyes.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Përshkrime fushash:

- `enabled`: A të aktivizohet koha ekzekutimi i funksioneve, nëse skedari ekziston, paragonishëm `true`.
- `max_workers`: Numri maksimal i instancave konkurrente për bërës, duhet të jetë më i madh se `0`, paragonishëm `8`.
- `mem_limit_mb`: Kufiri i memoriasë për instancë të vetme (MiB), duhet të jetë më i madh se `0`, paragonishëm `64`.
- `timeout_ms`: Kufiri i kohëzvarritjes për ekzekutim të vetëm (milisekonda), duhet të jetë më i madh se `0`, paragonishëm `30000`.

## Detyra të programuara: cron.nt

Përcakto parametrat e rrjedhjes së planifikimit të detyrave të shpërndara të programuara.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Përshkrime fushash:

- `enabled`: A të aktivizohet planifikuesi i detyrave të programuara, nëse skedari ekziston, paragonishëm `true`.
- `tick_ms`: Hapi i kontrollit të rrjedhjes së planifikimit (milisekonda), duhet të jetë më i madh se `0`, paragonishëm `1000`.
- `max_concurrent`: Numri maksimal i detyrave të triggjeruara konkurrente për instancë të vetme, duhet të jetë më i madh se `0`, paragonishëm `16`.

## Zgjidhje autoritare e emrave domaini: dns.nt

Aktivizo shërbimin e integruar të zgjidhjes autoritare të emrave domaini UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Përshkrime fushash:

- `enabled`: A të aktivizohet shërbimi i zgjidhjes së emrave domaini, nëse skedari ekziston, paragonishëm `true`.
- `listen_addr`: Adresa IP e dëgjimit.
- `listen_port`: Porti i dëgjimit.
- `max_udp_payload`: Numri maksimal i bajteve të ngarkesës së përgjigjes UDP.
- `rrl_per_sec`: Kufiri i normës së përgjigjeve (për sekondë).
- `cache_max_byte`: Kufiri i memoriasë së keshit (bajt).
- `soa_mname`: Emri i shërbyesit kryesor të domainit SOA.
- `soa_rname`: Domaini i e-mailit të administratorit SOA.
- `soa_serial`: Numri seriale SOA.
- `soa_refresh`: Intervali i rifreskimin SOA (sekonda).
- `soa_retry`: Intervali i përsëritjes SOA (sekonda).
- `soa_expire`: Koha e mbarimit SOA (sekonda).
- `soa_minimum`: Koha e jetës minimale e negjimit të keshit SOA (sekonda).
- `root_base`: Prefiksi bazë i domainit rrënjë.

## Shërbimi i postës: mail.nt

Aktivizo pranimin e postës, dërgimin e postës dhe interfasi HTTP i terheqjes.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Përshkrime fushash:

- `enabled`: A të aktivizohet shërbimi i postës, nëse skedari ekziston, paragonishëm `true`.
- `hostname`: Emri i pritësit të postës i deklaruar jashtë.
- `port_li`: Portet e dëgjimit, pranohet varg i vetëm ose listë vargjesh (emër tjetër `ports`), secila duhet të jetë numër port i vlefshëm.
- `max_msg_byte`: Numri maksimal i bajteve për mesazh të vetëm.
- `auth_cache_ttl_ms`: Kohëzgjatja e vlefshme e keshit të autentikimit (milisekonda).
- `auth_cache_max_byte`: Kufiri i keshit të autentikimit (bajt).
- `outbound_concurrency`: Numri maksimal i konkurrencës së dërgimit.
- `tls_cert_path`: Shtegu i certifikatës TLS të shërbimit të postës.
- `tls_key_path`: Shtegu i çelësit privat TLS të shërbimit të postës.
- `tls_enabled`: A të aktivizohet TLS (varg boolean).
- `mem_budget_byte`: Kufiri i buxhetit të memoriasë (bajt).
- `max_received_hops`: Kufi maksimal i hapave të `Received`.
- `strict_dmarc_temp_err`: A nëse gabimet temporare DMARC trajtohen sipas modalitetit të rreptë (varg boolean).
- `fbl_local_parts`: Lista e adresave lokale të rrjedhës së kthimit (mbështet një varg të vetëm ose listë vargjesh).
- `trusted_fbl_domains`: Lista e domaineve të rrjedhës së kthimit të besuara (mbështet një varg të vetëm ose listë vargjesh).
- `bucket_resource_id`: Numri i burimit i lidhur me bucket-in e ruajtjes.
- `forward_http_listen`: Adresa e dëgjimit e shërbimit të transfertimit HTTP (duhet të jetë adresë soketi e ligjshme).
- `forward_http_trust_proxy`: A transfertimi HTTP beson kryet e proxy-së anasjelltë (varg boolean).
- `public_base_url`: URL rënjë për qasjen publike (duhet të fillojë me `http://` ose `https://`).

## Variabët e mjedisit të përdorur zakonisht

- `ANYDB_CONF_DIR`: Përcakton shtegun e direktorës së konfigurimit; është aktiv kur nga komanda nuk kalohet `--conf-dir`; nëse nuk caktohet, lexon si vlerë e parafundme `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Cakton fjalëkalimin e parafundme për superpërdoruesin e PostgreSQL.
- Interface-i i administrimit HTTP nuk lexon më variabël mjedisi të tokës statike; përdorni tokën `adb1` të emeluar nga `anydb init` ose `anydb recover-root`, duke e kaluar përmes `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
