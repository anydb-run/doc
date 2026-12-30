# Skýringar um stilliefi

AnyDB notar [NestedText](https://nestedtext.org/) (`.nt`) efnisskaflauppsetningarstillingar; öll svið verða prófuð í strangt still við ræsingu og stafsetningarvillur eða óþekkt svið leiða beint til að ræsingin sé hönfuð.

Forgangsröð við greiningu á stilliefnisskafi er: skipanalína `--conf-dir` > umhverfisbreytla `ANYDB_CONF_DIR` > sjálfgefin slóð `/etc/anydb`.

Í efnisskafinu er `node.nt` skilyrð; aðrar `.nt` skrár má setja inn eftir þörf til að virkja viðeigandi hlutverk, eða skrifa `enabled: false` í skránni til að slökva að.

## Skilyrð: node.nt

`node.nt` skilgreinir hnútauðkenni, hlustunarnetfang, kjarna fjöldi, sendiöryggi, samningstópológí og deildar keyrslubreytur.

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

Algeng efstu svið:

- `node_id`: einögn hnútauðkenni innan einingar; `anydbd` krefst óneiklegs heiltölu en `anydb-compactd` styður líka ótóm texta.
- `worker_core_cnt`: fjöldi vinnukjarna.
- `pin_cpu_li`: valkvætt, kommuskilin listi yfir CPU kjarnafestingar (t.d. `"1,2,3,4"`).
- `data_dir`: efnisskafla fyrir vistun gagna og yfurgagna á disk.
- `keyspace_prefix`: forvitalegt lykilrými-forskeyti sem deilt er milli allra hreyfa.
- `admin_listen`: HTTP stjórnunar- og skynjara hlustunarnetfang, veitir `/livez`, `/healthz`, `/metrics` og stjórnunarviðmót; mælt er með því að binda við innra net eða staðbundinn netfang í framkvæmdum.
- `admin_uds`: staðbundin stjórnunar Unix-safnir slóð (notuð fyrir upphafsstillings- og endurheimtarskipunir).
- `node_key`: slóð að hnúta HMAC undirritunarlykli skrá.
- `uds_dir`: staðbundin prótókoll Unix-safnir efnisskafla.
- `peer_listen`: aðalhlustunarnetfang fyrir QUIC samskipti á milli hnuta.
- `peer_listen_li`: valkvætt, auka hlustunarnetfangi fyrir hnuta-þvertak samskipti (má ekki vera tómt eða endurtekist).
- `advertise_endpoint_li`: listi yfir fleiri planu endapunkta sem þessi hnútur tilkynnar út (hvert lið styður `addr`, valkvæða `net_class` gildið `private` eða `public`, valkvæða `planes` gildið `control` / `data` / `bulk` / `all`, valkvæða `nic_group` og valkvæða `weight` sjálfgefð `100`); `endpoint_li` er eldri gagna, bæði má ekki mótstæða.
- `peer_endpoint_li`: kommuskilinn strengur yfir efnings-mótvandur netföng.
- `shutdown_grace_ms`: vandað niðurskeyting leppa bíðigluggi (kílómetrar).
- `kv_enabled`: stýrir ljóst hvort KV hlutverk sé virkt þegar `--roles` er ekki borið fram.
- `consensus_enabled`: stýrir ljóst hvort samningshlutverk sé virkt þegar `--roles` er ekki borið fram.
- `kv_peer_li`: listi yfir KV mótvandur netföng notuð fyrir yfir-hnuta leiðslu.
- `obj_peer_li`: listi yfir hlutageymslu mótvandur netföng notuð fyrir yfir-hnuta leiðslu.

Sendiöryggs svið `tls` (má arfa af hverjum prótókollhluta og yfirrita eftir þörf):

- `tls.mode`: TLS stig, gildi `disabled`, `allow` eða `require`; efsta `tls_mode` er gagna, bæði má ekki mótstæða.
- `tls.cert`: PEM vottorðakeðja skráslóð; efsta `tls_cert` er gagna.
- `tls.key`: PEM frikjá skráslóð; efsta `tls_key` er gagna.
- `tls.peer_ca_cert`: CA skráslóð til staðfestingar vottorðakeðju, notuð fyrir hnuta-QUIC tvöfaldt TLS.
- `tls.peer_cert`: vottorðakeðja skráslóð notuð fyrir samskipti á milli þessa hnúts.
- `tls.peer_key`: frikjá skráslóð notuð fyrir samskipti á milli þessa hnúts.
- Ofangreind þrjú `peer_*` svið verða að vera stillt samtímis eða allavelt sleppt; þáttmál er bannað að stilla aðeins hluta eða skilja tómið. Þegar alnetað nálganlegt tilkynnt endapunktur er til staðar og staðfesting er virk, eru þrjú svið skilyrð.

Samninga- og skurðhluta undirsvið `consensus`:

- `cluster_id`: heildar-einögn núllfráhnútu efningsauðkenni.
- `seed_li`: listi yfir fræhnúta netföng notuð við efningsræsingu eða innskráningu.
- `witness_li`: listi yfir vitningarhnúta netföng (`node_id@ip:port` eða `ip:port`).
- `consensus_peer_li`: samningarliðalisti (`node_id@ip:port`).
- `learner`: hvort keyra sem óatkvæðandi námsnema.
- `lease_ttl_ms`: gildistími aðalnúts leigu (kílómetrar).
- `heartbeat_ms`: samninga hjartsláttur bili (kílómetrar).
- `election_timeout_ms`: kosningartímabönd (kílómetrar).
- `shard_count`: fjöldi skurðhluta við upphafsstillingu.
- `init_shard_li`: ljós listi yfir skurðhlutanúmer sem starfa við ræsingu.

Annað valkvætt keyrsluundirsvið:

- `storage`: inniheldur `data_dir` og kommuskilin `peer_endpoint_li`.
- `autoid`: sjálfvirk aukningarnúmer geymslustilling, inniheldur `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: mæling vistun og varðveiting stefna, inniheldur `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Hlutageymsla: obj.nt

Skilgreinir staðbundnar efnahagslegar NVMe slóðir, upphaflegar leiðréttingarkóða geymslupöll og fjarlægðarhluta hnúta netföng.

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

Sviðskýringar:

- `enabled`: hvort hlutageymslu hlutverk sé virkt; sjálfgefið `true` þegar skrá er til staðar.
- `nvme_li`: listi yfir staðbundnar efnahagslegar NVMe efniskaflar eða hreint bitablok tæki, hvert lið inniheldur skilyrð `path` og valkvæða `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` og `ec_m` verða að vera í pörum eða báðar sleppa; þegar sleppt er er arfað frá hnitfræðilegum tölum fyrsta geymslupols).
- `pool_li`: upphaflegur geymslupölalisti, pölnafn má ekki vera tómt eða endurtekist, hvert lið inniheldur:
  - `name`: geymslupölnafn.
  - `ec`: leiðréttingarkóða hlutfall `K+M` (`K >= 1`, beinskref eins vélar er `1+0`); sjálfgefið krefur `K + M <= 32`.
  - `allow_wide_ec`: hvort leyfi breitt leiðréttingarkóða hlutfall yfir 32 skurðhluta (hámark `K + M <= 255`).
  - `stripe_byte`: Fjöldi bytes í strengsegni, verður að vera meira en `0`, sjálfgefið `65536`.
  - `weight`: Þyngd skráningarstefnu, verður að vera meira en `0`, sjálfgefið `100`.
  - `tier`: Skilmerkt geymslulos, má ekki vera auð, sjálfgefið `standard`.
- `obj_peer_li`: Listi yfir auka staðsetningar fjarlægðarráðanóða.

## PostgreSQL samningur: pg.nt

Kveikja á línustefningshlusta fyrir PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Skilgreining á svæðum:

- `enabled`: Hvort PostgreSQL gátt sé virk, sjálfgefið `true` þegar skrá finnst.
- `plain_listen`: Opinn TCP hlustaheimilisfang.
- `tls_listen`: Sjálfstæður TLS hlustaheimilisfang; eftir stillingu verður gildur TLS hamur að vera `allow` eða `require` ásamt `cert` og `key`.
- `uds_dir`: Unix samsæmdamappa sem yfirskrifar í `node.nt`.
- `tls`: Sjálfstæður TLS yfirskriftalitur, erfðir sjálfgefið `tls` stillingar úr `node.nt`.
- `default_org_timeout`: Sjálfgefin hámarkslímtími fyrir setning (ms).

## S3 hlutageymslugátt: s3.nt

Kveikja á S3 samhæfðri hlutageymslu HTTP gátt.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Skilgreining á svæðum:

- `enabled`: Hvort S3 gátt sé virk, sjálfgefið `true` þegar skrá finnst.
- `listen`: S3 HTTP hlustaheimilisfang (heiður `plain_listen`, má ekki hafa mótsagnir ef bæði eru stillt).
- `plain_listen`: Útskýrt opinn hlustaheimilisfang.
- `virtual_host_domain_li`: Listi yfir nethöfn í sýndarvinnslustíga ham; innbyggð gáttin styður nú eina auðlausa nethöfn.

Eftirfarandi svæði eru skiluð í stillingarmyndskilgreining, en innbyggð S3 gátt styður þau ekki enn; ef ekki-tómum gildum er skilað við ræsingu verða þau hafin á frávisti: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (undirmunir innihalda `name`, `pool`, `ec`, `allow_wide_ec`).

## Bakgrunns samanþjöppun: compact.nt

Kveikja á skilyfjalausri bakgrunns-LSM sameiningu og endurhæfingu einangraðra skráa hlutverk.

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

Skilgreining á svæðum:

- `enabled`: Hvort samanþjöppunarhlutverki sé virkt, sjálfgefið `true` þegar skrá finnst.
- `work_dir`: Valfrjálst, staðbundinn undirmappa fyrir tímabundna samanþjöppunarsortun (má ekki vera auð þegar fyllt út).
- `poll_ms`: Spurnarbil verkefna (ms), verður að vera meira en `0`, sjálfgefið `1000`.
- `heartbeat_ms`: Hjartaslagsbil leigu (ms), verður að vera meira en `0`, sjálfgefið `2000`.
- `lease_timeout_ms`: Leigulímtími (ms), verður að vera strangt meira en `heartbeat_ms`, sjálfgefið `10000`.
- `gc_grace_ms`: Óttaleysi fyrir örugga endurhæfingu útrunninna SST (ms), verður að vera meira en `0`, sjálfgefið `60000`.
- `max_job_cnt`: Hámarkstala samtíma samanþjöppunarverkefna í hring, verður að vera meira en `0`, sjálfgefið `4`.
- `bottommost_level`: Neðsta LSM-stig sem samanþjöppun miðar að, verður að vera meira en `0`, sjálfgefið `6`.

## Fallkeyrslustígur án vinnslustöðva: worker.nt

Stilla auðlindamörk fyrir einangruð fall án vinnslustöðva gerðir.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Skilgreining á svæðum:

- `enabled`: Hvort fallkeyrslustígur sé virkur, sjálfgefið `true` þegar skrá finnst.
- `max_workers`: Hámarkstala samtíma ískilda á kjarna, verður að vera meira en `0`, sjálfgefið `8`.
- `mem_limit_mb`: Hámarks málmunur fyrir ískil (MiB), verður að vera meira en `0`, sjálfgefið `64`.
- `timeout_ms`: Hámarkslímtími fyrir eina keyrslu (ms), verður að vera meira en `0`, sjálfgefið `30000`.

## Ákvæðatíma verkefni: cron.nt

Stilla dreifðar ákvæðatíma verkefnasteflunarhringbrigja.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Skilgreining á svæðum:

- `enabled`: Hvort ákvæðatíma steflar sé virkur, sjálfgefið `true` þegar skrá finnst.
- `tick_ms`: Athugunarhlíð steflingarhrings (ms), verður að vera meira en `0`, sjálfgefið `1000`.
- `max_concurrent`: Hámarkstala samtíma virkja verkefna á ískil, verður að vera meira en `0`, sjálfgefið `16`.

## Stjórnandi nettöfnun: dns.nt

Kveikja á innbyggða UDP/TCP stjórnandi nettöfnunarþjónustu.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Skilgreining á svæðum:

- `enabled`: Hvort nettöfnunarþjónustan sé virk, sjálfgefið `true` þegar skrá finnst.
- `listen_addr`: IP heimilisfang sem hlustað er á.
- `listen_port`: Hlustaauðlun.
- `max_udp_payload`: Hámarksfjöldi bytes í UDP svarhlut.
- `rrl_per_sec`: Svarsíðamörk (á sekúndu).
- `cache_max_byte`: Hámarks málmunur geymsluminni (byte).
- `soa_mname`: Stjórnandi nethöfn sem SOA.
- `soa_rname`: Staðgilda netfang sem SOA.
- `soa_serial`: SOA raðtala.
- `soa_refresh`: SOA uppfærslubil (sek).
- `soa_retry`: SOA endurprófunarbil (sek).
- `soa_expire`: SOA útrunn (sek).
- `soa_minimum`: Lágmarks gildistími neikvæðrar geymslu SOA (sek).
- `root_base`: Grunnrætar byrjunarræsi.

## Póstþjónusta: mail.nt

Kveikja á innraf póstviðtöku, útraf póstsendingu og framsendingu HTTP gátar.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Skilgreining á svæðum:

- `enabled`: Hvort póstþjónustan sé virk, sjálfgefið `true` þegar skrá finnst.
- `hostname`: Útimeldur póstvélarheiti.
- `port_li`: Hlustaauðlun, styður einn streng eða lista yfir strengi (heiður `ports`), hvert lið verður að vera löglegur auðlunartali.
- `max_msg_byte`: Hámarksfjöldi bytes í einum póst.
- `auth_cache_ttl_ms`: Gildistími auðkenningugeymslu (ms).
- `auth_cache_max_byte`: Hámarksstærð auðkenningugeymslu (byte).
- `outbound_concurrency`: Hámarksfjöldi samtíma úrgöfna.
- `tls_cert_path`: Staðsetning TLS vottorðs fyrir póstþjónustu.
- `tls_key_path`: Staðsetning TLS einkalykil fyrir póstþjónustu.
- `tls_enabled`: Hvort TLS sé virkt (booleskur strengur).
- `mem_budget_byte`: Hámarksháttur málmunars (byte).
- `max_received_hops`: Hámarkstala `Received` skrefa.
- `strict_dmarc_temp_err`: Hvort DMARC tímabundin villa sé meðhöndluð í strangri stillingu (bólastrengur).
- `fbl_local_parts`: Listi yfir staðbundin netföng endurgjöfarlykkju (styður einn streng eða lista af strengjum).
- `trusted_fbl_domains`: Listi yfir traust lén endurgjöfarlykkju (styður einn streng eða lista af strengjum).
- `bucket_resource_id`: Auðkenni auðlindar tengdrar fötunni.
- `forward_http_listen`: Hlustunarheimilisfang HTTP-áframsendingarþjónustu (verður að vera gilt socket-heimilisfang).
- `forward_http_trust_proxy`: Hvort HTTP-áframsending treysti öfugum proxy-hausum (bólastrengur).
- `public_base_url`: Ytri rót-URL (verður að hefjast á `http://` eða `https://`).

## Algengar umhverfisbreytur

- `ANYDB_CONF_DIR`: Tilgreinir slóð að stillingarmöppu; gildir þegar `--conf-dir` er ekki gefið á skipanalínu; sjálfgefið er að lesa `/etc/anydb` ef ekki er stillt.
- `ANYDB_POSTGRESQL_PASSWORD`: Stillir sjálfgefið lykilorð fyrir PostgreSQL-supernotanda.
- Stjórnunar-HTTP-viðmót les ekki lengur kyrrstæðar umhverfisbreytur fyrir tóka; notaðu `adb1`-tóka sem `anydb init` eða `anydb recover-root` gefa út og sendu hann með `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
