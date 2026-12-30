# Konfigureerimismärkuste viide

AnyDB kasutab [NestedText](https://nestedtext.org/) (`.nt`) kataloogipõhist konfigureerimist; kõik väljad valideeritakse käivitumisel range režiimis, kirjaviga või tundmatu väli keelab käivitamise koheselt.

Kataloogipõhise konfigureerimise lahendamisjärjekord on: käsurea `--conf-dir` > keskkonnamuutuja `ANYDB_CONF_DIR` > vaikimisi asukoht `/etc/anydb`.

Kataloogis on `node.nt` kohustuslik fail; ülejäänud `.nt` failid saab lisada vastavalt vajadusele, et aktiveerida vastav roll, või kirjutada failis selgelt `enabled: false`, et see keelata.

## Kohustuslik: node.nt

`node.nt` määratleb sõlme identiteedi, kuulamisadressid, tuumade arvu, edastusohutuse, konsensuse topoloogia ning jagatud ajajooksu parameetrid.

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

Ülemisel tasemel levinud väljad:

- `node_id`: klastris unikaalne sõlme identifikaator; `anydbd` nõuab mittenegatiivset täisarvu, `anydb-compactd` toetab ka mittetühja teksti.
- `worker_core_cnt`: töötajatuumade arv.
- `pin_cpu_li`: valikuline, komaga eraldatud CPU tuumade kinnitamisloend (nt `"1,2,3,4"`).
- `data_dir`: kohalike andmete ja metateabe salvestamiskataloog.
- `keyspace_prefix`: kõigiinjade vahel jagatud loogiline kiirpide eraldusprefiks.
- `admin_listen`: halduse ja terviseuuringute HTTP kuulamisadress, pakub liideseid `/livez`, `/healthz`, `/metrics` ning haldusliideseid; tootmiskeskkonnas soovitatakse siduda sisenvõrgu või kohaliku masina aadressiga.
- `admin_uds`: kohaliku halduse Unix pistiku asukoht (kasutatakse inicialiseerimise ja taastamise käskude korral).
- `node_key`: sõlme HMAC allkirastamise võtme faili asukoht.
- `uds_dir`: kohaliku protokoli Unix pistikuteede kataloog.
- `peer_listen`: sõlmedevahelise QUIC põhikuulamisadress.
- `peer_listen_li`: valikuline, täiendav sõlmedevaheliste kuulamisadresside loend (ei tohi olla tühi ega dubleeruv).
- `advertise_endpoint_li`: käesoleva sõlme väljale deklareeritud mitmeplaani lõpppunktide loend (iga element toetab `addr`, valikuline `net_class` väärtusega `private` või `public`, valikuline `planes` väärtusega `control` / `data` / `bulk` / `all`, valikuline `nic_group`, valikuline `weight` vaikeväärtusega `100`); `endpoint_li` on vanema versiooni sünonüüm, kaks ei tohi omavahel konfliktida.
- `peer_endpoint_li`: komaga eraldatud klastra vastaspool aadresside sõne.
- `shutdown_grace_ms`: sujuva peatamise tühjenemise ootusaken (millisekundis).
- `kv_enabled`: kui `--roles` ei ole edastatud, selgelt juhib, kas KV roll on aktiveeritud.
- `consensus_enabled`: kui `--roles` ei ole edastatud, selgelt juhib, kas konsensusroll on aktiveeritud.
- `kv_peer_li`: KV vastaspool aadresside loend sõlmedevaheliseks suunamiseks.
- `obj_peer_li`: objektide halduse vastaspool aadresside loend sõlmedevaheliseks suunamiseks.

Edastusohutuse väljad `tls` (protokollimoodulid võivad pärida ja vajadusel ümber kirjutada):

- `tls.mode`: TLS tase, väärtused `disabled`, `allow` või `require`; ülemisel tasemel `tls_mode` on sünonüüm, kaks ei tohi omavahel konfliktida.
- `tls.cert`: PEM sertifikaatide ahja faili asukoht; ülemisel tasemel `tls_cert` on sünonüüm.
- `tls.key`: PEM saladvõtme faili asukoht; ülemisel tasemel `tls_key` on sünonüüm.
- `tls.peer_ca_cert`: sertifikaadi ahja kontrollimise CA faili asukoht, kasutatakse sõlmedevaheliseks kaissuunaliseks TLS-iks QUIC kaudu.
- `tls.peer_cert`: käesoleva sõlme sõlmedevaheliseks sideks kasutatava sertifikaatide ahja faili asukoht.
- `tls.peer_key`: käesoleva sõlme sõlmedevaheliseks sideks kasutatava saladvõtme faili asukoht.
- Kõik kolm ülalnimetatud `peer_*` välja tuleb kasutada korraga või jäätta täielikult puutumatuks; osaline kirjutamine või tühja jätmine on keelatud; kui on olemas avaliku võrgu kaudu saadav deklaratsiooni lõpp-punkt ja kontroll on sisselülitatud, on kõik kolm kohustuslik.

Konsensus ja shardide alamosa `consensus`:

- `cluster_id`: globaalselt unikaalne mittenulline klasteri identifikaator.
- `seed_li`: klasteri käivitamisel või liitumisel kasutatavate seemnesõlmede aadresside loend.
- `witness_li`: tunnistajate sõlmede aadresside loend (`node_id@ip:port` või `ip:port`).
- `consensus_peer_li`: konsensusliikmete loend (`node_id@ip:port`).
- `learner`: kas käivitada häältestamata õppuri staatuses.
- `lease_ttl_ms`: peasõlme lease kehtivusaeg (millisekundis).
- `heartbeat_ms`: konsensusi südame löögi intervall (millisekundis).
- `election_timeout_ms`: valimise aegumisaeg (millisekundis).
- `shard_count`: bootstrapi käigus jagatud shardide arv.
- `init_shard_li`: käivitamisel selgelt hallatavate shardide numbrite loend.

Muud valikulised ajajooksu alamosad:

- `storage`: sisaldab `data_dir` ja komaga eraldatud `peer_endpoint_li`.
- `autoid`: automaatselt kasvava numbri puhverdamise optimeerimine, sisaldab `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: mõõtmiste salvestamine ja säilitamise strateegiad, sisaldab `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektide haldus: obj.nt

Määratleb kohalikud füüsilised NVMe asukohad, esialgsed paranduskoodi halduspaagid ning kaug objektisõlmede aadressid.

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

Väljade selgitus:

- `enabled`: kas objektide halduse roll on aktiveeritud; faili olemasolul on vaikimisi `true`.
- `nvme_li`: kohalike füüsiliste NVMe kataloogide või paljaste plokkseadmete loend, iga element sisaldab kohustuslikku `path` ning valikulisi `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` ja `ec_m` tuleb kirjutada paarina või jäätta mõlemad puutumatuks; puutumisel pärib esimese halduspaagi geomeetriaparameetrid).
- `pool_li`: esialgsete halduspaagide loend, paagi nimi ei tohi olla tühi ega dubleeruv, iga element sisaldab:
  - `name`: halduspaagi nimi.
  - `ec`: paranduskoodi suhe `K+M` (`K >= 1`, ühe masina otse kirjutamine on `1+0`); vaikimisi nõue `K + M <= 32`.
  - `allow_wide_ec`: kas lubada üle 32 shardi laia suhtega paranduskood (maksimaalselt `K + M <= 255`).
  - `stripe_byte`: ribade ühiku bajtimaht, peab olema suurem kui `0`, vaikimisi `65536`.
  - `weight`: kirjutamissuundlemise kaal, peab olema suurem kui `0`, vaikimisi `100`.
  - `tier`: salvestuskihi silt, ei tohi olla tühi, vaikimisi `standard`.
- `obj_peer_li`: täiendavate kaugobjektisalvestussõlmede aadresside loetelu.

## PostgreSQL protokoll: pg.nt

Võimaldab PostgreSQL traadiprotokulli kuulamise.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Väldide kirjeldused:

- `enabled`: kas PostgreSQL värav on kasutusel, faili olemasolul vaikimisi `true`.
- `plain_listen`: selgeteksti TCP kuulamise aadress.
- `tls_listen`: iseseisev TLS kuulamise aadress; seadistamisel nõutakse, et kehtiv TLS režiim oleks `allow` või `require` ning et oleksid olemas `cert` ja `key`.
- `uds_dir`: kirjutab üle `node.nt` Unix pistiku kausta.
- `tls`: iseseisev TLS ülekirjutuse lõik, pärandatud `node.nt` `tls` vaikeseadetest.
- `default_org_timeout`: vaiklausetöötluse aegumise ülempiir (millisekundes).

## S3 objektisalvestuse värav: s3.nt

Võimaldab S3-ga ühilduva objektisalvestuse HTTP värava.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Väldide kirjeldused:

- `enabled`: kas S3 värav on kasutusel, faili olemasolul vaikimisi `true`.
- `listen`: S3 HTTP kuulamise aadress (sünonüüm `plain_listen`-iga; samaaegsel seadistamisel ei tohi olla vastuolu).
- `plain_listen`: ekspliitne selgeteksti kuulamise aadress.
- `virtual_host_domain_li`: veebrisõlme režiimi domeeninime loetelu; praegune sisseehitatud värav toetab maksimaalselt 1 mittetühja domeeninime.

Järgmised väärid on kirjutatud konfigureerimismooduli määramisse, kuid praegune sisseehitatud S3 värav neid veel ei toeta; käivitamisel sisestatud mittetühjad väärtused lükatakse tagasi: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (alamväärid hõlmavad `name`, `pool`, `ec`, `allow_wide_ec`).

## Taustal käiv tihendamine: compact.nt

Võimaldab olekuta taustal käiva LSM liitmise ja hüljatud failide taastamise rolli.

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

Väldide kirjeldused:

- `enabled`: kas tihendamise roll on kasutusel, faili olemasolul vaikimisi `true`.
- `work_dir`: valikuline, kohalik alamtihenduse järjestamise ajutine kaust (sisestamisel ei tohi olla tühi).
- `poll_ms`: ülesannete polletamise vahemik (millisekundes), peab olema suurem kui `0`, vaikimisi `1000`.
- `heartbeat_ms`: üürilepingu südamelöögi vahemik (millisekundes), peab olema suurem kui `0`, vaikimisi `2000`.
- `lease_timeout_ms`: üürilepingu aegumisaeg (millisekundes), peab olema rangevalt suurem kui `heartbeat_ms`, vaikimisi `10000`.
- `gc_grace_ms`: aegunud SST turvalise taastamise leebimisaja (millisekundes), peab olema suurem kui `0`, vaikimisi `60000`.
- `max_job_cnt`: ühe tsükli maksimaalne samaaegselt käivituvate tihendusülesannete arv, peab olema suurem kui `0`, vaikimisi `4`.
- `bottommost_level`: tihendamise eesmärgi kõige alumine LSM kiht, peab olema suurem kui `0`, vaikimisi `6`.

## Serverless funktsioonide runtime: worker.nt

Seadistab serverless funktsioonide isoleeritud instancia ressursipiirangud.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Väldide kirjeldused:

- `enabled`: kas funktsioonide runtime on kasutusel, faili olemasolul vaikimisi `true`.
- `max_workers`: tuuma kohta maksimaalne samaaegsete instancia arv, peab olema suurem kui `0`, vaikimisi `8`.
- `mem_limit_mb`: ühe instantsi mälulimiit (MiB), peab olema suurem kui `0`, vaikimisi `64`.
- `timeout_ms`: ühekordse käivituse aegumise ülempiir (millisekundes), peab olema suurem kui `0`, vaikimisi `30000`.

## Ajastatud ülesanded: cron.nt

Seadistab jaotatud ajastatud ülesannete ajakavanduslitsi parameetreid.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Väldide kirjeldused:

- `enabled`: kas ajakavandur on kasutusel, faili olemasolul vaikimisi `true`.
- `tick_ms`: ajakavanduslitsi kontrolli sammu pikkus (millisekundes), peab olema suurem kui `0`, vaikimisi `1000`.
- `max_concurrent`: ühe instantsi maksimaalne samaaegselt käivituvate ülesannete arv, peab olema suurem kui `0`, vaikimisi `16`.

## Autoriteetne DNS-i resolutsioon: dns.nt

Võimaldab sisseehitatud UDP/TCP autoriteetse domeenide resolutsiooni teenuse.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Väldide kirjeldused:

- `enabled`: kas domeenide resolutsiooni teenus on kasutusel, faili olemasolul vaikimisi `true`.
- `listen_addr`: kuulamise IP-aadress.
- `listen_port`: kuulamise port.
- `max_udp_payload`: maksimaalne UDP vastuse koormuse bajtimaht.
- `rrl_per_sec`: vastuste kiiruse piirang (sekundis).
- `cache_max_byte`: puhvri mälulimiit (baitides).
- `soa_mname`: SOA peamise nimeserveri nimi.
- `soa_rname`: SOA administraatori e-posti domeen.
- `soa_serial`: SOA jadanumber.
- `soa_refresh`: SOA uuendamise intervall (sekundis).
- `soa_retry`: SOA uuestkatse intervall (sekundis).
- `soa_expire`: SOA aegumisaeg (sekundis).
- `soa_minimum`: SOA negatiivse puhvri minimaalne eluiga (sekundis).
- `root_base`: juurdomeeni baas-eesliide.

## E-kirjade teenus: mail.nt

Võimaldab sissetulevate kirjade vastuvõtu, väljundkirjade saatmise ja edastamise HTTP liidese.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Väldide kirjeldused:

- `enabled`: kas e-kirjade teenus on kasutusel, faili olemasolul vaikimisi `true`.
- `hostname`: väljapoole teadaantud e-kirjade teenuse masinanimi.
- `port_li`: kuulamise port; toetab üht stringi või stringide loetelu (sünonüüm `ports`), iga üksus peab olema kehtiv numbrioru.
- `max_msg_byte`: ühe kirje maksimaalne bajtimaht.
- `auth_cache_ttl_ms`: autentimise puhvri kehtivusaeg (millisekundes).
- `auth_cache_max_byte`: autentimise puhvri mälulimiit (baitides).
- `outbound_concurrency`: väljundkirjade maksimaalne samaaegsus.
- `tls_cert_path`: e-kirjade teenuse TLS-sertifikaadi asukoht.
- `tls_key_path`: e-kirjade teenuse TLS privaatvõtme asukoht.
- `tls_enabled`: kas TLS on lubatud (tüübistring).
- `mem_budget_byte`: mälueleme limiit (baitides).
- `max_received_hops`: `Received` maksimaalne hüpete arv.
- `strict_dmarc_temp_err`: kas DMARC ajutine viga käsitatakse range režiimis (booli sõne).
- `fbl_local_parts`: tagasisideahela kohalike aadresside loetelu (toetab ühte stringi või stringide loetelu).
- `trusted_fbl_domains`: usaldatud tagasisideahela domeenide loetelu (toetab ühte stringi või stringide loetelu).
- `bucket_resource_id`: seotud salveami ressursside number.
- `forward_http_listen`: HTTP edastusteenuse kuulamis-aadress (peab olema kehtiv pesa aadress).
- `forward_http_trust_proxy`: kas HTTP edastus usaldab pöördproksi päiseid (booli sõne).
- `public_base_url`: väliseks ligipääsuks mõeldud juur-URL (peab algama `http://` või `https://`).

## Sagedasti kasutatavad keskkonnamuutujad

- `ANYDB_CONF_DIR`: määratleb konfiguratsioonikausta tee; kehtib, kui käsureale ei edastata `--conf-dir`, ja kui muutujat ei ole seadistatud, loetakse vaikimisi `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: määratleb vaikea PostgreSQLi superkasutaja parooli.
- Haldus-HTTP-liides ei loe enam staatilise tokeni keskkonnamuutujat; kasuta `anydb init` või `anydb recover-root` poolt väljastatud `adb1` tokeni ja edasta see `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` päises.
