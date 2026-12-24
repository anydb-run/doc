# Ndërtimi i imazheve kontejneresh AnyDB dhe publikimi në rrjetin publik

Ofrojnë përkufizime imazhesh kontejnerish me shumë arkitektura për AnyDB, konfigurime shërbimesh bazë dhe mjetet automatizuese të kompilimit dhe shtyrjes.

Imazhi është paketuar mbi një bazë runtime dinamike minimale, duke zvogëluar madhësinë por duke ruajtur aftësinë e ngarkimit dinamik të moduleve të jashtme të zgjerimeve; menjëherë pas vendosjes mund të lidhet me klusterë depozitimi çelës-çifte të shpërndarë dhe ofron shërbime protokollash të përshtatshme.

## Shpjegimi i skedarëve dhe direktorive

- `.dockerignore`: lista e bardhë e kontekstit të ndërtimit, që lejon vetëm produktet e kompilimit kryqezor dhe direktoratët e konfigurimeve parazgjedhje
- `Dockerfile`: përkufizimi i imazhit të lehtë të rrethit ekzekutues për paketimin e produkteve me arkitektura të ndryshme
- `Dockerfile.source`: përkufizimi i ndërtimit të pavarur me shumë faza nga kodi burimor, për mjedise pa kompilues ndërkryqëzues
- `dist.js`: skripti i kompilimit me shumë arkitektura bazuar në Bun, shtyrjes në magazinën publike dhe sinkronizimit të faqes së përmbjedhjes
- `conf/anydb.nt`: modeli i konfigurimit parazgjedhje të serverit, i paketuar në imazh

## Fillim i shpejtë i klusterit të kontejnerëve

Repozitori i deploy-it përgjegjet për ndërtimin dhe publikimin e imazheve të PD dhe TiKV. Imazhi i AnyDB paketon vetëm anën server, klientin dhe konfigurimet standarde të tij. Mjafton të klononi repozitorin e deploy-it për të nisur klasterin.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Nisni klasterin demonstrues më të thjeshtë (të dhënat ruhen në ./data/pd dhe ./data/tikv)
./up.js

# Ose nisni mjedisin lokal të zhvillimit me një klikim, me konsola pgAdmin dhe phpMyAdmin pa fjalëkalim (përshtatet automatikisht me gjuhën e sistemit)
./dev.js
```

Nëse GitHub nuk është i arritshëm, mund të klononi duke përdorur adresën e AtomGit: `https://atomgit.com/anydb/docker.git`. Për detaje më të hollësishme për direktorët dhe opsionet, shihni [depozitën e deploy-imit me kontejner](https://github.com/anydb-run/docker).

## Zgjedhja e imazhit dhe strategjia e ndërtimit

- Baza e ekzekutimit përdor variantin pa privilegje të [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), duke ruajtur vetëm bibliotekat dinamike minimale të kohës së ekzekutimit dhe certifikatat, duke hequr interpretuesin e komandave dhe menaxherin e paketave, por duke ruajtur aftësinë për ngarkim dinamik të zgjerimeve të jashtme
- Gjatë kompilimit aktivizohen optimizimi i plotë i kohës së lidhjes, njësi e vetme kompilimi, politika e ndërprerjes së menjëhershme të përjashtimeve dhe prerja e simboleve; pas prodhimit të ekzekutuesve me dy arkitektura përmes kompilimit ndërkryqëzues në makinën pritëse, ata instalohen drejtpërdrejt në imazhin bazë
- Për bazën e udhëzimeve të procesorit, platformat e desktopit dhe të serverëve kërkojnë mbështetje për setet e udhëzimeve AVX2 dhe AES, ndërsa platformat e integruara dhe serverët me dendësi të lartë kërkojnë mbështetje për udhëzimet e kriptimit të zgjeruar dhe ato vektoriale

## Kompilimi dhe publikimi në rrjetin publik

### Kërkesat e mjedisit

- Rrethi ekzekutues Bun i nevojshëm për ekzekutimin e skriptit të publikimit
- Konfigurimi i zinxhirit të veglave me versionin e caktuar të kompilatorit natë të Rust dhe komponentët e kodit burimor të bibliotekës standarde
- Zig dhe ndërtuesi paketues për kompilimin ndërkryqëzues me arkitektura të ndryshme
- Mjedisi i motorit të kontejnerëve me autentifikimin e kryer paraprakisht në depozitën publike të imazheve

### Procesi i publikimit me një komandë

Pas hyrjes në direktorinë e paketimit të imazhit, mund të ekzekutoni sipas nevojës: paraprak, dërgim zyrtar në rrjetin publik, vetëm përditësim faqes së përshkrimit, ose verifikim vendor për një arkitekturë të vetme:

```bash
cd anydb/docker/anydb

# Parashikoni kontekstin e zbuluar, emrin e depozitës, numrin e versionit dhe sekuencën e komandave për të ekzekutuar
./dist.js --dry-run

# Kompilim kryqëzues për dy arkitektura, krijim i imazhi me manifest të përzier, dërgim në depozitën publike dhe sinkronizim i faqes së përshkrimit në anglisht
./dist.js

# Vetëm sinkronizim i faqes së përshkrimit në anglisht të depozitës te Docker Hub, pa ngritje të kompilimit dhe dërgimit të imazhit
./dist.js --readme-only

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
- `--readme`: Përcakton qartë rrugën e dokumentit për përditësimin e faqes së përshkrimit të depozitës së Docker Hub (parazgjedhja përdor dokumentin rrënjë të depozitës së deploy-imit; te kufiri kalohet te dokumenti burimor i integruar, plotësisht në anglisht)
- `--readme-only`: Vetëm sinkronizim i përditësimit të faqes së përshkrimit të depozitës së Docker Hub, duke anashkaluar kompilimin dhe dërgimin e imazhit
- `--no-readme`: Pas dërgimit të imazhit, anashkalohet sinkronizimi i faqes së përshkrimit të depozitës së Docker Hub
- `--dry-run`: vetëm printon rezultatet e analizës dhe planin e komandave, pa nisur kompilimin real apo ngarkimin e imazhit

### Ndërtimi i pavarur me shumë faza nga kodi burimor

Në një mjedis CI pa kompilues kryqëzues të parapërgatitur, mund të ekzekutoni skedarin standard me shumë faza në rrënjën e hapësirës së punës së kodit kryesor për të përfunduar paketimin dhe dërgimin:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
