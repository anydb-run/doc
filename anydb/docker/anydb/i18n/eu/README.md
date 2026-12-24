# AnyDB kontainer-irudiaren eraikuntza eta sare publikoan argitaratzea

AnyDB-rako arkitektura anitzeko kontainer-irudien definizioak, oinarrizko zerbitzuen konfigurazioa eta konpilazio- eta bidalketa automatikoko tresnak eskaintzen ditu.

Irudia oinarrizko run-time dinamiko baten gainean sortzen da; tamaina murrizteaz gain, kanpoko hedapen-moduluak dinamikoki kargatzeko gaitasuna mantentzen du. Prest dago berehala kluster banatuetako gako-balio biltegiekin konektatzeko eta protokolo bateragarrietako zerbitzuak eskaintzeko.

## Zuzenbide-azalpenak

- `.dockerignore`: eraikuntza-testuinguruaren zerrenda onartua; arkitektura gurutzatuko emaitzak eta konfigurazio-direktorio estandarra baino ez ditu onartzen
- `Dockerfile`: Arkitektura arteko ostalen paketatzerako oin arinaren irudi-definizioa
- `Dockerfile.source`: Kruaz-kompilazio ingurune gabeentzako kode iturriko etapa anitzeko eraikuntza independentearen definizioa
- `dist.js`: Bun-en oinarritutako arkitektura anitzeko konpilazioa, sare publikoko biltegietara bidalketa eta azalpen-orriaren sinkronizazioa egiten dituen scripta
- `conf/anydb.nt`: irudian barne sartzen den zerbitzariaren konfigurazio-eredu estandarra

## Kontainer-klusterra azkar abiaraztea

Despliegune-biltegiak PD eta TiKV irudiak eraikitzeko eta argitaratzeko ardura du. AnyDB irudiak bere zerbitzaria, bezeroa eta konfigurazio lehenetsia bakarrik biltzen ditu. Despliegune-biltegia klonatzearekin klusterra abiarazteko nahikoa da.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Abiarazi erakustaldi-kluster sinpleena (datuak ./data/pd eta ./data/tikv direktorioetan gordetzen dira)
./up.js

# Edo abiarazi tokiko garapen-ingurune bat, klik bakar batez, pasahorurik gabeko pgAdmin eta phpMyAdmin kontsolekin (sistemaren hizkuntzara automatikoki egokitzen da)
./dev.js
```

GitHubera sartzeko aukerik ez badago, AtomGit helbidea erabil daiteke klonatzeko: `https://atomgit.com/anydb/docker.git`. Direktorio eta aukera gehiagoren azalpenak [kontainer-deployment biltegian](https://github.com/anydb-run/docker) ikus daitezke.

## Irudi-hautaketa eta eraikuntza-estrategia

- Run-time oinarria [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) bertsio pribilegiorik gabekoa da; run-timearen liburutegi dinamiko eta ziurtagiri minimoak baino ez ditu gordetzen, interpretatzaileak eta pakete-kudeatzaileak kenduz, baina kanpoko hedapenak dinamikoki kargatzeko gaitasuna mantenduz
- Konpilazioan, loturako optimizazio osoa, unitate bakarretako konpilazioa, abort zuzeneko erantzukizun estrategia eta sinboloen ariketa gaituta; ostalarrian kruaz-kompilazio bidez bi arkiteturako exekutatzaileak sortu eta zuzenean oinirritako irudira sartuta
- Prozesadore-instrukzio osasuna aldetik, mahaigain eta zerbitzari plataformek AVX2 eta AES instrukzio-multzoa egin behar dute; metatu eta dentsitate handiko zerbitzari plataformek zifratze zabaltua eta bektore instrukzio-multzoa egin behar dute

## Konpilatu eta sare publikora argitaratu

### Ingurunearen eskakizunak

- Argitaratze-eskriptea exekutatzeko behar den Bun run-timea
- Toolchain-a bertsio zehatz baten Rust gaueko konpiladorearen eta estandar-liburutegiaren iturri-osagaiak konfiguratzeko
- Arkitektura desberdinak zeharkatuz zeharkako konpilazioa egiteko Zig eta pakete-eraikitzailea
- Helburuko irudi publikoen biltegian autentifikazioa aldez aurretik amaitu duen kontainerraren motorraren ingurunea

### Klik bateko argitaratze-prozesua

Irudiaren paketatze-direktorioan sartu ondoren, beharren arabera egin daitezke aurrebista, sare publikora behin betiko bidalketa, azalpen-orria bakarrik eguneratzea edo tokiko arkitektura bakarreko egiaztapena:

```bash
cd anydb/docker/anydb

# Identifikatutako testuingurua, biltegiko izena, bertsio-zenbakia eta exekutatuko komando-sekuentzia aurrebistan
./dist.js --dry-run

# Arkitektura bikoitzeko emaitzak gurutzatuz konpilatu, zerrenda mistoko irudi bat sortu, sare publikoko biltegira bidali eta ingelesezko azalpen-orria sinkronizatu
./dist.js

# Biltegiko ingelesezko azalpen-orria bakarrik sinkronizatu Docker Hubera; ez da irudiaren konpilaziorik edo bidalketarik abiarazten
./dist.js --readme-only

# Tokian bakarrik egungo arkitekturaren irudia eraiki egiaztapenerako, sare publikora bultzatu gabe
./dist.js --no-push --platforms linux/arm64
```

Ohiko eskripte-aukeren azalpena:

- `--image`: Helburuko irudi-biltegiko izena gainidazteko; adierazi ezean, lehentasunez irakurri ingurune-aldagaia edo saioa duen kontuaren biltegi lehenetsia
- `--tag`: Argitaratutako irudiari etiketa zehatz bat gehitzeko; balio lehenetsian, bertsio-eta, bertsioa-plus-commit-laburpen-eta lehenetsitako azken etiketak argitaratzen dira
- `--platforms`: Helburuko eraikuntza-plataformen zerrenda gainidazteko; lehenetsiz, PC eta zerbitzari hodelu ohikoen prozesadore-arkitektura hartzen ditu barne
- `--glibc`: Helburuko oinarrizko liburutegiaren gutxieneko bertsio-kompatibilitatearen sufixa gainidazteko
- `--context`: Kontainerraren motorraren testuinguru-izena esplizituki zehazteko; adierazi ezean, aktibo dauden nodoak banan-banan detektatzen ditu automatikoki
- `--builder`: Arkitektura anitzeko eraikitzaile-instantziaren izena gainidazteko
- `--skip-build`: Konpiladorearen eraikuntza-urratsa saltatzeko, eta tokiko helburu-direktorioan dauden argitalpen-produktuak berrerabiliz berriro paketea sortzeko
- `--no-push`: Sare publikora bultzatzearen ekintza desaktibatzeko; plataforma bakarreko eraikuntzan, irudia zuzenean instalatzen da tokiko irudi-biltegian
- `--readme`: Docker Hub-eko biltegiko azalpen-orria eguneratzeko erabiliko den dokumentuaren bidea adierazten du argi eta garbi (lehenetsita, deployment-biltegiko erroko dokumentua erabiltzen da; luzera-muga gaindituz gero, barneko iturri-ingelesezko dokumentura itzultzen da)
- `--readme-only`: Docker Hub-eko biltegiko azalpen-orria bakarrik sinkronizatu eta eguneratu; konpilazioa eta irudiaren bidalketa saltatzen ditu
- `--no-readme`: irudia bidali ondoren, Docker Hub-eko biltegiko azalpen-orriaren sinkronizazioa saltatzen du
- `--dry-run`: Azterketaren emaitzak eta aginduen plana bakarrik inprimatzeko, benetako konpilaziorik edo irudi-bultzatzerik abiarazi gabe

### Iturri-kodearen eraikuntza fase anitzeko independentea

Aurreinstalaturiko arkitektura-gurutzatuko konpilagailerik gabeko integrazio jarraituko inguruneetan, kode-laneko eremu nagusiaren erroan exekutatu daiteke etapak anitzeko deskribapen-estandarra, paketatzea eta bidalketa osatz

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
