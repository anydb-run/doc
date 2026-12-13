# AnyDB-ren deployamendu kontainerizatua eta irudi-argitaldeta

AnyDB-rentzat arkitetura aniztako kontainer irudiak, demo-orrera lokalak eta argitaldeta publikoko tresnak eskaintzen ditu.

Irudia oin dinamiko minimalista baten oinarrian eraikitakoa da, tamaina txikia eta kanpoko hedapen-gaitasuna uztartzen dituena; TiKV taldearekin lotzeko prest dago, PostgreSQL, MariaDB eta Valkey protokolo-zerbitzuak esperimentatzeko.

## Zuzenbide-azalpenak

- `.dockerignore`: Eraikuntza-testuinguruko zerrenda zuria, konpilazio-ostaturik eta konfiguraio lehenetsi-direktorio soilik utzituta
- `.env`: Demo-orkerak erabiltzen dituen irudi-zenbaketa lehenetsiak eta ostalarri-portu-mapaketa ingurumen-aldagaiak
- `Dockerfile`: Arkitektura arteko ostalen paketatzerako oin arinaren irudi-definizioa
- `Dockerfile.source`: Kruaz-kompilazio ingurune gabeentzako kode iturriko etapa anitzeko eraikuntza independentearen definizioa
- `dist.js`: Bun oinarriko arkitetura arteko konpilazioa eta gordailu publikora push egiteko scripta
- `docker-compose.yml`: Nodo bakarreko demo-taldera oreratze-fitxategia, iraulen datu-direktorioak esplizituki muntatuta
- `conf/anydb.nt`: Kontainer barneko zerbitzu nagusiko konfiguraioa, berez sare bereko PD nodoarekin lotzeko
- `conf/pd.toml`: Kopiatu bakarreko PD zerbitzuaren konfiguraioa
- `conf/tikv.toml`: Bigarren belaunaldiko interfazeak eta TTL gaitutako TiKV bilketa-konfiguraioa

## Irudi-hautaketa eta eraikuntza-estrategia

- Denbora erabilerako oinarria [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) bertsio ez-privilegiatua da, oin dinamiko liburuak eta ziurtagiriak soilik mantenduta, aginte-interpretatzaileak eta paketa-kudeatzaileak kenduta; tamaina txikitzeaz gain, kanpoko PostgreSQL hedapenak dinamikoki kargatzeko gaitasuna mantentzen du
- Konpilazioan, loturako optimizazio osoa, unitate bakarretako konpilazioa, abort zuzeneko erantzukizun estrategia eta sinboloen ariketa gaituta; ostalarrian kruaz-kompilazio bidez bi arkiteturako exekutatzaileak sortu eta zuzenean oinirritako irudira sartuta
- Prozesadore-instrukzio osasuna aldetik, mahaigain eta zerbitzari plataformek AVX2 eta AES instrukzio-multzoa egin behar dute; metatu eta dentsitate handiko zerbitzari plataformek zifratze zabaltua eta bektore instrukzio-multzoa egin behar dute

## Demo-taldera abiarazi

Hurrengo orereketa metadata zuzendaritza-nodoak, banatutako tekla-balio bilketa nodoak eta zerbitzu nagusia aldi berean abiatuko ditu, iraulen datu-direktorioak ostalarri-lan-eremura zuzenean muntatuz, disko idazketak behatzeko eta kontainera berriro eraikitzean egoera mantentzeko.

1. Ostalarriko iraulen muntazio-direktorioak sortu eta atzealdean taldera abiarazi:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Ostalarri eta kontainer arteko datu-balio-mapaketa honako hau da:

- `./data/pd` zuzendaritza-nodoaren `/pd-data`-n muntatuta, talde-topologia eta ordu-marka banaketa egoera iraun-biltzeko
- `./data/tikv` bilketa-nodoaren `/tikv-data`-n muntatuta, oinarriko tekla-balioa eta erregistro-datua iraun-biltzeko

3. Talde-saaskun-egoera eta barneko detekzio-proba egiaztatu:

```bash
# Kontaineren martxan dagoen eta saaskun-egiaztapen egoera ikusi
docker compose ps

# Barneko diagnostika tresnak exekutatu, metadata-nodoen, bilketa-motorearen eta protokolo entzunariaren konexioa egiaztatzeko
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Kudeaketa aldeko saaskun eta bizia probak sar
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Protokoro entzun portu bakoitza konektatu irakurketa eta idazketa esperientzia lortzeko:

```bash
# PostgreSQL protokoro portua konektatu
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB protokoloaren ataka konektatzeko
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protokoloaren ataka konektatzeko
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Datu iraunkorren direktorioa ikusteko, geldiarazteko eta berrezartzeko:

```bash
# Ostalariaren muntatutako direktorioan dauden datu iraunkorren fitxategiak egiaztatzeko
ls -lh data/tikv data/pd

# Kontainerra geldiarazi eta kendu soilik, ostalariaren diskoan dauden datuak hurrengo berreskurapenerako gordetzen
docker compose down

# Klusterra guztiz berri abiarazi behar denean, datu lokalaren direktorioa garbitu
rm -rf data/pd data/tikv
```

Ostalariak izen bereiziko daemon-testuingurua aktibatuta badu, gehitu `--context` parametroa edo esportatu dagokion ingurune-aldagaia orkestrazio-komandoa exekutatu aurretik.

## Konpilatu eta sare publikora argitaratu

### Ingurunearen eskakizunak

- Argitaratze-eskriptea exekutatzeko behar den Bun run-timea
- Toolchain-a bertsio zehatz baten Rust gaueko konpiladorearen eta estandar-liburutegiaren iturri-osagaiak konfiguratzeko
- Arkitektura desberdinak zeharkatuz zeharkako konpilazioa egiteko Zig eta pakete-eraikitzailea
- Helburuko irudi publikoen biltegian autentifikazioa aldez aurretik amaitu duen kontainerraren motorraren ingurunea

### Klik bateko argitaratze-prozesua

Kontainerraren direktorioan sartu ondoren, beharrenez egin ahal da aurrebista, sare publikora bultzatze ofiziala edo tokiko arkitektura bakarreko egiaztapena:

```bash
cd anydb/docker/anydb

# Identifikatutako testuingurua, biltegiko izena, bertsio-zenbakia eta exekutatuko komando-sekuentzia aurrebistan
./dist.js --dry-run

# Bi arkitekturako produktuak zeharkako konpilazioz sortu, zerrenda mistoko irudia prestatu eta sare publikoko biltegira bultzatu
./dist.js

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
- `--dry-run`: Azterketaren emaitzak eta aginduen plana bakarrik inprimatzeko, benetako konpilaziorik edo irudi-bultzatzerik abiarazi gabe

### Iturri-kodearen eraikuntza fase anitzeko independentea

Aurrez instalatutako zeharkako konpilagairik gabeko integrazio jarraituko inguruneetan, kode-laneko espazioko erro-direktorioan fase anitzeko deskribapen-fitxategi estandarra exekutatu daiteke paketea sortu eta bultzatzeko:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
