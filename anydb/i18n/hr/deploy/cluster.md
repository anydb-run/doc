# Produkcijski klaster

Prijelaz s jednog čvora na produkcijski klaster ne zahtijeva zamjenu slika niti uvodenje vanjskih koordinacijskih komponenti.

Dovoljno je za svaki host pripremiti direktorij [NestedText](https://nestedtext.org/) konfiguracije i smjestiti ga u `/etc/anydb` te je moguće rasporediti simetrični klaster visoke dostupnosti od tri čvora ili ga dalje podijeliti po ulogama u arhitekturu s odvojenim pohranjivanjem i računanjem.

Produkcijsko okruženje podržava dvije metode instalacije: preuzimanje Linux binarnog paketa putem GitHub Releases i povjeravanje sustavu systemd, ili izravno pokretanje kontejnera pomoću službene Docker slike.

## Instalacija binarnog programa (preporuka: gola hardverska instalacija u produkciji)

Sljedeći primjer preuzima arhivu za odговarajuću arhitekturu s GitHub Releases i provjerava SHA-256 sažetak; zamijenite `VERSION` željenom verzijom izdanja (npr. `v0.1.0`), a `ARCH` zamijenite s `x86_64` ili `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Arhive se ujednačeno raspakiraju u poddirektorij `anydb/`, čime se izbjegava zagađivanje trenutnog radnog direktorija; unutrašnja struktura je sljedeća:

- `anydb/anydbd`: glavni poslužiteljski program
- `anydb/anydb`: upravljačka vrsta i alat za održavanje
- `anydb/conf/`: zadani direktorij konfiguracije za jedan čvor (uključuje `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: predložak jedrinke usluge za systemd
- `anydb/LICENSE`: dozvola s otvorenim izvorom

Instalirajte binarne, direktorij konfiguracije i jedrinke usluge za systemd u sustavske putanje te kreirajte podatkovni direktorij:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

U produkcijskom okruženju postavite `ANYDB_POSTGRESQL_PASSWORD` putem `/etc/default/anydb` ili override datoteke za systemd (`sudo systemctl edit anydb`) kako biste izbjegli hardkodiranje lozinke u jedrinku datoteku; upravljački token korijenskog tenanta `adb1` dobijte putem `anydb init` nakon prvog raspoređivanja.

Značenje i zadane vrijednosti polja u konfiguracijskim datotekama vidi u [Priručniku za konfiguracijske datoteke](./config.md).

## Planiranje portova i mreže

Osim vanjskih portova (`5432`, `9000`, `9187`), QUIC komunikacija između čvorova zauzima tri uzastopna UDP porta, počevši od `peer_listen` (zadano od `9200` do `9202`).

Prije raspoređivanja otvorite ovu skupinu UDP portova na unutarnjem firewallu klastera.

`admin_listen` osigurava zdravstvene provjere, metrike praćenja i upravljačko sučelje; u produkciji vezite na adresu interne mreže ili lokalnog hosta kako biste izbjegli izravnu izloženost javnom internetu.

## Scenarij 1: Simetrični klaster visoke dostupnosti od tri čvora

Pretpostavimo da su tri hosta na internoj mreži `10.0.0.1` (čvor 1), `10.0.0.2` (čvor 2) i `10.0.0.3` (čvor 3) zajedno čine sustav trostruke replikacije s konsenzusom svjedoka i `2+1` kodom ispravljanja grešaka za bazen objekata; klaster podnosi pad jednog čvora bez gubitka podataka i prekida usluge.

Na čvoru 1 kreirajte direktorij konfiguracije `./conf` i upišite sljedeće četiri datoteke:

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

Na čvoru 2 i čvoru 3 koristite isti direktorij, mijenjajući u `node.nt` samo vrijednosti za `node_id`, `admin_listen` i `peer_listen` u skladu s čvorom 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) i čvorom 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Na svim tri hosta pokrenite uslugu bilo kojom od sljedećih metoda.

Metoda A: pokretanje na golom hardveru putem systemd-a

Kopirajte konfiguraciju u `/etc/anydb`, zapišite lozinku baze podataka u `/etc/default/anydb` i pokrenite:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Pokretanje možete izravno provjeriti i u prvom planu:

```sh
anydbd --conf-dir /etc/anydb
```

Metoda B: pokretanje Docker kontejnera

Na svakom od tri hosta povežite lokalne direktorije za konfiguraciju i podatke te pokrenite kontejner u host mrežnom načinu:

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

Nakon što se sva tri čvora pokrenu, provjerite spremnost čvorova i stanje konsenzusa svjedoka:

Prvo iz jednokratnog tokena korijenskog tenanta `adb1` u odzivu čvora preuzmite upravljačke vjerodajnice, a zatim izvršite sljedeće upite prema upravljačkom sučelju.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

U ovom trenutku pisanje podataka na port `5432` ili `9000` bilo kojeg čvora automatski se trajno pohranjuje na svim čvorovima putem routiranja po dijelovima i sloja objekata; na poslovnoj strani dovoljno je spregnuti uobičajeni L4 load balancer na prednjem kraju kako bi se pružio jedinstveni ulaz za korisnike.

## Scenarij 2: Klaster s odvojenim pohranjivanjem i računanjem po ulogama

Kada poslovni protok i nadalje raste, držljivi sloj pohrane i bezdržni ulaz za izračunavanje mogu se rasporediti odvojeno, s neovisnim skaliranjem svake razine.

- Neovisna bezdržna protokolna vrsta (npr. čvor 4 `10.0.0.4`):

  U `node.nt` onemogućite lokalnu pohranu i konsenzus, zadržavajući samo popis routova prema pozadinskom klasteru, te u direktorij konfiguracije smjestite samo `pg.nt` ili `s3.nt`.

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

- Neovisni asinkroni čvor za kompaktiranje:

  Na jeftinijem stroju konfigurirajte `compact.nt` i pokrenite `anydbd --roles compact` ili samostalni demon `anydb-compactd`.

  Iz online upitnih čvorova izmjestite spajanje LSM i oslobađanje neiskorištenog prostora.

- Dvostruko TLS pojačanje između podruma:

  Kada čvorovi komuniciraju preko javne mreže, u `tls` odjeljku `node.nt` morate konfigurirati potpune `peer_ca_cert`, `peer_cert` i `peer_key` za omogućivanje dvostruke autifikacije i šifriranja QUIC protokola između čvorova.

- Direktno pisanje na sirovi NVMe u Linuxu:

  Čvorovi za produkcijsku pohranu mogu u `nvme_li` unutar `obj.nt` deklarirati putanju do sirovog blokovskog uređaja.

  Prilikom prvog iniciranja praznog sirovog diska, morate putem `--roles obj --init-raw-cluster <32-znamenkasti heksadecimalni ID klastera> --init-raw-device <glavni brojač:sporedni brojač:bajtova>` izričito odobriti identitet uređaja kako biste izbjegli pogrešno pisanje na sustavski disk.

## Sljedeći koraci

- [Iniciranje i upravljanje vjerodajnicama](./init.md): na čvorovima klastera putem `admin_uds` i `anydb init` dovršite ujednočeno iniciranje svih engineova.
- [Otvorenje PostgreSQL i dozvole](../pg/provision.md): povezivanje s bazom, upravljanje resursima više organizacija, korištenje ugrađenih ekstenzija i upiti o potrošnji.
- [Otvorenje i raspoređivanje pohrane objekata](../storage/provision.md): dobivanje ključeva za pristup te čitanje i pisanje objekata putem AWS CLI-a ili SDK-a.
- [Online povećanje i održavanje pohrane objekata](../storage/ops.md): prethodne provjere, topološko povećanje, usmjeravanje prometa težinskim pravilima i uredno pražnjenje.
- [Otvorenje i raspoređivanje funkcija](../fn/provision.md): raspoređivanje funkcija, upravljanje ključevima i konfiguracija okidača.
- [Priručnik za konfiguracijske datoteke](./config.md): potpuni opis svih `.nt` konfiguracijskih datoteka i okolišnih varijabli.
- [Pregled arhitekture](../arch/overview.md): razumjeti slojeviti dizajn, upravljanje više najamnika i načine integracije slojeva (detaljnije: [Sloj objektnog skladišta](../arch/storage.md) i [Sloj relacijske baze podataka](../arch/db.md)).
