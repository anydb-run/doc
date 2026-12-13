# AnyDB konténeres telepítése és lemezközi kiadás

Az AnyDB-hez több architektúrára készült konténerlemezképeket, helyi bemutató-orchestrációs klasztert és nyilvános kiadási eszközöket biztosít.

A lemezkép egy minimális dinamikus futásidejű alapon épül, így kompakt méretet és külső bővíthetőséget egyaránt kínál; használatba vétel után közvetlenül csatlakoztatható TiKV-klaszterhez a PostgreSQL-, MariaDB- és Valkey-protokollszolgáltatások kipróbálására.

## A könyvtárstruktúra ismertetője

- `.dockerignore`: a buildkontextus fehérlistája, amely csak a fordítási eredményeket és az alapértelmezett konfigurációs könyvtárat engedi át
- `.env`: a bemutató-orchestrációhoz használt alapértelmezett lemezképcímke- és gazdagépi portleképezési környezetváltozók
- `Dockerfile`: a több architektúrára készülő eredmények csomagolására szolgáló, könnyű futásidejű lemezkedefiníció
- `Dockerfile.source`: cross-compilation nélkül futtatható, önálló többlépcsős forráskód-build definíció
- `dist.js`: a Bun alapú, több architektúrára történő fordítási és nyilvános tárolóba való feltöltési szkript
- `docker-compose.yml`: egycsomópontos bemutatóklaszter-orchestrációs fájl, expliciten csatolt tartós adatkönyvtárral
- `conf/anydb.nt`: a konténeren belüli főszolgáltatás konfigurációs sablonja, amely alapértelmezés szerint ugyanazon a hálózaton lévő PD-csomópontokhoz csatlakozik
- `conf/pd.toml`: egy példányos PD-szolgáltatás konfigurációja
- `conf/tikv.toml`: a második generációs interfészt és TTL-t engedélyező TiKV-tárolókonfiguráció

## Lemezkepecselés és buildstratégia

- A futtatóalap az [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) nem privilégizált változatát használja: csak a minimális futásidejű dinamikus könyvtárakat és tanúsítványokat tartalmazza, a parancsértelmezőt és csomaggazdálkodót pedig eltávolítja. Ez csökkenti a méretet, miközben megőrzi a külső PostgreSQL-bővítmények dinamikus betöltésének lehetőségét.
- A fordítás során teljes linkelési optimalizálás, egységes fordítási egység, közvetlen kivétel-megszakítási stratégia és szimbólumlevágás lép életbe; a gazdagépen cross-compilation segítségével elkészült, két architektúrára szóló futtatható fájlokat közvetlenül az alaplemezképbe helyezik.
- Processorutasítások minimális szintjével kapcsolatban az asztali és szerverplatformoknak támogatniuk kell az AVX2- és AES-utasításkészleteket, a beágyazott és nagy sűrűségű szerverplatformoknak pedig a kiterjesztett titkosítási és vektorutasításokat.

## A bemutatóklaszter indítása

A következő orchestráció egyszerre indítja el a metadatagazdálkodási csomópontot, az elosztott kulcs-érték tároló csomópontot és a főszolgáltatást, a tartós adatkönyvtárat pedig közvetlenül a gazdagép munkakönyvtárához csatolja, így könnyen figyelhető a lemezre történő írás, az állapot pedig a konténer újrakészítése után is megmarad.

1. Hozzon létre tartós csatolási könyvtárat a gazdagépen, majd indítsa el háttérben a klasztert:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. A gazdagép és a konténer adagtárolói közötti leképezés a következő:

- `./data/pd` a `/pd-data` könyvtárhoz van csatolva a gazdálkodási csomóponton, a klaszter topológiájának és az időbélyeg-kihelyezési állapot tartós tárolására
- `./data/tikv` a `/tikv-data` könyvtárhoz van csatolva a tárolócsomóponton, az alacsonyabb réteg kulcs-érték adatainak és naplóinak tartós tárolására

3. Ellenőrizze a klaszter egészségállapotát és a beépített érzékelőpontokat:

```bash
# Megtekinti a konténerek futását és az egészség-ellenőrzés állapotát
docker compose ps

# Futtatja a beépített diagnosztikai eszközt, amely ellenőrzi a metadatacsomópont, a tárolómotor és a protokollfigyelő elérhetőségét
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Eléri a kezelőfelület egészség- és életjel-érzékelőpontjait
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Csatlakozzon a különféle protokollfigyelő portokhoz az olvasási és írási funkciók kipróbálásához:

```bash
# Csatlakozás a PostgreSQL-protokoll portjához
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Csatlakozás a MariaDB-protokoll portjához
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Csatlakozás a Valkey-protokoll portjához
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Nézze meg a tartós könyvtárakat, állítsa le és állítsa vissza az adatokat:

```bash
# Megtekinti a gazdagépen csatolt könyvtár tartós adagfájljait
ls -lh data/tikv data/pd

# Csak leállítja és leválasztja a konténereket, miközben megőrzi a gazdagép lemezen lévő adatokat a következő helyreállításhoz
docker compose down

# Új klaszter inicializálásakor törli a helyi adatkönyvtárat
rm -rf data/pd data/tikv
```

Ha a gazdagépen név szerint elkülönített démonkontextus van beállítva, adja hozzá a `--context` paramétert, vagy exportálja az ehöz tartozó környezetváltozót az orchestrációs parancs futtatása előtt.

## Fordítás és nyilvános kiadás

### Környezeti követelmények

- A kiadási szkript futtatásához szükséges Bun-futtatókörnyezet
- A szerszámláncban konfigurált, meghatározott verziójú éjszakai Rust-fordítóprogram és standardkönyvtár-forráskomponensek
- A több architektúrára történő cross-compilationhoz szükséges Zig és csomagoló buildelő
- A cél nyilvános lemezképtároló hitelesített bejelentkezésével már felkészült konténermotor-környezet

### Egyszerűsített kiadási folyamat

A konténerkönyvtárba lépve szükség szerint elvégezhető előnézet, hivatalos nyilvános feltöltés vagy helyi, egy architektúrára szóló ellenőrzés:

```bash
cd anydb/docker/anydb

# Előnézet: az észlelt kontextus, tárolónév, verziószám és a végrehajtandó parancsok sora
./dist.js --dry-run

# Cross-compilation a két architektúrára, vegyes listájú lemezkép készítése és feltöltése a nyilvános tárolóba
./dist.js

# Csak helyi build az aktuális architektúrára ellenőrzés céljából, nyilvános feltöltés nélkül
./dist.js --no-push --platforms linux/arm64
```

A gyakran használt szkriptopciók ismertetője:

- `--image`: felülírja a céllemezképtároló nevét; ha nincs megadva, először a környezetváltozót, majd az aktuálisan bejelentkezett fiók alapértelmezett tárolóját olvassa ki
- `--tag`: hozzáadja a közzéteendő lemezképcímke címkéjét; alapértelmezésben egyszerre kerül kiadásra a verziócímke, a verzió és commit-összefoglaló címke, valamint az alapértelmezett legújabb címke
- `--platforms`: felülírja a cél buildplatformok listáját; alapértelmezésben az általános személyi számítógépek és felhőszerverek processzorarchitektúráit tartalmazza
- `--glibc`: felülírja a cél alapkönyvtár minimális kompatibilitási verziófüggelékét
- `--context`: expliciten megadja a konténermotor kontextusnevét; ha nincs megadva, automatikusan végigkeresi az elérhető csomópontokat
- `--builder`: felülírja a több architektúrára építő buildelő példánévét
- `--skip-build`: átugorja a fordítóprogram buildelését, és közvetlenül az elérési útvonalban már meglévő kiadási eredményeket csomagolja újra
- `--no-push`: letiltja a nyilvános feltöltést; egyszintű build esetén az eredményeket közvetlenül a helyi lemezképtárolóba helyezi
- `--dry-run`: csak kiírja az elemzés eredményeit és a parancsrendtervet, anélkül, hogy valódi fordítást vagy lemezképfeltöltést indítana

### Önálló forráskódú többlépcsős build

Olyan folyamatos integrációs környezetben, ahol nincs előre telepített cross-compiler, a kódmunkaterület gyökérkönyvtárában futtatható a standard többlépcsős definíciófájl a csomagolás és feltöltés elvégzéséhez:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
