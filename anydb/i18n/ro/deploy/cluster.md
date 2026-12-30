# Cluster în producție

De la un singur nod la un cluster în producție, fără a înlocui imaginea sau a introduce componente externe de coordonare.

Este suficient să pregătiți un director de configurare [NestedText](https://nestedtext.org/) pentru fiecare gazdă și să îl amplasați la `/etc/anydb` pentru a deploya un cluster simetric de înaltă disponibilitate cu trei noduri, sau pentru a separa ulterior arhitectura pe roluri într-o arhitectură de separare stocare-calcul.

Mediul de producție susține simultan două metode de instalare: descărcarea pachetului binar Linux prin GitHub Releases și preluarea în custodie de systemd, sau rularea directă a containerului cu imaginea Docker oficială.

## Instalare binare (recomandat pentru bare-metal în producție)

Următorul exemplu descarcă arhiva corespunzătoare arhitecturii din GitHub Releases și verifică sumarul SHA-256; înlocuiți `VERSION` cu numărul de versiune al eliberării țintă (de ex. `v0.1.0`) și `ARCH` cu `x86_64` sau `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Arhiva se decomprimă în mod uniform în subdirectorul `anydb/`, pentru a evita poluarea directorului de lucru curent; structura internă este următoarea:

- `anydb/anydbd`: programul principal al serverului.
- `anydb/anydb`: client pe linia de comandă și unelte de exploatare.
- `anydb/conf/`: directorul de configurare implicit pentru un singur nod (conține `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`).
- `anydb/anydb.service`: șablon de unitate de serviciu systemd.
- `anydb/LICENSE`: licența open-source.

Instalați binarele, directorul de configurare și unitatea de serviciu systemd în căile de sistem și creați directorul de date:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

În mediul de producție, configurați `ANYDB_POSTGRESQL_PASSWORD` prin `/etc/default/anydb` sau printr-un fișier de suprascere systemd (`sudo systemctl edit anydb`), pentru a evita codificarea parolei în fișierul unității; tokenul de administrare al chiriașului rădăcină `adb1` se obține prin `anydb init` după prima implementare.

Semnificația și valorile implicite ale câmpurilor din fiecare fișier de configurare se găsesc în [Referința fișierelor de configurare](./config.md).

## Planificare porturi și rețea

Pe lângă porturile externe (`5432`, `9000`, `9187`), comunicarea QUIC între noduri ocupă trei porturi UDP consecutive începând de la `peer_listen` (implicit `9200` până la `9202`).

Înainte de implementare, permiteți în firewall-ul rețelei interne a clusterului această serie de porturi UDP.

`admin_listen` oferă verificări de sănătate, metrici de monitorizare și interfață de administrare; în mediul de producție, legați-l la o adresă internă sau locală, pentru a evita expunerea directă pe rețeaua publică.

## Scenariul 1: Cluster simetric de înaltă disponibilitate cu trei noduri

Se presupun trei gazde pe rețeaua internă: `10.0.0.1` (nodul 1), `10.0.0.2` (nodul 2), `10.0.0.3` (nodul 3), care formează împreună un consens cu martor pe trei replici și o piscină de obiecte cu cod erasure `2+1`, tolerând căderea unui singur nod fără pierdere de date și fără întreruperea serviciului.

Creați pe nodul 1 directorul de configurare `./conf` și scrieți următoarele patru fișiere:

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

Pe nodul 2 și nodul 3 folosiți același director, modificând doar în `node.nt` valorile `node_id`, `admin_listen` și `peer_listen` pentru nodul 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) și nodul 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Porniți serviciul pe cele trei gazde folosind oricare dintre metodele de mai jos.

Metoda A: pornire pe bare-metal prin systemd.

Copiați configurarea la `/etc/anydb`, scrieți parola bazei de date în `/etc/default/anydb`, apoi porniți:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Puteți, de asemenea, verifica comanda de pornire direct în prim-plan:

```sh
anydbd --conf-dir /etc/anydb
```

Metoda B: pornire container Docker.

Pe fiecare dintre cele trei gazde, atașați directorul local de configurare și cel de date, apoi porniți containerul în modul de rețea al gazdei:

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

După pornirea tuturor celor trei noduri, verificați starea de gata și starea consensului cu martori:

Obțineți mai întâi acreditările de administrare din tokenul unic de chiriaș rădăcină `adb1` din răspunsul nodului, apoi executați următoarele interogări ale interfeței de administrare.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

La acest moment, scrierea datelor pe portul `5432` sau `9000` al oricărui nod va fi persistată automat între noduri prin rutarea pe fragmente și stratul de obiecte; pe partea de aplicație, este suficient să conectați un echilibror de încărcare clasic pe stratul 4 la frontal pentru a oferi un punct de intrare unificat.

## Scenariul 2: Cluster cu separare stocare-calcul, divizat pe roluri

Pe măsură ce debitul aplicației continuă să crească, stocarea cu stare și punctul de intrare pe calcul fără stare pot fi implementate separat, cu extindere/reducere independentă pe fiecare strat.

- Portal de protocol fără stare, independent (de ex. nodul 4 `10.0.0.4`):

  În `node.nt`, dezactivați stocarea locală și consensul, păstrând doar lista de rutare către clusterul de backend, și plasați în directorul de configurare doar `pg.nt` sau `s3.nt`.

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

- Nod independent de compactare asincronă:

  Configurați `compact.nt` pe o mașină de cost redus și rulați `anydbd --roles compact` sau demonul independent `anydb-compactd`.

  Mutați unificarea LSM și colectarea gunoiului în afara nodurilor de interogare online.

- Întărire TLS bidirecțional între centre de date:

  Când nodurile se comunică peste rețeaua publică, trebuie configurați integral `peer_ca_cert`, `peer_cert` și `peer_key` în secțiunea `tls` din `node.nt`, pentru a activa autentificarea bidirecțională și criptarea QUIC între noduri.

- Scriere directă pe NVMe brut în Linux:

  Nodurile de stocare din producție pot declara calea dispozitivului de bloc brut în `nvme_li` din `obj.nt`.

  La prima inițializare a unui disc brut gol, trebuie aprobat explicit identificatorul dispozitivului prin `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, pentru a evita scrierea accidentală pe discul de sistem.

## Etapele următoare

- [Inițializare și managementul acreditărilor](./init.md): finalizați inițializarea unificată a tuturor motoarelor pe nodurile clusterului prin `admin_uds` și `anydb init`.
- [Activarea și permisiunile PostgreSQL](../pg/provision.md): conectarea la baza de date, gestionarea resurselor multi-organizație, utilizarea extensiilor încorporate și interogarea volumului de utilizare.
- [Activarea și implementarea stocării de obiecte](../storage/provision.md): obținerea cheilor de acces și citirea/scrierea obiectelor prin AWS CLI sau SDK.
- [Extindere online și exploatare stocare de obiecte](../storage/ops.md): verificare preliminară, extindere fierbinte, direcționare pe greutăți și golire grațioasă.
- [Activarea și implementarea runtime-ului de funcții](../fn/provision.md): implementarea funcțiilor, gestionarea cheilor și configurarea declanșatoarelor.
- [Referința fișierelor de configurare](./config.md): consultați descrierea completă a tuturor fișierelor de configurare `.nt` și a variabilelor de mediu.
- [Prezentare generală a arhitecturii](../arch/overview.md): Înțelegeți designul pe straturi, guvernarea multi-tenant și modul de integrare a straturilor (a se vedea [Stratul de stocare de obiecte](../arch/storage.md) și [Stratul de baze de date relaționale](../arch/db.md)).
