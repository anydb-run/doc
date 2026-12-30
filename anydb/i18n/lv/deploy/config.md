# Konfigurācijas faila atsauce

AnyDB izmanto [NestedText](https://nestedtext.org/)（`.nt`）direktorijas tipa konfigurāciju; visi lauki tiek stingri validēti starta laikā — rakstīšanas kļūdas vai nezināmi lauki tieši bloķē startu.

Konfigurācijas direktorijas noteikšanas prioritāte: komandrinda `--conf-dir` > vide mainīgais `ANYDB_CONF_DIR` > noklusētais ceļš `/etc/anydb`.

Direktorijā `node.nt` ir obligāts fails; pārējie `.nt` faili jāiekļauj pēc nepieciešamības, lai aktivizētu atbilstošo lomu, vai arī failā var eksplicīti norādīt `enabled: false`, lai to izslēgtu.

## Obligāts: node.nt

`node.nt` definē mezgla identitāti, klausīšanās adreses, kodolu skaitu, transporta drošību, konsensa topoloģiju un kopīgos darbības laika parametrus.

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

Augšlīmeņa bieži lietotie lauki:

- `node_id`：unikāls mezgla identifikators klasterī; `anydbd` prasa nenegatīvu veselo skaitli, bet `anydb-compactd` atbalsta arī netukšu tekstu.
- `worker_core_cnt`：darba kodolu skaits.
- `pin_cpu_li`：neobligāts, ar komatiem atdalītu CPU kodolu piesaistes saraksts (piem., `"1,2,3,4"`).
- `data_dir`：lokālā datu un metadatu saglabāšanas direktorija.
- `keyspace_prefix`：visiem dzinējiem kopīgs loģiskās atslēgu telpas izolācijas prefikss.
- `admin_listen`：HTTP pārvaldības un diagnostikas punktu klausīšanās adrese, kas nodrošina `/livez`, `/healthz`, `/metrics` un pārvaldības saskarnes; ražošanas vidē ieteicams piesaistīt iekšējā tīkla vai lokālo adresi.
- `admin_uds`：lokālā administrācijas Unix ligzdas ceļš (izmantots inicializācijas un atgūšanas komandām).
- `node_key`：mezgla HMAC paraksta atslēgas faila ceļš.
- `uds_dir`：lokālās protokola Unix ligzdu direktorija.
- `peer_listen`：galvenā QUIC klausīšanās adrese starp mezgliem.
- `peer_listen_li`：neobligāts, papildu klausīšanās adresu saraksts starp mezgliem (nedrīkst būt tukšs vai saturēt dubultus ierakstus).
- `advertise_endpoint_li`：šī mezgla ārējie daudzlīmeņu galapunktu paziņojumi (katrs ieraksts atbalsta `addr`, neobligāto `net_class` ar vērtību `private` vai `public`, neobligātos `planes` ar vērtību `control` / `data` / `bulk` / `all`, neobligāto `nic_group`, neobligāto `weight` ar noklusējuma vērtību `100`); `endpoint_li` ir vecās versijas sinonīms — abi nedrīkst konfliktēt.
- `peer_endpoint_li`：ar komatiem atdalīta klastera pretējās puses adresu virkne.
- `shutdown_grace_ms`：maigas izslēgšanas iztukšošanas gaidīšanas logons (milisekundēs).
- `kv_enabled`：ja `--roles` nav norādīts, eksplicīti nosaka, vai aktivizēt KV lomu.
- `consensus_enabled`：ja `--roles` nav norādīts, eksplicīti nosaka, vai aktivizēt konsensa lomu.
- `kv_peer_li`：KV adresu saraksts starpmezglu maršrutēšanai.
- `obj_peer_li`：objektu krātuves adresu saraksts starpmezglu maršrutēšanai.

Transporta drošības lauki `tls` (var manto no protokola moduļiem un pārrakstīt pēc nepieciešamības):

- `tls.mode`：TLS līmenis, vērtības `disabled`, `allow` vai `require`; augšlīmeņa `tls_mode` ir sinonīms — abi nedrīkst konfliktēt.
- `tls.cert`：PEM sertifikātu ķēdes faila ceļš; augšlīmeņa `tls_cert` ir sinonīms.
- `tls.key`：PEM privātās atslēgas faila ceļš; augšlīmeņa `tls_key` ir sinonīms.
- `tls.peer_ca_cert`：CA faila ceļš sertifikātu ķēdes validācijai; izmantots QUIC abpusējai TLS starp mezgliem.
- `tls.peer_cert`：sertifikātu ķēdes faila ceļš komunikācijai starp mezgliem.
- `tls.peer_key`：privātās atslēgas faila ceļš komunikācijai starp mezgliem.
- Iepriekš minētie trīs `peer_*` lauki jānorāda vienlaikus vai jāatstāj vienlaikus tukši; aizliegts norādīt tikai daļu lauku vai atstāt tos tukšus; ja ir publiski sasniedzami paziņojumu galapunkti un validācija ir aktivizēta, visi trīs lauki ir obligāti.

Konsensa un šķēļu apakšsekcija `consensus`:

- `cluster_id`：globāli unikāls, nullei nevienāds klastera identifikators.
- `seed_li`：sēkla mezglu adresu saraksts, ko izmanto klastera startā vai pievienošanās.
- `witness_li`：liecinieku mezglu adresu saraksts (`node_id@ip:port` vai `ip:port`).
- `consensus_peer_li`：konsensa locekļu saraksts (`node_id@ip:port`).
- `learner`：vai startēt nebalsojošā mācīšanās režīmā.
- `lease_ttl_ms`：primārā mezgla nomas derīguma termiņš (milisekundēs).
- `heartbeat_ms`：konsensa sirdspukstu intervāls (milisekundēs).
- `election_timeout_ms`：vēlēšanu noilguma laiks (milisekundēs).
- `shard_count`：šķēļu skaits bootstrap inicializācijā.
- `init_shard_li`：eksplicīti apstrādāto šķēļu numuru saraksts starta laikā.

Citi neobligātie darbības laika apakšsekcijas:

- `storage`：satur `data_dir` un ar komatiem atdalītu `peer_endpoint_li`.
- `autoid`：autoinkrementa kešatmiņas optimizācija, satur `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`：mērījumu diskā rakstīšanas un saglabāšanas politika, satur `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektu krātuve: obj.nt

Definē lokālo fizisko NVMe ceļu, sākotnējo izdzēšanas koda glabāšanas tīmekli un attālo objektu mezglu adresi.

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

Lauku apraksts:

- `enabled`：vai aktivizēt objektu krātuves lomu; ja fails pastāv, noklusējumā `true`.
- `nvme_li`：lokālo fizisko NVMe direktoriju vai neapstrādātu bloku ierīču saraksts; katrs ieraksts satur obligāto `path` un neobligātos `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` un `ec_m` jānorāda pa pāriem vai jāatstāj vienlaikus tukši; ja netiek norādīti, tiek manto no pirmā glabāšanas tīkla ģeometrijas parametri).
- `pool_li`：sākotnējo glabāšanas tīklu saraksts; tīkla nosaukums nedrīkst būt tukšs vai dublēts, katrs ieraksts satur:
  - `name`：glabāšanas tīkla nosaukums.
  - `ec`：izdzēšanas koda attiecība `K+M` (`K >= 1`; viena mezgla tieša rakstīšana ir `1+0`); noklusējumā prasīts `K + M <= 32`.
  - `allow_wide_ec`：vai atļaut plašas attiecības izdzēšanas kodu ar vairāk nekā 32 šķēlēm (maksimāli `K + M <= 255`).
  - `stripe_byte`: joslas vienības bajtu skaits, jābūt lielākam par `0`, noklusējumā `65536`.
  - `weight`: rakstīšanas plānošanas svars, jābūt lielākam par `0`, noklusējumā `100`.
  - `tier`: datu krājumu slāņu marķieris, nedrīkst būt tukšs, noklusējumā `standard`.
- `obj_peer_li`: papildu tālsatiksmes objektu datu krātuves mezglu adresu saraksts.

## PostgreSQL protokols: pg.nt

Iespējo PostgreSQL protokola klausīšanos.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Lauku apraksts:

- `enabled`: vai ir iespējoti PostgreSQL vārti, ja fails pastāv, noklusējumā `true`.
- `plain_listen`: nešifrēta TCP klausīšanās adrese.
- `tls_listen`: neatkarīga TLS klausīšanās adrese; konfigurējot prasīta derīga TLS režīma vērtība `allow` vai `require` un `cert` ar `key`.
- `uds_dir`: pārtver `node.nt` Unix ligzdas katalogu.
- `tls`: neatkarīgs TLS pārtveršanas segments, mantots no `node.nt` `tls` noklusētajām konfigurācijām.
- `default_org_timeout`: noklusētā teikuma laika robeža (milisekundēs).

## S3 objektu datu krātuves vārti: s3.nt

Iespējo S3 savienojamo objektu datu krātuves HTTP vārtus.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Lauku apraksts:

- `enabled`: vai ir iespējoti S3 vārti, ja fails pastāv, noklusējumā `true`.
- `listen`: S3 HTTP klausīšanās adrese (savstarpēji sinonīmi ar `plain_listen`; konfigurējot abas, tām nedrīkst konfliktēt).
- `plain_listen`: eksplicīta nešifrēta klausīšanās adrese.
- `virtual_host_domain_li`: virtuālā saimnieka režīma domēnu vārdu saraksts; pašreizējie iebūvētie vārti atbalsta maksimāli 1 ne tukšu domēna vārdu.

Sekojošie lauki ir iekļauti konfigurācijas shēmas definīcijā, taču pašreizējie iebūvētie S3 vārti tos vēl neatbalsta; palaišanas laikā aizpildot ar nulleksnu vērtību, tie tiks noraidīti: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (apakšvienības ietver `name`, `pool`, `ec`, `allow_wide_ec`).

## Fona kompaktēšana: compact.nt

Iespējo bezstāvokļa fona LSM apvienošanas un pamestu failu atbrīvošanas lomu.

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

Lauku apraksts:

- `enabled`: vai ir iespējota kompaktēšanas loma, ja fails pastāv, noklusējumā `true`.
- `work_dir`: nepieciešamības gadījumā, lokālais apakškompaktēšanas kārtošanas pagaidu katalogs (aizpildot, nedrīkst būt tukšs).
- `poll_ms`: uzdevumu polinga intervāls (milisekundēs), jābūt lielākam par `0`, noklusējumā `1000`.
- `heartbeat_ms`: nomas pulsa intervāls (milisekundēs), jābūt lielākam par `0`, noklusējumā `2000`.
- `lease_timeout_ms`: nomas derīguma beigu laiks (milisekundēs), jābūt stingri lielākam par `heartbeat_ms`, noklusējumā `10000`.
- `gc_grace_ms`: beigušu SST drošas atbrīvošanas grācijas periods (milisekundēs), jābūt lielākam par `0`, noklusējumā `60000`.
- `max_job_cnt`: maksimālais vienlaicīgo kompaktēšanas uzdevumu skaits vienā ciklā, jābūt lielākam par `0`, noklusējumā `4`.
- `bottommost_level`: kompaktēšanas mērķa apakšējais LSM līmenis, jābūt lielākam par `0`, noklusējumā `6`.

## Bezservera funkciju izpildes vide: worker.nt

Konfigurē bezservera funkciju izolēto instānču resursu aizsardzības robežas.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Lauku apraksts:

- `enabled`: vai ir iespējota funkciju izpildes vide, ja fails pastāv, noklusējumā `true`.
- `max_workers`: maksimālais vienlaicīgo instānču skaits uz vienu serdu, jābūt lielākam par `0`, noklusējumā `8`.
- `mem_limit_mb`: vienas instānces atmiņas maksimālais apjoms (MiB), jābūt lielākam par `0`, noklusējumā `64`.
- `timeout_ms`: vienas izpildes laika robeža (milisekundēs), jābūt lielākam par `0`, noklusējumā `30000`.

## Plānotie uzdevumi: cron.nt

Konfigurē decentralizētā plānoto uzdevumu plānošanas cikla parametrus.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Lauku apraksts:

- `enabled`: vai ir iespējots plānoto uzdevumu plānotājs, ja fails pastāv, noklusējumā `true`.
- `tick_ms`: plānošanas cikla pārbaudes solis (milisekundēs), jābūt lielākam par `0`, noklusējumā `1000`.
- `max_concurrent`: vienas instānces maksimālais vienlaicīgi aktivizēto uzdevumu skaits, jābūt lielākam par `0`, noklusējumā `16`.

## Autoritatīvā domēnu vārdu rezolucija: dns.nt

Iespējo iebūvēto UDP/TCP autoritatīvo domēnu vārdu rezolucijas pakalpojumu.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Lauku apraksts:

- `enabled`: vai ir iespējots domēnu vārdu rezolucijas pakalpojums, ja fails pastāv, noklusējumā `true`.
- `listen_addr`: klausīšanās IP adrese.
- `listen_port`: klausīšanās ports.
- `max_udp_payload`: maksimālais UDP atbildes apjoms (bajtos).
- `rrl_per_sec`: atbilžu ātruma ierobežojums (sekundē).
- `cache_max_byte`: kešatmiņas maksimālais apjoms (bajtos).
- `soa_mname`: SOA galvenā domēna servera vārds.
- `soa_rname`: SOA administratora e-pasta domēns.
- `soa_serial`: SOA secības numurs.
- `soa_refresh`: SOA atjaunošanas intervāls (sekundēs).
- `soa_retry`: SOA atkārtota mēģinājuma intervāls (sekundēs).
- `soa_expire`: SOA derīguma beigu laiks (sekundēs).
- `soa_minimum`: SOA negatīvās kešatmiņas minimālais dzīves ilgums (sekundēs).
- `root_base`: saknes domēna atsauces prefikss.

## E-pasta pakalpojums: mail.nt

Iespējo ienākošo saņemšanu, izejošo nosūtīšanu un pārsūtīšanas HTTP interfeisu.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Lauku apraksts:

- `enabled`: vai ir iespējots e-pasta pakalpojums, ja fails pastāv, noklusējumā `true`.
- `hostname`: publiski paziņotais e-pasta saimniekvārds.
- `port_li`: klausīšanās porti; atbalsta vienu virkni vai virkņu sarakstu (sinonīms `ports`), katram elementam ir jābūt derīgam portnumuram.
- `max_msg_byte`: viena e-pasta maksimālais bajtu skaits.
- `auth_cache_ttl_ms`: autentifikācijas kešatmiņas derīguma termiņš (milisekundēs).
- `auth_cache_max_byte`: autentifikācijas kešatmiņas maksimālais apjoms (bajtos).
- `outbound_concurrency`: izejošās piegādes maksimālais vienlaicīgums.
- `tls_cert_path`: e-pasta pakalpojuma TLS sertifikāta ceļš.
- `tls_key_path`: e-pasta pakalpojuma TLS privātās atslēgas ceļš.
- `tls_enabled`: vai ir iespējots TLS (boolu virkne).
- `mem_budget_byte`: atmiņas budžeta maksimālais apjoms (bajtos).
- `max_received_hops`: maksimālais `Received` hopu skaits.
- `strict_dmarc_temp_err`: Vai DMARC īslaicīgās kļūdas apstrādāt stingrajā režīmā (Būla vērtība kā virkne).
- `fbl_local_parts`: Atsauksmes cilpas lokālo daļu saraksts (atbalsta vienu virkni vai virkņu sarakstu).
- `trusted_fbl_domains`: Uzticamo atsauksmes cilpas domēnu saraksts (atbalsta vienu virkni vai virkņu sarakstu).
- `bucket_resource_id`: Saistītā krātuves segmenta resursa ID.
- `forward_http_listen`: HTTP pārsūtīšanas pakalpojuma klausīšanās adrese (jābūt derīgai kontaktligzdas adresei).
- `forward_http_trust_proxy`: Vai HTTP pārsūtīšanā uzticēties apgrieztā starpniekservera galvenēm (Būla vērtība kā virkne).
- `public_base_url`: Publiskās piekļuves saknes URL (jāsākas ar `http://` vai `https://`).

## Biežāk izmantotie vides mainīgie

- `ANYDB_CONF_DIR`: Norāda konfigurācijas direktorijas ceļu; darbojas, ja komandrindā nav nodots `--conf-dir`; ja nav iestatīts, pēc noklusējuma nolasa `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Iestata noklusējuma PostgreSQL superlietotāja paroli.
- Administratīvā HTTP saskarne vairs nelasa statiskā marķiera vides mainīgo; izmantojiet ar `anydb init` vai `anydb recover-root` izsniegto `adb1` marķieri un nododiet to ar `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
