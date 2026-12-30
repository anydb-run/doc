# Referanse for konfigurasjonsfil

AnyDB nyttar [NestedText](https://nestedtext.org/) (`.nt`) for katalogbasert konfigurasjon. Alle felt blir validera i streng modus ved oppstart; skrivefeil eller ukjende felt vil medføre at oppstarta blir avvist.

Prioritetsrekkjefølgja for tolking av konfigurasjonskatalogen er: kommandolinje `--conf-dir` > miljøvariabel `ANYDB_CONF_DIR` > standardsti `/etc/anydb`.

I katalogen er `node.nt` obligatorisk; øvrig `.nt`-filer kan leggjast til etter behov for å aktivere dei tilhøyrande rollene, og ein kan òg skrive `enabled: false` direkte i fila for å slå dei av.

## Obligatorisk: node.nt

`node.nt` definerer nodeidentitet, lytteadresser, talet på kjernar, overføringstryggleik, konsensustopologi og delte køyrretidsparametrar.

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

Vanlege felt på toppnivå:

- `node_id`: Ein unik nodeidentifikator i klynga; `anydbd` krev eit ikkje-negativt heiltal, medan `anydb-compactd` òg godtek ikkje-tom tekst.
- `worker_core_cnt`: Talet på arbeidskjernar.
- `pin_cpu_li`: Valfritt, kommaseind liste over CPU-kjerner som skal bindast (til dømes `"1,2,3,4"`).
- `data_dir`: Katalogen for lokale data og metadata på disk.
- `keyspace_prefix`: Eit isolerande prefiks for det logiske nøkkelrommet som er delt mellom alle motorar.
- `admin_listen`: HTTP-styrings- og sonderingsadresse; tilbyr `/livez`, `/healthz`, `/metrics` og styringsgrensesnitt. I produksjon tilrår vi binding til internadresse eller lokaladresse.
- `admin_uds`: Stien til den lokale Unix-socketen for styring (brukt ved initialisering og gjenoppretting).
- `node_key`: Stien til HMAC-signeringsnøkkel fila for noden.
- `uds_dir`: Katalogen for lokale protokoll Unix-socketar.
- `peer_listen`: Hovudlytteadresse for QUIC mellom nodar.
- `peer_listen_li`: Valfritt, ei liste over ytterlegare lytteadressar mellom nodar (ikkje tillate tom eller duplisert).
- `advertise_endpoint_li`: Lista over fleirplan-enderpunkt som noden kunngjere utad (kvar element støttar `addr`, valfritt `net_class` med `private` eller `public`, valfritt `planes` med `control` / `data` / `bulk` / `all`, valfritt `nic_group`, valfritt `weight` med standard `100`); `endpoint_li` er ein eldre alias, dei to kan ikkje vere i konflikt.
- `peer_endpoint_li`: Kommaseinde strengar med klyngemotpartadressar.
- `shutdown_grace_ms`: Ventevindauget (i ms) for å tømme køyrer før elegant avslutting.
- `kv_enabled`: Eksplisitt kontroll av om KV-rolle skal aktiverast når `--roles` ikkje er oppgjeve.
- `consensus_enabled`: Eksplisitt kontroll av om konsensusrolle skal aktiverast når `--roles` ikkje er oppgjeve.
- `kv_peer_li`: Liste over KV-motpartadressar brukt ved ruting mellom nodar.
- `obj_peer_li`: Liste over objektlagrings-motpartadressar brukt ved ruting mellom nodar.

Overføringstryggleiks-felt, `tls` (kan arvast av kvar protokollmodul og overskrivast ved behov):

- `tls.mode`: TLS-nivå, verdiar `disabled`, `allow` eller `require`; `tls_mode` på toppnivå er ein alias, dei to kan ikkje vere i konflikt.
- `tls.cert`: Stien til PEM-sertifikatkjedefila; `tls_cert` på toppnivå er ein alias.
- `tls.key`: Stien til PEM-privatnøkkel fila; `tls_key` på toppnivå er ein alias.
- `tls.peer_ca_cert`: Stien til CA-fila for validering av sertifikatkjeder, brukt ved tovegs TLS over QUIC mellom nodar.
- `tls.peer_cert`: Stien til sertifikatkjedefila brukt i kommunikasjon mellom nodar.
- `tls.peer_key`: Stien til privatnøkkel fila brukt i kommunikasjon mellom nodar.
- Desse tre `peer_*`-felta må anten konfigurerast samla eller utelatast samla; det er ikkje tillate å berre konfigurere nokre eller late dei vere tomme. Når det finst offentleg tilgjengelege kunngjerde endepunkt og validering er aktivert, er alle tre obligatoriske.

Konsensus- og shard-delar, `consensus`:

- `cluster_id`: Ein globalt unik, ikkje-nul klyngeidentifikator.
- `seed_li`: Liste over seed-node adressar brukt ved oppstart av klynga eller ved innmelding.
- `witness_li`: Liste over vitneadressar (`node_id@ip:port` eller `ip:port`).
- `consensus_peer_li`: Liste over konsensusmedlem (`node_id@ip:port`).
- `learner`: Om noden skal startast som ikkje-røystande lærar.
- `lease_ttl_ms`: Leigetidsverdien for hovudnoden (i ms).
- `heartbeat_ms`: Intervall for konsensushjarteslag (i ms).
- `election_timeout_ms`: Tidsavbrot for val (i ms).
- `shard_count`: Talet på shardar ved initiering.
- `init_shard_li`: Liste over shardnummer som skal administrerast eksplisitt ved oppstart.

Andre valfrie køyrretidsdeler:

- `storage`: Inneheld `data_dir` og kommaseind `peer_endpoint_li`.
- `autoid`: Optimalisering av cache for automatisk genererte ID-ar; inneheld `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: Strategi for loggføring og bevaring av bruksdata; inneheld `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektlagring: obj.nt

Definerer lokale fysiske NVMe-stiar, initial erasure-kodelagringspool og adressar til eksterne objektnodar.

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

Feltforklaring:

- `enabled`: Om objektlagringsrolla skal aktiverast; standard er `true` når fila finst.
- `nvme_li`: Liste over lokale fysiske NVMe-katalogar eller råblokkeiningar; kvart element har obligatorisk `path`, samt valfrie `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` og `ec_m` må anten fylgast saman eller utelatast saman; ved utelating arvast geometriparametrane frå den første lagringspoolen).
- `pool_li`: Liste over initiale lagringspoolar; poolnamn må ikkje vere tomme eller dupliserte; kvart element inneheld:
  - `name`: Namnet på lagringspoolen.
  - `ec`: Erasure-kodingsforhold `K+M` (`K >= 1`, direkte skriving på éin maskin er `1+0`); standardkrav er `K + M <= 32`.
  - `allow_wide_ec`: Om breie erasure-kodingsforhold med over 32 shardar er tillatne (maks `K + M <= 255`).
  - `stripe_byte` : Talet på byte per stripeeining, må vere større enn `0`, standardverdi `65536`.
  - `weight` : Vekt for skriving i køyestyringa, må vere større enn `0`, standardverdi `100`.
  - `tier` : Merkelapp for lagringsnivå, kan ikkje vere tom, standardverdi `standard`.
- `obj_peer_li` : Liste over adresser til ekstra eksterne objektlagringsnodar.

## PostgreSQL-protokoll: pg.nt

Slå på lytting etter PostgreSQL-linjeprotokoll.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Feltforklaringar:

- `enabled` : Om PostgreSQL-gatewayen skal slås på. Når fila finst, er standardverdien `true`.
- `plain_listen` : Adresse for klårtekstlytting over TCP.
- `tls_listen` : Egen TLS-lyttingsadresse; ved konfigurasjon krevst at gyldig TLS-modus er `allow` eller `require`, og at både `cert` og `key` er oppgjevne.
- `uds_dir` : Unix-socketkatalog som overskriv `node.nt`.
- `tls` : Eit separat TLS-område som arvar standardkonfigurasjonen for `tls` frå `node.nt`.
- `default_org_timeout` : Standard tidsavbrotsgrense for setningar (millisekund).

## S3-objektlagringsgateway: s3.nt

Slå på ein HTTP-gateway for objektlagring som er kompatibel med S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Feltforklaringar:

- `enabled` : Om S3-gatewayen skal slås på. Når fila finst, er standardverdien `true`.
- `listen` : S3 HTTP-lyttingsadresse (samme som `plain_listen`; ved samla konfigurasjon må adressene ikkje vere i konflikt).
- `plain_listen` : Eksplisitt adresse for klårtekstlytting.
- `virtual_host_domain_li` : Liste over domenenamn for virtuell vertmodus. Den noverande innebygde gatewayen støttar høgst eitt ikkje-tomt domenenamn.

Følgjande felt er allereie skrive inn i konfigurasjonsmodusdefinisjonen, men den noverande innebygde S3-gatewayen støttar dei enno ikkje. Dersom dei blir fylte inn med ikkje-tomme verdiar ved oppstart, blir oppstarten avvist: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (med underfelta `name`, `pool`, `ec` og `allow_wide_ec`).

## Bakgrunnskompaktering: compact.nt

Slå på ein tilstandslaus bakgrunnsrolle for LSM-merging og innsamling av isolerte filer.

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

Feltforklaringar:

- `enabled` : Om kompakteringsrolla skal slås på. Når fila finst, er standardverdien `true`.
- `work_dir` : Valfri lokal underkatalog for mellombels sortering under kompaktering (må vere oppgjeven og ikkje tom).
- `poll_ms` : Pollingintervall for oppgåver (millisekund), må vere større enn `0`, standardverdi `1000`.
- `heartbeat_ms` : Hjarteknippintervall for leigeavtalar (millisekund), må vere større enn `0`, standardverdi `2000`.
- `lease_timeout_ms` : Tidsavbrot for leigeavtalar (millisekund), må vere strengt større enn `heartbeat_ms`, standardverdi `10000`.
- `gc_grace_ms` : Trygg utsetjingstid for innsamling av utgåtte SST-filer (millisekund), må vere større enn `0`, standardverdi `60000`.
- `max_job_cnt` : Maksimalt tal på samtidige kompakteringsoppgåver per runde, må vere større enn `0`, standardverdi `4`.
- `bottommost_level` : Det nedste LSM-nivået som kompakteringa skal målrette mot, må vere større enn `0`, standardverdi `6`.

## Tjenestelaus funksjonskjøretid: worker.nt

Konfigurer ressursbegrensingar for isolerte instansar av den tjenestelause funksjonskjøretida.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Feltforklaringar:

- `enabled` : Om funksjonskjøretida skal slås på. Når fila finst, er standardverdien `true`.
- `max_workers` : Maksimalt tal på samtidige instansar per kjerne, må vere større enn `0`, standardverdi `8`.
- `mem_limit_mb` : Maksimalt minne per instans (MiB), må vere større enn `0`, standardverdi `64`.
- `timeout_ms` : Tidsavbrotsgrense for éi enkelt utføring (millisekund), må vere større enn `0`, standardverdi `30000`.

## Tidsstyrte oppgåver: cron.nt

Konfigurer parametrar for den distribuerte runden for planlegging av tidsstyrte oppgåver.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Feltforklaringar:

- `enabled` : Om den tidsstyrte planleggaren skal slås på. Når fila finst, er standardverdien `true`.
- `tick_ms` : Stig for kontrollrunden i planleggjaren (millisekund), må vere større enn `0`, standardverdi `1000`.
- `max_concurrent` : Maksimalt tal på samtidige utløyste oppgåver per instans, må vere større enn `0`, standardverdi `16`.

## Autoritativ domenenamneløysing: dns.nt

Slå på den innebygde autoritative domenenamneløysingstenesta for UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Feltforklaringar:

- `enabled` : Om domenenamneløysingstenesta skal slås på. Når fila finst, er standardverdien `true`.
- `listen_addr` : IP-adresse for lytting.
- `listen_port` : Port for lytting.
- `max_udp_payload` : Maksimal storleik på UDP-responsdata i byte.
- `rrl_per_sec` : Responsbegrensing (per sekund).
- `cache_max_byte` : Maksimalt minne for hurtigbufring (byte).
- `soa_mname` : Hovuddomeneservernamn for SOA.
- `soa_rname` : E-postdomene for SOA-administratoren.
- `soa_serial` : SOA-sekvensnummer.
- `soa_refresh` : SOA-oppfriskingsintervall (sekund).
- `soa_retry` : SOA-nyforsøksintervall (sekund).
- `soa_expire` : SOA-utløpstid (sekund).
- `soa_minimum` : Minste levetid for negativ SOA-caching (sekund).
- `root_base` : Grunnprefiks for rotdomenet.

## E-postteneste: mail.nt

Slå på HTTP-grensesnitt for innkomande mottak, utgåande sending og videresending av e-post.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Feltforklaringar:

- `enabled` : Om e-posttenesta skal slås på. Når fila finst, er standardverdien `true`.
- `hostname` : E-postvertnamnet som blir opplyst eksternt.
- `port_li` : Porter for lytting; støttar anten éin streng eller ei liste over strengar (alias `ports`), og kvar verdi må vere ein gyldig portnummer.
- `max_msg_byte` : Maksimal storleik på éin e-postmelding i byte.
- `auth_cache_ttl_ms` : Levetid for autentiseringshurtigbufring (millisekund).
- `auth_cache_max_byte` : Maksimal storleik på autentiseringshurtigbufring (byte).
- `outbound_concurrency` : Maksimalt tal på samtidige utgåande leveringar.
- `tls_cert_path` : Bane til TLS-sertifikatet for e-posttenesta.
- `tls_key_path` : Bane til den private TLS-nøkkelan for e-posttenesta.
- `tls_enabled` : Om TLS skal slås på (boolesk streng).
- `mem_budget_byte` : Maksimalt minnebudsjett (byte).
- `max_received_hops` : Maksimalt tal på `Received`-hopar.
- `strict_dmarc_temp_err`: om midlertidige DMARC-feil skal handfastast i streng modus (boolesk streng).
- `fbl_local_parts`: liste over lokale adressear for tilbakeknappingsløkke (støttar éin streng eller ei strengliste).
- `trusted_fbl_domains`: liste over støtte tilbakeknappingsløkke-domenar (støttar éin streng eller ei strengliste).
- `bucket_resource_id`: ressursidentifikator for den relaterte lagerkrua.
- `forward_http_listen`: lytteadresse for HTTP-videreforskytingstjenesten (må vere ei gyldig sokkeladresse).
- `forward_http_trust_proxy`: om HTTP-videreforskyting skal ta imot hovud frå omvendt proxy (boolesk streng).
- `public_base_url`: rot-URL for eksternt tilgjenge (må starte med `http://` eller `https://`).

## Vanlege miljøvariablar

- `ANYDB_CONF_DIR`: angir stien til konfigurasjonskatalogen; gjeld når `--conf-dir` ikkje er overlevert på kommandolinja, og les som standard frå `/etc/anydb` når ikkje sett.
- `ANYDB_POSTGRESQL_PASSWORD`: set standardpassordet for PostgreSQL-superbrukaren.
- Forvaltings-HTTP-grenseflata les ikkje lenger statiske tokenmiljøvariablar; bruk `adb1`-tokenet som er utstedt av `anydb init` eller `anydb recover-root`, og send det inn via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
