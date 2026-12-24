# Az AnyDB konténerek képmásának elkészítése és nyilvános közzététele

Az AnyDB-hoz több architektúrára kiterjedő konténerképmás-definíciókat, alapvető szolgáltatás-konfigurációkat, valamint automatizált fordítási és közzétételi eszközöket biztosít.

A képmás egy minimális, dinamikus futtatókörnyezeti alapon épül fel: méretét csökkentve ugyanakkor megőrzi a külső bővítménymodulok dinamikus betöltésének lehetőségét, és használatba vétel után közvetlenül csatlakoztatható elosztott kulcs-érték tárolóklaszterekhez kompatibilis protokollszolgáltatásokkal.

## A könyvtárstruktúra ismertetője

- `.dockerignore`: a buildkontextus fehérlistája, csak a keresztfordítási eredmények és az alapértelmezett konfigurációs könyvtár engedélyezettek
- `Dockerfile`: a több architektúrára készülő eredmények csomagolására szolgáló, könnyű futásidejű lemezkedefiníció
- `Dockerfile.source`: cross-compilation nélkül futtatható, önálló többlépcsős forráskód-build definíció
- `dist.js`: a Bun alapú, több architektúrára kiterjedő fordítási, nyilvános tárolóba történő közzétételi és összefoglalóoldal-szinkronizálási szkript
- `conf/anydb.nt`: a képmásba csomagolt alapértelmezett szerveroldali konfigurációs sablon

## A konténerklaszter gyors elindítása

A telepítési tároló a PD- és TiKV-leképezések összeállításáért és közzétételéért felelős. Az AnyDB-leképezés kizárólag a saját szerveroldalát, kliensét és alapértelmezett konfigurációit tartalmazza. A klaster elindításához elegendő klónozni a telepítési tárolót.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# A legegyszerűbb bemutatóklaster elindítása (az adatok a ./data/pd és a ./data/tikv könyvtárakban kerülnek mentésre)
./up.js

# Vagy egy, jelszó nélküli pgAdmin- és phpMyAdmin-konzolt tartalmazó, egyetlen lépésben elindítható helyi fejlesztői környezet elindítása (automatikusan alkalmazkodik a rendszer nyelvéhez)
./dev.js
```

Ha a GitHub nem érhető el, az AtomGit-címen is klonálható: `https://atomgit.com/anydb/docker.git`. A további könyvtárak és opciók leírása a [Konténer-telepítési repozitóriumban](https://github.com/anydb-run/docker) található.

## Lemezkepecselés és buildstratégia

- A futtatóalap az [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) nem privilégizált változatát használja, csak a minimális futtatóidő-dinamikus könyvtárakat és tanúsítványokat tartalmazza, a parancsmagyarázót és a csomagkezelőt elhagyva, ugyanakkor megőrizve a külső bővítmények dinamikus betöltésének lehetőségét
- A fordítás során teljes linkelési optimalizálás, egységes fordítási egység, közvetlen kivétel-megszakítási stratégia és szimbólumlevágás lép életbe; a gazdagépen cross-compilation segítségével elkészült, két architektúrára szóló futtatható fájlokat közvetlenül az alaplemezképbe helyezik.
- Processorutasítások minimális szintjével kapcsolatban az asztali és szerverplatformoknak támogatniuk kell az AVX2- és AES-utasításkészleteket, a beágyazott és nagy sűrűségű szerverplatformoknak pedig a kiterjesztett titkosítási és vektorutasításokat.

## Fordítás és nyilvános kiadás

### Környezeti követelmények

- A kiadási szkript futtatásához szükséges Bun-futtatókörnyezet
- A szerszámláncban konfigurált, meghatározott verziójú éjszakai Rust-fordítóprogram és standardkönyvtár-forráskomponensek
- A több architektúrára történő cross-compilationhoz szükséges Zig és csomagoló buildelő
- A cél nyilvános lemezképtároló hitelesített bejelentkezésével már felkészült konténermotor-környezet

### Egyszerűsített kiadási folyamat

A képmás csomagolási könyvtárába lépve igény szerint elvégezhető az előnézet, a hivatalos nyilvános közzététel, az összefoglalóoldal frissítése vagy a helyi, egy architektúrára vonatkozó ellenőrzés:

```bash
cd anydb/docker/anydb

# Előnézet: az észlelt kontextus, tárolónév, verziószám és a végrehajtandó parancsok sora
./dist.js --dry-run

# Két architektúrára kiterjedő keresztfordítási eredmények elkészítése, vegyes listás képmás létrehozása, nyilvános tárolóba történő közzététele és az angol nyelvű összefoglalóoldal szinkronizálása
./dist.js

# Csak a repozitórium angol nyelvű összefoglalóoldalának szinkronizálása a Docker Hubbal, a képmás fordítása és közzététele nélkül
./dist.js --readme-only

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
- `--readme`: explicit módon megadja a Docker Hub-repozitórium összefoglalóoldalának frissítéséhez használt dokumentáció elérési útját (alapértelmezés szerint előnyben részesíti a telepítési repozitórium gyökérdokumentumát, méretkorlát-túllépés esetén visszalép a beépített, kizárólag angol nyelvű forrásdokumentációra)
- `--readme-only`: kizárólag a Docker Hub-repozitórium összefoglalóoldalának szinkronizálása és frissítése, a fordítás és a képmás közzététele kihagyása
- `--no-readme`: A kép feltöltése után kihagyja a Docker Hub-tár leírásoldalának szinkronizálását
- `--dry-run`: csak kiírja az elemzés eredményeit és a parancsrendtervet, anélkül, hogy valódi fordítást vagy lemezképfeltöltést indítana

### Önálló forráskódú többlépcsős build

Olyan folyamatos integrációs környezetben, amelyben nincs előre telepített keresztkompilátor, a fő kódmunkaterület gyökérkönyvtárában futtatható a szabványos többlépcsős leírófájl a csomagolás és a feltöltés elvégzéséhez:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
