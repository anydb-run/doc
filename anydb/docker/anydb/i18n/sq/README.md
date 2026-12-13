# Implementimi me kontejnerë dhe publikimi i imazheve të AnyDB

Siguron imazhe kontejneri me shumë arkitektura për AnyDB, një klaster demonstrues lokal të orkestruar dhe mjete për publikimin në rrjetin publik.

Imazhet bazohen në një enkapsulim minimal të rrethit ekzekutues dinamik, duke balancuar madhësinë kompakte me aftësinë për zgjerime të jashtme; sapo të nisin, mund të lidhen me një klaster TiKV për të provuar shërbimet e protokolleve PostgreSQL, MariaDB dhe Valkey.

## Shpjegimi i skedarëve dhe direktorive

- `.dockerignore`: lista e bardhë e kontekstit të ndërtimit, lejon vetëm produktet e kompilimit dhe direktorinë e parazgjedhures së konfigurimit
- `.env`: variablat e mjedisit për etiketat parazgjedhure të imazheve dhe portat e mapuara te makina pritëse, të përdorura nga orkestrimi demonstrues
- `Dockerfile`: përkufizimi i imazhit të lehtë të rrethit ekzekutues për paketimin e produkteve me arkitektura të ndryshme
- `Dockerfile.source`: përkufizimi i ndërtimit të pavarur me shumë faza nga kodi burimor, për mjedise pa kompilues ndërkryqëzues
- `dist.js`: skripti i bazuar në Bun për kompilimin me arkitektura të ndryshme dhe ngarkimin në depozitën publike
- `docker-compose.yml`: skedari i orkestrimit për një klaster demonstrues me një nyje, me montim shprehës të direktorive të të dhënave të qëndrueshme
- `conf/anydb.nt`: modeli i konfigurimit për shërbimin kryesor brenda kontejnerit, i cili parazgjedhur lidhet me nyjet PD në të njëjtin rrjet
- `conf/pd.toml`: konfigurimi i shërbimit PD me një replikë
- `conf/tikv.toml`: konfigurimi i ruajtjes së TiKV me ndërfaqen e gjeneratës së dytë dhe TTL të aktivizuara

## Zgjedhja e imazhit dhe strategjia e ndërtimit

- Baza ekzekutuese përdor variantin pa privilegje të [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), duke ruajtur vetëm bibliotekat dinamike minimale të rrethit ekzekutues dhe certifikatat, duke hequr interpretuesin e komandave dhe menaxherin e paketave; kështu zvogëlohet madhësia, por ruhet aftësia për të ngarkuar dinamikisht zgjerime të jashtme PostgreSQL
- Gjatë kompilimit aktivizohen optimizimi i plotë i kohës së lidhjes, njësi e vetme kompilimi, politika e ndërprerjes së menjëhershme të përjashtimeve dhe prerja e simboleve; pas prodhimit të ekzekutuesve me dy arkitektura përmes kompilimit ndërkryqëzues në makinën pritëse, ata instalohen drejtpërdrejt në imazhin bazë
- Për bazën e udhëzimeve të procesorit, platformat e desktopit dhe të serverëve kërkojnë mbështetje për setet e udhëzimeve AVX2 dhe AES, ndërsa platformat e integruara dhe serverët me dendësi të lartë kërkojnë mbështetje për udhëzimet e kriptimit të zgjeruar dhe ato vektoriale

## Nisja e klasterit demonstrues

Orkestrimi i mëposhtëm do të nisë njëkohësisht nyjen e orkestrimit të metadatave, nyjen e ruajtjes së shpërndarë çelës-vlerë dhe shërbimin kryesor, dhe do të montojë direktorinë e të dhënave të qëndrueshme drejtpërdrejt në direktorinë e punës së makinës pritëse, për të lehtësuar vëzhgimin e shkrimeve në disk dhe ruajtjen e gjendjes pas rindërtimit të kontejnerit.

1. Krijoni direktorinë e montimit të qëndrueshëm në makinën pritëse dhe nisni klasterin në sfond:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Marrëdhënia e mapimit të vëllimeve të të dhënave ndërmjet makinës pritëse dhe kontejnerit është si më poshtë:

- `./data/pd` montohet në `/pd-data` të nyjes së orkestrimit, për ruajtje të qëndrueshme të topologjisë së klasterit dhe gjendjes së caktimit të vulave kohore
- `./data/tikv` montohet në `/tikv-data` të nyjes së ruajtjes, për ruajtje të qëndrueshme të çelësave-vlerave themelore dhe të dhënave të logut

3. Kontrolloni gjendjen e shëndetshme të klasterit dhe sondat e integruara:

```bash
# Shikoni gjendjen e ekzekutimit të kontejnerëve dhe kontrollet e shëndetit
docker compose ps

# Ekzekutoni mjetin e integruar të diagnostikimit për të verifikuar lidhshmërinë e nyjes së metadatave, motorit të ruajtjes dhe dëgjuesit të protokollit
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Qasuni sondave të shëndetit dhe të jetueshmërisë në anën administrative
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Lidhuni me portat e dëgjimit të protokolleve për të provuar leximin dhe shkrimin:

```bash
# Lidhuni me portën e protokollit PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Lidhuni me portën e protokollit MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Lidhuni me portën e protokollit Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Shikoni direktorinë e qëndrueshme, ndalni dhe rrishtoni të dhënat:

```bash
# Kontrolloni skedarët e të dhënave të qëndrueshme nën direktorinë e montuar të makinës pritëse
ls -lh data/tikv data/pd

# Ndaloni dhe çinstaloni vetëm kontejnerët, duke ruajtur të dhënat në diskun e makinës pritëse për rikuperimin e ardhshëm
docker compose down

# Kur nevojitet inicimi i ri i klasterit, pastroni direktorinë lokale të të dhënave
rm -rf data/pd data/tikv
```

Nëse makina pritëse ka aktivizuar një kontekst të emërtuar veçmas për proceset në sfond, shtoni parametrin `--context` ose eksportoni variablin përkatës të mjedisit përpara se të ekzekutoni komandën e orkestrimit.

## Kompilimi dhe publikimi në rrjetin publik

### Kërkesat e mjedisit

- Rrethi ekzekutues Bun i nevojshëm për ekzekutimin e skriptit të publikimit
- Konfigurimi i zinxhirit të veglave me versionin e caktuar të kompilatorit natë të Rust dhe komponentët e kodit burimor të bibliotekës standarde
- Zig dhe ndërtuesi paketues për kompilimin ndërkryqëzues me arkitektura të ndryshme
- Mjedisi i motorit të kontejnerëve me autentifikimin e kryer paraprakisht në depozitën publike të imazheve

### Procesi i publikimit me një komandë

Pasi të hyni në direktorinë e kontejnerit, mund të ekzekutoni, sipas nevojës, parashikimin, ngarkimin zyrtar në rrjetin publik ose verifikimin lokal me një arkitekturë:

```bash
cd anydb/docker/anydb

# Parashikoni kontekstin e zbuluar, emrin e depozitës, numrin e versionit dhe sekuencën e komandave për të ekzekutuar
./dist.js --dry-run

# Kompiloni ndërkryqëzues produktet me dy arkitektura, krijoni një imazh me listë të përzier dhe ngarkojeni në depozitën publike
./dist.js

# Ndërtoni vetëm në lokal imazhin për arkitekturën aktuale për verifikim, pa e ngarkuar në rrjetin publik
./dist.js --no-push --platforms linux/arm64
```

Shpjegimi i opsioneve të zakonshme të skriptit:

- `--image`: mbulon emrin e depozitës së imazhit të synuar; nëse nuk jepet, përparësi i jepet variablit të mjedisit ose depozitës parazgjedhure të llogarisë së aktualisht të lidhur
- `--tag`: shton etiketën e caktuar për imazhin e publikimit; në mungesë, publikohen njëkohësisht etiketa e versionit, etiketa e versionit me përmbledhje komiti dhe etiketa parazgjedhure e fundit
- `--platforms`: mbulon listën e platformave të synuara për ndërtim; parazgjedhur përfshin arkitekturat e zakonshme të procesorëve për kompjuterët personalë dhe serverët në cloud
- `--glibc`: mbulon prapashtesën e versionit minimal të përputhshmërisë së bibliotekës bazë të synuar
- `--context`: specifikon shprehimisht emrin e kontekstit të motorit të kontejnerëve; nëse nuk jepet, zbulon automatikisht një nga nyjet aktive
- `--builder`: mbulon emrin e instancës së ndërtuesit me shumë arkitektura
- `--skip-build`: anashkalon hapin e ndërtimit të kompilatorit dhe ripaketon drejtpërdrejt produktet ekzistuese të publikimit në direktorinë lokale të synuar
- `--no-push`: çaktivizon veprimin e ngarkimit në rrjetin publik; kur ndërtohet vetëm një platformë, imazhi instalohet drejtpërdrejt në bibliotekën lokale të imazheve
- `--dry-run`: vetëm printon rezultatet e analizës dhe planin e komandave, pa nisur kompilimin real apo ngarkimin e imazhit

### Ndërtimi i pavarur me shumë faza nga kodi burimor

Në një mjedis të integrimi të vazhdueshëm pa kompilues ndërkryqëzues të parainstaluar, mund të ekzekutoni skedarin standard me shumë faza në direktorinë rrënjë të hapësirës së punës së kodit për të përfunduar paketimin dhe ngarkimin:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
