# Reference konfiguračních souborů

AnyDB používá adresářové konfigurace ve formátu [NestedText](https://nestedtext.org/) (`.nt`), všechna pole se při spuštění ověřují v přísném režimu; překlepy nebo neznámá pole způsobí okamžité zamítnutí spuštění.

Priorita řešení konfiguračního adresáře: příkaz `--conf-dir` > proměnná prostředí `ANYDB_CONF_DIR` > výchozí cesta `/etc/anydb`.

Soubor `node.nt` v adresáři je povinný; ostatní soubory `.nt` se vkládají podle potřeby pro aktivaci odpovídající role, případně lze v souboru explicitně napsat `enabled: false` pro deaktivaci.

## Povinné: node.nt

`node.nt` definuje identitu uzlu, adresy pro naslouchání, počet jader, zabezpečení přenosu, topologii konsenzu a sdílené běhové parametry.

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

Běžná pole horní úrovně:

- `node_id`: jedinečný identifikátor uzlu v klastru; `anydbd` vyžaduje nezáporné celé číslo, `anydb-compactd` podporuje také nenulový text.
- `worker_core_cnt`: počet pracovních jader.
- `pin_cpu_li`: volitelné, seznam přiřazených jader CPU oddělených čárkou (např. `"1,2,3,4"`).
- `data_dir`: adresář pro ukládání lokálních dat a metadat na disk.
- `keyspace_prefix`: sdílený izolační prefix logického klíčového prostoru mezi jednotlivými enginy.
- `admin_listen`: adresa HTTP pro správu a průzkum, poskytuje `/livez`, `/healthz`, `/metrics` a správací rozhraní; v produkčním prostředí se doporučuje vazba na vnitřní síť nebo lokální adresu.
- `admin_uds`: cesta k lokálnímu Unix socketu pro správu (použití inicializačních a obnovovacích příkazů).
- `node_key`: cesta k souboru HMAC klíče pro podpis uzlu.
- `uds_dir`: adresář lokálních protokolových Unix socketů.
- `peer_listen`: hlavní adresa pro naslouchání QUIC mezi uzly.
- `peer_listen_li`: volitelné, seznam dalších adres pro naslouchání mezi uzly (nesmí být prázdný ani obsahovat duplicity).
- `advertise_endpoint_li`: seznam multiplane endpointů hlášených tímto uzlem dovnitř (každá položka podporuje `addr`, volitelné `net_class` s hodnotou `private` nebo `public`, volitelné `planes` s hodnotou `control` / `data` / `bulk` / `all`, volitelné `nic_group`, volitelné `weight` s výchozí hodnotou `100`); `endpoint_li` je starší alias, obě nesmí být ve konfliktu.
- `peer_endpoint_li`: řetězec adres protějšků v klastru oddělených čárkou.
- `shutdown_grace_ms`: čekací okno pro hladké ukončení a vyprázdnění (v milisekundách).
- `kv_enabled`: explicitní ovládání aktivace role KV, pokud není předáno `--roles`.
- `consensus_enabled`: explicitní ovládání aktivace role konsenzu, pokud není předáno `--roles`.
- `kv_peer_li`: seznam adres KV protějšků pro meziuzlové směrování.
- `obj_peer_li`: seznam adres protějšků objektového úložiště pro meziuzlové směrování.

Pole zabezpečení přenosu `tls` (mohou být dědičně převzata jednotlivými moduly protokolu a překryta dle potřeby):

- `tls.mode`: úroveň TLS, hodnoty `disabled`, `allow` nebo `require`; horní `tls_mode` je alias, obě nesmí být ve konfliktu.
- `tls.cert`: cesta k souboru řetězce certifikátů PEM; horní `tls_cert` je alias.
- `tls.key`: cesta k souboru soukromého klíče PEM; horní `tls_key` je alias.
- `tls.peer_ca_cert`: cesta k souboru CA pro validaci řetězce certifikátů, použitá pro vzájemné TLS QUIC mezi uzly.
- `tls.peer_cert`: cesta k souboru řetězce certifikátů pro komunikaci mezi uzly.
- `tls.peer_key`: cesta k souboru soukromého klíče pro komunikaci mezi uzly.
- Výše uvedené tři položky `peer_*` musí být buď všechny nastaveny, nebo všechny vynechané; nastavování pouze části polí či ponechání prázdného pole není povoleno; pokud existuje do veřejné sítě dosažitelný hlášený endpoint a je zapnuta validace, všechny tři jsou povinné.

Podsekce konsenzu a fragmentace `consensus`:

- `cluster_id`: globálně jedinečný nenulový identifikátor clusteru.
- `seed_li`: seznam adres semenných uzlů použitých při spuštění nebo připojení do clusteru.
- `witness_li`: seznam adres witness uzlů (`node_id@ip:port` nebo `ip:port`).
- `consensus_peer_li`: seznam členů konsenzu (`node_id@ip:port`).
- `learner`: zda se uzel spouští v režimu nevoting learner.
- `lease_ttl_ms`: doba platnosti lease hlavního uzlu (v milisekundách).
- `heartbeat_ms`: interval tepů konsenzu (v milisekundách).
- `election_timeout_ms`: časový limit volby (v milisekundách).
- `shard_count`: počet fragmentů při bootstrap inicializaci.
- `init_shard_li`: seznam čísel fragmentů explicitně svěřených při spuštění.

Ostatní volitelné běhové podsekce:

- `storage`: obsahuje `data_dir` a `peer_endpoint_li` oddělené čárkou.
- `autoid`: ladění cache autoinkrementálních čísel, obsahuje `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: strategie ukládání měřicích dat na disk a retenční politiky, obsahuje `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Objektové úložiště: obj.nt

Definuje lokální fyzické cesty NVMe, počáteční pool s korekčním kódováním a adresy vzdálených objektových uzlů.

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

- `enabled`: zda je aktivována role objektového úložiště, výchozí hodnota `true`, pokud soubor existuje.
- `nvme_li`: seznam lokálních fyzických NVMe adresářů nebo raw blokových zařízení, každá položka obsahuje povinné `path` a volitelné `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` a `ec_m` musí být vyplněny ve páru nebo oba vynechány; pokud jsou vynechány, dědí se geometrické parametry prvního storage poolu).
- `pool_li`: seznam počátečních storage poolů, název poolu nesmí být prázdný ani duplicovat, každá položka obsahuje:
  - `name`: název storage poolu.
  - `ec`: poměr korekčního kódování `K+M` (`K >= 1`, pro přímý zápis na jeden stroj `1+0`); výchozí požadavek `K + M <= 32`.
  - `allow_wide_ec`: zda je povolen široký poměr korekčního kódování s více než 32 fragmenty (maximálně `K + M <= 255`).
  - `stripe_byte`: Počet bajtů v jednotce proužku, musí být větší než `0`, výchozí hodnota `65536`.
  - `weight`: Váha plánování zápisu, musí být větší než `0`, výchozí hodnota `100`.
  - `tier`: Štítek vrstvení úložiště, nemůže být prázdný, výchozí hodnota `standard`.
- `obj_peer_li`: Seznam adres dalších vzdálených uzlů objektového úložiště.

## Protokoly PostgreSQL: pg.nt

Povolí naslouchání liniového protokolu PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Popis polí:

- `enabled`: Zda je brána PostgreSQL povolena; pokud soubor existuje, výchozí hodnota je `true`.
- `plain_listen`: Adresa plain TCP naslouchání.
- `tls_listen`: Nezávislá adresa TLS naslouchání; po konfiguraci vyžaduje, aby platný režim TLS byl `allow` nebo `require` a byly k dispozici `cert` i `key`.
- `uds_dir`: Přepíše adresář Unix socketu z `node.nt`.
- `tls`: Nezávislá sekce překryvu TLS, dědí výchozí konfiguraci `tls` z `node.nt`.
- `default_org_timeout`: Výchozí maximální časový limit příkazu (ms).

## Brána objektového úložiště S3: s3.nt

Povolí HTTP bránu objektového úložiště kompatibilní se S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Popis polí:

- `enabled`: Zda je brána S3 povolena; pokud soubor existuje, výchozí hodnota je `true`.
- `listen`: Adresa HTTP naslouchání S3 (vazně alias s `plain_listen`, při současném nastavení nesmí být v konfliktu).
- `plain_listen`: Explicitní adresa plain naslouchání.
- `virtual_host_domain_li`: Seznam domén pro virtual host režim; aktuální vestavěná brána podporuje maximálně 1 nenulovou doménu.

Následující pole jsou součástí definice konfiguračního schématu, ale aktuální vestavěná S3 brána je dosud nepodporuje; při spouštění budou nenulové hodnoty zamítnuty: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (podpolí obsahují `name`, `pool`, `ec`, `allow_wide_ec`).

## Pozadová kompakce: compact.nt

Povolí bezstavovou pozadovou roli pro kompaktaci LSM a úklid osiřelých souborů.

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

- `enabled`: Zda je role kompakce povolena; pokud soubor existuje, výchozí hodnota je `true`.
- `work_dir`: Volitelné, místní dočasný adresář pro řazení subkompaktace (nesmí být prázdný, pokud je vyplněno).
- `poll_ms`: Interval opakování úlohy (ms), musí být větší než `0`, výchozí hodnota `1000`.
- `heartbeat_ms`: Interval tepu lease (ms), musí být větší než `0`, výchozí hodnota `2000`.
- `lease_timeout_ms`: Čas vypršení lease (ms), musí být striktně větší než `heartbeat_ms`, výchozí hodnota `10000`.
- `gc_grace_ms`: Karanténní doba pro bezpečné uvolnění expirovaných SST (ms), musí být větší než `0`, výchozí hodnota `60000`.
- `max_job_cnt`: Maximální počet současně běžících úloh kompakce v jednom kole, musí být větší než `0`, výchozí hodnota `4`.
- `bottommost_level`: Nejhlubší hladina LSM jako cíl kompakce, musí být větší než `0`, výchozí hodnota `6`.

## Běhové prostředí serverless funkcí: worker.nt

Nastaví ochranná omezení zdrojů pro izolované instance serverless funkcí.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Popis polí:

- `enabled`: Zda je běhové prostředí funkcí povoleno; pokud soubor existuje, výchozí hodnota je `true`.
- `max_workers`: Maximální počet současných instancí na jádro, musí být větší než `0`, výchozí hodnota `8`.
- `mem_limit_mb`: Horní limit paměti pro jednu instanci (MiB), musí být větší než `0`, výchozí hodnota `64`.
- `timeout_ms`: Maximální časový limit jednoho spuštění (ms), musí být větší než `0`, výchozí hodnota `30000`.

## Plánované úlohy: cron.nt

Nastaví parametry plánovací smyčky distribuovaných plánovaných úloh.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Popis polí:

- `enabled`: Zda je plánovač povolen; pokud soubor existuje, výchozí hodnota je `true`.
- `tick_ms`: Krokový interval kontroly plánovací smyčky (ms), musí být větší než `0`, výchozí hodnota `1000`.
- `max_concurrent`: Maximální počet současně spuštěných úloh v jedné instanci, musí být větší než `0`, výchozí hodnota `16`.

## Autoritativní rozlišení domén: dns.nt

Povolí vestavěnou autoritativní službu rozlišení domén přes UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Popis polí:

- `enabled`: Zda je služba rozlišení domén povolena; pokud soubor existuje, výchozí hodnota je `true`.
- `listen_addr`: Adresa pro naslouchání IP.
- `listen_port`: Port pro naslouchání.
- `max_udp_payload`: Maximální počet bajtů datové části UDP odpovědi.
- `rrl_per_sec`: Omezení rychlosti odpovědí (za sekundu).
- `cache_max_byte`: Horní limit paměti cache (bajty).
- `soa_mname`: Název primárního nameserveru SOA.
- `soa_rname`: Doména e-mailu správce SOA.
- `soa_serial`: Seriálové číslo SOA.
- `soa_refresh`: Interval aktualizace SOA (s).
- `soa_retry`: Interval opakování SOA (s).
- `soa_expire`: Čas vypršení SOA (s).
- `soa_minimum`: Minimální doba existence záporné cache SOA (s).
- `root_base`: Základní předpona kořenové domény.

## Poštovní služba: mail.nt

Povolí příjem dopisů, odesílání dopisů a HTTP rozhraní pro přeposílání.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Popis polí:

- `enabled`: Zda je poštovní služba povolena; pokud soubor existuje, výchozí hodnota je `true`.
- `hostname`: Hostname poštovního serveru deklarovaný směrem ven.
- `port_li`: Porty pro naslouchání, podporuje jeden řetězec nebo seznam řetězců (alias `ports`), každá položka musí být platné číslo portu.
- `max_msg_byte`: Maximální počet bajtů jednoho e-mailu.
- `auth_cache_ttl_ms`: Platnost cache autentizace (ms).
- `auth_cache_max_byte`: Horní limit cache autentizace (bajty).
- `outbound_concurrency`: Maximální soubežnost odchozího doručování.
- `tls_cert_path`: Cesta k TLS certifikátu poštovní služby.
- `tls_key_path`: Cesta k soukromému TLS klíči poštovní služby.
- `tls_enabled`: Zda je TLS povoleno (boolovský řetězec).
- `mem_budget_byte`: Horní limit rozpočtu paměti (bajty).
- `max_received_hops`: Maximální počet `Received` hopů.
- `strict_dmarc_temp_err`: Zda se dočasné chyby DMARC zpracovávají v přísném režimu (boolovský řetězec).
- `fbl_local_parts`: Seznam lokálních adres feedback loopu (podporován jeden řetězec nebo seznam řetězců).
- `trusted_fbl_domains`: Seznam důvěryhodných domén feedback loopu (podporován jeden řetězec nebo seznam řetězců).
- `bucket_resource_id`: Identifikační číslo zdroje asociovaného s bucketem.
- `forward_http_listen`: Adresa pro naslouchání služby HTTP forward (musí být platná adresa soketu).
- `forward_http_trust_proxy`: Zda HTTP forward důvěřuje hlavičkám reverzní proxy (boolovský řetězec).
- `public_base_url`: Kořenové URL pro externí přístup (musí začínat `http://` nebo `https://`).

## Častě používané proměnné prostředí

- `ANYDB_CONF_DIR`: Určuje cestu k adresáři konfigurace; platí, pokud není v příkazovém řádku předáno `--conf-dir`, pokud není nastaveno, výchozí hodnotou je `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Nastaví heslo výchozího superuživatele PostgreSQL.
- Správcovské HTTP rozhraní již nečte statickou proměnnou prostředí s tokem; použijte token `adb1` vydaný příkazem `anydb init` nebo `anydb recover-root` a přenášejte jej přes `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
