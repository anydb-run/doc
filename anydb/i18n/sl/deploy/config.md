# Referenca konfiguracijske datoteke

AnyDB uporablja [NestedText](https://nestedtext.org/) (`.nt`) konfiguracijo v obliki imenika; vsa polja se ob zagonu preverijo v strogem načinu, napačno črkovanje ali neznana polja pa neposredno povzročijo zavrnitev zagona.

Prioriteta razreševanja konfiguracijskega imenika je: ukazna vrstica `--conf-dir` > spremenljivka okolja `ANYDB_CONF_DIR` > privzeta pot `/etc/anydb`.

V imeniku je `node.nt` obvezna datoteka; preostale datoteke `.nt` po potrebi dodate, da omogočite ustrezno vlogo, lahko pa v datoteki izrecno napišete `enabled: false` in jo izklopite.

## Obvezno: node.nt

`node.nt` določa identiteto vozlišča, naslove za poslušanje, število jeder, varnost prenosa, topologijo konsenza in skupne parametre izvajanja.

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

Pogosta polja na najvišji ravni:

- `node_id`: enolični identifikator vozlišča v gruči; `anydbd` zahteva nenegativno celo število, `anydb-compactd` pa podpira tudi neprazno besedilo.
- `worker_core_cnt`: število delovnih jeder.
- `pin_cpu_li`: neobvezno, z vejico ločen seznam vezav procesorskih jeder (npr. `"1,2,3,4"`).
- `data_dir`: lokalni imenik za shranjevanje podatkov in metapodatkov.
- `keyspace_prefix`: izolacijska predpona logičnega ključnega prostora, ki jo delijo vsi pogoni.
- `admin_listen`: naslov za poslušanje HTTP administracije in preverjanj, ki nudi `/livez`, `/healthz`, `/metrics` in administrativne vmesnike; v produkcijskem okolju priporočamo vezavo na notranji ali lokalni naslov.
- `admin_uds`: lokalna pot Unixovega vtiča za administracijo (za ukaza za inicializacijo in obnovitev).
- `node_key`: pot do datoteke s ključem HMAC za podpisovanje vozlišča.
- `uds_dir`: imenik Unixovih vtičev lokalnih protokolov.
- `peer_listen`: glavni naslov za poslušanje QUIC med vozlišči.
- `peer_listen_li`: neobvezno, seznam dodatnih naslovov za poslušanje med vozlišči (ne sme biti prazen ali vsebovati dvojnikov).
- `advertise_endpoint_li`: seznam večravninskih končnih točk, ki jih to vozlišče oglašuje navzven (vsak element podpira `addr`, neobvezni `net_class` z vrednostjo `private` ali `public`, neobvezni `planes` z vrednostjo `control` / `data` / `bulk` / `all`, neobvezni `nic_group`, neobvezni `weight` s privzeto vrednostjo `100`); `endpoint_li` je alias stare različice in oba se ne smeta razhajati.
- `peer_endpoint_li`: z vejico ločen niz naslovov sopotnikov v gruči.
- `shutdown_grace_ms`: časovno okno čakanja za izpraznitev ob uglajeni zaustavitvi (milisekunde).
- `kv_enabled`: kadar `--roles` ni podan, izrecno nadzira, ali se omogoči vloga KV.
- `consensus_enabled`: kadar `--roles` ni podan, izrecno nadzira, ali se omogoči vloga konsenza.
- `kv_peer_li`: seznam naslovov sopotnikov KV za usmerjanje med vozlišči.
- `obj_peer_li`: seznam naslovov sopotnikov objektnega shranjevanja za usmerjanje med vozlišči.

Polja varnosti prenosa `tls` (protokolni moduli jih lahko podedujejo in po potrebi prepišejo):

- `tls.mode`: raven TLS z vrednostmi `disabled`, `allow` ali `require`; najvišji `tls_mode` je alias in oba se ne smeta razhajati.
- `tls.cert`: pot do datoteke z verigo potrdil PEM; najvišji `tls_cert` je alias.
- `tls.key`: pot do datoteke z zasebnim ključem PEM; najvišji `tls_key` je alias.
- `tls.peer_ca_cert`: pot do datoteke CA za preverjanje verige potrdil, ki se uporablja za obojestranski TLS QUIC med vozlišči.
- `tls.peer_cert`: pot do datoteke z verigo potrdil, ki jo to vozlišče uporablja za komunikacijo med vozlišči.
- `tls.peer_key`: pot do datoteke z zasebnim ključem, ki ga to vozlišče uporablja za komunikacijo med vozlišči.
- Zgornja tri polja `peer_*` morajo biti konfigurirana hkrati ali hkrati izpuščena; delna konfiguracija ali prazne vrednosti so prepovedane; kadar obstajajo javno dosegljive oglaševane končne točke in je preverjanje omogočeno, so vsa tri polja obvezna.

Razdelek konsenza in deljenja na delčke `consensus`:

- `cluster_id`: globalno enolični neničelni identifikator gruče.
- `seed_li`: seznam naslovov začetnih vozlišč, ki se uporabljajo ob zagonu ali pridružitvi gruči.
- `witness_li`: seznam naslovov pričevalnih vozlišč (`node_id@ip:port` ali `ip:port`).
- `consensus_peer_li`: seznam članov konsenza (`node_id@ip:port`).
- `learner`: ali se zažene kot učeče se vozlišče brez glasovalne pravice.
- `lease_ttl_ms`: veljavnost zakupa primarnega vozlišča (milisekunde).
- `heartbeat_ms`: interval utripa konsenza (milisekunde).
- `election_timeout_ms`: časovna omejitev volitev (milisekunde).
- `shard_count`: število delčkov ob začetni inicializaciji.
- `init_shard_li`: seznam številk delčkov, ki jih vozlišče ob zagonu izrecno gosti.

Drugi neobvezni podrazdelki izvajanja:

- `storage`: vsebuje `data_dir` in z vejico ločeni `peer_endpoint_li`.
- `autoid`: nastavljanje predpomnilnika samodejno naraščajočih števil, vsebuje `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: politika zapisa meritev na disk in hrambe, vsebuje `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektno shranjevanje: obj.nt

Določa lokalne fizične poti NVMe, začetni shrambeni bazen s popravnim kodiranjem in naslove oddaljenih objektnih vozlišč.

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

Opis polj:

- `enabled`: ali se omogoči vloga objektnega shranjevanja; kadar datoteka obstaja, je privzeto `true`.
- `nvme_li`: seznam lokalnih fizičnih imenikov NVMe ali surovih blokovnih naprav; vsak element vsebuje obvezni `path` ter neobvezne `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` in `ec_m` morata biti navedena v paru ali hkrati izpuščena; če sta izpuščena, se podedujejo geometrijski parametri prvega shrambenega bazena).
- `pool_li`: seznam začetnih shrambenih bazenov; ime bazena ne sme biti prazno ali podvojeno, vsak element vsebuje:
  - `name`: ime shrambenega bazena.
  - `ec`: razmerje popravnega kodiranja `K+M` (`K >= 1`, neposredno pisanje na enem stroju je `1+0`); privzeto se zahteva `K + M <= 32`.
  - `allow_wide_ec`: ali se dovoli široko razmerje popravnega kodiranja z več kot 32 delčki (največ `K + M <= 255`).
  - `stripe_byte`: Število bajtov v enoti pasu, mora biti večje od `0`, privzeto `65536`.
  - `weight`: Teža v urniku zapisovanja, mora biti večja od `0`, privzeto `100`.
  - `tier`: Oznaka plasti shranjevanja, ne sme biti prazna, privzeto `standard`.
- `obj_peer_li`: Seznam naslovov dodatnih oddaljenih vozlišč objektne shrambe.

## Protokol PostgreSQL: pg.nt

Omogoči poslušanje žičnega protokola PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Pojasnila polj:

- `enabled`: Ali je omogočen prehodni modul PostgreSQL, če datoteka obstoji, privzeto `true`.
- `plain_listen`: Naslov za poslušanje TCP v ravnem besedilu.
- `tls_listen`: Ločen naslov za poslušanje TLS; po konfiguraciji zahteva veljaven način TLS `allow` ali `require` ter prisotnost `cert` in `key`.
- `uds_dir`: Prepiše imenik Unix vtičnic iz `node.nt`.
- `tls`: Ločen prekrivni odsek TLS, deduje privzeto konfiguracijo `tls` iz `node.nt`.
- `default_org_timeout`: Privzeti zgornji časovni limit izpovedi (milisekunde).

## Prehodni modul objektne shrambe S3: s3.nt

Omogoči HTTP prehodni modul objektne shrambe, združljiv s S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Pojasnila polj:

- `enabled`: Ali je omogočen prehodni modul S3, če datoteka obstoji, privzeto `true`.
- `listen`: Naslov za poslušanje HTTP za S3 (vzajemni preimenoval z `plain_listen`, če sta oba konfigurirana, morata biti skladna).
- `plain_listen`: Eksplicitni naslov za poslušanje v ravnem besedilu.
- `virtual_host_domain_li`: Seznam domen v načinu virtualnega gostiteljstva, trenutni vgrajeni prehodni modul podpira največ 1 neprazno domeno.

Naslednja polja so zapisana v definicijo konfiguracijskega vzorca, jih pa trenutni vgrajeni S3 prehodni modul še ne podpira; ob zagonu, če so izpolnjene z nepraznimi vrednostmi, bodo zavrnjene: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (podpolji vsebujejo `name`, `pool`, `ec`, `allow_wide_ec`).

## Ozadna kompakcija: compact.nt

Omogoči vlogo brez stanja za ozadno združevanje LSM in reševanje osirotanih datotek.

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

Pojasnila polj:

- `enabled`: Ali je omogočena vloga kompakcije, če datoteka obstoji, privzeto `true`.
- `work_dir`: Neobvezno, lokalni začasni imenik za razvrščanje pri podkompakciji (če je izpolnjeno, ne sme biti prazno).
- `poll_ms`: Razmik vpraševanja za naloge (milisekunde), mora biti večje od `0`, privzeto `1000`.
- `heartbeat_ms`: Razmik utripa najema (milisekunde), mora biti večje od `0`, privzeto `2000`.
- `lease_timeout_ms`: Čas izteka najema (milisekunde), mora biti strogo večji od `heartbeat_ms`, privzeto `10000`.
- `gc_grace_ms`: Obdobje milosti za varno izpovracenje poteklih SST datotek (milisekunde), mora biti večje od `0`, privzeto `60000`.
- `max_job_cnt`: Največje število sočasnih nalog kompakcije v eni cikli, mora biti večje od `0`, privzeto `4`.
- `bottommost_level`: Najnižja raven LSM za ciljno kompakcijo, mora biti večja od `0`, privzeto `6`.

## Izvedbeno okolje za funkcije brez strežnika: worker.nt

Konfiguracija varovnih ograj virov za izolirane primere funkcij brez strežnika.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Pojasnila polj:

- `enabled`: Ali je omogočeno izvedbeno okolje za funkcije, če datoteka obstoji, privzeto `true`.
- `max_workers`: Največje število sočasnih primerov na jedro, mora biti večje od `0`, privzeto `8`.
- `mem_limit_mb`: Zgornja meja pomnilnika na primer (MiB), mora biti večja od `0`, privzeto `64`.
- `timeout_ms`: Zgornja meja časa čakanja za en sam zagon (milisekunde), mora biti večja od `0`, privzeto `30000`.

## Občasne naloge: cron.nt

Konfiguracija parametrov cikel razporejanja razdeljenih občasnih nalog.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Pojasnila polj:

- `enabled`: Ali je omogočen občasni razporejevalnik, če datoteka obstoji, privzeto `true`.
- `tick_ms`: Korak preverjanja cikel razporejanja (milisekunde), mora biti večje od `0`, privzeto `1000`.
- `max_concurrent`: Največje število sočasnih sproženih nalog na primer, mora biti večje od `0`, privzeto `16`.

## Avtoritativno razreševanje domen: dns.nt

Omogoči vgrajeno avtoritativno storitev razreševanja domen prek UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Pojasnila polj:

- `enabled`: Ali je omogočena storitev razreševanja domen, če datoteka obstoji, privzeto `true`.
- `listen_addr`: IP naslov za poslušanje.
- `listen_port`: Port za poslušanje.
- `max_udp_payload`: Največje število bajtov obsega odgovora UDP.
- `rrl_per_sec`: Omejitev hitrosti odgovorov (na sekundo).
- `cache_max_byte`: Zgornja meja pomnilnika predpomnilnika (bajti).
- `soa_mname`: Ime glavnega strežnika domen SOA.
- `soa_rname`: Domena e-pošte skrbnika SOA.
- `soa_serial`: Verižna številka SOA.
- `soa_refresh`: Razmik osveževanja SOA (sekunde).
- `soa_retry`: Razmik ponovnih poskusov SOA (sekunde).
- `soa_expire`: Čas izteka SOA (sekunde).
- `soa_minimum`: Najkrajši čas življenja negativnega predpomnilnika SOA (sekunde).
- `root_base`: Osnovna predpona korenne domene.

## E-poštna storitev: mail.nt

Omogoči prejemanje, pošiljanje in posredovanje e-pošte ter HTTP vmesnik.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Pojasnila polj:

- `enabled`: Ali je omogočena e-poštna storitev, če datoteka obstoji, privzeto `true`.
- `hostname`: Zunanje javljeno ime e-poštnega gostja.
- `port_li`: Porti za poslušanje, podpira posamezni niz ali seznam nizov (preimenovano kot `ports`), vsaka postavka mora biti veljavna številka porta.
- `max_msg_byte`: Največje število bajtov posamezne e-poštnke.
- `auth_cache_ttl_ms`: Veljavnost predpomnilnika preverjanja pristojnosti (milisekunde).
- `auth_cache_max_byte`: Zgornja meja predpomnilnika preverjanja pristojnosti (bajti).
- `outbound_concurrency`: Največje število sočasnih dostavitev odhodnih pošiljk.
- `tls_cert_path`: Pot do potrdila TLS za e-pošno storitev.
- `tls_key_path`: Pot do zasebnega ključa TLS za e-pošno storitev.
- `tls_enabled`: Ali je omogočen TLS (boolanski niz).
- `mem_budget_byte`: Zgornja meja proračuna pomnilnika (bajti).
- `max_received_hops`: Zgornja meja najvišjega števila skokov polja `Received`.
- `strict_dmarc_temp_err`: Ali so začasne napake DMARC obravnane v strožem načinu (boolovsni niz).
- `fbl_local_parts`: Seznam lokalnih naslovov zank povratnih informacij (podpira en sam niz ali seznam nizov).
- `trusted_fbl_domains`: Seznam zaupanih imen domen zank povratnih informacij (podpira en sam niz ali seznam nizov).
- `bucket_resource_id`: ID vira povezanega skladiščnega koša.
- `forward_http_listen`: Naslov poslušanja storitve za HTTP posredovanje (mora biti veljaven naslov soketa).
- `forward_http_trust_proxy`: Ali storitev za HTTP posredovanje zaupa glavam obratnjega posrednika (boolovsni niz).
- `public_base_url`: Javni korenski URL (mora se začeti z `http://` ali `https://`).

## Pogoste spremenljivke okolja

- `ANYDB_CONF_DIR`: Določi pot do imenika za konfiguracijo; velja, ko na ukazni vrstici ni podan parameter `--conf-dir`; če ni nastavljen, se privzeto bere iz `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Nastavi privzeto geslo za superuporabnika PostgreSQL.
- Upravljavski HTTP vmesnik ne bere več spremenljivke okolja s statičnim žetonom; uporabite žeton `adb1`, ki ga izda ukaz `anydb init` ali `anydb recover-root`, in ga prenesite prek `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
