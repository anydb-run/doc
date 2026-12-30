# Referentie voor het configuratiebestand

AnyDB gebruikt een mapgebaseerde configuratie in [NestedText](https://nestedtext.org/)-formaat (`.nt`); alle velden worden bij het opstarten in strikte modus gevalideerd, en spelfouten of onbekende velden leiden direct tot weigering van de start.

De prioriteit voor het bepalen van de configuratiemap is: opdrachtregel `--conf-dir` > omgevingsvariabele `ANYDB_CONF_DIR` > standaardpad `/etc/anydb`.

In de map is `node.nt` een verplicht bestand; de overige `.nt`-bestanden kunnen naar behoefte worden toegevoegd om de bijbehorende rol in te schakelen, of u kunt in het bestand expliciet `enabled: false` opnemen om deze uit te schakelen.

## Verplicht: node.nt

`node.nt` definieert de identiteit van het knooppunt, het luisteradres, het aantal kernen, de transportbeveiliging, de consensus-topologie en gedeelde runtime-parameters.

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

Veelgebruikte velden op het hoogste niveau:

- `node_id`: unieke knooppuntidentificatie binnen de cluster; `anydbd` vereist een niet-negatief geheel getal, `anydb-compactd` ondersteunt ook niet-lege tekst.
- `worker_core_cnt`: het aantal werkcores.
- `pin_cpu_li`: optioneel, een door komma's gescheiden lijst van CPU-kernen waaraan gebonden wordt (bijv. `"1,2,3,4"`).
- `data_dir`: de lokale map waarin gegevens en metadata worden opgeslagen.
- `keyspace_prefix`: het isolatieprefix voor de logische keyspace die door de engines wordt gedeeld.
- `admin_listen`: het listenadres voor HTTP-beheer en probes, met `/livez`, `/healthz`, `/metrics` en beheerinterfaces; in een productieomgeving wordt aangeraden te binden aan een intern of lokaal adres.
- `admin_uds`: het pad van de lokale Unix-socket voor beheer (gebruikt voor initialisatie- en herstelopdrachten).
- `node_key`: het pad naar het bestand met de HMAC-ondertekeningssleutel van het knooppunt.
- `uds_dir`: de map voor lokale Unix-sockets van het protocol.
- `peer_listen`: het primaire QUIC-listenadres tussen knooppunten.
- `peer_listen_li`: optioneel, een lijst met extra listenadressen tussen knooppunten (mag niet leeg zijn en mag geen duplicaten bevatten).
- `advertise_endpoint_li`: de lijst met naar buiten aangekondigde multi-plane endpoints van dit knooppunt (elk item ondersteunt `addr`, optioneel `net_class` met `private` of `public`, optioneel `planes` met `control` / `data` / `bulk` / `all`, optioneel `nic_group`, en optioneel `weight` met standaard `100`); `endpoint_li` is een verouderde alias en beide mogen niet met elkaar conflicteren.
- `peer_endpoint_li`: een door komma's gescheiden string met adressen van cluster-tegenpartijen.
- `shutdown_grace_ms`: het wachtvenster voor het leegloopvenster bij een sierlijke afsluiting (milliseconden).
- `kv_enabled`: bepaalt expliciet of de KV-rol wordt ingeschakeld wanneer `--roles` niet is doorgegeven.
- `consensus_enabled`: bepaalt expliciet of de consensusrol wordt ingeschakeld wanneer `--roles` niet is doorgegeven.
- `kv_peer_li`: de lijst met KV-tegenpartijadressen voor routering tussen knooppunten.
- `obj_peer_li`: de lijst met tegenpartijadressen voor objectopslag voor routering tussen knooppunten.

Velden voor transportbeveiliging `tls` (kunnen door de afzonderlijke protocolmodules worden overgenomen en naar behoefte worden overschreven):

- `tls.mode`: het TLS-niveau, met de waarden `disabled`, `allow` of `require`; `tls_mode` op het hoogste niveau is een alias en beide mogen niet met elkaar conflicteren.
- `tls.cert`: het pad naar het PEM-bestand met de certificaatketen; `tls_cert` op het hoogste niveau is een alias.
- `tls.key`: het pad naar het PEM-bestand met de privésleutel; `tls_key` op het hoogste niveau is een alias.
- `tls.peer_ca_cert`: het pad naar het CA-bestand voor het verifiëren van de certificaatketen, gebruikt voor tweerichtings-TLS tussen knooppunten via QUIC.
- `tls.peer_cert`: het pad naar het certificaatketenbestand dat voor communicatie tussen knooppunten wordt gebruikt.
- `tls.peer_key`: het pad naar het privésleutelbestand dat voor communicatie tussen knooppunten wordt gebruikt.
- De bovengenoemde drie `peer_*`-velden moeten allemaal tegelijk worden geconfigureerd of allemaal tegelijk worden weggelaten; het is niet toegestaan slechts een deel van de velden in te vullen of ze leeg te laten; wanneer er naar buiten aangekondigde endpoints zijn die via het publieke netwerk bereikbaar zijn en verificatie is ingeschakeld, zijn alle drie de velden verplicht.

Het consensus- en shard-subsegment `consensus`:

- `cluster_id`: een wereldwijd unieke, niet-nul clusteridentificatie.
- `seed_li`: de lijst met seed-knooppuntadressen die wordt gebruikt bij het starten van of toetreden tot de cluster.
- `witness_li`: de lijst met witness-knooppuntadressen (`node_id@ip:port` of `ip:port`).
- `consensus_peer_li`: de lijst met consensusleden (`node_id@ip:port`).
- `learner`: of het knooppunt wordt gestart als een niet-stemmende learner.
- `lease_ttl_ms`: de geldigheidsduur van de lease van het hoofdknooppunt (milliseconden).
- `heartbeat_ms`: het interval van de consensus-heartbeat (milliseconden).
- `election_timeout_ms`: de time-out voor verkiezingen (milliseconden).
- `shard_count`: het aantal shards bij de initiële bootstrap.
- `init_shard_li`: de lijst met shardnummers die bij het opstarten expliciet worden gehost.

Overige optionele runtime-subsegmenten:

- `storage`: bevat `data_dir` en een door komma's gescheiden `peer_endpoint_li`.
- `autoid`: afstemming van de cache voor automatisch oplopende nummers, met `max_entry`, `min_step`, `max_step`, `max_step_i32` en `ttl_ms`.
- `usage`: het beleid voor het wegschrijven en bewaren van metingen, met `flush_interval_ms`, `hourly_retention_day` en `daily_retention_month`.

## Objectopslag: obj.nt

Definieert de lokale fysieke NVMe-paden, de initiële erasure-coded opslagpool en de adressen van externe objectknooppunten.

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

Toelichting op de velden:

- `enabled`: of de objectopslagrol wordt ingeschakeld; wanneer het bestand bestaat, is de standaardwaarde `true`.
- `nvme_li`: de lijst met lokale fysieke NVMe-mappen of raw block-devices; elk item bevat het verplichte `path` en de optionele velden `io_budget_cost`, `ec_k` en `ec_m` (`ec_k` en `ec_m` moeten samen worden ingevuld of tegelijk worden weggelaten; bij weglating worden de geometrische parameters van de eerste opslagpool overgenomen).
- `pool_li`: de lijst met initiële opslagpools; poolnamen mogen niet leeg zijn en niet dubbel voorkomen; elk item bevat:
  - `name`: de naam van de opslagpool.
  - `ec`: de erasure-codeverhouding `K+M` (`K >= 1`; voor direct schrijven op één machine is dit `1+0`); standaard geldt de eis `K + M <= 32`.
  - `allow_wide_ec`: of brede erasure-codeverhoudingen met meer dan 32 shards zijn toegestaan (maximaal `K + M <= 255`).
  - `stripe_byte`: aantal bytes per stripe-eenheid, moet groter zijn dan `0`, standaard `65536`.
  - `weight`: schrijfplanningsweging, moet groter zijn dan `0`, standaard `100`.
  - `tier`: label voor opslaglaag, mag niet leeg zijn, standaard `standard`.
- `obj_peer_li`: lijst met extra adressen van externe objectopslagnodes.

## PostgreSQL-protocol: pg.nt

Schakel de PostgreSQL-lijnprotocol-lyssener in.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Veldbeschrijvingen:

- `enabled`: bepaalt of de PostgreSQL-gateway is ingeschakeld; als het bestand bestaat, is de standaardwaarde `true`.
- `plain_listen`: adres voor onversleuteld TCP-lyssenen.
- `tls_listen`: apart TLS-lysseneradres; na configuratie vereist een geldige TLS-modus van `allow` of `require` met `cert` en `key` aanwezig.
- `uds_dir`: het Unix-socketpad dat `node.nt` overschrijft.
- `tls`: een onafhankelijk TLS-overschrijvingsdeel dat overneemt van de `tls`-standaardconfiguratie in `node.nt`.
- `default_org_timeout`: de standaard bovenlimiet voor statement-timeout (milliseconden).

## S3-objectopslaggateway: s3.nt

Schakelt een S3-compatibele objectopslag-HTTP-gateway in.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Veldbeschrijving:

- `enabled`: of de S3-gateway ingeschakeld is; als het bestand bestaat, is de standaardwaarde `true`.
- `listen`: het S3 HTTP-luisteradres (alias van `plain_listen`; mogen niet tegelijkertijd tegenstrijdig ingesteld zijn).
- `plain_listen`: het expliciete plaintext-luisteradres.
- `virtual_host_domain_li`: de domeinlijst voor virtuele hostmodus; de huidige ingebouwde gateway ondersteunt maximaal 1 niet-leeg domein.

De volgende velden zijn opgenomen in de configuratiemodeldefinitie, maar worden door de huidige ingebouwde S3-gateway nog niet ondersteund; het invoeren van niet-lege waarden wordt bij opstarten afgewezen: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subitems: `name`, `pool`, `ec`, `allow_wide_ec`).

## Achtergrondcompactatie: compact.nt

Schakelt de stateless achtergrondrol in voor LSM-samenvoeging en herstel van weesbestanden.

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

Veldbeschrijving:

- `enabled`: of de compactatierol ingeschakeld is; als het bestand bestaat, is de standaardwaarde
- `work_dir`: Optioneel, lokaal tijdelijk subcompaction-sorteermap (mag niet leeg zijn wanneer ingevuld).
- `poll_ms`: Pollingsinterval voor taken (milliseconden), moet groter zijn dan `0`, standaard `1000`.
- `heartbeat_ms`: Lease-heartbeatinterval (milliseconden), moet groter zijn dan `0`, standaard `2000`.
- `lease_timeout_ms`: Lease-vervaltijd (milliseconden), moet strikt groter zijn dan `heartbeat_ms`, standaard `10000`.
- `gc_grace_ms`: Grace-periode voor veilige opruiming van verlopen SST's (milliseconden), moet groter zijn dan `0`, standaard `60000`.
- `max_job_cnt`: Maximaal aantal concurrente compactietaken per cyclus, moet groter zijn dan `0`, standaard `4`.
- `bottommost_level`: Het laagste LSM-niveau als compactiedoel, moet groter zijn dan `0`, standaard `6`.

## Serverless-functievoertijd: worker.nt

Stel de resourcebeperkingen in voor geïsoleerde serverless-functie-instanties.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Veldbeschrijving:

- `enabled`: Geeft aan of de functievoertijd is ingeschakeld; als het bestand aanwezig is, is de standaard `true`.
- `max_workers`: Maximaal aantal concurrente instanties per kern, moet groter zijn dan `0`, standaard `8`.
- `mem_limit_mb`: Geheugencap per instantie (MiB), moet groter zijn dan `0`, standaard `64`.
- `timeout_ms`: Maximale timeout per uitvoering (milliseconden), moet groter zijn dan `0`, standaard `30000`.

## Geplande taken: cron.nt

Stel de parameters in voor de distributieplanningscyclus van geplande taken.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Veldbeschrijving:

- `enabled`: Geeft aan of de geplande schakelaar is ingeschakeld; als het bestand aanwezig is, is de standaard `true`.
- `tick_ms`: Stapgrootte van de schakelcycluscontrole (milliseconden), moet groter zijn dan `0`, standaard `1000`.
- `max_concurrent`: Maximaal aantal concurrent geactiveerde taken per instantie, moet groter zijn dan `0`, standaard `16`.

## Autoritatieve domeinresolutie: dns.nt

Schakel de ingebouwde UDP/TCP-autoritatieve domeinresolutedienst in.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Veldbeschrijving:

- `enabled`: Geeft aan of de domeinresolutedienst is ingeschakeld; als het bestand aanwezig is, is de standaard `true`.
- `listen_addr`: IP-adres voor luisteren.
- `listen_port`: Luisterpoort.
- `max_udp_payload`: Maximaal aantal bytes voor de UDP-responspayload.
- `rrl_per_sec`: Responssnelheidslimiet (per seconde).
- `cache_max_byte`: Maximale cachegeheugencap (bytes).
- `soa_mname`: Naam van de primaire SOA-namenserver.
- `soa_rname`: Domeinnaam van het e-mailadres van de SOA-beheerder.
- `soa_serial`: SOA-reeksnummer.
- `soa_refresh`: SOA-verversingsinterval (seconden).
- `soa_retry`: SOA-herspoorinterval (seconden).
- `soa_expire`: SOA-vervaltijd (seconden).
- `soa_minimum`: Minimale levensduur voor SOA-negatieve cache (seconden).
- `root_base`: Referentievoorvoegsel voor het rootdomein.

## E-maildienst: mail.nt

Schakel de HTTP-interfaces in voor het ontvangen van binnenkomende e-mails, het versturen van uitgaande e-mails en voor het doorsturen.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Veldbeschrijving:

- `enabled`: Geeft aan of de e-maildienst is ingeschakeld; als het bestand aanwezig is, is de standaard `true`.
- `hostname`: Extern aangekondigde e-mailhostnaam.
- `port_li`: Luisterpoort, ondersteunt een enkele string of een lijst van strings (alias `ports`), waarbij elk item een geldig poortnummer moet zijn.
- `max_msg_byte`: Maximaal aantal bytes per e-mail.
- `auth_cache_ttl_ms`: Geldigheidsduur van de authenticatiecache (milliseconden).
- `auth_cache_max_byte`: Maximale grootte van de authenticatiecache (bytes).
- `outbound_concurrency`: Maximale concurrentie voor uitgaande bezorging.
- `tls_cert_path`: Pad naar het TLS-certificaat van de e-maildienst.
- `tls_key_path`: Pad naar de TLS-privésleutel van de e-maildienst.
- `tls_enabled`: Geeft aan of TLS is ingeschakeld (booleaanse string).
- `mem_budget_byte`: Maximale geheugenbudgetgrens (bytes).
- `max_received_hops`: Maximaal aantal `Received`-hops.
- `strict_dmarc_temp_err`：bepaalt of DMARC-tijdelijke fouten in strikte modus worden afgehandeld (boolean-string).
- `fbl_local_parts`：lijst met lokale adressen voor de feedbackloop (steunt één string of een stringlijst).
- `trusted_fbl_domains`：lijst met vertrouwde domeinnamen van de feedbackloop (steunt één string of een stringlijst).
- `bucket_resource_id`：bron-ID van de gerelateerde opslagbucket.
- `forward_http_listen`：luisteradres voor de HTTP-forwardingservice (moet een geldig socketadres zijn).
- `forward_http_trust_proxy`：bepaalt of de HTTP-forwarding reverse-proxy-headers vertrouwt (boolean-string).
- `public_base_url`：openbare basis-URL voor externe toegang (moet beginnen met `http://` of `https://`).

## Veelgebruikte omgevingsvariabelen

- `ANYDB_CONF_DIR`：stelt het pad voor de configuratiemap in; van toepassing wanneer de commandline-optie `--conf-dir` niet is opgegeven; als niet ingesteld, leest standaard uit `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`：stelt het standaardwachtwoord in voor de PostgreSQL-supergebruiker.
- De beheer-HTTP-interface leest omgevingsvariabelen voor statische tokens niet meer; gebruik de `adb1`-token die is uitgegeven door `anydb init` of `anydb recover-root` en geef deze door via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
