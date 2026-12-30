# Referanse for konfigurasjonsfil

AnyDB bruker katalogbasert konfigurasjon i [NestedText](https://nestedtext.org/)-format (`.nt`). Alle felt valideres strengt ved oppstart, og skrivefeil eller ukjente felt gjør at oppstarten avvises umiddelbart.

Prioritetsrekkefølgen ved parsing av konfigurasjonskataloger er: kommandolinjealternativet `--conf-dir` > miljøvariabelen `ANYDB_CONF_DIR` > standardstien `/etc/anydb`.

`node.nt` er en obligatorisk fil i katalogen. Øvrige `.nt`-filer kan legges til etter behov for å aktivere tilsvarende roller. Du kan også deaktivere en rolle ved uttrykkelig å skrive `enabled: false` i filen.

## Obligatorisk: node.nt

`node.nt` definerer nodens identitet, lytteadresse, antall kjerner, sikker overføring, konsensustopologi og delte kjøreparametere.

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

Vanlige felt på toppnivå:

- `node_id`: En unik identifikator for noden i klyngen. `anydbd` krever et ikke-negativt heltall, mens `anydb-compactd` også støtter ikke-tom tekst.
- `worker_core_cnt`: Antall arbeidskjerner.
- `pin_cpu_li`: Valgfri liste over CPU-kjerner som noden bindes til, skilt med komma (for eksempel `"1,2,3,4"`).
- `data_dir`: Katalogen der lokale data og metadata lagres på disk.
- `keyspace_prefix`: Et isolerende prefiks for det logiske nøkkelrommet som deles av alle motorer.
- `admin_listen`: Adressen der HTTP-administrasjon og sonderinger lyttes etter. Dette tilbyr `/livez`, `/healthz`, `/metrics` og administrasjonsgrensesnitt. I produksjonsmiljø anbefales det å binde til en internadresse eller localhost.
- `admin_uds`: Stien til den lokale Unix-socketen for administrasjon (brukes til initialiserings- og gjenopprettingskommandoer).
- `node_key`: Stien til filen med HMAC-signeringsnøkkelen for noden.
- `uds_dir`: Katalogen for lokale Unix-sockets for protokoller.
- `peer_listen`: Hovedadressen der noder lytter etter QUIC-kommunikasjon mellom seg.
- `peer_listen_li`: Valgfri liste over ytterligere adresser for kommunikasjon mellom noder (kan ikke være tom eller inneholde dupliserte oppføringer).
- `advertise_endpoint_li`: Listen over eksternt kunngjorte endepunkter for denne noden. Hver oppføring kan ha `addr`, valgfritt `net_class` med verdiene `private` eller `public`, valgfritt `planes` med verdiene `control` / `data` / `bulk` / `all`, valgfritt `nic_group` og valgfritt `weight` med standardverdien `100`. `endpoint_li` er en eldre alias, og de to kan ikke være i konflikt.
- `peer_endpoint_li`: En kommaseparert liste med adressestrenger for motparter i klyngen.
- `shutdown_grace_ms`: Tidsvinduet for å vente på at ressurser tømmes ved jevn nedstenging (millisekunder).
- `kv_enabled`: Kontrollere eksplisitt om KV-rollen skal aktiveres dersom `--roles` ikke er oppgitt.
- `consensus_enabled`: Kontrollere eksplisitt om konsensusrollen skal aktiveres dersom `--roles` ikke er oppgitt.
- `kv_peer_li`: Listen med KV-motpartsadresser som brukes til ruting mellom noder.
- `obj_peer_li`: Listen med motpartsadresser for objektlagring som brukes til ruting mellom noder.

Felt for sikker overføring, `tls` (kan arves av enkelte protokollmoduler og overskrives ved behov):

- `tls.mode`: TLS-nivået, med verdiene `disabled`, `allow` eller `require`. `tls_mode` på toppnivå er en alias, og de to kan ikke være i konflikt.
- `tls.cert`: Stien til PEM-filen med sertifikatkjeden. `tls_cert` på toppnivå er en alias.
- `tls.key`: Stien til PEM-filen med privatnøkkelen. `tls_key` på toppnivå er en alias.
- `tls.peer_ca_cert`: Stien til CA-filen som brukes til å validere sertifikatkjeden for toveis TLS mellom noder over QUIC.
- `tls.peer_cert`: Stien til PEM-filen med sertifikatkjeden som brukes for kommunikasjon mellom noder.
- `tls.peer_key`: Stien til PEM-filen med privatnøkkelen som brukes for kommunikasjon mellom noder.
- Disse tre `peer_*`-feltene må enten konfigureres samlet eller utelates samlet. Det er ikke tillatt å konfigurere bare noen av dem eller la dem stå tomme. Hvis noden har eksternt tilgjengelige kunngjorte endepunkter og validering er aktivert, må alle tre være oppgitt.

Konsensus- og shard-delen `consensus`:

- `cluster_id`: En globalt unik klyngeidentifikator som ikke er null.
- `seed_li`: Listen med adresser til seed-noder som brukes ved oppstart eller innmelding i klyngen.
- `witness_li`: Listen med adresser til vitnenoder (`node_id@ip:port` eller `ip:port`).
- `consensus_peer_li`: Listen med konsensusmedlemmer (`node_id@ip:port`).
- `learner`: Angir om noden skal starte som en ikke-stemmende learner.
- `lease_ttl_ms`: Tidslevetiden for leietiden til primærnoden (millisekunder).
- `heartbeat_ms`: Tidsintervallet mellom konsensushjerteslag (millisekunder).
- `election_timeout_ms`: Tidsavbruddet for valg (millisekunder).
- `shard_count`: Antallet sharder ved initialisering.
- `init_shard_li`: Listen med shard-numre som eksplisitt skal administreres ved oppstart.

Andre valgfrie kjøreunderdeler:

- `storage`: Inneholder `data_dir` og en kommaseparert liste over `peer_endpoint_li`.
- `autoid`: Finjustering av hurtigbufferen for selvøkende tall, inkludert `max_entry`, `min_step`, `max_step`, `max_step_i32` og `ttl_ms`.
- `usage`: Policyer for lagring og beholdning av måledata, inkludert `flush_interval_ms`, `hourly_retention_day` og `daily_retention_month`.

## Objektlagring: obj.nt

Definerer lokal fysisk NVMe-sti, en initialiseringspool for erasure coding og adresser til eksterne objektnoder.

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

Feltbeskrivelser:

- `enabled`: Angir om objektlagringsrollen skal aktiveres. Hvis filen finnes, er standardverdien `true`.
- `nvme_li`: Liste over lokale fysiske NVMe-kataloger eller råblokkenheter. Hver oppføring må inneholde `path` og kan ha valgfrie `io_budget_cost`, `ec_k` og `ec_m` (`ec_k` og `ec_m` må enten fylles ut som par eller utelates begge; dersom de utelates, arves geometriparametrene fra den første lagringspoolen).
- `pool_li`: Liste over initialiseringspooler. Poolnavnene kan ikke være tomme eller dupliserte. Hver oppføring inneholder:
  - `name`: Navnet på lagringspoolen.
  - `ec`: Erasure coding-forholdet `K+M` (`K >= 1`; for direkte skriving på én maskin brukes `1+0`). Standardkravet er `K + M <= 32`.
  - `allow_wide_ec`: Angir om brede erasure coding-forhold med mer enn 32 sharder er tillatt (maksimalt `K + M <= 255`).
  - `stripe_byte`: Antall byte i stripeenhet, må være større enn `0`, standard `65536`.
  - Skrivingsplanleggingsvekt, må være større enn `0`, standard `100`.
  - Lagdelingsmerke for lagring, kan ikke være tom, standard `standard`.
- `obj_peer_li`: Liste over adresser til ytterligere fjerne objektlagring-noder.

## PostgreSQL-protokoll: pg.nt

Aktiverer PostgreSQL-linearprotokolllytting.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Feltbeskrivelser:

- Om PostgreSQL-gatewayen skal aktiveres, standard er `true` når filen finnes.
- `plain_listen`: Lytteadresse for klartekst-TCP.
- `tls_listen`: Uavhengig TLS-lytteadresse; når konfigurert, kreves at den aktive TLS-modusen er `allow` eller `require` samt at `cert` og `key` er angitt.
- `uds_dir`: UNIX-socketkatalog som overskriver `node.nt`.
- Uavhengig TLS-
- `default_org_timeout`: Standard øvre gren for setningstid (millisekunder).

## S3-objektlagringsgateway: s3.nt

Aktiver en HTTP-gateway for objektlagring som er kompatibel med S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Feltbeskrivelse:

- Angir om S3-gatewayen skal aktiveres. Når filen finnes, er standardverdien `true`.
- S3 HTTP-lytteadresse (alias for `plain_listen`; ved samtidig konfigurasjon må adressene ikke være i konflikt).
- `plain_listen`: Eksplisitt lytteadresse for klartekst.
- `virtual_host_domain_li`: Domeneliste for virtuell vertsmode. Den innebygde gatewayen støtter for øyeblikket opptil 1 ikke-tomt domenenavn.

Følgende felt er skrevet inn i konfigurasjonsmodusens definisjon, men den innebygde S3-gatewayen støtter dem ennå ikke. Hvis de fylles inn med en ikke-tom verdi ved oppstart, vil oppstarten bli avvist: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (underfeltene inkluderer `name`, `pool`, `ec` og `allow_wide_ec`).

## Bakgrunnskompaktering: compact.nt

Aktiver en tilstandsfri bakgrunnsrolle for LSM-merging og gjenvinning av isolerte filer.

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

Feltbeskrivelse:

- Angir om kompakteringsrollen skal aktiveres. Når filen finnes, er standardverdien `true`.
- `work_dir`: Valgfritt, lokalt midlertidig katalog for delkompakt sortering (må ikke være tom når den fylles ut).
- `poll_ms`: Intervall for oppgavepolling (millisekunder), må være større enn `0`, standard `1000`.
- `heartbeat_ms`: Intervall for utleiing-hjerterytme (millisekunder), må være større enn `0`, standard `2000`.
- `lease_timeout_ms`: Utleiing-utløpstid (millisekunder), må være strengt større enn `heartbeat_ms`, standard `10000`.
- `gc_grace_ms`: Graceperiode for sikker opprydding av utløpte SST (millisekunder), må være større enn `0`, standard `60000`.
- `max_job_cnt`: Maksimalt antall samtidige komprimeringsoppgaver per runde, må være større enn `0`, standard `4`.
- `bottommost_level`: Underste LSM-nivå som komprimeringsmål, må være større enn `0`, standard `6`.

## Serverløs funksjonskjøretid: worker.nt

Konfigurer ressursbegrensninger for isolerte instanser av serverløse funksjoner.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Feltbeskrivelse:

- Angir om funksjonskjøretiden skal aktiveres. Når filen finnes, er standardverdien `true`.
- `max_workers`: Maksimalt antall samtidige instanser per kjerne, må være større enn `0`, standard `8`.
- `mem_limit_mb`: Minnegren per instans (MiB), må være større enn `0`, standard `64`.
- `timeout_ms`: Øvre gren for tidsutløp per eksekvering (millisekunder), må være større enn `0`, standard `30000`.

## Tidsstyrte oppgaver: cron.nt

Konfigurer parametere for den distribuerte syklusen for planlegging av tidsstyrte oppgaver.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Feltbeskrivelse:

- Angir om den tidsstyrte planleggeren skal aktiveres. Når filen finnes, er standardverdien `true`.
- `tick_ms`: Sjekksteg i skjeduleringsløkken (millisekunder), må være større enn `0`, standard `1000`.
- `max_concurrent`: Maksimalt antall samtidige utløste oppgaver per instans, må være større enn `0`, standard `16`.

## Autoritativ domenenavnsløsning: dns.nt

Aktiver den innebygde autoritative domenenavnsløsingstjenesten for UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Feltbeskrivelse:

- Angir om domenenavnsløsningstjenesten skal aktiveres. Når filen finnes, er standardverdien `true`.
- `listen_addr`: Lytte-IP-adresse.
- `listen_port`: Lytteport.
- `max_udp_payload`: Maksimalt antall byte i UDP-svarlast.
- `rrl_per_sec`: Svarhastighetsbegrensning (pr. sekund).
- `cache_max_byte`: Minnegren for hurtiglager (byte).
- `soa_mname`: Navn på primær domeneserver for SOA.
- `soa_rname`: E-postdomene for administrator for SOA.
- `soa_serial`: SOA-serienummer.
- `soa_refresh`: SOA-oppdateringsintervall (sekunder).
- `soa_retry`: SOA-gjenforsøksintervall (sekunder).
- `soa_expire`: SOA-utløpstid (sekunder).
- `soa_minimum`: Minste levetid for SOA-negativt hurtiglager (sekunder).
- `root_base`: Referanseprefiks for rotomene.

## E-postservice: mail.nt

Aktiverer innmottak av post, utsending og videresending via HTTP-gransegrensesnitt.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Feltbeskrivelse:

- `enabled`: Om e-postservicen er aktivert, standard er `true` når filen finnes.
- `hostname`: E-postvertsnavn som annonseres utad.
- `port_li`: Lytteport(er). Støtter enklestreng eller strengliste (alias `ports`). Hvert element må være et gyldig portnummer.
- `max_msg_byte`: Maksimalt antall byte per e-post.
- `auth_cache_ttl_ms`: Gyldig levetid for godkjenningshurtiglager (millisekunder).
- `auth_cache_max_byte`: Grense for godkjenningshurtiglager (byte).
- `outbound_concurrency`: Maksimal samtidighet for utsending av post.
- `tls_cert_path`: Sti til TLS-sertifikat for e-postservice.
- `tls_key_path`: TLS-privatnøkkelsti for e-posttjenesten.
- `tls_enabled`: Om TLS er aktivert (boolesk streng).
- `mem_budget_byte`: Øvre grense for minnebudsjett (byte).
- `max_received_hops`: Maksantall `Received`-hopp.
- `strict_dmarc_temp_err`：Hvorvidt midlertidige DMARC-feil skal behandles i streng modus (booleanstreng).
- `fbl_local_parts`：Liste over lokale FBL-adresser (støtter enkeltstreng eller strengliste).
- `trusted_fbl_domains`：Liste over tillitsfulle FBL-domener (støtter enkeltstreng eller strengliste).
- `bucket_resource_id`：Ressurs-ID for den tilknyttede lagringsbåsen.
- `forward_http_listen`：Lytteadresse for HTTP-videresendingstjenesten (må være en gyldig sokkeladresse).
- `forward_http_trust_proxy`：Hvorvidt HTTP-videresending skal stole på reverse proxy-headers (booleanstreng).
- `public_base_url`：Offentlig rot-URL (må begynne med `http://` eller `https://`).

## Vanlige miljøvariabler

- `ANYDB_CONF_DIR`：Angir stien til konfigurasjonskatalogen; gjelder når `--conf-dir` ikke er gitt på kommandolinjen. Leses fra `/etc/anydb` som standard hvis ikke satt.
- `ANYDB_POSTGRESQL_PASSWORD`：Setter standardpassord for superbrukeren i PostgreSQL.
- Administrasjons-HTTP-grensesnittet leser ikke lenger statiske token-miljøvariabler; bruk i stedet et `adb1`-token generert av `anydb init` eller `anydb recover-root`, sendt via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
