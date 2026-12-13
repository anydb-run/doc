# AnyDB kontenera deplojo kaj bildpublikigo

Provizas plurarkitekturajn kontenerajn bildojn por AnyDB, lokan demonstracian orkestritan klustron kaj publikretan publikan ilaron.

La bildoj baziĝas sur minimuma dinamika rulumtempa enkapsulado, kun ekvilibro inter kompakteco kaj eksteraj etendoj; malfermante la skatelon, eblas konekti al TiKV-klustro kaj sperti la protokolservojn de PostgreSQL, MariaDB kaj Valkey.

## Kataloga priskribo

- `.dockerignore`: Permeslista de la konstrukonteksto, permesante nur la kompilaĵojn kaj la difaltan konfiguran dosierujon
- `.env`: Difaltaj etikedoj de la bildoj uzataj de la demonstracia orkestrado kaj miliecaj variabloj por gastigilaj mapitaj pordoj
- `Dockerfile`: Leĝera rulumtempa bilda difino por paki produktarojn tra pluraj arkitekturoj
- `Dockerfile.source`: Sendepa plurfaza fontkoda konstrua difino por medioj sen kruc-kompililo
- `dist.js`: Krucarkitektura kompilo kaj publi depozeja puŝskripto bazita sur Bun
- `docker-compose.yml`: Ununoda demonstracia klustra orkestra dosiero, eksplicite montanta daŭrajn datudosierujojn
- `conf/anydb.nt`: Konfigura ŝablono de la ĉefservo en la kontenero, difalte konektanta al PD-nodoj en la sama reto
- `conf/pd.toml`: Unukopia PD-serva konfiguro
- `conf/tikv.toml`: TiKV-stoka konfiguro kun duageneraciaj interfacoj kaj TTL ŝaltitaj

## Bildelektado kaj konstrustrategio

- La rulumbazo uzas la neprivilegian varianton de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), retenante nur minimumajn dinamikajn rulumtempajn bibliotekojn kaj atestilojn, forigante komandinterpretojn kaj pakaĵadministrilojn; tiel la volumo malpliiĝas, sed la kapablo dinamike ŝargi eksterajn PostgreSQL-etendojn restas
- En la kompila fazo aktivigas plenan ligationtempon optimiton, unuan kompilan union, rektan ĉesigadon de esceptoj kaj simbla trankondukon; post kruc-kompilado sur la gastigilo por produkti duarkitekturajn executeblaĵojn, tiujn rekte enmetas en la bazbildon
- Rilate la procesoran instrukcian bazon, desktopaj kaj servilaj platformoj postulas apogon de la AVX2- kaj AES-instrukciajaroj, dum enmetitaj kaj alte densecaj servilaj platformoj postulas apogon de estendita ĉifrado kaj vektoraj instrukciajaroj

## Lanĉi la demonstracian klustron

La sekvanta orkestrado samtempe lanĉos la metadatan disponan nodon, la distribuatan klucvaloran stoknodon kaj la ĉefservon, kaj montos la daŭrajn datudosierujojn rekte al la gastigila labora dosierujo, por ebligi observadon de diskaj skriboj kaj konservadon de la stato post la rekonstruo de konteneroj.

1. Krei la gastigilan daŭran montitan dosierujon kaj lanĉi la klustron fone:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. La mapo inter gastigilaj kaj konteneraj datuvolumoj estas jen:

- `./data/pd` montita al la dispona nodo `/pd-data`, por daŭre konservi la klustran topologion kaj la tempomarkan asignatan staton
- `./data/tikv` montita al la stoknodo `/tikv-data`, por daŭre konservi la subajn klucvalorajn kaj ĵurnalajn datumojn

3. Kontroli la klustran sanan staton kaj la enmetitajn sondilajn sondilojn:

```bash
# Rigi la konteneran funkcian kaj sanan kontrolstaton
docker compose ps

# Ruli la enmetitan diagnostikan ilaron, verifiki la konekteblecon de la metadatan nodon, la stokinĝenon kaj la protokolan aŭskultadon
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Aliĝi la administran sanan kaj vivan sondilon
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Konekti al la diversaj protokolaj aŭskultaj pordoj por skribo kaj legado:

```bash
# Konekti al la PostgreSQL-protokola pordo
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Konekti al la MariaDB-protokola pordo
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Konekti al la Valkey-protokola pordo
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Rigi la daŭrajn dosierujojn, haltigi kaj restarigi la datumojn:

```bash
# Kontroli la daŭrajn datumdosierojn sub la gastigila montita dosierujo
ls -lh data/tikv data/pd

# Nur haltigi kaj demonti la kontenerojn, konservante la gastigilan diskdatumon por la sekva restaŭro
docker compose down

# Por tute nova klastro, purigi la lokajn datudosierujojn
rm -rf data/pd data/tikv
```

Se la gastigilo uzas propranomeblan sendepan daemona kontekston, aldonu la `--context` argumenton aŭ eksportu la korespondan miliecan variablon antaŭ ruli la orkestrajn komandojn.

## Kompilo kaj publikigo al la publireto

### Meziaj postuloj

- La Bun-rulumtempo necesa por ruli la publikigan skripton
- La ilĉeno kun specife versio de la nokta Rust-kompililo kaj la normbiblioteka fontkoda komponaĵo
- Zig kaj kapsula konstruilo por krucarkitektura kompilo
- Kontenera enĝena medio kun antaŭe kompletigita aŭtentigo kaj ensalono al la celita publi bilda depozejo

### Unuklaka publikiga fluo

En la kontenera dosierujo, eblas laŭbezone plenumi antaŭrigardon, oficialan publikretan puŝon aŭ lokan unuarkaturan verifikon:

```bash
cd anydb/docker/anydb

# Antaŭrigardi la identigitan kontekston, depozejan nomon, versian numeron kaj la sekvon de komandoj por plenumo
./dist.js --dry-run

# Kruc-kompili duarkitekturajn produktarojn, krei miksitajn inventarajn bildojn kaj puŝi ilin al la publi depozejo
./dist.js

# Nur loka konstruado de la nuna arkitektura bildo por verifiko, sen publi puŝo
./dist.js --no-push --platforms linux/arm64
```

Priskribo de oftaj skriptaj opcioj:

- `--image`: Anstataŭigi la celan bilda depozejan nomon; se ne provizita, prioritate legi la miliecan variablon aŭ la difaltan depozelon de la ensalonta kontoo
- `--tag`: Aldoni specifitan etikedon por la publikigo; difalte samteme publikigi la versietikedon, la versio kun komitumresumo etikedon kaj la difaltan plejnovan etikedon
- `--platforms`: Anstataŭigi la celan konstrupatformliston; difalte kovrante komunajn personajn komputilojn kaj nublaj gastigiloj procesarkitekturojn
- `--glibc`: Anstataŭigi la celan minimuman kompatan version de la bazbiblioteko
- `--context`: Eksplicite indiki la konteneran enĝenan kontekstan nomon; se ne provizita, aŭtomate serĉi vivantajn nodojn unu post la alia
- `--builder`: Anstataŭigi la plurarkaturan konstruilan instacnomon
- `--skip-build`: Transiri la kompilan konstrufazon kaj rekte reuzi la ekzistantajn distribuajn produktarojn el la loka celudirektorio por repaki
- `--no-push`: Malŝalti la publikan puŝon; por unupatforma konstruo, rekte instali en la lokan bildaran arkivon
- `--dry-run`: Nur eldoni la analizrezultojn kaj la instrukcian planon, sen verda kompilo aŭ bildaran puŝo

### Sendepa fontkoda plurfaza konstruo

En sen antaŭinstala kruc-kompililo daŭra integriga medio, eblas ruli la standardan plurfazan priskribodosieron en la radikala fontkodlabora dosierujo por fini la pakaĵon kaj puŝon:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
