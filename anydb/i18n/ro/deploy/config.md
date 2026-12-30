# Referință pentru fișierul de configurare

AnyDB utilizează o configurare de tip director în format [NestedText](https://nestedtext.org/) (`.nt`). Toate câmpurile sunt validate în modul strict la pornire; erorile de scriere sau câmpurile necunoscute vor bloca direct pornirea.

Prioritatea de rezolvare a directorului de configurare este: `--conf-dir` de pe linia de comandă > variabila de mediu `ANYDB_CONF_DIR` > calea implicită `/etc/anydb`.

Fișierul `node.nt` din director este obligatoriu; celelalte fișiere `.nt` pot fi adăugate opțional pentru a activa rolurile corespunzătoare. De asemenea, se poate adăuga explicit `enabled: false` în fișier pentru a dezactiva un rol.

## Obligatoriu: node.nt

`node.nt` definește identitatea nodului, adresa de ascultare, numărul de nuclee, securitatea transmisiei, topologia de consens și parametrii de runtime partajați.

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

Câmpuri frecvent utilizate la nivel superior:

- `node_id`: identificator unic al nodului în cadrul clusterului; `anydbd` necesită un număr întreg nenegativ, în timp ce `anydb-compactd` acceptă și un șir de caractere nenul.
- `worker_core_cnt`: numărul de nuclee de lucru.
- `pin_cpu_li`: opțional, listă de nuclee CPU la care se leagă procesul, separate prin virgulă (de exemplu, `"1,2,3,4"`).
- `data_dir`: directorul local în care sunt persistate datele și metadatele.
- `keyspace_prefix`: prefixul de izolare a spațiului logic de chei partajat de toate motoarele.
- `admin_listen`: adresa de ascultare pentru managementul HTTP și sonde, care oferă `/livez`, `/healthz`, `/metrics` și interfețe de management; în mediul de producție se recomandă legarea la o adresă de rețea internă sau locală.
- `admin_uds`: calea către socket-ul Unix de management local (utilizat pentru comenzile de inițializare și recuperare).
- `node_key`: calea către fișierul cu cheia de semnare HMAC a nodului.
- `uds_dir`: directorul pentru socket-urile Unix ale protocoalelor locale.
- `peer_listen`: adresa principală de ascultare QUIC între noduri.
- `peer_listen_li`: opțional, listă suplimentară de adrese de ascultare între noduri (nu poate fi goală și nu poate conține adrese duplicate).
- `advertise_endpoint_li`: listă de endpoint-uri multiplan declarate extern de acest nod (fiecare element poate include `addr`, opțional `net_class` cu valorile `private` sau `public`, opțional `planes` cu valorile `control` / `data` / `bulk` / `all`, opțional `nic_group` și opțional `weight` cu valoarea implicită `100`); `endpoint_li` este un alias pentru versiunea veche și nu poate intra în conflict cu acesta.
- `peer_endpoint_li`: șir de adrese ale nodurilor din cluster, separate prin virgulă.
- `shutdown_grace_ms`: intervalul de așteptare pentru finalizarea operațiunilor în timpul opririi controlate (milisecunde).
- `kv_enabled`: controlează explicit activarea rolului KV atunci când `--roles` nu este specificat.
- `consensus_enabled`: controlează explicit activarea rolului de consens atunci când `--roles` nu este specificat.
- `kv_peer_li`: listă de adrese ale nodurilor KV pentru rutarea între noduri.
- `obj_peer_li`: listă de adrese ale nodurilor de stocare a obiectelor pentru rutarea între noduri.

Câmpuri de securitate a transmisiei `tls` (pot fi moștenite de modulele de protocol și suprascrise după caz):

- `tls.mode`: nivelul TLS, cu valorile `disabled`, `allow` sau `require`; `tls_mode` la nivel superior este un alias și nu poate intra în conflict cu acesta.
- `tls.cert`: calea către fișierul cu lanțul de certificate PEM; `tls_cert` la nivel superior este un alias.
- `tls.key`: calea către fișierul cu cheia privată PEM; `tls_key` la nivel superior este un alias.
- `tls.peer_ca_cert`: calea către fișierul CA pentru validarea lanțului de certificate, utilizat pentru TLS bidirecțional QUIC între noduri.
- `tls.peer_cert`: calea către fișierul cu lanțul de certificate utilizat pentru comunicarea între noduri.
- `tls.peer_key`: calea către fișierul cu cheia privată utilizată pentru comunicarea între noduri.
- Cele trei câmpuri `peer_*` de mai sus trebuie configurate simultan sau omise complet; este interzisă configurarea parțială sau lăsarea lor goale. Atunci când există endpoint-uri declarate accesibile pe rețeaua publică și validarea este activată, toate cele trei sunt obligatorii.

Subsecțiunea de consens și shard-uri `consensus`:

- `cluster_id`: identificator unic, nenul, al clusterului global.
- `seed_li`: listă de adrese ale nodurilor seminte utilizate la pornirea sau alăturarea la cluster.
- `witness_li`: listă de adrese ale nodurilor martor (`node_id@ip:port` sau `ip:port`).
- `consensus_peer_li`: listă de membri ai consensului (`node_id@ip:port`).
- `learner`: indică dacă nodul pornește ca învățăcel fără drept de vot.
- `lease_ttl_ms`: durata de viață a lease-ului nodului primar (milisecunde).
- `heartbeat_ms`: intervalul de heartbeat al consensului (milisecunde).
- `election_timeout_ms`: timpul de expirare pentru alegeri (milisecunde).
- `shard_count`: numărul de shard-uri la inițializarea de bootstrapping.
- `init_shard_li`: listă de numere de shard-uri gestionate explicit la pornire.

Alte subsecțiuni opționale de runtime:

- `storage`: include `data_dir` și `peer_endpoint_li` separate prin virgulă.
- `autoid`: optimizări pentru cache-ul de numere autoincrementabile, incluzând `max_entry`, `min_step`, `max_step`, `max_step_i32` și `ttl_ms`.
- `usage`: politici de scriere pe disc și de păstrare, incluzând `flush_interval_ms`, `hourly_retention_day` și `daily_retention_month`.

## Stocare de obiecte: obj.nt

Definește calea fizică locală NVMe, pool-ul de stocare inițial cu cod de corectare a erorilor și adresele nodurilor remote de obiecte.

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

Descrierea câmpurilor:

- `enabled`: indică dacă rolul de stocare a obiectelor este activat; prezența fișierului implică valoarea implicită `true`.
- `nvme_li`: listă de directoare NVMe fizice locale sau dispozitive de bloc brute, fiecare incluzând `path` obligatoriu și opțional `io_budget_cost`, `ec_k` și `ec_m` (`ec_k` și `ec_m` trebuie specificate împreună sau omise împreună; la omitere, se moștenesc parametrii geometrici ai primului pool de stocare).
- `pool_li`: listă de pool-uri de stocare inițiale; numele pool-urilor nu pot fi goale sau duplicate, iar fiecare element include:
  - `name`: numele pool-ului de stocare.
  - `ec`: proporția codului de corectare a erorilor `K+M` (`K >= 1`; pentru scriere directă pe un singur nod, se folosește `1+0`); implicit, se impune `K + M <= 32`.
  - `allow_wide_ec`: indică dacă sunt permise proporții largi de cod de corectare a erorilor cu peste 32 de shard-uri (maxim `K + M <= 255`).
  - `stripe_byte`: numărul de octeți ai unității stripe, trebuie să fie mai mare decât `0`, implicit `65536`.
  - `weight`: ponderea de programare a scrierilor, trebuie să fie mai mare decât `0`, implicit `100`.
  - `tier`: eticheta de stratificare a stocării, nu poate fi goală, implicit `standard`.
- `obj_peer_li`: listă de adrese suplimentare ale nodurilor de stocare a obiectelor la distanță.

## Protocol PostgreSQL: pg.nt

Activează ascultarea pe protocolul wire PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Descrierea câmpurilor:

- `enabled`: dacă se activează gateway-ul PostgreSQL, implicit `true` când fișierul există.
- `plain_listen`: adresa de ascultare TCP în clar.
- `tls_listen`: adresă de ascultare TLS separată; după configurare impune ca modul TLS valid să fie `allow` sau `require` și să existe `cert` și `key`.
- `uds_dir`: suprascrie directorul socket-urilor Unix din `node.nt`.
- `tls`: secțiune separată de suprascriere TLS, moștenește configurația implicită `tls` din `node.nt`.
- `default_org_timeout`: limita implicită de timeout pentru instrucțiuni (milisecunde).

## Gateway de stocare a obiectelor S3: s3.nt

Activează gateway-ul HTTP de stocare a obiectelor compatibil S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Descrierea câmpurilor:

- `enabled`: dacă se activează gateway-ul S3, implicit `true` când fișierul există.
- `listen`: adresa de ascultare HTTP S3 (alias reciproc cu `plain_listen`; dacă sunt configurate ambele, nu trebuie să intre în conflict).
- `plain_listen`: adresă de ascultare explicită în clar.
- `virtual_host_domain_li`: listă de domenii pentru modul virtual host; gateway-ul încorporat actual suportă cel mult 1 domeniu nevid.

Următoarele câmpuri sunt deja scrise în definiția schemei de configurare, dar gateway-ul S3 încorporat actual nu le suportă încă; la pornire, dacă li se completează valori nevide, vor fi respinse: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subelementele includ `name`, `pool`, `ec`, `allow_wide_ec`).

## Compactare în fundal: compact.nt

Activează rolul fără stare de compactare LSM în fundal și recuperare a fișierelor orfane.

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

Descrierea câmpurilor:

- `enabled`: dacă se activează rolul de compactare, implicit `true` când fișierul există.
- `work_dir`: opțional, director temporar local pentru sortarea subcompactării (când este completat, nu poate fi gol).
- `poll_ms`: intervalul de interogare a sarcinilor (milisecunde), trebuie să fie mai mare decât `0`, implicit `1000`.
- `heartbeat_ms`: intervalul de heartbeat al lease-ului (milisecunde), trebuie să fie mai mare decât `0`, implicit `2000`.
- `lease_timeout_ms`: timpul de expirare al lease-ului (milisecunde), trebuie să fie strict mai mare decât `heartbeat_ms`, implicit `10000`.
- `gc_grace_ms`: perioada de grație pentru recuperarea în siguranță a SST-urilor expirate (milisecunde), trebuie să fie mai mare decât `0`, implicit `60000`.
- `max_job_cnt`: numărul maxim de sarcini de compactare concurente într-o rundă, trebuie să fie mai mare decât `0`, implicit `4`.
- `bottommost_level`: cel mai de jos nivel LSM țintă al compactării, trebuie să fie mai mare decât `0`, implicit `6`.

## Runtime pentru funcții serverless: worker.nt

Configurează protecțiile de resurse pentru instanțele izolate ale funcțiilor serverless.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Descrierea câmpurilor:

- `enabled`: dacă se activează runtime-ul de funcții, implicit `true` când fișierul există.
- `max_workers`: numărul maxim de instanțe concurente per nucleu, trebuie să fie mai mare decât `0`, implicit `8`.
- `mem_limit_mb`: limita de memorie per instanță (MiB), trebuie să fie mai mare decât `0`, implicit `64`.
- `timeout_ms`: limita superioară a timpului de așteptare pentru o singură execuție (milisecunde), trebuie să fie mai mare decât `0`, valoare implicită `30000`.

## Sarcini programate: cron.nt

Configurează parametrii buclei de agendare pentru sarcinile programate distribuite.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Descrierea câmpurilor:

- `enabled`: indică dacă agendatorul programat este activat; dacă fișierul există, valoarea implicită este `true`.
- `tick_ms`: pasul de verificare al buclei de agendare (milisecunde), trebuie să fie mai mare decât `0`, valoare implicită `1000`.
- `max_concurrent`: numărul maxim de sarcini declanșate concurent pe instanță, trebuie să fie mai mare decât `0`, valoare implicită `16`.

## Rezolvare autoritativă a numelor de domeniu: dns.nt

Activează serviciul integrat de rezolvare autoritativă a numelor de domeniu prin UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Descrierea câmpurilor:

- `enabled`: indică dacă serviciul de rezolvare a numelor de domeniu este activat; dacă fișierul există, valoarea implicită este `true`.
- `listen_addr`: adresa IP de ascultare.
- `listen_port`: portul de ascultare.
- `max_udp_payload`: numărul maxim de octeți ai încărcăturii de răspuns UDP.
- `rrl_per_sec`: limitarea ratei de răspuns (pe secundă).
- `cache_max_byte`: limita maximă a memoriei de cache (octeți).
- `soa_mname`: numele serverului primar de domeniu SOA.
- `soa_rname`: domeniul adresei de e-mail a administratorului SOA.
- `soa_serial`: numărul de serie SOA.
- `soa_refresh`: intervalul de reîmprospătare SOA (secunde).
- `soa_retry`: intervalul de reîncercare SOA (secunde).
- `soa_expire`: timpul de expirare SOA (secunde).
- `soa_minimum`: timpul minim de viață al cache-ului negativ SOA (secunde).
- `root_base`: prefixul de bază al domeniului rădăcină.

## Serviciul de e-mail: mail.nt

Activează interfețele HTTP pentru recepția mesajelor de intrare, trimiterea mesajelor de ieșire și redirecționare.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Descrierea câmpurilor:

- `enabled`: dacă serviciul de e-mail este activat; valoarea implicită este `true` atunci când fișierul există.
- `hostname`: numele de gazdă al serviciului de e-mail anunțat public.
- `port_li`: porturile de ascultare, acceptă un singur șir sau o listă de șiruri (alias `ports`); fiecare element trebuie să fie un număr de port valid.
- `max_msg_byte`: numărul maxim de octeți pentru un singur e-mail.
- `auth_cache_ttl_ms`: durata de valabilitate a cache-ului de autentificare (milisecunde).
- `auth_cache_max_byte`: limita maximă a cache-ului de autentificare (octeți).
- `outbound_concurrency`: numărul maxim de livrări simultane în ieșire.
- `tls_cert_path`: calea certificatului TLS al serviciului de e-mail.
- `tls_key_path`: calea cheii private TLS al serviciului de e-mail.
- `tls_enabled`: dacă TLS este activat (șir boolean).
- `mem_budget_byte`: limita maximă a bugetului de memorie (octeți).
- `max_received_hops`: limita maximă a numărului de hopuri `Received`.
- `strict_dmarc_temp_err`: Determină dacă erorile temporale DMARC sunt tratate în modul strict (șir booleean).
- `fbl_local_parts`: Listă de adrese locale pentru bucla de feedback (acceptă un șir sau o listă de șiri).
- `trusted_fbl_domains`: Listă de domenii de buclă de feedback încrezute (acceptă un șir sau o listă de șiri).
- `bucket_resource_id`: Identificatorul resursei asociat cu recipientul de stocare.
- `forward_http_listen`: Adresa de ascultare a serviciului de forward HTTP (trebuie să fie o adresă de socket validă).
- `forward_http_trust_proxy`: Determină dacă serviciul de forward HTTP încreze anteturile proxy-ului invers (șir booleean).
- `public_base_url`: URL-ul rădăcină pentru accesul extern (trebuie să înceapă cu `http://` sau `https://`).

## Variabile de mediu des utilizate

- `ANYDB_CONF_DIR`: Specifică ruta directorului de configurare; are efect în absența parametrui de linie de comandă `--conf-dir`, iar dacă nu este setat, se citește implicit din `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Setează parola utilizatorului superuor PostgreSQL implicit.
- Interfața HTTP de administrare nu mai citește variabilele de mediu pentru tokenuri statice; utilizați tokenurile `adb1` emise prin `anydb init` sau `anydb recover-root`, transmise prin antetul `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
