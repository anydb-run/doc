# Construirea și publicarea imaginii container AnyDB

Furnizează definiții de imagini container multi-arhitectură pentru AnyDB, configurații de servicii de bază și instrumente de compilare și publicare automată.

Imaginea este bazată pe o platformă de rulare dinamică minimală, care reduce dimensiunea, dar păstrează capacitatea de a încărca dinamic module de extensie externe. Este gata de utilizare pentru a se conecta la un cluster distribuit de stocare cheie-valoare și pentru a oferi servicii compatibile cu protocoalele standard.

## Descrierea structurii directorului

- `.dockerignore`: listă albă pentru contextul de construcție, permițând doar produsele de compilare încrucișată și directorul de configurații implicite
- `Dockerfile`: definiția imaginii de runtime ușoare pentru împachetarea produselor multi-arhitectură
- `Dockerfile.source`: definiția de construire multi-etapă din sursă, independentă, pentru medii fără compiler de cross-compilare
- `dist.js`: script bazat pe Bun pentru compilare multi-arhitectură, publicare în depozitul public și sincronizarea paginii de prezentare
- `conf/anydb.nt`: șablon de configurație implicită pentru server, inclus în imagine

## Pornirea rapidă a unui cluster de containere

Depozitul de implementare este responsabil pentru construirea și publicarea imaginilor PD și TiKV. Imaginea AnyDB include doar propriul server, clientul și configurațiile implicite. Puteți porni clusterul prin clonarea depozitului de implementare.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Porniți cel mai simplu cluster de demonstrație (datele sunt salvate în ./data/pd și ./data/tikv)
./up.js

# Sau porniți un mediu de dezvoltare locală cu un singur clic, care include consolele pgAdmin și phpMyAdmin fără parolă (se adaptează automat la limba sistemului)
./dev.js
```

Dacă nu puteți accesa GitHub, puteți clona folosind adresa AtomGit: `https://atomgit.com/anydb/docker.git`. Pentru mai multe detalii despre directoare și opțiuni, consultați [depozitul de implementare a containerelor](https://github.com/anydb-run/docker).

## Selectarea imaginii și strategia de construire

- Platforma de rulare utilizează varianta fără privilegii a [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), păstrând doar bibliotecile dinamice minime de rulare și certificatele, eliminând interpretorul de comenzi și managerul de pachete, dar menținând capacitatea de a încărca dinamic extensii externe
- La compilare se activează optimizarea completă la legare, unitate unică de compilare, strategia de excepție de tip abort direct și tăierea simbolurilor; pe gazdă, prin cross-compilare se produc binare dual-arhitectură, apoi sunt încorporate direct în imaginea de bază
- Din punctul de vedere al bazelinei de instrucțiuni de procesor, platformele desktop și server impun suport pentru seturile de instrucțiuni AVX2 și AES, iar platformele embedded și serverele de densitate ridicată impun suport pentru seturi de instrucțiuni de criptare extinsă și vectorizate

## Compilare și publicare pe rețeaua publică

### Cerințe de mediu

- Runtime-ul Bun necesar rulării scriptului de publicare
- Lanțul de unelte configurează un compiler Rust nightly de versiune specifică, împreună cu componentele de sursă ale bibliotecii standard
- Zig și constructorul de împachetare pentru cross-compilare multi-arhitectură
- Mediul de motor container cu autentificare pre-completată pentru repository-ul public de imagini țintă

### Flux de publicare cu un singur pas

După intrarea în directorul de împachetare al imaginii, puteți executa, după caz, previzualizarea, publicarea oficială în depozitul public, actualizarea exclusivă a paginii de prezentare sau verificarea locală pe o singură arhitectură:

```bash
cd anydb/docker/anydb

# Previzualizați contextul identificat, numele repository-ului, numărul de versiune și secvența de comenzi de executat
./dist.js --dry-run

# Compilați încrucișat pentru două arhitecturi, creați o imagine cu listă mixtă, publicați-o în depozitul public și sincronizați pagina de prezentare în engleză
./dist.js

# Sincronizați doar pagina de prezentare în engleză a depozitului pe Docker Hub, fără a declanșa compilarea sau publicarea imaginii
./dist.js --readme-only

# Construiește local doar imaginea pentru arhitectura curentă pentru verificare, fără push pe rețeaua publică
./dist.js --no-push --platforms linux/arm64
```

Descrierea opțiunilor frecvente ale scriptului:

- `--image`: suprascrie numele repository-ului de imagini țintă; nespecificat, se citește variabila de mediu sau repository-ul implicit al contului autentificat curent
- `--tag`: adaugă etichete de imagine pentru publicarea specificată; implicit se publică eticheta de versiune, eticheta de versiune + rezumat commit și eticheta implicită latest
- `--platforms`: suprascrie lista platformelor de construire țintă; implicit include arhitecturile de procesoare comune pentru PC-uri și instanțe cloud
- `--glibc`: suprascrie sufixul versiunii minime compatibile a bibliotecii de bază țintă
- `--context`: specifică explicit numele contextului motorului de container; nespecificat, detectează automat pe rând nodurile vii
- `--builder`: suprascrie numele instanței constructorului multi-arhitectură
- `--skip-build`: sare peste pașul de compilare, reutilizează direct produsele de distribuție existente din directorul țintă local și repachetează
- `--no-push`: dezactivează acțiunea de push pe rețeaua publică; la construire pe o singură platformă, încarcă direct în biblioteca locală de imagini
- `--readme`: specifică explicit calea către documentația utilizată pentru actualizarea paginii de prezentare a depozitului Docker Hub (implicit se utilizează prioritar documentația din rădăcina depozitului de implementare; în caz de depășire a limitelor, se revine la documentația sursă integrată, exclusiv în engleză)
- `--readme-only`: sincronizează și actualizează doar pagina de prezentare a depozitului Docker Hub, omițând compilarea și publicarea imaginii
- `--no-readme`: după publicarea imaginii, omite sincronizarea paginii de prezentare a depozitului Docker Hub
- `--dry-run`: afișează doar rezultatele de analiză și planul de comenzi, fără a declanșa compilare reală sau push de imagini

### Construire multi-etapă din sursă, independentă

Într-un mediu de integrare continuă fără compilatoare încrucișate preinstalate, puteți rula fișierul standard de descriere multi-fază din rădăcina spațiului de lucru al codului principal pentru a finaliza împachetarea și publicarea:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
