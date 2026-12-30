# Éles klaszter

Átmigrálás egyetlen gépről éles klaszterre, image-cseré vagy külső koordinációs komponens bevezetése nélkül.

Minden host számára egy [NestedText](https://nestedtext.org/) konfigurációs könyvtár elkészítése és a `/etc/anydb` útvonalra másolása elegendő háromcsomós szimmetrikus high-availability klaszter üzemeltetéséhez, vagy szerepek szerint szétválasztott tárolás-számítás elválasztású architektúra megvalósításához.

Az éles környezet mindkét telepítési módot támogatja: Linux bináris csomag letöltése a GitHub Releases oldaláról és systemd által üzemeltetése, vagy hivatalos Docker image használatával konténer futtatása.

## Bináris telepítése (ajánlott éles bare-metalhez)

Az alábbi példa a GitHub Releases oldalról tölti le a megfelelő architektúrához tartozó csomagot, és ellenőrzi a SHA-256 digestet. Helyettesítse a `VERSION`-t a célkiadás verziószámal (pl. `v0.1.0`), az `ARCH`-t pedig `x86_64`-re vagy `aarch64`-ra:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

A csomag egy `anydb/` alkönyvtárra kerül kibontásra, hogy ne szennyezze a jelenlegi munkakönyvtárat. A belső szerkezet a következő:

- `anydb/anydbd`: a szerver főprogramja
- `anydb/anydb`: parancssori kliens és üzemeltető eszköz
- `anydb/conf/`: az alapértelmezett egység-üzemeltetésű konfigurációs könyvtár (tartalmazza a `node.nt`, `obj.nt`, `pg.nt` és `s3.nt` fájlokat)
- `anydb/anydb.service`: systemd szolgáltatási sablon
- `anydb/LICENSE`: nyílt forráskódú licenc

Binárisok, konfigurációs könyvtár és systemd szolgáltatási sablon telepítése rendszerútvonalakra, valamint adatkönyvtár létrehozása:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Éles környezetben a `ANYDB_POSTGRESQL_PASSWORD` beállítása a `/etc/default/anydb` vagy systemd felülíró fájl (`sudo systemctl edit anydb`) segítségével történjen, elkerülve a jelszó a szolgáltatásfájlba való beágyazását; a gyökértanú `adb1` adminisztratív tokenjét az első telepítés után az `anydb init` paranccsal szerezze meg.

A konfigurációs fájlok mezőinek jelentése és alapértelmezett értéke a [Konfigurációs fájlok kézikönyve](./config.md) dokumentumban található.

## Portok és hálózati tervezés

A külső portok (`5432`, `9000`, `9187`) mellett a csomópontok közötti QUIC kommunikáció a `peer_listen`-től kezdődő három egymást követő UDP portot foglal el (alapértelmezetten `9200` és `9202` között).

Telepítés előtt nyissa meg a klaszter belső hálózati tűzfalán az említett UDP-portokat.

Az `admin_listen` health checkhez, figyelő mutatókhoz és adminisztrációs interfészhez szolgál; éles környezetben belső hálózati vagy helyi címhez kösse, ne tegye közvetlenül a nyilvános internetre.

## 1. forgatókönyv: Háromcsomós szimmetrikus high-availability klaszter

Tegyük fel, hogy három belső hálózati host: `10.0.0.1` (1. csomópont), `10.0.0.2` (2. csomópont) és `10.0.0.3` (3. csomópont) közösen háromszoros másolatú tanú-alapú konszenzust és `2+1` erasure code objektumtárat alkot, amely egy csomópont leállását is tolerálja adatvesztés és szolgáltatásmegszakadás nélkül.

A 1. csomóponton hozza létre a `./conf` konfigurációs könyvtárat, és írja be az alábbi négy fájlt:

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

A 2. és 3. csomóponton ugyanazt a könyvtárat használja, csak a `node.nt`-ben a `node_id`, `admin_listen` és `peer_listen` értékeket módosítsa 2. csomóponthoz (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) és 3. csomóponthoz (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

A három hoston a szolgáltatást az alábbi módszerek bármelyikével indíthatja el.

A mód: bare-metal systemd indítás

Másolja a konfigurációt a `/etc/anydb` útvonalra, írja be a `/etc/default/anydb` fájlba az adatbázis-jelszót, majd indítsa el a szolgáltatást:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Az indítási parancs ellenőrzéséhez közvetlenül előtérben is futtathatja:

```sh
anydbd --conf-dir /etc/anydb
```

B mód: Docker konténer indítás

A három hoston külön-külön csatlakoztassa a helyi konfigurációs és adatkönyvtárat, majd host hálózati módban indítsa el a konténert:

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

Mindhárom csomópont elindulása után ellenőrizze a csomópontok készenlét- és tanú-alapú konszenzus-állapotát:

Először szerezze meg az adminisztrációs hitelesítő adatokat a csomópont-válaszban található egyszeri `adb1` gyökértanú-tokenből, majd futtassa az alábbi adminisztrációs interfész-levélkérdéseket.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Ekkor bármelyik csomópont `5432` vagy `9000` portjára írt adat a shard routing és az objektumréteg révén automatikusan csomópontok közötti tartósításon megy keresztül; az üzleti oldalon egy szokásos 4. szintű terheléselosztó csatolása elöl egységes belépési pontot biztosít a külső felhasználók számára.

## 2. forgatókönyv: Szerepek szerint szétválasztott tárolás-számítás elválasztású klaszter

Amikor az üzleti áteresztőképesség tovább nő, a státuszt tároló réteget és a státuszmentes számító belépési pontot külön telepítheti, minden réteg önállóan skálázható.

- Független státuszmentes protokoll-kapu (pl. 4. csomópont `10.0.0.4`):

  A `node.nt`-ben kapcsolja ki a helyi tárolást és a konszenzust, csak a hátsó klaszterre mutató útválasztási listát tárolja, és a konfigurációs könyvtárban kizárólag a `pg.nt` vagy `s3.nt` fájlt helyezze el.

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

- Független aszinkron tömörítési csomópont:

  Alacsony költségű gépen állítsa be a `compact.nt`-t, futtassa az `anydbd --roles compact` parancsot vagy a különálló `anydb-compactd` daemon-t.

  Az LSM-egyesítés és a hullámtakarítás kiszállítása az online lekérdezési csomópontokról.

- Központok közötti kölcsönös TLS-megerősítés:

  Amikor a csomópontok a nyilvános interneten kommunikálnak, a `node.nt` `tls` szekciójában kötelező a teljes `peer_ca_cert`, `peer_cert` és `peer_key` konfigurálása a csomópontok közötti QUIC-kölcsönös hitelesítés és titkosítás engedélyezéséhez.

- Linux natív NVMe közvetlen írás:

  Éles tároló csomóponton a `obj.nt` `nvme_li` mezőjében nyilatkoztatható a nyers block-eszköz útvonala.

  Üres nyers lemez első inicializálásakor a `--roles obj --init-raw-cluster <32 hex karakteres klaszterazonosító> --init-raw-device <főeszköznem:alsóeszköznem:byteok>` paranccsal kell egyértelműen megerősíteni az eszköz azonosítását, hogy elkerülhető a rendszerlemez véletlen felülírása.

## További lépések

- [Inicializálás és hitelesítéskezelés](./init.md): a klaszter csomópontjain az `admin_uds` és az `anydb init` segítségével végezhető el a teljes motor egységes inicializálása.
- [PostgreSQL aktiválása és jogosultságok](../pg/provision.md): adatbázis-csatlakozás, több szervezeti egység erőforrásainak kezelése, beépített kiterjesztések használata és használati adatok lekérdezése.
- [Objektumtárolás aktiválása és telepítése](../storage/provision.md): hozzáférési kulcsok beszerzése és objektumok olvasása-írása AWS CLI vagy SDK segítségével.
- [Objektumtárolás online bővítése és üzemeltetése](../storage/ops.md): előzetes ellenőrzés, forró bővítés, súlyozott forgalomirányítás és szabályozott kiürítés.
- [Függvényfutási környezet aktiválása és telepítése](../fn/provision.md): függvények telepítése, kulcsok kezelése és trigger-konfiguráció.
- [Konfigurációs fájlok kézikönyve](./config.md): minden `.nt` konfigurációs fájl és környezeti változó teljes leírása.
- [Architektúra áttekintése](../arch/overview.md): a rétegesített tervezés, a többbérlős governance és a rétegek integrációs módjának megismerése (részletek: [Objektumtárolási réteg](../arch/storage.md) és [Relációs adatbázis-réteg](../arch/db.md)).
