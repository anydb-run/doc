# Kontejnizirano razmještanje i objavljivanje slika AnyDB

Obavljamo višearhitekturne kontejnerske slike za AnyDB, lokalni demonstracijski orkestrirani klaster te alate za objavljivanje na javnoj mreži.

Slike su zasnovane na minimalnom dinamičkom runtimeu, a istovremeno osiguravaju kompaktan volumen i mogućnost vanjske proširenosti. Odmah nakon postavljanja mogu se povezati s TiKV klasterom radi isprobavanja usluga protokola PostgreSQL, MariaDB i Valkey.

## Objašnjenje direktorija

- `.dockerignore`: bijela lista konteksta izgradnje, propušta isključivo kompilacijske artefakte i zadani direktorij konfiguracije
- `.env`: varijable okruženja za zadane oznake slika i portove preslikane na domaći stroj koje koristi demo orkestracija
- `Dockerfile`: definicija lagane izvršne slike namijenjena pakiranju artefakata za više arhitektura
- `Dockerfile.source`: definicija samostalne višefazne gradnje iz izvora za okruženja bez prekrstnog kompajlera
- `dist.js`: skripta na temelju Buna za prekrstno kompajliranje i slanje u javno skladište
- `docker-compose.yml`: orkestracijska datoteka demo klastera s jednim čvorom, s eksplicitnim montiranjem perzistentnog direktorija podataka
- `conf/anydb.nt`: predložak konfiguracije glavnog servisa u kontejneru, po zadani se povezuje s PD čvorom u istoj mreži
- `conf/pd.toml`: konfiguracija PD servisa s jednom kopijom
- `conf/tikv.toml`: konfiguracija TiKV pohrane s omogućenim sučeljima druge generacije i TTL

## Odabir slika i strategija izgradnje

- Temelj za izvođenje koristi nepodrećenu varijantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), koja zadržava isključivo minimalne dinamičke knjižnice za vrijeme izvođenja i certifikate, uklanjajući tumač naredbi i upravitelj paketa; čime se smanjuje veličina uz zadržavanje mogućnosti dinamičkog učitavanja vanjskih PostgreSQL ekstenzija
- Tijekom kompajliranja omogućuje se potpuna optimizacija u vremenu veze, pojedinačna jedinica kompajliranja, izravna strategija prekida i skraćivanje simbola; nakon prekrstnog kompajliranja na domaćem stroju izvedene izvršive datoteke za dvije arhitekture izravno se upakiraju u temeljnu sliku
- Što se tiče osnovne naredbene linije procesora, desktop i server platforme zahtijevaju podršku AVX2 i AES naredbenog skupa, a ugrađene i visokogustoćne server platforme zahtijevaju podršku proširenog šifriranja i vektorskih naredbenih skupova

## Pokretanje demo klastera

Sljedeća orkestracija istovremeno pokreće čvor za raspoređivanje metapodataka, distribuirani ključ-vrijednost pohranski čvor i glavni servis, te perzistentni direktorij podataka izravno montira na radni direktorij domaćeg stroja, čime se olakšava praćenje upisa na disk i zadržavanje stanja nakon ponovne izgradnje kontejnera.

1. Kreiranje perzistentnog montiranog direktorija na domaćem stroju i pokretanje klastera u pozadini:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Odnos preslikavanja volumena domaćeg stroja i kontejnera:

- `./data/pd` montira se na `/pd-data` čvoru za raspoređivanje, za perzistentno spremanje topologije klastera i stanja dodjele vremenskih žigova
- `./data/tikv` montira se na `/tikv-data` pohranskog čvora, za perzistentno spremanje temeljnih ključ-vrijednost podataka i zapisa dnevnika

3. Provjera statusa zdravstvenog stanja klastera i ugrađenih detekcijskih sonda:

```bash
# Pregled statusa izvođenja i zdravstvenih provjera kontejnera
docker compose ps

# Izvođenje ugrađenog dijagnostičkog alata, provjera povezanosti čvora metapodataka, pohranskog mehanizma i slušanja protokola
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Prikaz sonda za zdravlje i dostupnost upravljačkog sučelja
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Povezivanje s portovima za slušanje različitih protokola radi čitanja i pisanja:

```bash
# Povezivanje s PostgreSQL protokolnim portom
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Povezivanje s MariaDB protokolnim portom
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Povezivanje s Valkey protokolnim portom
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Prikaz perzistentnog direktorija, zaustavljanje i resetiranje podataka:

```bash
# Provjera perzistentnih datoteka podataka u montiranom direktoriju domaćeg stroja
ls -lh data/tikv data/pd

# Samo zaustavljanje i odmontiranje kontejnera, zadržavanje podataka na disku domaćeg stroja za sljedeću obnovu
docker compose down

# Prije potrebe za potpuno novom inicijalizacijom klastera očistite lokalni direktorij podataka
rm -rf data/pd data/tikv
```

Ako je na domaćem stroju aktiviran kontekst demona s zasebnim imenom, dodajte `--context` parametar ili izvezite odgovarajuću varijablu okruženja prije pokretanja orkestracijske naredbe.

## Kompajliranje i objava na javno

### Zahtjevi okruženja

- Bun okruženje za izvođenje potrebno za pokretanje skripte za objavu
- Postavke alatnog lanca specificiraju noćnu verziju Rust kompajlera i komponentu izvora standardne knjižnice
- Zig i omotač graditelja za prekrstno kompajliranje između arhitektura
- Kontejnersko okruženje s unaprijed dovršenom autenticiranjem i prijavom na ciljno javno skladište slika

### Jednoklikni proces objave

Nakon ulaska u kontejnerski direktorij, po potrebi izvršite pregled, formalno slanje na javno ili lokalnu jednoarhitekturnu provjeru:

```bash
cd anydb/docker/anydb

# Pregled prepoznatog konteksta, imena skladišta, brojke verzije i niza naredbi za izvršenje
./dist.js --dry-run

# Prekrstno kompajliranje artefakata za dvije arhitekture, izrada hibridne manifest slike i slanje u javno skladište
./dist.js

# Izgradnja samo lokalno za trenutnu arhitekturu radi provjere, bez slanja na javno
./dist.js --no-push --platforms linux/arm64
```

Objašnjenje često korištenih opcija skripte:

- `--image`: prekriva ime ciljanog skladišta slika; ako nije proslijeđeno, prioritetno se čita varijabla okruženja ili zadano skladište trenutno prijavljenog računa
- `--tag`: dodaje određenu oznaku slike za objavu; zadano istovremeno objavljuje verzionu oznaku, oznaku verzije s sažetkom commita i zadanu najnoviju oznaku
- `--platforms`: prekriva popis ciljnih platformi za izgradnju; zadano pokriva česte arhitekture procesora osobnih računala i oblacyjnych servera
- `--glibc`: prekriva najnižu kompatibilnu verziju sufixa temeljne knjižnice
- `--context`: eksplicitno specificira ime konteksta kontejnerskog inženja; ako nije proslijeđen, automatski se detektiraju aktivni čvorovi
- `--builder`: prekriva ime instancije graditelja za više arhitektura
- `--skip-build`: preskače korak kompajliranja, izravno ponovno upakira postojeće izdavanje iz lokalnog ciljanog direktorija
- `--no-push`: onemogućuje radnju slanja na javno; pri izgradnji za jednu platformu izravno se upakira u lokalnu zbirku slika
- `--dry-run`: ispisuje samo rezultat analize i plan naredbi, bez pokretanja stvarnog kompajliranja ili slanja slika

### Samostalna višefazna gradnja iz izvora

U CI okruženju bez unaprijed instaliranog prekrstnog kompajlera, u korijenskom direktoriju radnog prostora koda može se pokrenuti standardna višefazna opisi datoteka za pakiranje i slanje:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
