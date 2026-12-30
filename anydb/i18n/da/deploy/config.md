# Referencer til konfigurationsfiler

AnyDB bruger [NestedText](https://nestedtext.org/) (`.nt`) mappebaseret konfiguration; alle filder valideres i streng tilstand ved opstart, og stavefejl eller ukendte filer afvises direkte.

Prioritet for opslag af konfigurationsmappe: kommandolinje `--conf-dir` > miljøvariabel `ANYDB_CONF_DIR` > standardsti `/etc/anydb`.

Fil `node.nt` i mappen er obligatorisk; de øvrige `.nt`-filer aktiverer den tilhørende rolle ved blot at placere dem i mappen, eller de kan deaktiveres ved at skrive `enabled: false` i filen.

## Obligatorisk: node.nt

`node.nt` definerer nodeidentitet, lytteadresser, antallet af processorkerne, transmissionssikkerhed, konsensus-topologi og delte kørselstidsparametre.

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

Gængse toplevel-felter:

- `node_id`: unik node-identifikator inden for clusteret; `anydbd` kræver et ikke-negativt heltal, `anydb-compactd` understøtter også ikke-tom tekst.
- `worker_core_cnt`: antal arbejdsprocessorkerne.
- `pin_cpu_li`: valgfrit, kommaadskilt liste over CPU-kernebindinger (fx `"1,2,3,4"`).
- `data_dir`: lokalt mappe til logning af data og metadata.
- `keyspace_prefix`: logisk nøglespacerings-forå til isolering, fælles for alle motorer.
- `admin_listen`: HTTP-administrations- og probe-lytteadresse, der udbeder `/livez`, `/healthz`, `/metrics` og administrationsgrænseflader; i produktionsmiljø anbefales binding til intranet eller lokal adresse.
- `admin_uds`: lokal administrations Unix-socket-sti (bruges til initialiserings- og gendannelseskommandoer).
- `node_key`: filsti til nodeens HMAC-signeringsnøgle.
- `uds_dir`: lokal protokol Unix-socket-mappe.
- `peer_listen`: primær QUIC-lytteadresse mellem noder.
- `peer_listen_li`: valgfrit, ekstra liste over lytteadresser mellem noder (må ikke være tom eller indeholde duplikater).
- `advertise_endpoint_li`: liste over nodeens udadrettede fladeendepunkter (hvert element understøtter `addr`, valgfrit `net_class` med værdien `private` eller `public`, valgfrit `planes` med `control` / `data` / `bulk` / `all`, valgfrit `nic_group`, valgfrit `weight` med standardværdien `100`); `endpoint_li` er et ældre alias, de to må ikke modstride hinanden.
- `peer_endpoint_li`: kommaadskilt streng med clusterets modpartadresser.
- `shutdown_grace_ms`: ventetid for dræning ved graciøs lukning (millisekunder).
- `kv_enabled`: eksplicit kontrol for om KV-rolle skal aktiveres, når `--roles` ikke er angivet.
- `consensus_enabled`: eksplicit kontrol for om konsensusrollen skal aktiveres, når `--roles` ikke er angivet.
- `kv_peer_li`: liste over KV-modpartadresser til rutevalg mellem noder.
- `obj_peer_li`: liste over objektlagring-modpartadresser til rutevalg mellem noder.

Transmissionssikkerhedsfelter `tls` (kan arves af hver protokollmodul og overskrives efter behov):

- `tls.mode`: TLS-niveau, værdier `disabled`, `allow` eller `require`; toplevel `tls_mode` er et alias, de to må ikke modstride hinanden.
- `tls.cert`: filsti til PEM-certifikatkæde; toplevel `tls_cert` er et alias.
- `tls.key`: filsti til PEM-privatnøgle; toplevel `tls_key` er et alias.
- `tls.peer_ca_cert`: CA-filsti til validering af certifikatkæder, anvendes til QUIC-mødret TLS mellem noder.
- `tls.peer_cert`: filsti til certifikatkæden, der bruges til kommunikation mellem noder.
- `tls.peer_key`: filsti til privatnøglen, der bruges til kommunikation mellem noder.
- De ovennævnte tre `peer_*`-felter skal konfigureres samtidigt eller alle udelades; det er ikke tilladt kun at angive delvist eller efterlade dem tomme. Når der findes et offentligt tilgængeligt annoncierende endepunkt og validering er aktiveret, er alle tre felter obligatoriske.

Konsensus- og shardingsektion `consensus`:

- `cluster_id`: globalt unikt ikke-nul cluster-identifikator.
- `seed_li`: liste over seed-node-adresser brugt ved clusterets opstart eller tiltrædelse.
- `witness_li`: liste over vidne-node-adresser (`node_id@ip:port` eller `ip:port`).
- `consensus_peer_li`: liste over konsensusmedlemmer (`node_id@ip:port`).
- `learner`: om noden skal startes som ikke-voterende lærer.
- `lease_ttl_ms`: levetid for hovednode-leje (millisekunder).
- `heartbeat_ms`: konsensus-hjerteslagsinterval (millisekunder).
- `election_timeout_ms`: timeout for valg (millisekunder).
- `shard_count`: antal skiver ved bootstrap-initialisering.
- `init_shard_li`: liste over skivenumre der eksplicit hystes ved opstart.

Andre valgfrie kørselstidsektioner:

- `storage`: indeholder `data_dir` og kommaadskilt `peer_endpoint_li`.
- `autoid`: cachejustering for auto-increment-numre, indeholder `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: logningsinterval og bevaringsstrategi, indeholder `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektlagring: obj.nt

Definerer lokale fysiske NVMe-stier, initiale forklinskode-lagringspools og fjerne objekt-node-adresser.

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

Fildeskrivelse:

- `enabled`: om objektlagringsrollen skal aktiveres, standard er `true` når filen findes.
- `nvme_li`: liste over lokale fysiske NVMe-mapper eller rå blok-enheder, hvert element indeholder obligatorisk `path` samt valgfri `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` og `ec_m` skal udfyldes som par eller begge udelades; ved udeladelse arves geometriparameterne fra den første lagringspool).
- `pool_li`: liste over initiale lagringspools, poolnavn må ikke være tomt eller duplikeret, hvert element indeholder:
  - `name`: lagringspool-navn.
  - `ec`: forklinskode-forhold `K+M` (`K >= 1`, direkte skrivning på én maskine er `1+0`); standardkrav er `K + M <= 32`.
  - `allow_wide_ec`: om brede forklinskode-forhold med mere end 32 skiver skal tillades (maks. `K + M <= 255`).
  - `stripe_byte`: Antal byte i stribeeenhed, skal være større end `0`, standardværdi er `65536`.
  - `weight`: Indskrivningsplanlægningsvægt, skal være større end `0`, standardværdi er `100`.
  - `tier`: Lagdelt lageretiket, må ikke være tom, standardværdi er `standard`.
- `obj_peer_li`: Liste over adresser for yderligere fjerntliggende objektlagerknuder.

## PostgreSQL-protokol: pg.nt

Aktivér PostgreSQL-lineprotokollorette.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Feltbeskrivelser:

- `enabled`: Om PostgreSQL-gatewayen skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `plain_listen`: Uforskydelsesbeskyttet TCP-lytteadresse.
- `tls_listen`: Uafhængig TLS-lytteadresse; efter konfiguration kræves at den aktive TLS-tilstand er `allow` eller `require` samt at `cert` og `key` er angivet.
- `uds_dir`: Tilsidestiller `node.nt`'s Unix-socket-mappe.
- `tls`: Uafhængig TLS-tilsidesættelsessection, arver `tls`-standardkonfigurationen fra `node.nt`.
- `default_org_timeout`: Standard øvre grænse for udløbstid for udsagn (millisekunder).

## S3-objektlager-gateway: s3.nt

Aktivér en S3-kompatibel objektlager-HTTP-gateway.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Feltbeskrivelser:

- `enabled`: Om S3-gatewayen skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `listen`: S3 HTTP-lytteadresse (alias for `plain_listen`, må ikke være konfliktive hvis begge er konfigureret).
- `plain_listen`: Eksplicit uforskydelsesbeskyttet lytteadresse.
- `virtual_host_domain_li`: Liste over domænenavne i virtual host-tilstand, den aktuelle indlejrede gateway understøtter højst 1 ikke-tomt domænenavn.

Følgende felter er inkluderet i konfigurationsmodeldefinitionen, men understøttes ikke i den aktuelle indlejrede S3-gateway; hvis ikke-tomme værdier udfyldes ved opstart, vil de blive afvist: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (underposter inkl. `name`, `pool`, `ec`, `allow_wide_ec`).

## Baggrunds-kompaktering: compact.nt

Aktivér den tilstandsløse baggrundsrolle til LSM-fusion og reclamation af forældede filer.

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

Feltbeskrivelser:

- `enabled`: Om kompakteringsrollen skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `work_dir`: Valgfri, lokal midlertidig mappe til underkompakteringssamling (må ikke være tom hvis udfyldt).
- `poll_ms`: Opgavepolling-intervall (millisekunder), skal være større end `0`, standardværdi er `1000`.
- `heartbeat_ms`: Leasing-hjertebank-intervall (millisekunder), skal være større end `0`, standardværdi er `2000`.
- `lease_timeout_ms`: Leasing-udløbstid (millisekunder), skal være strengt større end `heartbeat_ms`, standardværdi er `10000`.
- `gc_grace_ms`: Sikker opsigelsesgraceperiode for udløbne SST-filer (millisekunder), skal være større end `0`, standardværdi er `60000`.
- `max_job_cnt`: Maksimum antal samtidige kompakteringsopgaver pr. runde, skal være større end `0`, standardværdi er `4`.
- `bottommost_level`: Laveste LSM-niveau som kompakteringsmål, skal være større end `0`, standardværdi er `6`.

## Serverless-funktions-runtime: worker.nt

Konfigurer ressourcegrænser for isolerede serverless-funktionsinstanser.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Feltbeskrivelser:

- `enabled`: Om funktions-runtimen skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `max_workers`: Maksimum samtidige instanser pr. kerne, skal være større end `0`, standardværdi er `8`.
- `mem_limit_mb`: Højest tilladte hukommelse pr. instans (MiB), skal være større end `0`, standardværdi er `64`.
- `timeout_ms`: Højest tilladte udløbstid pr. eksekvering (millisekunder), skal være større end `0`, standardværdi er `30000`.

## Tidsplanlagte opgaver: cron.nt

Konfigurer parametre for den distribuerede tidsplanlagte planlægningsloop.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Feltbeskrivelser:

- `enabled`: Om den tidsplanlagte planlægger skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `tick_ms`: Tjekskridtstørrelse for planlægningsloopen (millisekunder), skal være større end `0`, standardværdi er `1000`.
- `max_concurrent`: Maksimum samtidige udløste opgaver pr. instans, skal være større end `0`, standardværdi er `16`.

## Autoritativt DNS-navneløsning: dns.nt

Aktivér den indbyggede UDP/TCP autoritative DNS-navneløsningstjeneste.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Feltbeskrivelser:

- `enabled`: Om navneløsningstjenesten skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `listen_addr`: Lytte IP-adresse.
- `listen_port`: Lytte port.
- `max_udp_payload`: Maksimum antal byte i UDP-svarets payload.
- `rrl_per_sec`: Svarhastighedsbegrænsning (pr. sekund).
- `cache_max_byte`: Højest tilladte cachehukommelse (byte).
- `soa_mname`: Navn på primær SOA-namnserver.
- `soa_rname`: SOA-administratorers e-mail-domæne.
- `soa_serial`: SOA-serienummer.
- `soa_refresh`: SOA-opsdateringsinterval (sekunder).
- `soa_retry`: SOA-forsøgsinterval (sekunder).
- `soa_expire`: SOA-udløbstid (sekunder).
- `soa_minimum`: Minimum TTL for negativ cache (sekunder).
- `root_base`: Røddomænets referencepræfiks.

## E-mail-tjeneste: mail.nt

Aktivér indgående mailmodtagelse, udgående mailling og videregivelse via HTTP-grænseflade.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Feltbeskrivelser:

- `enabled`: Om e-mail-tjenesten skal aktiveres, standardværdi er `true` hvis filen eksisterer.
- `hostname`: Eksternt deklarerede e-mail-værtsnavn.
- `port_li`: Lytteport(er), understøtter en enkelt streng eller en liste over strenge (alias: `ports`), hver post skal være et gyldigt portnummer.
- `max_msg_byte`: Maksimum antal byte pr. e-mail.
- `auth_cache_ttl_ms`: Autentificeringscache-levetid (millisekunder).
- `auth_cache_max_byte`: Maksimum størrelse for autentificeringscache (byte).
- `outbound_concurrency`: Maksimum samtidighed for udgående levering.
- `tls_cert_path`: Stien til e-mail-tjenestens TLS-certifikat.
- `tls_key_path`: Stien til e-mail-tjenestens TLS-privatnøgle.
- `tls_enabled`: Om TLS skal aktiveres (boolsk streng).
- `mem_budget_byte`: Højest tilladte hukommelsesbudget (byte).
- `max_received_hops`: Maksimum antal `Received`-hop.
- `strict_dmarc_temp_err`：Om DMARC-midlertidige fejl skal behandles i streng tilstand (boolsk streng).
- `fbl_local_parts`：Liste over lokale adresser i feedback-løkken (understøtter enkelt streng eller strengliste).
- `trusted_fbl_domains`：Liste over betroede feedback-løkke-domænenavne (understøtter enkelt streng eller strengliste).
- `bucket_resource_id`：Ressource-ID for den tilknyttede opbevaringskubbe.
- `forward_http_listen`：Lytteadresse for HTTP-forwardingtjenesten (skal være en gyldig sokkeladresse).
- `forward_http_trust_proxy`：Om HTTP-forwarding tillader reverse proxy-headers (boolsk streng).
- `public_base_url`：Ekstern grund-URL (skal begynde med `http://` eller `https://`).

## Almindelige miljøvariabler

- `ANYDB_CONF_DIR`：Angiver konfigurationsmappestien. Gælder, hvis `--conf-dir` ikke er angivet på kommandolinjen. Læser som standard fra `/etc/anydb`, hvis ikke indstillet.
- `ANYDB_POSTGRESQL_PASSWORD`：Indstiller standardadgangskode for PostgreSQL-superbruger.
- Forvaltnings-HTTP-grænsefladen læser ikke længere statiske token-miljøvariabler. Brug i stedet et `adb1`-token udstedt af `anydb init` eller `anydb recover-root`, og angiv det via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
