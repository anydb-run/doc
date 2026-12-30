# Referenca konfiguracijske datoteke

AnyDB koristi [NestedText](https://nestedtext.org/) (`.nt`) direktorijsku konfiguraciju; sva polja se pri pokretanju provjeravaju u strogom načinu, a greške u pisanju ili nepoznata polja izravno odbijaju pokretanje.

Prioritet rješavanja direktorija konfiguracije je: redak naredbi `--conf-dir` > varijabla okruženja `ANYDB_CONF_DIR` > zadani put `/etc/anydb`.

Datoteka `node.nt` u direktoriju je obavezna; ostale `.nt` datoteke stavljaju se prema potrebi kako bi se omogućila odgovarajuća uloga, a u datoteci se može eksplicitno napisati `enabled: false` za onemogućavanje.

## Obavezno: node.nt

`node.nt` definira identitet čvora, adrese poslušanja, broj jezgri, sigurnost prijenosa, topologiju konsenzusa i zajedničke parametre tijekom izvršavanja.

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

Često korištena vršna polja:

- `node_id`: jedinstveni identifikator čvora unutar klastera; `anydbd` zahtijeva nenegativan cijeli broj, a `anydb-compactd` podržava i neprazan tekst.
- `worker_core_cnt`: broj radnih jezgri.
- `pin_cpu_li`: opcionalno, popis vezanja jezgri CPU odvojenih zareznikom (npr. `"1,2,3,4"`).
- `data_dir`: lokalni direktorij za upisivanje podataka i metapodataka na disk.
- `keyspace_prefix`: prefiks izolacije logičkog prostora ključeva koji dijele svi inženji.
- `admin_listen`: adresa poslušanja za HTTP upravljanje i probnike, osigurava `/livez`, `/healthz`, `/metrics` i upravljačke sučelje; u produkcijskom okruženju preporučuje se vezanje na unutarnju mrežu ili lokalni stroj.
- `admin_uds`: put lokalnog Unix soketa za upravljanje (za naredbe inicijalizacije i oporavka).
- `node_key`: put datoteke s ključem za HMAC potpis čvora.
- `uds_dir`: direktorij lokalnih Unix soketa protokola.
- `peer_listen`: glavna adresa poslušanja QUIC-a između čvorova.
- `peer_listen_li`: opcionalno, dodatni popis adresa poslušanja između čvorova (ne smije biti prazan ili dupliciran).
- `advertise_endpoint_li`: popis višeravnih krajnjih točaka koje ovaj čvor oglašava prema van (svaka stavka podržava `addr`, opcionalno `net_class` s vrijednošću `private` ili `public`, opcionalno `planes` s vrijednošću `control` / `data` / `bulk` / `all`, opcionalno `nic_group`, opcionalno `weight` zadano `100`); `endpoint_li` je sinonim za stariju verziju, a oboje ne smiju sukobljavati.
- `peer_endpoint_li`: niz adresa udaljenih krajeva klastera odvojenih zareznikom.
- `shutdown_grace_ms`: vremenski okvir pražnjenja pri urednom gašenju (milisekunde).
- `kv_enabled`: eksplicitno upravlja je li uloga KV omogućena kada se ne proslijedi `--roles`.
- `consensus_enabled`: eksplicitno upravlja je li uloga konsenzusa omogućena kada se ne proslijedi `--roles`.
- `kv_peer_li`: popis adresa udaljenih krajeva KV za usmjeravanje između čvorova.
- `obj_peer_li`: popis adresa udaljenih krajeva objektnog pohranjivanja za usmjeravanje između čvorova.

Polja sigurnosti prijenosa `tls` (mogu se naslijediti od pojedinih modula protokola i prema potrebi predefiniirati):

- `tls.mode`: razina TLS-a, vrijednosti `disabled`, `allow` ili `require`; vršni `tls_mode` je sinonim, a oboje ne smiju sukobljavati.
- `tls.cert`: put datoteke s lancem certifikata u PEM formatu; vršni `tls_cert` je sinonim.
- `tls.key`: put datoteke s tajnim ključem u PEM formatu; vršni `tls_key` je sinonim.
- `tls.peer_ca_cert`: put CA datoteke za provjeru lanca certifikata, koristi se za dvosmjerni TLS QUIC-a između čvorova.
- `tls.peer_cert`: put datoteke s lancem certifikata za komunikaciju između čvorova.
- `tls.peer_key`: put datoteke s tajnim ključem za komunikaciju između čvorova.
- Navedena tri polja `peer_*` moraju se konfigurirati istovremeno ili istovremeno izostaviti; zabranjeno je konfigurirati samo neka polja ili ostaviti ih prazna; kada postoji krajnja točka oglašavanja dostupna s javne mreže i provjera je omogućena, sva tri polja su obavezna.

Podsegment za konsenzus i sharding `consensus`:

- `cluster_id`: globalno jedinstveni neništan identifikator klastera.
- `seed_li`: popis adresa sjemenskih čvorova za pokretanje ili pridruživanje klasteru.
- `witness_li`: popis adresa svjedoka (`node_id@ip:port` ili `ip:port`).
- `consensus_peer_li`: popis članova konsenzusa (`node_id@ip:port`).
- `learner`: pokreće se li kao učenik bez prava glasa.
- `lease_ttl_ms`: trajanje zakupa glavnog čvora (milisekunde).
- `heartbeat_ms`: razmak otkucaja srca konsenzusa (milisekunde).
- `election_timeout_ms`: istek vremena za izbor (milisekunde).
- `shard_count`: broj sharded podsjakova pri bootstrap inicijalizaciji.
- `init_shard_li`: popis brojeva podsjakova koje se eksplicitno hostira pri pokretanju.

Ostali opcionalni podsegmenti tijekom izvršavanja:

- `storage`: sadrži `data_dir` i odvojen zarezom `peer_endpoint_li`.
- `autoid`: podešavanje keša samopovećavajućeg broja, sadrži `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: upisivanje mjerenja na disk i politika zadržavanja, sadrži `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektno pohranjivanje: obj.nt

Definira lokalne fizičke NVMe putanje, početni bazen korekcijskih kodova i adrese udaljenih objektnih čvorova.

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

Opis polja:

- `enabled`: je li uloga objektnog pohranjivanja omogućena; zadano je `true` ako datoteka postoji.
- `nvme_li`: popis lokalnih fizičkih NVMe direktorija ili sirovih blokovskih uređaja; svaka stavka sadrži obavezno `path` te opcionalno `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` i `ec_m` moraju se ispuniti u parovima ili istovremeno izostaviti; ako se izostave, nasljeđuju se geometrijski parametri prvog bazena).
- `pool_li`: početni popis bazena za pohranu; naziv bazena ne smije biti prazan ili dupliciran; svaka stavka sadrži:
  - `name`: naziv bazena za pohranu.
  - `ec`: omjer korekcijskog koda `K+M` (`K >= 1`, izravan zapis na jedinstveni stroj je `1+0`); zadano zahtijeva `K + M <= 32`.
  - `allow_wide_ec`: dopušta li se široki omjer korekcijskog koda s više od 32 podsjaka (najviše `K + M <= 255`).
  - `stripe_byte`: broj bajtova jedinice trake, mora biti veći od `0`, zadano `65536`.
  - `weight`: težina raspoređivanja upisa, mora biti veća od `0`, zadano `100`.
  - `tier`: oznaka sloja pohrane, ne može biti prazna, zadano `standard`.
- `obj_peer_li`: dodatni popis adresa udaljenih čvorova za pohranu objekata.

## PostgreSQL protokol: pg.nt

Omogući slušanje PostgreSQL žičanog protokola.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Opis polja:

- `enabled`: je li omogućen PostgreSQL pristupnik, ako datoteka postoji zadano je `true`.
- `plain_listen`: adresa za slušanje običnog TCP-a.
- `tls_listen`: Neovisita TLS adresa za slušanje; nakon konfiguracije zahtijeva da je valjani TLS način rada `allow` ili `require` te da su prisutni `cert` i `key`.
- `uds_dir`: Nadjačuje direktorij Unix soketa iz `node.nt`.
- `tls`: Neovisita TLS sekcija za nadjačavanje; nasljeđuje zadane postavke `tls` iz `node.nt`.
- `default_org_timeout`: Zadani gornji limit vremena isteka izraza (u milisekundama).

## Gateway za objektnu pohranu S3: s3.nt

Omogućuje S3-kompatibilan HTTP gateway za pohranu objekata.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Opis polja:

- `enabled`: Određuje je li S3 gateway aktivan; ako datoteka postoji, zadana vrijednost je `true`.
- `listen`: S3 HTTP adresa za slušanje (sinonim za `plain_listen`; ako se obje postavke koriste, ne smiju biti u sukobu).
- `plain_listen`: Eksplicitna adresa za slušanje bez šifriranja.
- `virtual_host_domain_li`: popis domena u načinu virtualnog hosta; trenutni ugrađeni pristupnik podržava najviše 1 nepraznu domenu.

Sljedeća polja zapisana su u definiciju konfiguracijske sheme, ali ih trenutni ugrađeni S3 pristupnik još ne podržava; ako se pri pokretanju navedu neprazne vrijednosti, bit će odbijene: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (podstavke sadrže `name`, `pool`, `ec`, `allow_wide_ec`).

## Pozadinsko kompaktiranje: compact.nt

Omogućuje bezstanovnu ulogu za pozadinsko LSM spajanje i prikupljanje napuštenih datoteka.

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

Opis polja:

- `enabled`: označava je li uloga kompaktiranja omogućena; ako datoteka postoji, zadana vrijednost je `true`.
- `work_dir`: neobavezno, lokalni privremeni direktorij za sortiranje potkompakcija (ako se navede, ne smije biti prazan).
- `poll_ms`: interval ispitivanja zadataka (milisekunde), mora biti veći od `0`, zadano `1000`.
- `heartbeat_ms`: interval otkucaja srca leasea (milisekunde), mora biti veći od `0`, zadano `2000`.
- `lease_timeout_ms`: vrijeme isteka leasea (milisekunde), mora biti strogo veće od `heartbeat_ms`, zadano `10000`.
- `gc_grace_ms`: razdoblje odgode za sigurno oslobađanje isteklih SST-ova (milisekunde), mora biti veće od `0`, zadano `60000`.
- `max_job_cnt`: najveći broj istodobnih zadataka kompaktiranja u jednom krugu, mora biti veći od `0`, zadano `4`.
- `bottommost_level`: najniža razina LSM-a na koju cilja kompaktiranje, mora biti veća od `0`, zadano `6`.

## Izvršno okruženje za bezserverne funkcije: worker.nt

Konfigurira zaštitne granice resursa za izolirane instance bezservernih funkcija.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Opis polja:

- `enabled`: označava je li izvršno okruženje za funkcije omogućeno; ako datoteka postoji, zadana vrijednost je `true`.
- `max_workers`: najveći broj istodobnih instanci po jezgri, mora biti veći od `0`, zadano `8`.
- `mem_limit_mb`: gornja granica memorije po instanci (MiB), mora biti veća od `0`, zadano `64`.
- `timeout_ms`: gornja granica vremenskog ograničenja za jedno izvršenje (milisekunde), mora biti veća od `0`, zadano `30000`.

## Zakazani zadaci: cron.nt

Konfigurira parametre petlje raspoređivanja distribuiranih zakazanih zadataka.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Opis polja:

- `enabled`: je li omogućen planer zakazanih zadataka, ako datoteka postoji zadano je `true`.
- `tick_ms`: korak provjere petlje raspoređivanja (milisekunde), mora biti veći od `0`, zadano `1000`.
- `max_concurrent`: najveći broj istovremeno pokrenutih zadataka po instanci, mora biti veći od `0`, zadano `16`.

## Autoritativno razrješavanje naziva domena: dns.nt

Omogućuje ugrađenu UDP/TCP uslugu autoritativnog razrješavanja naziva domena.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Opis polja:

- `enabled`: je li omogućena usluga razrješavanja naziva domena, ako datoteka postoji zadano je `true`.
- `listen_addr`: IP adresa za slušanje.
- `listen_port`: port za slušanje.
- `max_udp_payload`: najveći broj bajtova korisnog tereta UDP odgovora.
- `rrl_per_sec`: ograničenje brzine odgovora (u sekundi).
- `cache_max_byte`: gornja granica memorije predmemorije (bajtovi).
- `soa_mname`: naziv primarnog poslužitelja naziva domena SOA.
- `soa_rname`: domena administratorske e-pošte SOA.
- `soa_serial`: serijski broj SOA.
- `soa_refresh`: interval osvježavanja SOA (sekunde).
- `soa_retry`: interval ponovnog pokušaja SOA (sekunde).
- `soa_expire`: vrijeme isteka SOA (sekunde).
- `soa_minimum`: minimalno vrijeme trajanja negativne predmemorije SOA (sekunde).
- `root_base`: osnovni prefiks korijenske domene.

## Usluga e-pošte: mail.nt

Omogućuje dolazno primanje, odlazno slanje i HTTP sučelje za prosljeđivanje.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Opis polja:

- `enabled`: je li omogućena usluga e-pošte, ako datoteka postoji zadano je `true`.
- `hostname`: naziv glavnog računala e-pošte koji se objavljuje prema van.
- `port_li`: port za slušanje, podržava jedan niz ili popis nizova (alias `ports`), svaka stavka mora biti valjan broj porta.
- `max_msg_byte`: najveći broj bajtova jedne poruke e-pošte.
- `auth_cache_ttl_ms`: vrijeme valjanosti predmemorije autentifikacije (milisekunde).
- `auth_cache_max_byte`: gornja granica predmemorije autentifikacije (bajtovi).
- `outbound_concurrency`: najveći broj istovremenih odlaznih dostava.
- `tls_cert_path`: putanja TLS certifikata usluge e-pošte.
- `tls_key_path`: putanja TLS privatnog ključa usluge e-pošte.
- `tls_enabled`: je li omogućen TLS (boolean niz).
- `mem_budget_byte`: gornja granica memorijskog proračuna (bajtovi).
- `max_received_hops`: najveća gornja granica broja skokova `Received`.
- `strict_dmarc_temp_err`: DMARC privremene greške – obrađuju li se u strogom načinu rada (booleva niska).
- `fbl_local_parts`: Popis lokalnih adresa povratne petlje (podržava se pojedinačna niska ili popis niski).
- `trusted_fbl_domains`: Popis povjerenih domena povratne petlje (podržava se pojedinačna niska ili popis niski).
- `bucket_resource_id`: Broj resura pridruženog buкета.
- `forward_http_listen`: Adresa na kojoj služi HTTP usmjerivačka usluga (mora biti ispravan zapis adrese utikača).
- `forward_http_trust_proxy`: Prihvaća li HTTP usmjeravanje zaglavlja obrnutog posrednika (booleva niska).
- `public_base_url`: Javni korenski URL (mora započinjavati s `http://` ili `https://`).

## Česte okolišne varijable

- `ANYDB_CONF_DIR`: Definira putanju direktorija s postavkama; aktivno je kada nije proslijeđen argument naredbenog retka `--conf-dir`, a ako nije postavljen, zadano se čita `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Postavlja zadano lozinku superkorisnika PostgreSQLa.
- Administrativno HTTP sučelje više ne čita okolišnu varijablu s statičkim lozinkom; koristite `adb1` lozinke izdane naredbama `anydb init` ili `anydb recover-root` i proslijedite ih putem `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
