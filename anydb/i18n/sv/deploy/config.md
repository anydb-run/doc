# Konfigurationsfilreferens

AnyDB använder katalogbaserad konfiguration med [NestedText](https://nestedtext.org/) (`.nt`). Alla fält valideras strikt vid start; stavfel eller okända fält gör att starten avvisas direkt.

Prioritetsordningen för att tolka konfigurationskatalogen är: kommandoradsargument `--conf-dir` > miljövariabel `ANYDB_CONF_DIR` > standardsökväg `/etc/anydb`.

Filen `node.nt` i katalogen är obligatorisk; övriga `.nt`-filer kan läggas till efter behov för att aktivera motsvarande roller, eller så kan man uttryckligen skriva `enabled: false` i filen för att stänga av dem.

## Obligatorisk: node.nt

`node.nt` definierar nodidentitet, lyssningsadresser, antal kärnor, transportsäkerhet, konsensustopologi och delade körtidsparametrar.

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

Vanliga fält på toppnivå:

- `node_id`: Unikt nod-ID i klustret; `anydbd` kräver ett icke-negativt heltal, medan `anydb-compactd` även stöder icke-tom text.
- `worker_core_cnt`: Antal arbetskärnor.
- `pin_cpu_li`: Valfritt, kommateckenseparerad lista över CPU-kärnor att binda till (t.ex. `"1,2,3,4"`).
- `data_dir`: Katalog för lagring av lokala data och metadata på disk.
- `keyspace_prefix`: Isoleringsprefix för det logiska nyckelutrymme som delas av motorerna.
- `admin_listen`: Lyssningsadress för HTTP-administration och probar, som tillhandahåller `/livez`, `/healthz`, `/metrics` samt administrationsgränssnitt; i produktionsmiljö rekommenderas att binda till en intern nätverksadress eller lokal adress.
- `admin_uds`: Sökväg till lokal Unix-socket för administration (används för initialiserings- och återställningskommandon).
- `node_key`: Sökväg till filen med nodens HMAC-signeringsnyckel.
- `uds_dir`: Katalog för lokala Unix-sockets för protokoll.
- `peer_listen`: Huvudlyssningsadress för QUIC mellan noder.
- `peer_listen_li`: Valfritt, lista över ytterligare lyssningsadresser mellan noder (får inte vara tom eller innehålla dubbletter).
- `advertise_endpoint_li`: Lista över de flerplansendpunkter som noden annonserar externt (varje post stöder `addr`, valfritt `net_class` med värdet `private` eller `public`, valfritt `planes` med värdet `control` / `data` / `bulk` / `all`, valfritt `nic_group`, valfritt `weight` med standardvärdet `100`); `endpoint_li` är ett äldre alias och de två får inte kollidera.
- `peer_endpoint_li`: Kommateckenseparerad sträng med adresser till klustrets motparter.
- `shutdown_grace_ms`: Väntefönster vid graceful nedstängning för att tömma köer (millisekunder).
- `kv_enabled`: Styr uttryckligen om KV-rollen ska aktiveras när `--roles` inte anges.
- `consensus_enabled`: Styr uttryckligen om konsensusrollen ska aktiveras när `--roles` inte anges.
- `kv_peer_li`: Lista med KV-motpartsadresser som används för routing mellan noder.
- `obj_peer_li`: Lista med motpartsadresser för objektlagring som används för routing mellan noder.

Transportssäkerhetsfältet `tls` (kan ärvas av protokollmoduler och vid behov skrivas över):

- `tls.mode`: TLS-nivå med värdena `disabled`, `allow` eller `require`; `tls_mode` på toppnivå är ett alias och de två får inte kollidera.
- `tls.cert`: Sökväg till PEM-filen med certifikatkedjan; `tls_cert` på toppnivå är ett alias.
- `tls.key`: Sökväg till PEM-filen med privat nyckel; `tls_key` på toppnivå är ett alias.
- `tls.peer_ca_cert`: Sökväg till CA-filen för validering av certifikatkedjan, används för ömsesidig QUIC-TLS mellan noder.
- `tls.peer_cert`: Sökväg till certifikatkedjefilen som används för kommunikation mellan noder.
- `tls.peer_key`: Sökväg till den privata nyckelfilen som används för kommunikation mellan noder.
- De tre ovanstående `peer_*`-fälten måste konfigureras samtidigt eller utelämnas samtidigt; det är förbjudet att endast konfigurera en del av fälten eller lämna dem tomma; när det finns annonserade endpunkter som är nåbara från det publika nätet och validering är aktiverad är alla tre obligatoriska.

Avsnittet för konsensus och sharding, `consensus`:

- `cluster_id`: Globalt unikt, nollskilt kluster-ID.
- `seed_li`: Lista med seed-nodadresser som används när klustret startas eller när en nod ansluter sig.
- `witness_li`: Lista med vittnesnodadresser (`node_id@ip:port` eller `ip:port`).
- `consensus_peer_li`: Lista över konsensusmedlemmar (`node_id@ip:port`).
- `learner`: Om noden ska starta som en icke-röstande learner.
- `lease_ttl_ms`: Giltighetstid för huvudnodens lease (millisekunder).
- `heartbeat_ms`: Intervall för konsensushjärtslag (millisekunder).
- `election_timeout_ms`: Tidsgräns för val (millisekunder).
- `shard_count`: Antal shardar vid bootstrap-initialisering.
- `init_shard_li`: Lista med shard-nummer som uttryckligen hanteras vid start.

Övriga valfria underavsnitt för körtid:

- `storage`: Innehåller `data_dir` och en kommateckenseparerad `peer_endpoint_li`.
- `autoid`: Justering av cachen för självökande nummer, innehåller `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: Policy för skrivning till disk och bevarande av mätdata, innehåller `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektlagring: obj.nt

Definierar lokala fysiska NVMe-sökvägar, initiala erasure-kodade lagringspooler och adresser till fjärranslutna objektnoder.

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

Fältbeskrivning:

- `enabled`: Om objektlagringsrollen ska aktiveras; standardvärdet är `true` när filen finns.
- `nvme_li`: Lista över lokala fysiska NVMe-kataloger eller råa blockenheter; varje post innehåller obligatoriskt `path` samt valfritt `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` och `ec_m` måste anges i par eller utelämnas samtidigt; om de utelämnas ärvs geometriparametrarna från den första lagringspoolen).
- `pool_li`: Lista över initiala lagringspooler; poolnamnen får inte vara tomma eller upprepade, varje post innehåller:
  - `name`: Lagringspoolens namn.
  - `ec`: Erasure code-förhållande `K+M` (`K >= 1`, direkt skrivning på en enskild nod är `1+0`); standardkravet är `K + M <= 32`.
  - `allow_wide_ec`: Om breda erasure code-förhållanden med fler än 32 shardar ska tillåtas (maximalt `K + M <= 255`).
  - `stripe_byte`: Antal byte per stripenhet, måste vara större än `0`, standard `65536`.
  - `weight`: Skrivplaneringsvikt, måste vara större än `0`, standard `100`.
  - `tier`: Lagringstiers etikett, får inte vara tom, standard `standard`.
- `obj_peer_li`: Lista med adresser för ytterligare fjärrobjektlagringsnoder.

## PostgreSQL-protokoll: pg.nt

Aktiverar PostgreSQL-trådprotokollslässning.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Fältbeskrivning:

- `enabled`: Om PostgreSQL-gatewayen ska aktiveras, standard är `true` när filen finns.
- `plain_listen`: Klartext-TCP-läsadress.
- `tls_listen`: Oberoende TLS-läsadress; vid konfigurering krävs att giltigt TLS-läge är `allow` eller `require` samt att `cert` och `key` finns.
- `uds_dir`: Ersätter `node.nt` Unix-uttagsskatalog.
- `tls`: Oberoende TLS-överskrivningssektion, ärver från standardkonfigurationen för `tls` i `node.nt`.
- `default_org_timeout`: Standard maximal instruktionstid (ms).

## S3 objektlagringsgateway: s3.nt

Aktivera HTTP-gateway för S3-kompatibel objektlagring.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Fältbeskrivning:

- `enabled`: Om S3-gatewayn ska aktiveras, standard är `true` när filen finns.
- `listen`: S3 HTTP-lyssningsadress (alias för `plain_listen`; får inte krocka om båda konfigureras).
- `plain_listen`: Explicit plaintext-lyssningsadress.
- `virtual_host_domain_li`: List av domännamn i virtuelt värdläge; den inbyggda gatewayn stöder för närvarande maximalt 1 icke-tomt domännamn.

Följande fält är definierade i konfigurationsmönstret men stödjas ännu inte av den inbyggda S3-gatewayn; icke-tomma värden avvisas vid start: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (underposter inkluderar `name`, `pool`, `ec`, `allow_wide_ec`).

## Bakgrundskompaktion: compact.nt

Aktivera den tillståndslösa bakgrundsrollen för LSM-kompaktion och återvinning av isolerade filer.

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

Fältbeskrivning:

- `enabled`: Om kompaktionsrollen ska aktiveras, standard är `true` när filen finns.
- `work_dir`: Valfri, lokal tillfällig mapp för sortering vid delkompaktion (får inte vara tom om angiven).
- `poll_ms`: Pollningsintervall för uppgifter (ms), måste vara större än `0`, standard `1000`.
- `heartbeat_ms`: Hjärtataktintervall för leasen (ms), måste vara större än `0`, standard `2000`.
- `lease_timeout_ms`: Leasens utgångstid (ms), måste vara strikt större än `heartbeat_ms`, standard `10000`.
- `gc_grace_ms`: Graceperiod för säker återvinning av utgångna SST-filer (ms), måste vara större än `0`, standard `60000`.
- `max_job_cnt`: Maximalt antal parallella kompakationsuppgifter per omgång, måste vara större än `0`, standard `4`.
- `bottommost_level`: Lägst LSM-nivå som kompakthem, måste vara större än `0`, standard `6`.

## Serverlöst funktionsruntime: worker.nt

Konfigurera resursbegränsningar för isolerade instanser av serverlösa funktioner.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Fältbeskrivning:

- `enabled`: Om funktionsruntimen ska aktiveras, standard är `true` när filen finns.
- `max_workers`: Maximalt antal parallella instanser per kärna, måste vara större än `0`, standard `8`.
- `mem_limit_mb`: Maxminne per instans (MiB), måste vara större än `0`, standard `64`.
- `timeout_ms`: Maxtimeout per exekvering (ms), måste vara större än `0`, standard `30000`.

## Schemauppgifter: cron.nt

Konfigurera parametrar för distribuerad schemauppgiftsplanering.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Fältbeskrivning:

- `enabled`: Om schemaaggregatorn ska aktiveras, standard är `true` när filen finns.
- `tick_ms`: Stegtid för planeringscykelns kontroll (ms), måste vara större än `0`, standard `1000`.
- `max_concurrent`: Maximalt antal parallellt aktiverade uppgifter per instans, måste vara större än `0`, standard `16`.

## Autoritativ DNS-upplösning: dns.nt

Aktivera inbyggd UDP/TCP autoritativ DNS-upplösningstjänst.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Fältbeskrivning:

- `enabled`: Om DNS-upplösningstjänsten ska aktiveras, standard är `true` när filen finns.
- `listen_addr`: IP-adress att lyssna på.
- `listen_port`: Port att lyssna på.
- `max_udp_payload`: Maximalt antal bytes i UDP-svarspayload.
- `rrl_per_sec`: Svarshastighetsbegränsning (per sekund).
- `cache_max_byte`: Maxgräns för cache-minne (bytes).
- `soa_mname`: Namn på SOA primära DNS-server.
- `soa_rname`: SOA administratörs e-postdomän.
- `soa_serial`: SOA-seriesnummer.
- `soa_refresh`: SOA-uppdateringsintervall (sekunder).
- `soa_retry`: SOA-omprövningsintervall (sekunder).
- `soa_expire`: SOA-utgångstid (sekunder).
- `soa_minimum`: SOA minimalt TTL för negativ cache (sekunder).
- `root_base`: Basprefix för rotzonen.

## E-posttjänst: mail.nt

Aktivera inkommande mottagning, utgående sändning och HTTP-gränssnitt för vidarebefordran.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Fältbeskrivning:

- `enabled`: Om e-posttjänsten ska aktiveras, standard är `true` när filen finns.
- `hostname`: Utåt meddelat e-postvärdnamn.
- `port_li`: Lyssningsportar, stöder enskild sträng eller stränglista (alias: `ports`), varje post måste vara ett giltigt portnummer.
- `max_msg_byte`: Maximalt antal bytes per e-postmeddelande.
- `auth_cache_ttl_ms`: Autentiseringscache-TTL (ms).
- `auth_cache_max_byte`: Maxgräns för autentiseringscache (bytes).
- `outbound_concurrency`: Maximal parallellitet för utgående leverans.
- `tls_cert_path`: Sökväg till e-posttjänstens TLS-certifikat.
- `tls_key_path`: Sökväg till e-posttjänstens privata TLS-nyckel.
- `tls_enabled`: Om TLS ska aktiveras (boolesk sträng).
- `mem_budget_byte`: Maxgräns för minnesbudget (bytes).
- `max_received_hops`: Maximalt antal `Received`-hopp.
- `strict_dmarc_temp_err`: Anger om tillfälliga DMARC-fel hanteras i strikt läge (boolesk sträng).
- `fbl_local_parts`: Lista över lokala adresser för feedbackloopen (accepterar en sträng eller en lista med strängar).
- `trusted_fbl_domains`: Lista över betrodda feedbackloop-domäner (accepterar en sträng eller en lista med strängar).
- `bucket_resource_id`: Resurs-ID för den associerade lagringskorgen.
- `forward_http_listen`: Lyssnande adress för HTTP-forwarderingstjänsten (måste vara en giltig socketadress).
- `forward_http_trust_proxy`: Anger om HTTP-forwardering litar på proxy-hävers (boolesk sträng).
- `public_base_url`: Publikt grund-URL (måste börja med `http://` eller `https://`).

## Vanliga miljövariabler

- `ANYDB_CONF_DIR`: Anger sökvägen till konfigurationskatalogen; gäller när `--conf-dir` inte anges i kommandoraden. Som standard läses `/etc/anydb` om variabeln inte är satt.
- `ANYDB_POSTGRESQL_PASSWORD`: Sätter lösenordet för standard-PostgreSQL-superanvändaren.
- Admin HTTP-gränssnittet läser inte längre statiska token-miljövariabler. Använd i stället `adb1`-tokenen som utfärdas av `anydb init` eller `anydb recover-root`, och skicka den via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
