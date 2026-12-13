# AnyDB konténer-koordináció és helyi fejlesztési környezet

Konténer-koordinációs konfigurációk egy AnyDB bemutatóklaszter gyors elindításához és egy központi helyi fejlesztési és hibakeresési környezethez, előre beállított tartós adathordozó-meghajtásokkal és beépített rendszergazdai konzolhozzáféréssel.

## A telepítési tároló klónozása

Klónozza a telepítési könyvtárat a nyilvános kódtárolóból azonnali használatra – nincs szükség a teljes forráskódtároló letöltésére:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Kína alapú hálózatokon az AtomGit forrásból is klónozhat:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## A könyvtár áttekintése

- `.env.example`: A bemutatóklaszter példakörnyezeti változófájla, amely tartalmazza az alapértelmezett képmegjelöléseket, a gazdagép loopback-csatolt portjait és a minta hitelesítő adatokat
- `docker-compose.yml`: Könnyű demonstrációs klaszter-koordinációs fájl, amely sorrendben indítja el a metaadat-ütemezőt, a kulcs-érték tárolási csomópontokat és a fő szolgáltatást
- `conf/anydb.nt`: A konténeren belüli fő szolgáltatás konfigurációs sablonja, amely alapértelmezés szerint ugyanazon a hálózaton belüli ütemezőhöz kapcsolódik, és megnyitja a kompatibilitási protokoll portjait
- `conf/pd.toml`: Egyszálas metaadat-ütemező konfiguráció
- `conf/tikv.toml`: Elosztott tárolási konfiguráció második generációs interfészekkel és TTL-alapú tisztítással
- `conf/pgadmin/servers.json`: Előre konfigurált jelszó nélküli csatlakozási paraméterlista; a háttérrendszer bejelentkezési jelszavai automatikusan környezeti változókon keresztül kerülnek beinjekcióra
- `dev/docker-compose.yml`: Helyi fejlesztési és hibakeresési koordinációs fájl, amely a bemutatóklaszterhez egy bejelentkezés nélküli konzolszolgáltatást ad hozzá
- `dev/up.js`: Egykattintásos szkript a kulcsok és a rendszer nyelvének inicializálásához, majd az összes fejlesztési szolgáltatás elindításához
- `dev/down.js`: Szkript a fejlesztési klaszter leállításához; a helyi tartós adatkönyvtárak alapértelmezés szerint megmaradnak

## Egykattintásos helyi fejlesztési környezet

Ideális a mindennapi helyi fejlesztéshez és integrációs tesztekhez; egyszerre indítja el a metaadatcsomópontot, a tárolómotort, a fő szolgáltatást és a beépített rendszergazdai konzolt:

```bash
cd dev
./up.js
```

Az indítási szkript automatikusan elvégzi a következő beállításokat:

- Az első futtatás során létrehoz egy helyi környezeti konfigurációs fájlt, amelyet csak az aktuális felhasználó olvashat, és véletlenszerűen generált háttérrendszer-adatbázis- és gyorsítótár-csatlakozási jelszavakat ír bele, hogy a hitelesítő adatok ne kerüljenek parancssori argumentumokba vagy a tároló előzményeibe
- Automatikusan érzékeli a gazdagép operációs rendszerének felhasználói felületi nyelvét, és beírja a konzolbeállításokba, így megszűnik a nyelv kézi váltásának vagy a konzol-bejelentkezési adatok megadásának szükségessége
- Korábban beállított csatlakozási bejegyzés található a konzolban, így közvetlenül megnyithatja az adatbázis- és táblakezelő felületet anélkül, hogy kézzel megadná a gazdagép-címeket vagy az adatbázis-jelszavakat
- Az indítás befejezése után asztali környezetekben automatikusan megnyílik egy böngésző a konzolhoz, és kiírásra kerülnek az összes protokollcsatlakozási parancs, valamint a gyorsítótár-hozzáférési jelszó

Tudós parameter description: Wait, "Gyakori paraméterleírások:"

- `--pull`: Húzza le a legújabb képet a nyilvános tárolóból az indítás előtt
- `--no-open`: Ugrálja át a böngészőablak automatikus megnyitását az indítás és a nyelvbeállítás befejezése után
- `--context`: Kifejezetten adja meg a konténer-motor kontextusának nevét; elhagyása esetén az elérhető démonok automatikusan érzékelhetők
- `--lang`: Kézi módosítsa a felhasználói felület nyelvazonosítóját; elhagyása esetén automatikusan illeszkedik a gazdagép rendszerének nyelvéhez

Állítsa le a fejlesztési klasztert:

```bash
# Csak állítsa le és távolítsa el a konténereket; a tartós adatok és a helyi jelszóbeállítások megmaradnak
./down.js

# Állítsa le a konténereket, és törölje a tartós adatmappát is
./down.js --clean
```

## A bemutató klaszter elindítása

A következő orchesztráció minimális ellenőrzéshez vagy szerveres próbaüzemhez alkalmas, és kifejezetten a tartós mappákat csatolja a gazdagép munkakönyvtárához:

1. Hozza létre a tartós csatolási mappát, és indítsa el háttérben:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. A gazdagép és a konténer közötti adathangolások a következők:

- A ./data/pd a scheduler-konténer /pd-data könyvtárához van csatolva, és tartósan tárolja a klaszter topológiáját és időbélyeg-állapotát
- A ./data/tikv a storage-konténer /tikv-data könyvtárához van csatolva, és tartósan tárolja az alapvető kulcs-érték adatokat és naplókat

A bemutató orchesztráció alapértelmezés szerint csak a gazdagép loopback-címére kötődik, és környezetváltozók segítségével engedélyezi a jelszó nélküli helyi gyors próbaüzemet; nyilvános elérhetőséghez vagy termelési telepítéshez tekintse meg a példaként szolgáló környezetfájlt, hogy önállóan konfigurálja a hozzáférési hitelesítő adatokat, és távolítsa el a jelszó nélküli beállítást.

3. Ellenőrizze a klaszter állapotát, és vizsgálja meg a végpontokat:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Csatlakozzon az egyes kompatibilitási protokollportokhoz próbaüzemhez:

```bash
# Csatlakozzon a PostgreSQL-protokoll portjához
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Csatlakozás a MariaDB protokollportjához
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Csatlakozás a Valkey protokollportjához
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Lemezírási műveletek ellenőrzése, leállítás vagy adatok visszaállítása:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## A képek forráskódja és nyilvános kiadásai

A több architektúrához készült, könnyű futtatóképeket egy Debian alapú, minimális, nem rendszergazdai, dinamikus futtatókörnyezetre építve csomagoljuk. A kapcsolódó build-szkripteket és leírófájlokat a fő forrásrepozitórium konténer-csomagolási almappájában tartjuk nyilván: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) és [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
