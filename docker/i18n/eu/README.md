# AnyDB Kontainer Orkestrazioa eta Garapen Lokal Ingurunea

Kontainer orkestrazioaren konfigurazioak, AnyDB demo klusterra azkar abiarazteko eta garapen lokal eta arazketa ingurune integrala sortzeko, datu-lenboko iraungarrien muntaketa prest eginda eta kudeaketa konsolera sarbidea barneratuta.

## Zezeztapen Biltokia Klonatzea

Biltoki publikoko koderakoan zezeztapen direktorioa klonatu, berehala hasi ahal izateko—iturburu biltoko osorik deskargatzeak ez du behar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Txinako sareetan, AtomGit iturburua klonatzea ere badago aukeran:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Direktorioaren Ikuspegia

- `.env.example`: Demo klusterrako ingurune aldagai fitxategi adibidea, irudi etiketa lehenetsiak, ostalaritza loopback-mapa portuak eta kredentzial adibideak barne
- `docker-compose.yml`: Demo klusterrako argi-orkestrazio fitxategia, metadatu planifikatzailea, gako-balio biltegiratze nodak eta zerbitzu nagusia sekuentziaz abiarazten dituena
- `conf/anydb.nt`: Kontaineraren barruko zerbitzu nagusiaren konfigurazio txantiloia, lehenespenez sare beraren barruko planifikatzailearekin konektatzeko konfiguratua eta konpatibiltasun protokolo portuak argitzeko
- `conf/pd.toml`: Kopuru bakarreko metadatu planifikatzailearen konfigurazioa
- `conf/tikv.toml`: Biltegiratze banatutako konfigurazioa, bigarren belaunaldiko interfaziekin eta TTL oinarriko garbipena gaituta
- `conf/pgadmin/servers.json`: Pasahitz gabe konektatzeko aurrez konfiguratutako parametro zerrenda; atzeko planoaren sarbide pasahitzak ingurune aldagaien bidez automatikoki injeztatzen dira
- `dev/docker-compose.yml`: Demo klusterraren gainean sarrera-zerbitzu bat gehitzen duen garapen lokal eta arazketa orkestrazio fitxategia
- `dev/up.js`: Gakoak eta sistemaren hizkuntza inicializatzeko, gero garapen zerbitzu guztiak abiarazteko, klik bakarreko scripta
- `dev/down.js`: Garapen klusterra gelditzeko scripta; tokiko datu iraungarriko direktorioak lehenespenez gordetzen dira

## Klik Bakarreko Garapen Lokal Ingurunea

Eguneroko garapen lokal eta integrazio probentzarako ideala; metadatu nodoa, biltegiratze motorra, zerbitzu nagusia eta kudeaketa konsolu barneratua aldi berean abiarazten ditu:

```bash
cd dev
./up.js
```

Abiarazte scriptak automatikoki egiten du honako konfigurazioa:

- Lehen abiadan, erabiltzaile unikoak irakur ditzakeen ingurune konfigurazio fitxategi lokal bat sortzen du, atzeko planoaren datu basearen eta cacheko konekta pasahitzak ausaz sortuta idaztuz, kredentzialak komando lerroko argumentuetatik edo biltokiaren historiatik urruntzeko
- Automatikoki detektatzen du ostalariaren eraginketa-sistemaren interfaziaren hizkuntza eta kontsolaren preferentzietan idazten du; horrela, ez da beharrezkoa hizkuntzak eskuz aldatzea edo kontsolarako sarrera-kredentzialak sartzea
- Konexio-sarrera bat aurrez konfiguraturik dago kontsolean, beraz, zuzenean ireki daiteke datu-basearen eta taulen kudeaketa-interfazea, ostalariaren helbideak edo datu-basearen pasahitzak eskuz bete beharrik gabe
- Abiarazpena amaitutakoan, nabigatzaile bat automatikoki abiarazten da mahaigaineko inguruneetan kontsola irekitzeko, eta protokoloetako konexio-agindu guztiak nahiz cache-rako sarbideko pasahitza inprimatzen dira

Parametro ohikoen deskribapenak:

- `--pull`: Deskargatu irudi berriena erregistro publikotik abiarazi aurretik
- `--no-open`: Ez abiarazi nabigatzaile-leiho bat automatikoki abiarazpena eta hizkuntza-konfigurazioa amaitu ondoren
- `--context`: Espezifikatu argi eta garbi edukiontzi-motorraren testuinguru-izena; aipatu ezean, dauden demonioak automatikoki detektatzen dira
- `--lang`: Interfaziaren hizkuntza-kodea eskuz gainidatzi; aipatu ezean, ostalari-sistemaren hizkuntzarekin automatikoki bat dator

Etendu garapen-klusterra:

```bash
# Etendu eta kendu edukiontiak soilik; datu iraunkorrak eta bertako pasahitzaren konfigurazioa mantentzen dira
./down.js

# Etendu edukiontiak eta garbitu datu iraunkorren direktorioa ere
./down.js --clean
```

## Demo-klusterra abiaraztea

Hurrengo orkestrazioa egokia da minimoko egiaztapenerako edo zerbitzariaren proba-ekimenetarako, eta datu iraunkorren direktorioak ostalariaren lan-direktorioan argi eta garbi muntatzen ditu:

1. Sortu muntaketa iraunkorreko direktorioa eta abiarazi atzealdean:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Ostalariaren eta edukiontziaren arteko datu-bolumenaren mapeamenduak honako hauek dira:

- `./data/pd` scheduler edukiontziaren `/pd-data` direktorioan muntatzen da, klusterreko topologia eta denbora-marken egoera iraunkortasunez gordetzeko
- `./data/tikv` storage edukiontziaren `/tikv-data` direktorioan muntatzen da, oinarrizko giltza-balio datuak eta erregistroak iraunkortasunez gordetzeko

Demo-orkestrazioak, lehenetsiz, ostalariaren loopback helbidearekin soilik lotzen da, eta ingurune-aldagaien bidez pasahitzik gabe bertatik azkar probatzeko sarbidea aktibatzen du; publikoki eskuragarri jartzeko edo ekoizpenerako instalatzeko, begiratu ingurune-fitxategiaren adibideari sarbide-kredentzialak bereizita konfiguratzeko eta pasahitzik gabeko ikurra kentzeko.

3. Kontrolatu klusterreko egoera eta egiaztatu amaiera-puntuak:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Lotu bateragarritasun-protokolo bakoitzaren atabira probatzeko:

```bash
# Lotu PostgreSQL protokoloaren atabira
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# MariaDBren protokoloaren atariari konektatu
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkeyren protokoloaren atariari konektatu
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Disko-idazketak egiaztatu, gelditu edo datuak berrezarri:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Irudiaren iturri-kodea eta argitalpen publikoak

Arkitektura anitzeko runtime-irudi arinak Debian minimoko pribilegiorik gabeko runtime-ingurune dinamikoan oinarrituta paketatzen dira. Dagozkion eraikuntza-eskriptuak eta deskribatzaile-fitxategiak iturri-repositorio nagusiaren edukiontzi-paketatzearen azpidirektorioan mantentzen dira: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) eta [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
