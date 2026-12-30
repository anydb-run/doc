# Konfigurációs fájlok referenciája

Az AnyDB [NestedText](https://nestedtext.org/) (`.nt`) alapú, könyvtárszerkezetű konfigurációt használ; minden mezőt induláskor szigorú módban ellenőriz, a helyesírási hiba vagy nem ismert mező esetén az indulás egyenesen el lesz utasítva.

A konfigurációs könyvtár feloldási prioritása: parancssori `--conf-dir` > `ANYDB_CONF_DIR` környezeti változó > alapértelmezett útvonal: `/etc/anydb`.

A könyvtárban a `node.nt` kötelező fájl; a többi `.nt` fájlt igény szerint elhelyezve a megfelelő szerep engedélyezhető, de a fájlban `enabled: false` explicit megadásával le is tiltatható.

## Kötelező: node.nt

A `node.nt` a csomópont azonosítóját, a figyelőcímeket, a magok számát, a szállítási biztonságot, a konszenzus-topológiát és a közös futásidős paramétereket definiálja.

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

Felsőszintű gyakori mezők:

- `node_id`: a klastron belüli egyedi csomópont-azonosító; az `anydbd` nem negatív egészet igényel, az `anydb-compactd` üresnél eltérő szöveget is támogat.
- `worker_core_cnt`: a munkamagok száma.
- `pin_cpu_li`: opcionális, vesszővel tagolt CPU-mag-hozzárendelési lista (pl. `"1,2,3,4"`).
- `data_dir`: a helyi adatok és metaadatok tárolási könyvtára.
- `keyspace_prefix`: a motorok által közösen használt logikai kulcstér-szigetelő előtag.
- `admin_listen`: HTTP-adminisztrációs és próbafigyelő-cím, amely `/livez`, `/healthz`, `/metrics` és adminisztrációs interfészeket kínál; éles környezetben belső hálózati vagy helyi címre kötése javasolt.
- `admin_uds`: helyi adminisztrációs Unix-csomapont-útvonal (kezdeményezési és helyreállítási parancsokhoz).
- `node_key`: a csomópont HMAC-aláírási titkos kulcsfájljának útvonala.
- `uds_dir`: helyi protokoll Unix-csomapont-könyvtára.
- `peer_listen`: csomópontok közti QUIC-fő figyelőcím.
- `peer_listen_li`: opcionális, további csomópontok közti figyelőcímek listája (nem lehet üres vagy duplikálva).
- `advertise_endpoint_li`: a jelen csomópont kifelé hirdetett több-sík végpontjainak listája (minden elem támogat `addr`-t, opcionális `net_class` `private` vagy `public` értékkel, opcionális `planes` `control` / `data` / `bulk` / `all` értékkel, opcionális `nic_group`-ot, opcionális `weight`-et, alapértelmezett értéke `100`); az `endpoint_li` a régi verzió neve, a kettő nem lehet ellentmondásos.
- `peer_endpoint_li`: vesszővel tagolt klastrasz partnercímek szövege.
- `shutdown_grace_ms`: a sima leállás üresítési várakozási ablaka (ms).
- `kv_enabled`: explicit módon vezérelji, hogy engedélyezve-e a KV szerep, ha nem adták meg a `--roles`-t.
- `consensus_enabled`: explicit módon vezérelji, hogy engedélyezve-e a konszenzus szerep, ha nem adták meg a `--roles`-t.
- `kv_peer_li`: a csomópontok közti útválasztáshoz használt KV-partnercímek listája.
- `obj_peer_li`: a csomópontok közti útválasztáshoz használt objektumtároló-partnercímek listája.

Szállítási biztonsági mezők: `tls` (az egyes protokollmodulok örökölhetik és igény szerint felülírhatják):

- `tls.mode`: TLS-szint, értéke `disabled`, `allow` vagy `require`; a felsőszintű `tls_mode` a neve, a kettő nem lehet ellentmondásos.
- `tls.cert`: PEM-tanúsítványlecslés-fájl útvonala; a felsőszintű `tls_cert` a neve.
- `tls.key`: PEM-titkos kulcsfájl útvonala; a felsőszintű `tls_key` a neve.
- `tls.peer_ca_cert`: a tanúsítványlecslés ellenőrzéséhez szükséges CA-fájl útvonala, csomópontok közti QUIC kétféle irányú TLS-hez.
- `tls.peer_cert`: a jelen csomópont partnerközti kommunikációjához használt tanúsítványlecslés-fájl útvonala.
- `tls.peer_key`: a jelen csomópont partnerközti kommunikációjához használt titkos kulcsfájl útvonala.
- A fenti három `peer_*` mezőt együttesen kell megadni vagy együttesen elhagyni; részleges kitöltés vagy üres hagyás nem megengedett; ha nyilvánosan elérhető hirdetett végpont létezik, és az ellenőrzés engedélyezve van, akkor mindhárom kötelező.

Konszenzus és tördázási alcsoport: `consensus`:

- `cluster_id`: globálisan egyedi, nem nulla klastr-azonosító.
- `seed_li`: a klastr indulásához vagy csatlakozásához használt magcsomópont-címek listája.
- `witness_li`: tanúcsomópont-címek listája (`node_id@ip:port` vagy `ip:port`).
- `consensus_peer_li`: konszenzus-tagok listája (`node_id@ip:port`).
- `learner`: hogy nem szavazó tanulócsmópontként indult-e.
- `lease_ttl_ms`: a vezető csomópont bérleti érvényességi ideje (ms).
- `heartbeat_ms`: konszenzus-szívverés-intervallum (ms).
- `election_timeout_ms`: választási időtúllépési küszöb (ms).
- `shard_count`: a bootstrapping kezdeti fázisban használt tördaszám.
- `init_shard_li`: induláskor explicit módon gazdálkodott tördaszámok listája.

Egyéb opcionális futásidős alcsoportok:

- `storage`: tartalmazza a `data_dir`-t és a vesszővel tagolt `peer_endpoint_li`-t.
- `autoid`: növekvő sorszámozási gyorsítótárra vonatkozó tuning; tartalmazza a `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms` mezőket.
- `usage`: mérési adathordozóra írás és megtartási stratégia; tartalmazza a `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month` mezőket.

## Objektumtárolás: obj.nt

Helyi fizikai NVMe-utvonalakat, kezdeti paritaskódásos tárolómedencét és távoli objektumcsomópont-címeket definiál.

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

Mezők magyarázata:

- `enabled`: hogy engedélyezve-e az objektumtárolás szerep; ha a fájl létezik, az alapértelmezett érték `true`.
- `nvme_li`: helyi fizikai NVMe-könyvtárak vagy nyersblokk-eszközök listája; minden elem tartalmazza a kötelező `path`-et, valamint az opcionális `io_budget_cost`, `ec_k`, `ec_m` mezőket (`ec_k` és `ec_m` párosban kell megadni vagy együttesen elhagyni; elhagyás esetén az első tárolómedence geometriai paramétereit örökli).
- `pool_li`: kezdeti tárolómedencék listája; a medencenek nem lehet üres vagy duplikált neve, minden elem tartalmazza:
  - `name`: tárolómedence-nev.
  - `ec`: paritaskódási arány `K+M` (`K >= 1`, egy csomópontos közvetlen írás esetén `1+0`); az alapértelmezett követelmény: `K + M <= 32`.
  - `allow_wide_ec`: hogy engedélyezve-e a 32 tördán túli széles arányú paritaskódás (max. `K + M <= 255`).
  - `stripe_byte`: A sáv egység mérete byte-ban, nagyobbnak kell lennie, mint `0`, alapérték: `65536`.
  - `weight`: Az írási ütemezési súly, nagyobbnak kell lennie, mint `0`, alapérték: `100`.
  - `tier`: Tárolási rétegzési címke, nem lehet üres, alapérték: `standard`.
- `obj_peer_li`: További távoli objektumtároló csomópont-címek listája.

## PostgreSQL-protokoll: pg.nt

PostgreSQL vonalprotokoll figyelés engedélyezése.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Mezők leírása:

- `enabled`: A PostgreSQL-kapu engedélyezése; ha a fájl létezik, az alapérték `true`.
- `plain_listen`: Szöveges (plain-text) TCP figyelési cím.
- `tls_listen`: Független TLS figyelési cím; beállítása esetén a hatékony TLS-módnak `allow` vagy `require`-nak kell lennie, és rendelkeznie kell `cert` és `key` mezővel.
- `uds_dir`: A `node.nt` Unix socket könyvtárának felülírása.
- `tls`: Független TLS felülíró szakasz, amely a `node.nt` `tls` alapértelmezett beállításait örököli.
- `default_org_timeout`: Az alapértelmezett nyelvtárgy-időkorlát (ms).

## S3 objektumtároló kapu: s3.nt

S3-kompatibilis objektumtároló HTTP-kapu engedélyezése.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Mezők leírása:

- `enabled`: Az S3-kapu engedélyezése; ha a fájl létezik, az alapérték `true`.
- `listen`: S3 HTTP figyelési cím (a `plain_listen` álnéve; ha mindkettőt beállítják, nem lehet ellentmondásos).
- `plain_listen`: Egyértelműen megadott szöveges (plain-text) figyelési cím.
- `virtual_host_domain_li`: Virtuális hosting módban használt tartománynév-lista; a jelenlegi beépített kapu legfeljebb 1 nem üres tartománynévet támogat.

A következő mezők szerepelnek a konfigurációs séma-ban, de a jelenlegi beépített S3-kapu még nem támogatja őket; indításkor nem üres érték megadása esetén elutasítás történik: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (almezők: `name`, `pool`, `ec`, `allow_wide_ec`).

## Háttérkompakció: compact.nt

Állapot nélküli háttér LSM-egyesítés és elhagyatott fájlok visszanyerésének szerepe engedélyezése.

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

Mezők leírása:

- `enabled`: A kompakció szerep engedélyezése; ha a fájl létezik, az alapérték `true`.
- `work_dir`: Opcionális, a helyi sub-kompakció rendezési ideiglenes könyvtár (ha kitöltve, nem lehet üres).
- `poll_ms`: Feladat-polling időköz (ms), nagyobbnak kell lennie, mint `0`, alapérték: `1000`.
- `heartbeat_ms`: Bérlet szívdobogó időköz (ms), nagyobbnak kell lennie, mint `0`, alapérték: `2000`.
- `lease_timeout_ms`: Bérlet lejáratideje (ms), szigorúan nagyobbnak kell lennie, mint `heartbeat_ms`, alapérték: `10000`.
- `gc_grace_ms`: Lejárt SST-fájlok biztonságos visszavonásának kegyelmi időzónája (ms), nagyobbnak kell lennie, mint `0`, alapérték: `60000`.
- `max_job_cnt`: Egy körben maximálisan párhuzamosan futó kompakciófeladatok száma, nagyobbnak kell lennie, mint `0`, alapérték: `4`.
- `bottommost_level`: A kompakció céljául szolgáló legalsó LSM-szint, nagyobbnak kell lennie, mint `0`, alapérték: `6`.

## Serverless függvényfutási környezet: worker.nt

Serverless függvények elszigetelt példányainak erőforrás-korlátjainak beállítása.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Mezők leírása:

- `enabled`: A függvényfutási környezet engedélyezése; ha a fájl létezik, az alapérték `true`.
- `max_workers`: Magonkénti maximálisan párhuzamos példányszám, nagyobbnak kell lennie, mint `0`, alapérték: `8`.
- `mem_limit_mb`: Egy példány maximális memóriahasználat (MiB), nagyobbnak kell lennie, mint `0`, alapérték: `64`.
- `timeout_ms`: Egy futtatás időtúllépési korlátja (ms), nagyobbnak kell lennie, mint `0`, alapérték: `30000`.

## Időzített feladatok: cron.nt

Osztott időzített feladatütemezési ciklus paramétereinek beállítása.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Mezők leírása:

- `enabled`: Az időzített ütemező engedélyezése; ha a fájl létezik, az alapérték `true`.
- `tick_ms`: Az ütemezési ciklus ellenőrzési lépésköze (ms), nagyobbnak kell lennie, mint `0`, alapérték: `1000`.
- `max_concurrent`: Egy példányban maximálisan párhuzamosan indított feladatok száma, nagyobbnak kell lennie, mint `0`, alapérték: `16`.

## Hivatalos névfeloldás (DNS): dns.nt

Beépített UDP/TCP hivatalos névfeloldó szolgáltatás engedélyezése.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Mezők leírása:

- `enabled`: A névfeloldó szolgáltatás engedélyezése; ha a fájl létezik, az alapérték `true`.
- `listen_addr`: Figyelési IP-cím.
- `listen_port`: Figyelési port.
- `max_udp_payload`: A maximális UDP választerheléti méret byte-ban.
- `rrl_per_sec`: Válaszsebesség-korlát (másodpercenként).
- `cache_max_byte`: Cache memóriakorlát (byte).
- `soa_mname`: SOA elsődleges névszerver neve.
- `soa_rname`: SOA adminisztrátori e-mail-tartomány.
- `soa_serial`: SOA sorszáma.
- `soa_refresh`: SOA frissítési időköz (másodperc).
- `soa_retry`: SOA újrapróbálási időköz (másodperc).
- `soa_expire`: SOA lejáratideje (másodperc).
- `soa_minimum`: SOA negatív cache minimális életideje (másodperc).
- `root_base`: Gyökértartomány alapértelmezett előtagja.

## E-mail szolgáltatás: mail.nt

Bejövő e-mail fogadás, kimenő küldés és továbbítás HTTP-kapujának engedélyezése.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Mezők leírása:

- `enabled`: Az e-mail szolgáltatás engedélyezése; ha a fájl létezik, az alapérték `true`.
- `hostname`: Kifelé hirdetett e-mail kiszolgálónév.
- `port_li`: Figyelési portok; egy string vagy string-lista formájában adható meg (a `ports` álnévvel), minden elemnek érvényes portszámnak kell lennie.
- `max_msg_byte`: Egy üzenet maximális mérete byte-ban.
- `auth_cache_ttl_ms`: Hitelesítési cache érvényességi ideje (ms).
- `auth_cache_max_byte`: Hitelesítési cache méretkorlát (byte).
- `outbound_concurrency`: Kimenő kézbesítés maximális párhuzamossága.
- `tls_cert_path`: E-mail szolgáltatás TLS-tanúsítvány útvonala.
- `tls_key_path`: E-mail szolgáltatás TLS privát kulcs útvonala.
- `tls_enabled`: A TLS engedélyezése (bool string).
- `mem_budget_byte`: Memória-keretösszeg korlát (byte).
- `max_received_hops`: A `Received` fejlécek maximális ugrásszáma.
- `strict_dmarc_temp_err`: Meghatározza, hogy a DMARC ideiglenes hibákat szigorú módban kezelik-e (booleános karakterlánc).
- `fbl_local_parts`: A visszajelzési hurok (FBL) helyi címek listája (egyes karakterlánc vagy karakterlánc-lista is megadható).
- `trusted_fbl_domains`: A megbízható visszajelzési hurok (FBL) domainnevek listája (egyes karakterlánc vagy karakterlánc-lista is megadható).
- `bucket_resource_id`: Az adott tárolóhoz (bucket) társított erőforrás azonosítója.
- `forward_http_listen`: Az HTTP-átirányító szolgáltatás figyelési címe (érvényes szoket-cím kell, hogy legyen).
- `forward_http_trust_proxy`: Meghatározza, hogy az HTTP-átirányító megbíz-e a fordított proxy fejlécekben (booleános karakterlánc).
- `public_base_url`: A nyilvános alap-URL (a `http://` vagy `https://` kezdettel kell indulnia).

## Gyakori környezeti változók

- `ANYDB_CONF_DIR`: A konfigurációs könyvtár útvonalának megadása; akkor lép érvénybe, ha a parancssori `--conf-dir` opció nincs megadva. Ha nincs beállítva, alapértelmezetten az `/etc/anydb` könyvtárat olvassa.
- `ANYDB_POSTGRESQL_PASSWORD`: A PostgreSQL szuperfelhasználó alapértelmezett jelszavának beállítása.
- Az adminisztrációs HTTP interfészek már nem olvasnak statikus tokent környezeti változóból; kérjük, használja a `anydb init` vagy a `anydb recover-root` paranccsal kibocsátott `adb1` tokent, az `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` fejlécen keresztül.
