# Orchestrationul containerelor AnyDB și mediul local de dezvoltare

Configurații de orchestrare a containerelor pentru a porni rapid un cluster demo AnyDB și un mediu local complet de dezvoltare și depanare, cu montări de volume de date persistente gata de utilizare și acces integrat la consola de administrare.

## Clonarea depozitului de implementare

Clonați directorul de implementare din depozitul public de cod pentru a începe imediat—nu este necesar să descărcați întregul depozit sursă:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Pe rețelele din China, puteți clona și din sursa AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Prezentare generală a directoarelor

- `.env.example`: Fișier exemplu cu variabile de mediu pentru clusterul demo, incluzând etichetele implicite ale imaginilor, porturile host mapate prin loopback și date de autentificare de probă
- `docker-compose.yml`: Fișier de orchestrare ușor pentru clusterul demo, care pornește în succesiune programatorul de metadate, nodurile de stocare cheie-valoare și serviciul principal
- `conf/anydb.nt`: Șablon de configurare al serviciului principal din interiorul containerului, configurat implicit să se conecteze la programatorul din aceeași rețea și să expună porturile protocoalelor de compatibilitate
- `conf/pd.toml`: Configurația programatorului de metadate cu o singură replică
- `conf/tikv.toml`: Configurația stocării distribuite cu interfețe de generație a doua și curățare bazată pe TTL activată
- `conf/pgadmin/servers.json`: Listă preconfigurată de parametri de conexiune fără parolă; parolele de autentificare ale backend-ului sunt injectate automat prin variabile de mediu
- `dev/docker-compose.yml`: Fișier de orchestrare pentru dezvoltarea și depanarea locală, care adaugă un serviciu de consolă fără autentificare peste clusterul demo
- `dev/up.js`: Script cu un singur clic pentru a inițializa cheile și limba sistemului, apoi pentru a lansa toate serviciile de dezvoltare
- `dev/down.js`: Script pentru oprirea clusterului de dezvoltare; directoarele locale de date persistente sunt păstrate implicit

## Mediu local de dezvoltare cu un singur clic

Ideal pentru dezvoltarea locală zilnică și testarea integrării; pornește simultan nodul de metadate, motorul de stocare, serviciul principal și consola de administrare integrată:

```bash
cd dev
./up.js
```

Scriptul de pornire efectuează automat următoarele setări:

- La prima rulare, generează un fișier de configurare a mediului local, lizibil doar de utilizatorul curent, scriind parole aleatorii pentru conexiunea la baza de date backend și la cache, pentru a păstra datele de autentificare în afara argumentelor liniei de comandă sau a istoricului depozitului
- Detectează automat limba interfeței sistemului de operare al gazdei și o scrie în preferințele consolei, eliminând necesitatea comutării manuale a limbii sau introducerea datelor de autentificare pentru consolă
- O intrare de conexiune este preconfigurată în consolă, astfel încât puteți deschide direct interfața de gestionare a bazei de date și a tabelelor, fără a completa manual adresele gazdei sau parolele bazei de date
- Odată ce pornirea este finalizată, un browser este lansat automat în mediile desktop pentru a deschide consola, iar toate comenzile de conexiune la protocoale, împreună cu parola de acces la cache, sunt afișate

Descrieri comune ale parametrilor:

- `--pull`: Descarcă cea mai recentă imagine din registrul public înainte de pornire
- `--no-open`: Sari peste lansarea automată a unei ferestre de browser după finalizarea pornirii și a configurării limbii
- `--context`: Specifică explicit numele contextului motorului de containere; dacă este omis, demonii disponibili sunt detectați automat
- `--lang`: Suprascrie manual codul limbii interfeței; dacă este omis, se potrivește automat cu limba sistemului gazdă

Opriți clusterul de dezvoltare:

```bash
# Opriți și eliminați doar containerele; datele persistente și configurația locală a parolei sunt păstrate
./down.js

# Opriți containerele și ștergeți, de asemenea, directorul de date persistente
./down.js --clean
```

## Pornirea clusterului de demonstrație

Orchestrarea de mai jos este potrivită pentru verificări minime sau rulări de probă pe server, montând explicit directoarele persistente în directorul de lucru al gazdei:

1. Creați directorul de montare persistentă și porniți în fundal:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Măpările volumelor de date de la gazdă la container sunt următoarele:

- `./data/pd` este montat în directorul containerului de planificare `/pd-data`, stocând persistent topologia clusterului și starea marcajului temporal
- `./data/tikv` este montat în directorul containerului de stocare `/tikv-data`, stocând persistent datele cheie-valoare subiacente și jurnalele

Orchestrarea de demonstrație se leagă implicit doar de adresa de buclă a gazdei și permite accesul rapid local fără parolă prin variabile de mediu; pentru a o expune public sau a o implementa în producție, consultați fișierul de mediu de exemplu pentru a configura independent datele de autentificare și a elimina indicatorul fără parolă.

3. Verificați starea clusterului și testați endpoint-urile:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Conectați-vă la fiecare port de protocol compatibil pentru o probă:

```bash
# Conectați-vă la portul protocolului PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Conectați-vă la portul de protocol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectați-vă la portul de protocol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Verificați scrierile pe disc, opriți sau resetați datele:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Cod sursă al imaginii și versiuni publice

Imaginile de rulare ușoare, multi-arhitectură, sunt pachetate pe baza unui mediu de rulare dinamic, minim, neprivilegiat, bazat pe Debian. Scripturile de build corespunzătoare și fișierele de descriere sunt menținute în subdirectorul de ambalare a containerelor din depozitul principal de cod sursă: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) și [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
