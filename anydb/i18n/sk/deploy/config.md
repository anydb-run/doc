# Referencia konfiguračného súboru

AnyDB používa adresárové konfigurovanie formátom [NestedText](https://nestedtext.org/) (`.nt`); všetky polia sa pri štarte overujú v prísnom režime, prípadné pravopisné chyby alebo neznáma polia vedú k odmietnutiu štartu.

Priorita riešenia adresára konfigurácie: príkazový riadok `--conf-dir` > prostredie premennej `ANYDB_CONF_DIR` > predvolená cesta `/etc/anydb`.

Súbor `node.nt` v adresári je povinný; ostatné súbory `.nt` stačí umiestniť podľa potreby na zapnutie príslušnej roly, prípadne ju možno explicitne vypnúť v súbore hodnotou `enabled: false`.

## Povinné: node.nt

`node.nt` definuje identitu uzla, adresy naslúchania, počet jadier, bezpečnosť prenosu, konsenzusovú topológiu a zdieľané parametre behu.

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

Bežné polia vrchnej úrovne:

- `node_id`: jedinečný identifikátor uzla v zoskupení; `anydbd` vyžaduje nezáporné celé číslo, `anydb-compactd` podporuje aj neprázdny text.
- `worker_core_cnt`: počet pracovných jadier.
- `pin_cpu_li`: voliteľné, zoznam viazania jadier CPU oddelených čiarkou (napr. `"1,2,3,4"`).
- `data_dir`: adresár lokálneho zápisu dát a metadát na disk.
- `keyspace_prefix`: predfix izolácie logického kľúčového priestora, zdieľaný medzi enginmi.
- `admin_listen`: adresa HTTP naslúchania pre správu a sondu, poskytuje `/livez`, `/healthz`, `/metrics` a správkové rozhrania; v produkčnom prostredí sa odporúča viazať na vnútornú sieť alebo lokálnu adresu.
- `admin_uds`: cesta lokálneho Unix socketu pre správu (slúži na inicializačné a obnovné príkazy).
- `node_key`: cesta k súboru s kľúčom HMAC podpisu uzla.
- `uds_dir`: adresár lokálnych protokolových Unix socketov.
- `peer_listen`: hlavná adresa naslúchania medzi uzlami (QUIC).
- `peer_listen_li`: voliteľné, zoznam dodatočných adries naslúchania medzi uzlami (nesmie byť prázdny ani obsahovať duplikáty).
- `advertise_endpoint_li`: zoznam viacplošných koncových bodov vyhlásených týmto uzlom dovon (každý prvek podporuje `addr`, voliteľné `net_class` so hodnotou `private` alebo `public`, voliteľné `planes` so hodnotou `control` / `data` / `bulk` / `all`, voliteľné `nic_group`, voliteľné `weight` s predvolenou hodnotou `100`); `endpoint_li` je starší alias, obe nesmú byť v konflikte.
- `peer_endpoint_li`: reťazec adries protidielov v zoskupení oddelených čiarkou.
- `shutdown_grace_ms`: okno čakania na vyprázdnenie pri graceful ukončení (ms).
- `kv_enabled`: explicitná kontrola zapnutia KV roly, keď nie je preložený parameter `--roles`.
- `consensus_enabled`: explicitná kontrola zapnutia konsenzusovej roly, keď nie je preložený parameter `--roles`.
- `kv_peer_li`: zoznam adries KV protidielov pre medzuzlové smerovanie.
- `obj_peer_li`: zoznam adries protidielov objektového úložiska pre medzuzlové smerovanie.

Polia bezpečnosti prenosu `tls` (dedia sa jednotlivými protocolovými modulmi a možno ich podľa potreby prepísať):

- `tls.mode`: úroveň TLS, hodnoty `disabled`, `allow` alebo `require`; vrchové `tls_mode` je alias, obe nemôžu byť v konflikte.
- `tls.cert`: cesta k súboru s reťazcom certifikátov PEM; vrchové `tls_cert` je alias.
- `tls.key`: cesta k súboru s privátnym kľúčom PEM; vrchové `tls_key` je alias.
- `tls.peer_ca_cert`: cesta k CA súboru na overenie reťazca certifikátov, použitý pre obojsmerný TLS medzi uzlami cez QUIC.
- `tls.peer_cert`: cesta k súboru s reťazcom certifikátov použitému pri medzuzlovej komunikácii.
- `tls.peer_key`: cesta k súboru s privátnym kľúčom použitým pri medzuzlovej komunikácii.
- Uvedené tri polia `peer_*` je nutné nastaviť súčasne alebo súčasne vynechať; zakazované je nastaviť iba čiastku polí alebo nechať prázdne; ak existuje verejne dostupné vyhlásené koncové bod a overovanie je zapnuté, všetky tri sú povinné.

Sekcia konsenzusu a šardingovania `consensus`:

- `cluster_id`: globálne jedinečný nenulový identifikátor zoskupenia.
- `seed_li`: zoznam adries semenných uzlov používaných pri štarte alebo pripojení do zoskupenia.
- `witness_li`: zoznam adries svedeckých uzlov (`node_id@ip:port` alebo `ip:port`).
- `consensus_peer_li`: zoznam členov konsenzusu (`node_id@ip:port`).
- `learner`: či sa uzol spúšťa ako nevhlasujúci člen (learner).
- `lease_ttl_ms`: trvanie lease hlavného uzla (ms).
- `heartbeat_ms`: interval konsenzusového heartbeatu (ms).
- `election_timeout_ms`: čas vypršania volieb (ms).
- `shard_count`: počet šardov pri bootstrap initializácii.
- `init_shard_li`: zoznam čísel šardov, ktoré sú pri štarte explicitne hostované.

Iné voliteľné sekcie behu:

- `storage`: obsahuje `data_dir` a zoznam `peer_endpoint_li` oddelený čiarkou.
- `autoid`: ladenie cache auto-increment, obsahuje `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: zápis meračísk a zásady retention, obsahuje `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektové úložisko: obj.nt

Definuje cesty lokálnych fyzických NVMe zariadení, počiatočné erórkodové úložiskové pooly a adresy diaľkových objektových uzlov.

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

Popis polí:

- `enabled`: či sa zapne rola objektového úložiska, pri existencii súboru je predvolená hodnota `true`.
- `nvme_li`: zoznam lokálnych fyzických NVMe adresárov alebo holých block zariadení, každý prvek obsahuje povinné `path` a voliteľné `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` a `ec_m` sa musia vyplniť v pári alebo súčasne vynechať; pri vynechaní sa dedia geometrické parametre prvého úložiskového poolu).
- `pool_li`: zoznam počiatočných úložiskových poolov, názov poolu nesmie byť prázdny ani duplikovaný, každý prvek obsahuje:
  - `name`: názov úložiskového poolu.
  - `ec`: pomer erórkódovania `K+M` (`K >= 1`, pre priamy zápis na jedinstom uzle je `1+0`); predvolaná požiadavka je `K + M <= 32`.
  - `allow_wide_ec`: či sa povoľuje široký pomer erórkódovania s viac ako 32 šardmi (max `K + M <= 255`).
  - `stripe_byte`: Počet bajtov jednotky pásu, musí byť väčší ako `0`, predvolená hodnota `65536`.
  - `weight`: Váha harmonizácie zápisu, musí byť väčšia ako `0`, predvolená hodnota `100`.
  - `tier`: Štítek vrstvenia úložiska, nesmie byť prázdny, predvolená hodnota `standard`.
- `obj_peer_li`: Zoznam adries ďalších vzdialených uzlov objektového úložiska.

## Protokól PostgreSQL: pg.nt

Umožniť naslúchanie protokólu PostgreSQL na úrovni prenosu.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Popis polí:

- `enabled`: Ak je brána PostgreSQL povolená; ak súbor existuje, predvolená hodnota je `true`.
- `plain_listen`: Adresa naslúchania nekryptovaného TCP.
- `tls_listen`: Nezávislá adresa naslúchania TLS; po nastavení vyžaduje, aby platný režim TLS bol `allow` alebo `require` a boli prítomné `cert` a `key`.
- `uds_dir`: Prevýšenie adresára Unix socketov pre `node.nt`.
- `tls`: Nezávislá sekcia prevýšovania TLS, dedí predvolenú konfiguráciu `tls` z `node.nt`.
- `default_org_timeout`: Predvolený horný limit časového vyprchania príkazu (ms).

## Brána objektového úložiska S3: s3.nt

Umožniť HTTP bránu objektového úložiska kompatibilnú so S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Popis polí:

- `enabled`: Ak je brána S3 povolená; ak súbor existuje, predvolená hodnota je `true`.
- `listen`: Adresa naslúchania S3 HTTP (alias pre `plain_listen`; pri súčasnom nastavení nesmú byť v rozpore).
- `plain_listen`: Explicitná adresa naslúchania nekryptovaného pripojenia.
- `virtual_host_domain_li`: Zoznam domén v režime virtuálneho hostiteľa, aktuálne vestavenná brána podporuje maximálne 1 neprázdnu doménu.

Nasledujúce polia sú zapísané do definície konfigurácie schémy, no aktuálne vestavenná S3 brána ich ešte nepodporuje; ak pri spustení zadáte neprázdnu hodnotu, budú odmietnuté: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (podpolia zahŕňajú `name`, `pool`, `ec`, `allow_wide_ec`).

## Pozadové kompaktovanie: compact.nt

Povoľ bezstavovú rolu pre pozadové spájanie LSM a reklamáciu osamelých súborov.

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

Popis polí:

- `enabled`: Určuje, či je rola kompaktovania povolená; ak súbor existuje, predvolená hodnota je `true`.
- `work_dir`: Voliteľné, lokálny dočasný adresár na zoraďovanie podkompaktovania (ak sa vyplní, nesmie byť prázdny).
- `poll_ms`: Interval opytovania úloh (ms), musí byť väčšie ako `0`, predvolená hodnota je `1000`.
- `heartbeat_ms`: Interval srdcovky prenájmu (ms), musí byť väčšie ako `0`, predvolená hodnota je `2000`.
- `lease_timeout_ms`: Čas vypršania prenájmu (ms), musí byť prísne väčšie ako `heartbeat_ms`, predvolená hodnota je `10000`.
- `gc_grace_ms`: Gracia lehota pre bezpečnú reklamáciu expirovaných SST (ms), musí byť väčšie ako `0`, predvolená hodnota je `60000`.
- `max_job_cnt`: Maximálny počet súbežných úloh kompaktovania v jednom kole, musí byť väčšie ako `0`, predvolená hodnota je `4`.
- `bottommost_level`: Najnižšia cieľová úroveň LSM pre kompaktovanie, musí byť väčšia ako `0`, predvolená hodnota je `6`.

## Runtime bezserverových funkcií: worker.nt

Nastavenie obmedzení zdrojov pre izolované instance bezserverových funkcií.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Popis polí:

- `enabled`: Určuje, či je runtime funkcií povolený; ak súbor existuje, predvolená hodnota je `true`.
- `max_workers`: Maximálny počet súbežných instancií na jadro, musí byť väčšie ako `0`, predvolená hodnota je `8`.
- `mem_limit_mb`: Limit pamäte na jednu instanciu (MiB), musí byť väčšie ako `0`, predvolená hodnota je `64`.
- `timeout_ms`: horný limit časového limitu jedného vykonania (milisekundy), musí byť väčší ako `0`, predvolené `30000`.

## Plánované úlohy: cron.nt

Konfiguruje parametre cyklu plánovania distribuovaných plánovaných úloh.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Popis polí:

- `enabled`: či je povolený plánovač, ak súbor existuje, predvolene `true`.
- `tick_ms`: krok kontroly plánovacieho cyklu (milisekundy), musí byť väčší ako `0`, predvolené `1000`.
- `max_concurrent`: maximálny počet súbežne spúšťaných úloh na jednu inštanciu, musí byť väčší ako `0`, predvolené `16`.

## Autoritatívne rozlišovanie doménových mien: dns.nt

Povoľuje vstavanú službu autoritatívneho rozlišovania doménových mien UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Popis polí:

- `enabled`: či je povolená služba rozlišovania doménových mien, ak súbor existuje, predvolene `true`.
- `listen_addr`: IP adresa na počúvanie.
- `listen_port`: port na počúvanie.
- `max_udp_payload`: maximálna veľkosť užitočného zaťaženia UDP odpovede v bajtoch.
- `rrl_per_sec`: limit rýchlosti odpovedí (za sekundu).
- `cache_max_byte`: horný limit pamäte vyrovnávacej pamäte (bajty).
- `soa_mname`: názov primárneho menného servera SOA.
- `soa_rname`: doménové meno e-mailu správcu SOA.
- `soa_serial`: sériové číslo SOA.
- `soa_refresh`: interval obnovy SOA (sekundy).
- `soa_retry`: interval opakovania SOA (sekundy).
- `soa_expire`: čas expirácie SOA (sekundy).
- `soa_minimum`: minimálna doba životnosti negatívnej vyrovnávacej pamäte SOA (sekundy).
- `root_base`: základný prefix koreňovej domény.

## Poštová služba: mail.nt

Povoľuje príjem prichádzajúcej pošty, odosielanie odchádzajúcej pošty a HTTP rozhranie na preposielanie.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Popis polí:

- `enabled`: či je povolená poštová služba, ak súbor existuje, predvolene `true`.
- `hostname`: názov poštového hostiteľa oznamovaný navonok.
- `port_li`: port na počúvanie, podporuje jeden reťazec alebo zoznam reťazcov (alias `ports`), každá položka musí byť platné číslo portu.
- `max_msg_byte`: maximálna veľkosť jedného e-mailu v bajtoch.
- `auth_cache_ttl_ms`: doba platnosti vyrovnávacej pamäte autentifikácie (milisekundy).
- `auth_cache_max_byte`: horný limit vyrovnávacej pamäte autentifikácie (bajty).
- `outbound_concurrency`: maximálny počet súbežných odchádzajúcich doručení.
- `tls_cert_path`: cesta k certifikátu TLS poštovej služby.
- `tls_key_path`: cesta k súkromnému kľúču TLS poštovej služby.
- `tls_enabled`: či je povolené TLS (booleovský reťazec).
- `mem_budget_byte`: horný limit pamäťového rozpočtu (bajty).
- `max_received_hops`: horný limit maximálneho počtu skokov `Received`.
- `strict_dmarc_temp_err`: či sa dočasné chyby DMARC spracujú v prísnom režime (booleanový reťazec).
- `fbl_local_parts`: zoznam lokálnych adries slučky spätnej väzby (podporuje jednotlivý reťazec alebo zoznam reťazcov).
- `trusted_fbl_domains`: zoznam dôveryhodných domén slučky spätnej väzby (podporuje jednotlivý reťazec alebo zoznam reťazcov).
- `bucket_resource_id`: identifikačné číslo zdroja asociovaného s ukladacím kôšom.
- `forward_http_listen`: naslúchacia adresa služby pre smerovanie HTTP (musí byť platná adresa socketu).
- `forward_http_trust_proxy`: či služba pre smerovanie HTTP dôveruje hlavičkám reverzného proxy (booleanový reťazec).
- `public_base_url`: koreňové URL pre externý prístup (musí začínať na `http://` alebo `https://`).

## Bežné premenné prostredia

- `ANYDB_CONF_DIR`: určuje cestu k konfiguračnému adresáru; platí, ak nie je uvedený príkazový parameter `--conf-dir`; ak nie je nastavený, predvolene číta z `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: nastaví heslo predvoleného superužívateľa PostgreSQL.
- Administratívne HTTP rozhranie už nečíta premennú prostredia so statickým tokenom; použite token `adb1` vydaný príkazom `anydb init` alebo `anydb recover-root` a odovzdajte ho cez hlavičku `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
