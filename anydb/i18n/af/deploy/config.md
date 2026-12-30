# Verwyssingsgids vir konfigurasie

AnyDB gebruik [NestedText](https://nestedtext.org/) (`.nt`) gidsgebaseerde konfigurasie; alle velds word by opstart in streng-modus geverifieer, en spellingfoute of onbekende velds sal opstart direk weier.

Die resolusievoorkeur vir die konfigurasiegids is: command line `--conf-dir` > omgewingsveranderlike `ANYDB_CONF_DIR` > verstelde pad `/etc/anydb`.

Binne die gids is `node.nt` 'n verpligte lêer; ander `.nt` lêers kan na vereiste ingevoeg word om die ooreenstemmende rol te aktiveer, of in die lêer eksplisiet `enabled: false` geskryf word om dit af te skakel.

## Verpligting: node.nt

`node.nt` definieer nod-identiteit, luisteradresse, kerngetal, oordragsekuriteit, konsensustopologie en gedeelde tydloop-parameters.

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

Gebruikte boonste-vlak-velds:

- `node_id`: unieke nod-identifiseerder binne die kluster; `anydbd` vereis 'n nie-negatiewe heelgetal, `anydb-compactd` ondersteun ook nie-leë teks.
- `worker_core_cnt`: werkerskerngetal.
- `pin_cpu_li`: opsioneel, kommageskeide lys van CPU-kernbindings (bv. `"1,2,3,4"`).
- `data_dir`: plaaslike data- en metadatasubstasiegids.
- `keyspace_prefix`: gedeelde logiese sleutelspasie-isolasievooraandeks vir alle enjins.
- `admin_listen`: HTTP-beheer- en gesondheidsproef-luisteradres, verskaf `/livez`, `/healthz`, `/metrics` en beheltings; in produksiegewens word aanbeveel om aan die inwendige netwerk of plaaslike adres te bind.
- `admin_uds`: plaaslike beheer Unix-sokkelpad (vir inisialisering en herstel-opdragte).
- `node_key`: nod-HMAC-handtekening-sleutellêerpad.
- `uds_dir`: plaaslike protokol Unix-sokkelgids.
- `peer_listen`: primêre QUIC-luisteradres tussen nodte.
- `peer_listen_li`: opsioneel, addisionele tussen-nod luisteradreslys (mag nie leë of gedupliseer wees nie).
- `advertise_endpoint_li`: multivlak-eadpuntlys waarmee hierdie nod na buite bekendgemaak word (elke item ondersteun `addr`, opsionele `net_class` met `private` of `public`, opsionele `planes` met `control` / `data` / `bulk` / `all`, opsionele `nic_group`, opsionele `weight` met verstelde `100`); `endpoint_li` is 'n ouer-alias, die twee mag nie in konflik wees nie.
- `peer_endpoint_li`: kommageskeide kluster-teenoorgestelde adresstring.
- `shutdown_grace_ms`: elegante afsluiting dreinagetagvenster (millisekondes).
- `kv_enabled`: beheer eksplisiet of die KV-rol geaktiveer word wanneer `--roles` nie oorgedra word nie.
- `consensus_enabled`: beheer eksplisiet of die konsensusrrol geaktiveer word wanneer `--roles` nie oorgedra word nie.
- `kv_peer_li`: KV-teenoorgestelde adreslys vir tussennodus-rutting.
- `obj_peer_li`: stoorobjek-teenoorgestelde adreslys vir tussennodus-rutting.

Oordragsekuriteitsveld `tls` (kan deur protokolmodule geërf en na vereiste oorskryf word):

- `tls.mode`: TLS-vlak, waardes `disabled`, `allow` of `require`; boonste `tls_mode` is 'n alias, die twee mag nie in konflik wees nie.
- `tls.cert`: PEM-sertifikaatkettinglêerpad; boonste `tls_cert` is 'n alias.
- `tls.key`: PEM-privaatsleutellêerpad; boonste `tls_key` is 'n alias.
- `tls.peer_ca_cert`: CA-lêerpad vir sertifikaatkettingverifikasie, gebruik vir tussennodus QUIC wedersydse TLS.
- `tls.peer_cert`: sertifikaatkettinglêerpad vir tussennodus-kommunikasie.
- `tls.peer_key`: privaatsleutellêerpad vir tussennodus-kommunikasie.
- Die bogenoemde drie `peer_*`-velds moet gelyktydig ingestel of gelyktydig weggelaat word; dit is verbode om slegs deel van die velds in te stel of leeg te laat; wanneer 'n publiek bereikbare aankondigings-eadpunt bestaan en verifikasie geaktiveer is, is al drie verpligtend.

Konsensus- en fragmentasiesubsegment `consensus`:

- `cluster_id`: globaal unieke nie-nul klusteridentifiseerder.
- `seed_li`: saadnodus-adreslys gebruik by kluster-opstart of toetrede.
- `witness_li`: getuig-nodus adreslys (`node_id@ip:port` of `ip:port`).
- `consensus_peer_li`: konsensus-lidlys (`node_id@ip:port`).
- `learner`: of as nie-stem-lerende gestart word.
- `lease_ttl_ms`: hoofnodus-huurtermyn (millisekondes).
- `heartbeat_ms`: konsensus-hartklop-intervalle (millisekondes).
- `election_timeout_ms`: kiesing oortydsduur (millisekondes).
- `shard_count`: fragmentgetal by boot-inisialisering.
- `init_shard_li`: eksplisiet bestuurde fragmentnommerlys by opstart.

Ander opsionele tydloop-subsegmente:

- `storage`: bevat `data_dir` en kommageskeide `peer_endpoint_li`.
- `autoid`: outo-incrementale nommerkashandeling, bevat `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: meting-skyfinskrywing en bewaringsstrategie, bevat `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objekstoor: obj.nt

Definieer plaaslike fisiese NVMe-pae, initsiële fouteerkorrigerende stoorpoele en verre objektodus-adresse.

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

Veldverklaring:

- `enabled`: of die objekstoorrol geaktiveer word; standaard `true` wanneer die lêer bestaan.
- `nvme_li`: plaaslike fisiese NVMe-gids of bloot blok-toestel-lys, elke item bevat verpligte `path` en opsionele `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` en `ec_m` moet gepaar ingevul of gelyktydig weggelaat word; by weglating word die eerste stoorpoel se geometriese parameters geërf).
- `pool_li`: initsiële stoorpoellys, poelnaam mag nie leë of gedupliseer wees nie, elke item bevat:
  - `name`: stoorpoelnaam.
  - `ec`: fouteerkorrigerende kode verhouding `K+M` (`K >= 1`, enkel-node direkte skryf is `1+0`); verstelde vereiste `K + M <= 32`.
  - `allow_wide_ec`: of wyde-verhouding fouteerkorrigerende kode met meer as 32 fragte toegelaat word (maksimum `K + M <= 255`).
  - `stripe_byte`: Aantal bytes per stroop-eenheid, moet groter wees as `0`, standaard `65536`.
  - `weight`: Skryf-skeduleringsgewig, moet groter wees as `0`, standaard `100`.
  - `tier`: Opberginglaag-etiket, mag nie leeg wees nie, standaard `standard`.
- `obj_peer_li`: Bykomende lys van afgeleë objek-opberging-knoopadresse.

## PostgreSQL-protokol: pg.nt

Aktiveer PostgreSQL-lynprotokol-luistering.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Veldbeskrywings:

- `enabled`: Of die PostgreSQL-poort geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `plain_listen`: Plattekarakter TCP-luisteradres.
- `tls_listen`: Onafhanklike TLS-luisteradres; wanneer geëkstraheer, vereis 'n geldige TLS-modus van `allow` of `require` met `cert` en `key`.
- `uds_dir`: Oorskryf die Unix-steekker-gids van `node.nt`.
- `tls`: Onafhanklike TLS-oorsteekgedeelte, geërf van die verstel-`tls`-konfigurasie in `node.nt`.
- `default_org_timeout`: Verstek uitspraak tydperk (millisekondes).

## S3-objek-opberging-poort: s3.nt

Aktiveer 'n S3-kompatible objek-opberging HTTP-poort.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Veldbeskrywings:

- `enabled`: Of die S3-poort geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `listen`: S3 HTTP-luisteradres (alias van `plain_listen`; as gelyktydig geëkstraheer, mag dit nie bots nie).
- `plain_listen`: Eksplisiete plattelêerruimte-luisteradres.
- `virtual_host_domain_li`: Virtuele gasheermodus-domeinlys; die huidige ingeboude poort ondersteun hoogstens 1 nie-lege domein.

Die volgende velde is in die konfigurasie-modedfinisie ingesluit, maar die huidige ingeboude S3-poort ondersteun dit nog nie; by opstart word nie-lege waardes verwerp: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (sub-items sluit `name`, `pool`, `ec`, `allow_wide_ec` in).

## Agtergrond-kompaksie: compact.nt

Aktiveer 'n stroomlose agtergrond LSM-samesmelting en weeslêer-herwinningsrol.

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

Veldbeskrywings:

- `enabled`: Of die kompaksie-rol geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `work_dir`: Opsioneel, plaaslike subkompaksie-sorteer tydelike gids (mag nie leeg wees nie indien gevul).
- `poll_ms`: Taak-polinginterval (millisekondes), moet groter wees as `0`, standaard `1000`.
- `heartbeat_ms`: Huur-hartklop-interval (millisekondes), moet groter wees as `0`, standaard `2000`.
- `lease_timeout_ms`: Huur-tydperk (millisekondes), moet streng groter wees as `heartbeat_ms`, standaard `10000`.
- `gc_grace_ms`: Verstreke SST veilige herwinningsgenadeperiode (millisekondes), moet groter wees as `0`, standaard `60000`.
- `max_job_cnt`: Maksimum gelyktydige kompaksietakke per siklus, moet groter wees as `0`, standaard `4`.
- `bottommost_level`: Kompaksie-teikens LSM-bodemvlak, moet groter wees as `0`, standaard `6`.

## Serverlose funksie-telukker: worker.nt

Konfigureer die hulpbrongrense vir serverlose funksie-isolasie-instansies.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Veldbeskrywings:

- `enabled`: Of die funksietelukker geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `max_workers`: Maksimum gelyktydige instansies per kern, moet groter wees as `0`, standaard `8`.
- `mem_limit_mb`: Geheuebo-grens per instansie (MiB), moet groter wees as `0`, standaard `64`.
- `timeout_ms`: Enkele uitvoering tydperk (millisekondes), moet groter wees as `0`, standaard `30000`.

## Gestelde taak: cron.nt

Konfigureer verspreide gestelde-taak-skeduleringslusparameters.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Veldbeskrywings:

- `enabled`: Of die gestelde skeduleerder geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `tick_ms`: Skeduleringslus kontrolesy-stap (millisekondes), moet groter wees as `0`, standaard `1000`.
- `max_concurrent`: Maksimum gelyktydige ontstekingstakke per instansie, moet groter wees as `0`, standaard `16`.

## Oorheid-domein-oplos: dns.nt

Aktiveer ingeboude UDP/TCP oorheid-domein-oplossingsdiens.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Veldbeskrywings:

- `enabled`: Of die domein-oplossingsdiens geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `listen_addr`: Luister IP-adres.
- `listen_port`: Luister port.
- `max_udp_payload`: Maksimum UDP-respons-heelte-aantal bytes.
- `rrl_per_sec`: Respons-tempo-beperk (per sekonde).
- `cache_max_byte`: Kas geheuebo-grens (bytes).
- `soa_mname`: SOA primêre domeindiensers naam.
- `soa_rname`: SOA bestuurder e-pos domein.
- `soa_serial`: SOA reeksnommer.
- `soa_refresh`: SOA verfris interval (sekondes).
- `soa_retry`: SOA probeer-ook interval (sekondes).
- `soa_expire`: SOA verval tyd (sekondes).
- `soa_minimum`: SOA ontken kas minimum lewensduur (sekondes).
- `root_base`: Wortel zone basiese prefix.

## E-posdiens: mail.nt

Aktiveer inkomende ontvang, uitgaande verstuur en verryk HTTP-koppelvlak.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Veldbeskrywings:

- `enabled`: Of die e-posdiens geaktiveer is; indien die lêer bestaan, is die verstelde waarde `true`.
- `hostname`: Eksterne aangekondigde e-pos gasheernaam.
- `port_li`: Luister port, ondersteun 'n enkele string of stringlys (alias `ports`), elke item moet 'n geldige portnommer wees.
- `max_msg_byte`: Maksimum bytes per e-pos.
- `auth_cache_ttl_ms`: Outentikasi kas geldigheidsduur (millisekondes).
- `auth_cache_max_byte`: Outentikasi kas boonste limiet (bytes).
- `outbound_concurrency`: Maksimum uitgaande lewering gelyktydigheid.
- `tls_cert_path`: E-posdiens TLS-sertifikaatpad.
- `tls_key_path`: E-posdiens TLS-sleutelpad.
- `tls_enabled`: Of TLS geaktiveer is (bolean string).
- `mem_budget_byte`: Geheue-begroting boonste limiet (bytes).
- `max_received_hops`: Maksimum `Received` hop-limiet.
- `strict_dmarc_temp_err`: Of DMARC-tydelike foute in streng modus hanteer word (Boolean-string).
- `fbl_local_parts`: Lys plaaslike terugvoerlus-adresse (ondersteun 'n enkele string of 'n lys stringe).
- `trusted_fbl_domains`: Lys betroubare terugvoerlus-domeine (ondersteun 'n enkele string of 'n lys stringe).
- `bucket_resource_id`: Hulpbronsnommer wat aan die stoor-bucket gekoppel is.
- `forward_http_listen`: Luisteradres vir die HTTP-voorsturdienst (moet 'n geldige sokkeligging wees).
- `forward_http_trust_proxy`: Of die HTTP-voorsturing omgekeerde proxy-koppe vertrou (Boolean-string).
- `public_base_url`: Openbare wortel-URL (moet met `http://` of `https://` begin).

## Gewone omgewingsvariabels

- `ANYDB_CONF_DIR`: Gee die konfigurasiedirektoorpad aan; geldig wanneer die opdragstrookopsie `--conf-dir` nie oorgegee word nie, en lees standaard `/etc/anydb` as dit nie ingestel is nie.
- `ANYDB_POSTGRESQL_PASSWORD`: Stel die verstoelewerde PostgreSQL-supergebruiker-wagwoord in.
- Die bestuur-HTTP-koppelvlak lees nie meer die statiese token-omgewingsvariabele nie; gebruik die `adb1`-token wat deur `anydb init` of `anydb recover-root` uitgereik word, en gee dit via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` aan.
