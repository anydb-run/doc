# AnyDB-kontainerorkestrasie en plaaslike ontwikkelingsomgewing

Kontainerorkestrasiekonfigurasies om vinnig ’n AnyDB-demokluster en ’n alles-in-een-omgewing vir plaaslike ontwikkeling en foutopsporing op te rig, met monterings van aanhoudende datavolumes wat reg uit die boks werk en ingeboude toegang tot die administrasiekonsole.

## Die ontplooiingsbewaarplek kloon

Kloon die ontplooiingsgids uit die openbare bewaarplek vir kodehosting om dadelik te begin—jy hoef nie die volledige bronbewaarplek af te laai nie:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Op netwerke in China kan jy ook vanuit die AtomGit-bron kloon:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Gidsoorsig

- `.env.example`: Voorbeeld van ’n omgewingsveranderlike-lêer vir die demokluster, insluitend verstekbeeldetikette, gasheerpoorte wat aan die terugkoppeladres gekoppel is, en voorbeeld-aanmeldingsbesonderhede
- `docker-compose.yml`: Liggewig-orkestrasielêer vir die demokluster wat die metadataskeduleerder, sleutel-waarde-bergingsnodusse en hoofdiens agtereenvolgens begin
- `conf/anydb.nt`: Konfigurasiesjabloon vir die hoofdiens binne die kontainer, wat by verstek ingestel is om aan die skeduleerder binne dieselfde netwerk te koppel en poorte vir verenigbaarheidsprotokolle beskikbaar te stel
- `conf/pd.toml`: Konfigurasie vir die metadataskeduleerder met ’n enkele replika
- `conf/tikv.toml`: Konfigurasie vir verspreide berging met tweedegenerasie-koppelvlakke en TTL-gebaseerde opruiming geaktiveer
- `conf/pgadmin/servers.json`: Vooraf gekonfigureerde lys met parameters vir wagwoordlose aansluitings; aanmeldwagwoorde vir die agtergrondstelsel word outomaties deur middel van omgewingsveranderlikes ingespuit
- `dev/docker-compose.yml`: Orkestrasielêer vir plaaslike ontwikkeling en foutopsporing wat ’n konsolediens sonder aanmelding by die demokluster voeg
- `dev/up.js`: Eenklikskrip om sleutels en die stelseltaal te inisialiseer en daarna alle ontwikkelingsdienste te begin
- `dev/down.js`: Skrip om die ontwikkelingskluster te stop; plaaslike gidse vir aanhoudende data word by verstek behou

## Plaaslike ontwikkelingsomgewing met een klik

Ideaal vir alledaagse plaaslike ontwikkeling en integrasietoetsing; begin die metadatanodus, bergingsenjin, hoofdiens en ingeboude administrasiekonsole gelyktydig:

```bash
cd dev
./up.js
```

Die opstartskrip voer die volgende opstelling outomaties uit:

- By die eerste uitvoering genereer dit ’n plaaslike konfigurasielêer vir omgewingsinstellings wat slegs deur die huidige gebruiker gelees kan word, en skryf lukraak gegenereerde wagwoorde vir aansluitings by die agtergronddatabasis en kas daarin, sodat aanmeldingsbesonderhede nie in opdragreëlargumente of die bewaarplek se geskiedenis beland nie
- Dit identifiseer outomaties die UI-taal van die gasheerbedryfstelsel en skryf dit in die konsolvoorkeur, wat die behoefte uitskakel om tale handmatig te skakel of konsolaanmeldingskredensiale in te voer
- 'n Verbindingsinskrywing is reeds in die konsol geconfigureer, sodat jy die databasis- en tabelbestuurskoppelvlak direk kan oopmaak sonder om gasheeradresse of databasiswagwoorde handmatig in te vul
- Sodra die opstart voltooi is, word 'n blaaier outomaties in lessenaarsomgewings geloods om die konsol oop te maak, en alle protokolverbindingsopdragte saam met die kasietoegangswagwoord word afgedruk

Algemene parameterbeskrywings:

- `--pull`: Laai die nuutste beeld van die openbare register af voordat dit begin
- `--no-open`: Slaan die outomatiese opening van 'n blaaiervenster oor nadat die opstart en taalkonfigurasie voltooi is
- `--context`: Spesifiseer uitdruklik die houer-enjinkonteksnaam; indien weggelaat, word beskikbare daemons outomaties opgespoor
- `--lang`: Oorskryf die UI-taalcode handmatig; indien weggelaat, pas dit outomaties by die gasheerstelsel se taal

Stel die ontwikkelingskluster stop:

```bash
# Stop en verwyder slegs houers; volgehoue data en plaaslike wagwoordkonfigurasie word behou
./down.js

# Stop houers en maak ook die volgehoue datadirektorie skoon
./down.js --clean
```

## Begin die demonstrasiekluster

Die volgende orkestrasie is geskik vir minimale verifikasie of bedienersproeflopies, deur volgehoue direkteries uitdruklik aan die gasheer se werksgids te koppel:

1. Skep die volgehoue koppelgids en begin op die agtergrond:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Die gasheer-na-houer-datavolumekoppelings is soos volg:

- `./data/pd` word aan die skedulerhouer se gids `/pd-data` gekoppel en bewaar die klustertopologie en tydstempeltoestand volgehoue
- `./data/tikv` word aan die bergingshouer se gids `/tikv-data` gekoppel en bewaar die onderliggende sleutel-waarde-data en logboeke volgehoue

Die demonstrasie-orkestrasie bind standaard slegs aan die gasheer se lus-terug-adres en skakel wagwoordvrye plaaslike vinnigeproef-toegang via omgewingsvariabele in; om dit openlik bloot te stel of vir produksie te ontplooi, verwys na die voorbeeld-omgewingslêer om toegangskredensiale onafhanklik te configureer en die wagwoordvrye vlag te verwyder

3. Kontroleer die klustertoestand en ondersoek eindpunte:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Verbind met elke versoenbaarheidsprotokolpoort vir 'n proef:

```bash
# Verbind met die PostgreSQL-protokolpoort
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Skakel aan by die MariaDB-protokolpoort
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Skakel aan by die Valkey-protokolpoort
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Kontroleer skyfieskrifte, stop of herstel data:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Beeldbronkode en openbare vrystellings

Multiregistrargrondige liggewig-tydloopbeelde word verpak op grond van ’n Debian-minimum, onbevoegde dinamiese tydloopomgewing. Die ooreenstemmende bouskripte en beskrywerlêers word onderhou in die subgids vir houerverpakking van die hoofbronrepotoriesie: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) en [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
