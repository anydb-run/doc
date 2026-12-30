# Referencja pliku konfiguracyjnego

AnyDB używa katalogowej konfiguracji w formacie [NestedText](https://nestedtext.org/) (`.nt`); wszystkie pola są weryfikowane w trybie surowym przy starcie – błędy ortograficzne lub nieznane pola skutkują odrzuceniem uruchomienia.

Priorytet rozwiązywania katalogu konfiguracyjnego: opcja wiersza poleceń `--conf-dir` > zmienna środowiskowa `ANYDB_CONF_DIR` > ścieżka domyślna `/etc/anydb`.

Plik `node.nt` w katalogu jest obowiązkowy; pozostałe pliki `.nt` należy dodać w miarę potrzeby, aby włączyć odpowiednie role – można je również wyłączyć, wpisując w pliku jawnie `enabled: false`.

## Obowiązkowe: node.nt

`node.nt` definiuje tożsamość węzła, adresy nasłuchu, liczbę rdzeni, bezpieczeństwo transmisji, topologię konsensusu oraz współdzielone parametry runtime.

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

Najczęściej używane pola najwyższego poziomu:

- `node_id`: unikalny identyfikator węzła w klastrze; `anydbd` wymaga nieujemnej liczby całkowitej, `anydb-compactd` obsługuje także niepusty tekst.
- `worker_core_cnt`: liczba rdzeni roboczych.
- `pin_cpu_li`: opcjonalna, rozdzielona przecinkami lista przypisań rdzeni CPU (np. `"1,2,3,4"`).
- `data_dir`: lokalny katalog zapisu danych i metadanych na dysku.
- `keyspace_prefix`: wspólny dla silników logiczny prefiks izolacji przestrzeni kluczy.
- `admin_listen`: adres nasłuchu HTTP do zarządzania i sondowania, udostępniający interfejsy `/livez`, `/healthz`, `/metrics` oraz administracyjne; w środowiskach produkcyjnych zaleca się używanie adresu sieci wewnętrznej lub lokalnej.
- `admin_uds`: ścieżka lokalnego gniazda Unix do zarządzania (używana do komend inicjalizacji i przywracania).
- `node_key`: ścieżka do pliku klucza sygnatury HMAC węzła.
- `uds_dir`: katalog lokalnych gniazd Unix protokołu.
- `peer_listen`: główny adres nasłuchu QUIC między węzłami.
- `peer_listen_li`: opcjonalna, dodatkowa lista adresów nasłuchu między węzłami (nie może być pusta ani zawierać duplikatów).
- `advertise_endpoint_li`: lista wielopłaszczyznowych endpointów ogłaszanych przez ten węzeł (każdy element obsługuje `addr`, opcjonalnie `net_class` przyjmujący `private` lub `public`, opcjonalnie `planes` przyjmujący `control` / `data` / `bulk` / `all`, opcjonalnie `nic_group`, opcjonalnie `weight` domyślnie `100`); `endpoint_li` jest aliasem starszej wersji – oba pola nie mogą być wzajemnie sprzeczne.
- `peer_endpoint_li`: rozdzielony przecinkami ciąg adresów partnerów w klastrze.
- `shutdown_grace_ms`: czas okna oczekiwania na drenowanie przy kontrolowanym zamknięciu (w ms).
- `kv_enabled`: jawne kontrolowanie włączenia roli KV, gdy nie podano `--roles`.
- `consensus_enabled`: jawne kontrolowanie włączenia roli konsensusu, gdy nie podano `--roles`.
- `kv_peer_li`: lista adresów partnerów KV używanych w routingu międzywęzłowym.
- `obj_peer_li`: lista adresów partnerów magazynu obiektów używanych w routingu międzywęzłowym.

Pola bezpieczeństwa transmisji `tls` (mogą być dziedziczone przez moduły protokołowe i nadpisywane w miarę potrzeby):

- `tls.mode`: poziom TLS, przyjmujący wartości `disabled`, `allow` lub `require`; `tls_mode` na najwyższym poziomie jest aliasem – oba pola nie mogą być wzajemnie sprzeczne.
- `tls.cert`: ścieżka do pliku łańcucha certyfikatów w formacie PEM; `tls_cert` na najwyższym poziomie jest aliasem.
- `tls.key`: ścieżka do pliku klucza prywatnego w formacie PEM; `tls_key` na najwyższym poziomie jest aliasem.
- `tls.peer_ca_cert`: ścieżka do pliku CA służącego do weryfikacji łańcucha certyfikatów, używana w dwustronnym TLS QUIC między węzłami.
- `tls.peer_cert`: ścieżka do pliku łańcucha certyfikatów używanego w komunikacji między węzłami.
- `tls.peer_key`: ścieżka do pliku klucza prywatnego używanego w komunikacji między węzłami.
- Wymienione powyżej trzy pola `peer_*` należy konfigurować łącznie lub całkowicie pominąć – niedopuszczalne jest ustawienie tylko części pól lub pozostawienie ich pustych; gdy istnieje ogólnodostępny endpoint ogłoszenia i włączona jest weryfikacja, wszystkie trzy pola są obowiązkowe.

Podsegment konsensusu i shardów `consensus`:

- `cluster_id`: globalnie unikalny, niezerowy identyfikator klastra.
- `seed_li`: lista adresów węzłów seed używanych przy uruchomieniu klastra lub dołączeniu do niego.
- `witness_li`: lista adresów węzłów świadek (`node_id@ip:port` lub `ip:port`).
- `consensus_peer_li`: lista członków konsensusu (`node_id@ip:port`).
- `learner`: czy uruchomić jako węzeł-uczeń bez prawa głosu.
- `lease_ttl_ms`: czas ważności najmu węzła głównego (w ms).
- `heartbeat_ms`: interwał bicia serca konsensusu (w ms).
- `election_timeout_ms`: czas wygaszenia wyboru lidera (w ms).
- `shard_count`: liczba shardów przy inicjalizacji bootstrap.
- `init_shard_li`: jawna lista numerów shardów hostowanych przy starcie.

Inne opcjonalne podsekcje runtime:

- `storage`: zawiera `data_dir` oraz rozdzieloną przecinkami `peer_endpoint_li`.
- `autoid`: strojenie bufora numerów autoinkrementacyjnych; zawiera `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: polityka zapisu metryk i retencji; zawiera `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Magazyn obiektów: obj.nt

Definiuje lokalne fizyczne ścieżki NVMe, początkową pulę magazynu z kodowaniem korekcyjnym oraz adresy zdalnych węzłów obiektów.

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

Opis pól:

- `enabled`: czy włączyć rolę magazynu obiektów; domyślnie `true`, gdy plik istnieje.
- `nvme_li`: lista lokalnych katalogów NVMe lub surowych urządzeń blokowych; każdy element zawiera obowiązkowe `path` oraz opcjonalne `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` i `ec_m` należy wypełniać parami lub całkowicie pominąć; po pominięciu dziedziczy się parametry geometryczne pierwszej pula magazynu).
- `pool_li`: lista początkowych pul magazynu; nazwa pula nie może być pusta ani duplikowana; każdy element zawiera:
  - `name`: nazwa pula magazynu.
  - `ec`: proporcja kodowania korekcyjnego `K+M` (`K >= 1`, bezpośredni zapis pojedynczego węzła to `1+0`); domyślnie wymaga `K + M <= 32`.
  - `allow_wide_ec`: czy dozwolone jest szeroka proporcja kodowania korekcyjnego przekraczająca 32 shardy (maksymalnie `K + M <= 255`).
  - `stripe_byte`: liczba bajtów w jednostce stripowania, musi być większa niż `0`, domyślnie `65536`.
  - `weight`: waga harmonogramowania zapisów, musi być większa niż `0`, domyślnie `100`.
  - `tier`: etykieta warstwy przechowywania, nie może być pusta, domyślnie `standard`.
- `obj_peer_li`: lista dodatkowych adresów zdalnych węzłów magazynu obiektowego.

## Protokół PostgreSQL: pg.nt

Włącza nasłuchiwanie w protokole liniowym PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Opis pól:

- `enabled`: czy włączyć bramkę PostgreSQL, domyślnie `true`, gdy plik istnieje.
- `plain_listen`: adres nasłuchiwania TCP w trybie jawnym.
- `tls_listen`: osobny adres nasłuchiwania TLS; po skonfigurowaniu wymaga aktywnego trybu TLS `allow` lub `require` oraz obecności `cert` i `key`.
- `uds_dir`: nadpisywanie katalogu gniazd Unix z `node.nt`.
- `tls`: osobna sekcja nadpisywania TLS; dziedziczy domyślne ustawienia `tls` z `node.nt`.
- `default_org_timeout`: domyślny górny limit czasu instrukcji (ms).

## Bramka magazynu obiektowego S3: s3.nt

Włącza kompatybilną z S3 bramkę HTTP magazynu obiektowego.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Opis pól:

- `enabled`: czy włączyć bramkę S3, domyślnie `true`, gdy plik istnieje.
- `listen`: adres nasłuchiwania HTTP S3 (wzajemny alias z `plain_listen`; jednoczesna konfiguracja obu nie może prowadzić do konfliktu).
- `plain_listen`: jawny adres nasłuchiwania w trybie jawnym.
- `virtual_host_domain_li`: lista domen w trybie hosta wirtualnego; wbudowana bramka obsługuje obecnie co najwyżej 1 niepustą domenę.

Poniższe pola są zapisane w definicji schematu konfiguracji, jednak wbudowana bramka S3 nie obsługuje ich jeszcze; podanie niepustych wartości spowoduje odrzucenie przy starcie: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (pozycje zawierają `name`, `pool`, `ec`, `allow_wide_ec`).

## Kompakcja w tle: compact.nt

Włącza bezstanową rolę kompaktacji LSM w tle i odzyskiwania osieroconych plików.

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

Opis pól:

- `enabled`: czy włączyć rolę kompaktacji, domyślnie `true`, gdy plik istnieje.
- `work_dir`: opcjonalny, lokalny katalog tymczasowy do sortowania podkompaktacji (jeśli podano, nie może być pusty).
- `poll_ms`: interwał odpytywania zadań (ms), musi być większy niż `0`, domyślnie `1000`.
- `heartbeat_ms`: interwał bicia serca najmu (ms), musi być większy niż `0`, domyślnie `2000`.
- `lease_timeout_ms`: czas wygaśnięcia najmu (ms), musi być ściśle większy niż `heartbeat_ms`, domyślnie `10000`.
- `gc_grace_ms`: okres karencji bezpiecznego odzyskiwania przeterminowanych plików SST (ms), musi być większy niż `0`, domyślnie `60000`.
- `max_job_cnt`: maksymalna liczba równoległych zadań kompaktacji w jednej rundzie, musi być większa niż `0`, domyślnie `4`.
- `bottommost_level`: najniższy poziom LSM jako cel kompaktacji, musi być większy niż `0`, domyślnie `6`.

## Środowisko wykonawcze funkcji serwerless: worker.nt

Konfiguracja ograniczeń zasobów dla izolowanych instancji funkcji serwerless.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Opis pól:

- `enabled`: czy włączyć środowisko wykonawcze funkcji, domyślnie `true`, gdy plik istnieje.
- `max_workers`: maksymalna liczba równoległych instancji na rdzeń, musi być większa niż `0`, domyślnie `8`.
- `mem_limit_mb`: górny limit pamięci pojedynczej instancji (MiB), musi być większy niż `0`, domyślnie `64`.
- `timeout_ms`: górny limit czasu pojedynczego wykonania (ms), musi być większy niż `0`, domyślnie `30000`.

## Zadania zaplanowane: cron.nt

Konfiguracja parametrów pętli harmonogramu dystrybuowanych zadań zaplanowanych.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Opis pól:

- `enabled`: czy włączyć harmonogramator zadań zaplanowanych, domyślnie `true`, gdy plik istnieje.
- `tick_ms`: krok sprawdzania pętli harmonogramu (ms), musi być większy niż `0`, domyślnie `1000`.
- `max_concurrent`: maksymalna liczba jednoczesnych wywołań zadań dla pojedynczej instancji, musi być większa niż `0`, domyślnie `16`.

## Autorytatywne rozwiązywanie nazw domen: dns.nt

Włącza wbudowaną usługę autorytatywnego rozwiązywania nazw domen przez UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Opis pól:

- `enabled`: czy włączyć usługę rozwiązywania nazw domen, domyślnie `true`, gdy plik istnieje.
- `listen_addr`: adres IP nasłuchiwania.
- `listen_port`: port nasłuchiwania.
- `max_udp_payload`: maksymalna liczba bajtów ładunku odpowiedzi UDP.
- `rrl_per_sec`: limit szybkości odpowiedzi (na sekundę).
- `cache_max_byte`: górny limit pamięci cache (bajty).
- `soa_mname`: nazwa głównego serwera domen SOA.
- `soa_rname`: domena adresu e-mail administratora SOA.
- `soa_serial`: numer seryjny SOA.
- `soa_refresh`: interwał odświeżania SOA (s).
- `soa_retry`: interwał ponowień SOA (s).
- `soa_expire`: czas wygaśnięcia SOA (s).
- `soa_minimum`: minimalny czas życia cache negatywnego SOA (s).
- `root_base`: bazowy prefiks domeny korzeniowej.

## Usługa pocztowa: mail.nt

Włącza interfejs HTTP do odbioru poczty przychodzącej, wysyłania poczychodzącej i przekazywania.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Opis pól:

- `enabled`: czy włączyć usługę pocztową, domyślnie `true`, gdy plik istnieje.
- `hostname`: nazwa hosta pocztowego ogłaszana na zewnątrz.
- `port_li`: porty nasłuchiwania, obsługiwane jako pojedynczy łańcuch lub lista łańcuchów (alias `ports`); każda pozycja musi być poprawnym numerem portu.
- `max_msg_byte`: maksymalna liczba bajtów pojedynczej wiadomości.
- `auth_cache_ttl_ms`: czas ważności cache uwierzytelniania (ms).
- `auth_cache_max_byte`: górny limit cache uwierzytelniania (bajty).
- `outbound_concurrency`: maksymalna liczba równoległych dostaw wysyłanych.
- `tls_cert_path`: ścieżka do certyfikatu TLS usługi pocztowej.
- `tls_key_path`: ścieżka do klucza prywatnego TLS usługi pocztowej.
- `tls_enabled`: czy włączyć TLS (łańcuch boolowski).
- `mem_budget_byte`: górny limit budżetu pamięci (bajty).
- `max_received_hops`: górny limit maksymalnej liczby przeskoczy nagłówka `Received`.
- `strict_dmarc_temp_err`: czy tymczasowe błędy DMARC są przetwarzane w trybie ścisłym (łańcuch boolowski).
- `fbl_local_parts`: lista lokalnych części adresów pętli informacyjnej (obsługuje pojedynczy łańcuch znaków lub listę łańcuchów znaków).
- `trusted_fbl_domains`: lista zaufanych domen pętli informacyjnej (obsługuje pojedynczy łańcuch znaków lub listę łańcuchów znaków).
- `bucket_resource_id`: numer zasobu powiązanego z koszem.
- `forward_http_listen`: adres nasłuchu usługi przekazywania HTTP (musi być poprawnym adresem gniazda).
- `forward_http_trust_proxy`: czy przekazywanie HTTP ufa nagłówkom proxy odwrotnej (łańcuch boolowski).
- `public_base_url`: publiczny URL bazowy (musi zaczynać się od `http://` lub `https://`).

## Zmienne środowiskowe

- `ANYDB_CONF_DIR`: określa ścieżkę do katalogu konfiguracyjnego; ma zastosowanie, gdy nie przekazano `--conf-dir` w wierszu poleceń; w przypadku braku ustawienia domyślnie odczytywane z `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: ustawia domyślne hasło superużytkownika PostgreSQL.
- Interfejs HTTP administracyjny nie odczytuje już zmiennych środowiskowych zawierających statyczne tokeny; użyj tokenów `adb1` wydanych przez `anydb init` lub `anydb recover-root`, przekazywanych w nagłówku `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
