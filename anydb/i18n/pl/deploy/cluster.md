# Klaster online

Przejście z pojedynczej maszyny do klastra online bez konieczności wymiany obrazu ani wprowadzania zewnętrznych komponentów koordynacji.

Wystarczy przygotować katalog konfiguracji [NestedText](https://nestedtext.org/) dla każdego hosta i umieścić go w `/etc/anydb`, aby wdrożyć symetryczny klaster wysokiej dostępności z trzema węzłami lub podzielić go dalej według ról w architekturę oddzielającą przechowywanie od obliczeń.

Środowisko online obsługuje jednocześnie dwie metody instalacji: pobranie binarnej paczki Linux z GitHub Releases i powierzenie jej zarządzaniu systemd lub bezpośrednie uruchomienie kontenera z oficjalnego obrazu Docker.

## Instalacja binarki (zalecane dla bare metal online)

Poniższy przykład pobiera archiwum dla odpowiedniej architektury z GitHub Releases i weryfikuje skróty SHA-256. Zastąp `VERSION` docelowym numerem wersji wydania (np. `v0.1.0`), a `ARCH` wartością `x86_64` lub `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Archiwum jest rozpakowywane do podkatalogu `anydb/`, aby nie zaśmiecać bieżącego katalogu roboczego. Struktura wewnętrzna jest następująca:

- `anydb/anydbd`: główny program po stronie serwera
- `anydb/anydb`: klient wiersza poleceń i narzędzia operacyjne
- `anydb/conf/`: domyślny katalog konfiguracji pojedynczej maszyny (zawiera `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: szablon jednostki usługi systemd
- `anydb/LICENSE`: licencja open source

Zainstaluj binarkę, katalog konfiguracji i jednostkę usługi systemd w ścieżkach systemowych oraz utwórz katalog danych:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

W środowisku produkcyjnym ustaw `ANYDB_POSTGRESQL_PASSWORD` za pomocą `/etc/default/anydb` lub pliku nadpisywania systemd (`sudo systemctl edit anydb`), aby uniknąć twardo zakodowania hasła w pliku jednostki; token administracyjny root tenanta `adb1` uzyskaj po pierwszym wdrożeniu za pomocą `anydb init`.

Znaczenie i wartości domyślne pól w plikach konfiguracji znajdziesz w [Referencji plików konfiguracji](./config.md).

## Planowanie portów i sieci

Poza portami zewnętrznymi (`5432`, `9000`, `9187`) komunikacja QUIC między węzłami zajmuje trzy kolejne porty UDP zaczynając od `peer_listen` (domyślnie `9200`–`9202`).

Przed wdrożeniem otwórz tę grupę portów UDP w firewalu sieci wewnętrznej klastra.

`admin_listen` zapewnia sprawdzenie stanu, metryki monitoringu i interfejs administracyjny; w środowisku online przypisz go do adresu sieci wewnętrznej lub lokalnego, aby uniknąć bezpośredniego wystawienia do internetu publicznego.

## Scenariusz 1: symetryczny klaster wysokiej dostępności z trzema węzłami

Zakładając, że trzy hosty w sieci wewnętrznej to odpowiednio `10.0.0.1` (węzeł 1), `10.0.0.2` (węzeł 2), `10.0.0.3` (węzeł 3), wspólnie tworzą one konsensus dowodów z trzema kopiami oraz pulę obiektów z kodem korekcji błędów `2+1`, tolerując awarię pojedynczego węzła bez utraty danych i przerwania usługi.

Na węźle 1 utwórz katalog konfiguracji `./conf` i zapisz następujące cztery pliki:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Na węźle 2 i węźle 3 użyj tego samego katalogu, zmieniając jedynie w `node.nt` wartości `node_id`, `admin_listen` i `peer_listen` odpowiednio na węzeł 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) i węzeł 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Uruchom usługę na trzech hostach za pomocą jednej z poniższych metod.

Metoda A: uruchomienie systemd na bare metal

Skopiuj konfigurację do `/etc/anydb`, zapisz hasło bazy danych w `/etc/default/anydb` i uruchom:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Możesz również zweryfikować komendę uruchomienia bezpośrednio w pierwszym planie:

```sh
anydbd --conf-dir /etc/anydb
```

Metoda B: uruchomienie kontenera Docker

Na każdym z trzech hostów zamontuj lokalne katalogi konfiguracji i danych, a następnie uruchom kontener w trybie sieci hosta:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Po uruchomieniu wszystkich trzech węzłów zweryfikuj gotowość węzłów i stan konsensusu dowodów:

Najpierw pobierz poświadczenia administracyjne z jednorazowego tokena root tenanta `adb1` w odpowiedzi węzła, a następnie wykonaj poniższe zapytania interfejsu administracyjnego.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

W tym momencie zapis danych do portu `5432` lub `9000` dowolnego węzła jest automatycznie trwały między węzłami dzięki routowaniu szarek i warstwie obiektów; po stronie biznesowej wystarczy podpiąć standardowy load balancer L4 przed frontem, aby zapewnić jednolity punkt dostępu.

## Scenariusz 2: klaster oddzielający przechowywanie od obliczeń według ról

Gdy przepustowość biznesowa nadal rośnie, można wdrożyć niezależnie warstwę przechowywania stanowego i bezstanowe wejście obliczeniowe, skalując każdą warstwę osobno.

- Niezależna bezstanowa brama protokołowa (np. węzeł 4 `10.0.0.4`):

  W `node.nt` wyłącz lokalne przechowywanie i konsensus, zachowaj tylko listę tras do klastra backendowego i umieść w katalogu konfiguracji wyłącznie `pg.nt` lub `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Niezależny węzeł asynchronicznego kompaktowania:

  Na maszynie niskich kosztów skonfiguruj `compact.nt` i uruchom `anydbd --roles compact` lub niezależny daemon `anydb-compactd`.

  Przenieś scalanie LSM i zbieranie śmieci (GC) z węzłów obsługi zapytań online.

- Wzmocnienie wzajemnym TLS między centrami danych:

  Przy komunikacji węzłów przez internet publiczny należy w sekcji `tls` w `node.nt` skonfigurować pełne `peer_ca_cert`, `peer_cert` i `peer_key`, aby włączyć wzajemną autoryzację i szyfrowanie QUIC między węzłami.

- Bezpośredni zapis na gołym NVMe w Linux:

  Produkcyjny węzeł magazynowy może zadeklarować ścieżkę gołego urządzenia blokowego w `nvme_li` w `obj.nt`.

  Przy pierwszym zainicjowaniu pustego gołego dysku należy za pomocą `--roles obj --init-raw-cluster <32-hex identyfikator klastra> --init-raw-device <główny_nr_urządzenia:poboczny_nr_urządzenia:liczba_bajtów>` jawnie zatwierdzić tożsamość urządzenia, aby uniknąć przypadkowego zapisania na dysk systemowy.

## Kolejne kroki

- [Inicjalizacja i zarządzanie poświadczeniami](./init.md): jednolita inicjalizacja wszystkich silników na węzłach klastra za pomocą `admin_uds` i `anydb init`.
- [Aktywacja i uprawnienia PostgreSQL](../pg/provision.md): łączenie z bazą danych, zarządzanie zasobami wielu organizacji, korzystanie z wbudowanych rozszerzeń i sprawdzanie zużycia.
- [Aktywacja i wdrożenie magazynu obiektowego](../storage/provision.md): uzyskiwanie kluczy dostępu i odczyt/zapis obiektów przez AWS CLI lub SDK.
- [Rozszerzanie online i operowanie magazynem obiektowym](../storage/ops.md): wstępna kontrola, hot-skalowanie, kierowanie ruchu według wag i eleganckie opróżnianie.
- [Aktywacja i wdrożenie środowiska wykonawczego funkcji](../fn/provision.md): wdrażanie funkcji, zarządzanie kluczami i konfigurowanie triggerów.
- [Referencja plików konfiguracji](./config.md): pełny opis wszystkich plików konfiguracji `.nt` i zmiennych środowiskowych.
- [Przegląd architektury](../arch/overview.md): Zapoznaj się z projektowaniem warstwowym, zarządzaniem wielo-tenantowym oraz integracją poszczególnych warstw (por. [Warstwa magazynu obiektowego](../arch/storage.md) i [Warstwa bazy danych relacyjnych](../arch/db.md)).
