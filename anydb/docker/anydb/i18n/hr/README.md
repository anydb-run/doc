# Izgradnja i javno objavljivanje AnyDB kontejnerskih slika

Pruža definicije višearhitekturnih kontejnerskih slika za AnyDB, osnovnu konfiguraciju usluga te alate za automatiziranu kompilaciju i slanje.

Slike su pakirane na temelju minimalističke dinamičke runtime osnove; volumen se smanjuje uz zadržavanje sposobnosti dinamičkog učitavanja vanjskih modulâ proširenja, pripremajući ih za integraciju s distribuiranim klasterima ključ-vrijednosnog skladišta i pružanje usluga kompatibilnog protokola.

## Objašnjenje direktorija

- `.dockerignore`: bijela lista konteksta izgradnje, dopušta samo artefakte križne kompilacije i zadaniu konfiguracijsku direktorij
- `Dockerfile`: definicija lagane izvršne slike namijenjena pakiranju artefakata za više arhitektura
- `Dockerfile.source`: definicija samostalne višefazne gradnje iz izvora za okruženja bez prekrstnog kompajlera
- `dist.js`: skripta za križnu kompilaciju, slanje u javni repo i sinkronizaciju stranice pregleda na temelju Buna
- `conf/anydb.nt`: zadani predložak server konfiguracije koji se upakuje u sliku

## Brzo pokretanje kontejnerskog klastera

Repozitorij za implementaciju zadužen je za izgradnju i objavljivanje slika PD-a i TiKV-a. Slika AnyDB-a uključuje samo vlastiti poslužitelj, klijent i zadane postavke. Kloniranjem repozitorija za implementaciju možete pokrenuti klaster.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Pokrenite najjednostavniji demonstracijski klaster (podaci se spremaju u ./data/pd i ./data/tikv)
./up.js

# Ili pokrenite lokalno razvojno okruženje s jednim klikom koje uključuje pgAdmin i phpMyAdmin konzole bez lozinke (automatski se prilagođava jeziku sustava)
./dev.js
```

Ako GitHub nije dostupan, možete koristiti AtomGit adresu za kloniranje: `https://atomgit.com/anydb/docker.git`. Više informacija o direktorijima i opcijama vidite u [kontejnerskom deploy repo-u](https://github.com/anydb-run/docker).

## Odabir slika i strategija izgradnje

- Runtime osnova koristi non-privileged varijantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), zadržavajući samo minimalne dinamičke runtime knjižnice i certifikate, uklanjajući interpreter naredbi i paketni menadžer, uz zadržavanje sposobnosti dinamičkog učitavanja vanjskih proširenja
- Tijekom kompajliranja omogućuje se potpuna optimizacija u vremenu veze, pojedinačna jedinica kompajliranja, izravna strategija prekida i skraćivanje simbola; nakon prekrstnog kompajliranja na domaćem stroju izvedene izvršive datoteke za dvije arhitekture izravno se upakiraju u temeljnu sliku
- Što se tiče osnovne naredbene linije procesora, desktop i server platforme zahtijevaju podršku AVX2 i AES naredbenog skupa, a ugrađene i visokogustoćne server platforme zahtijevaju podršku proširenog šifriranja i vektorskih naredbenih skupova

## Kompajliranje i objava na javno

### Zahtjevi okruženja

- Bun okruženje za izvođenje potrebno za pokretanje skripte za objavu
- Postavke alatnog lanca specificiraju noćnu verziju Rust kompajlera i komponentu izvora standardne knjižnice
- Zig i omotač graditelja za prekrstno kompajliranje između arhitektura
- Kontejnersko okruženje s unaprijed dovršenom autenticiranjem i prijavom na ciljno javno skladište slika

### Jednoklikni proces objave

Nakon ulaska u direktorij za pakiranje slika, po potrebi možete pokrenuti pregled, formalno javno slanje, samo ažuriranje stranice pregleda ili lokalnu validaciju jedne arhitekture:

```bash
cd anydb/docker/anydb

# Pregled prepoznatog konteksta, imena skladišta, brojke verzije i niza naredbi za izvršenje
./dist.js --dry-run

# Križna kompilacija za dvije arhitekture, izrada miješanog manifest slika, slanje u javni repo i sinkronizacija engleske stranice pregleda
./dist.js

# Samo sinkronizacija engleske stranice pregleda repo-a s Docker Hubom, bez pokretanja kompilacije i slanja slika
./dist.js --readme-only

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
- `--readme`: eksplicitno određuje putanju dokumenta za ažuriranje stranice pregleda Docker Hub repo-a (zadano: prioritizira se dokument s vrha deploy repo-a, kod prekoračenja limita vraća se na ugrađeni čisti engleski izvorni dokument)
- `--readme-only`: samo sinkronizacija i ažuriranje stranice pregleda Docker Hub repo-a, preskakanje kompilacije i slanja slika
- `--no-readme`: nakon slanja slika preskače sinkronizaciju stranice pregleda Docker Hub repo-a
- `--dry-run`: ispisuje samo rezultat analize i plan naredbi, bez pokretanja stvarnog kompajliranja ili slanja slika

### Samostalna višefazna gradnja iz izvora

U CI okolišu bez preinstaliranog križnog kompilatora, pokretanjem standardne višefazne deskripcije u korijenom direktoriju glavnog radnog prostora koda završava se pakiranje i slanje:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
