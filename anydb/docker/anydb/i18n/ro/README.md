# Orhonare containerizată AnyDB și publicarea imaginii

Furnizează imagini container multi-arhitectură pentru AnyDB, un cluster de demo orchestrat local și unelțe de publicare pe rețeaua publică.

Imaginea este encapsulată într-un runtime dinamic minimal, combinând volum compact cu capacitate de extindere externă; din cutie, poate fi conectată la un cluster TiKV pentru a experimenta serviciile de protocol PostgreSQL, MariaDB și Valkey.

## Descrierea structurii directorului

- `.dockerignore`: lista albă a contextului de compilare, permite doar produsele de compilare și directorul implicit de configurare
- `.env`: variabile de mediu pentru etichetele de imagine implicite și porturile mapate pe gazdă, utilizate de orchestrarea demo
- `Dockerfile`: definiția imaginii de runtime ușoare pentru împachetarea produselor multi-arhitectură
- `Dockerfile.source`: definiția de construire multi-etapă din sursă, independentă, pentru medii fără compiler de cross-compilare
- `dist.js`: script de cross-compilare multi-arhitectură și push către repository public, bazat pe Bun
- `docker-compose.yml`: fișier de orchestrare pentru un cluster de demo single-node, cu montare explicită a directorului de date persistente
- `conf/anydb.nt`: șablon de configurare a serviciului principal din container, implicit se conectează la nodul PD din aceeași rețea
- `conf/pd.toml`: configurarea serviciului PD cu replică unică
- `conf/tikv.toml`: configurarea stocării TiKV cu interfață de a doua generație și TTL activate

## Selectarea imaginii și strategia de construire

- Platforma de execuție utilizează varianta ne-privilegiată [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), păstrând doar bibliotecile dinamice runtime minime și certificatele, eliminând interpreterul de comenzi și managerul de pachete, reducând volumul, simultan cu păstrarea capacității de a încărca dinamic extensii externe PostgreSQL
- La compilare se activează optimizarea completă la legare, unitate unică de compilare, strategia de excepție de tip abort direct și tăierea simbolurilor; pe gazdă, prin cross-compilare se produc binare dual-arhitectură, apoi sunt încorporate direct în imaginea de bază
- Din punctul de vedere al bazelinei de instrucțiuni de procesor, platformele desktop și server impun suport pentru seturile de instrucțiuni AVX2 și AES, iar platformele embedded și serverele de densitate ridicată impun suport pentru seturi de instrucțiuni de criptare extinsă și vectorizate

## Pornirea clusterului de demo

Orchestrarea de mai jos pornește simultan nodul de scheduling metadata, nodul de stocare distribuții key-value și serviciul principal, montând direct directorul de date persistente în directorul de lucru al gazdei, pentru a facilita observarea scrierilor pe disc și păstrarea stării după reconstrucția containerului.

1. Creați directoarele de montare persistentă pe gazdă și porniți clusterul în fundal:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Relația de mapare a volumelor de date între gazdă și container este următoarea:

- `./data/pd` este montat la nodul de scheduling pe `/pd-data`, pentru păstrarea persistentă a topologiei clusterului și a stării de alocare a ștampilelor temporale
- `./data/tikv` este montat la nodul de stocare pe `/tikv-data`, pentru păstrarea persistentă a datelor key-value de nivel inferior și a jurnalelor

3. Verificați starea de sănătate a clusterului și sondele de detectare încorporate:

```bash
# Vizualizarea stării de rulare a containerului și a verificărilor de sănătate
docker compose ps

# Rulați instrumentul de diagnostic încorporat, verificați conectivitatea nodului metadata, motorului de stocare și a ascultătorilor de protocol
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Accesați sondele de sănătate și de viabilitate pe partea de management
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Conectați-vă la porturile de ascultare ale fiecărui protocol pentru a experimenta citirea și scrierea:

```bash
# Conectați-vă la portul de protocol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Conectați-vă la portul de protocol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectați-vă la portul de protocol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Vizualizați directoarele persistente, opriți și resetați datele:

```bash
# Verificați fișierele de date persistente din directorul montat pe gazdă
ls -lh data/tikv data/pd

# Opriți și demontați doar containerul, păstrând datele de pe discul gazdei pentru recuperarea la următoarea rulare
docker compose down

# Curățați directorul local de date la inițializarea completă a clusterului
rm -rf data/pd data/tikv
```

Dacă gazda are un context de daemon cu denumire independentă, adăugați parametru `--context` sau exportați variabila de mediu corespunzătoare înainte de a rula comanda de orchestrare.

## Compilare și publicare pe rețeaua publică

### Cerințe de mediu

- Runtime-ul Bun necesar rulării scriptului de publicare
- Lanțul de unelte configurează un compiler Rust nightly de versiune specifică, împreună cu componentele de sursă ale bibliotecii standard
- Zig și constructorul de împachetare pentru cross-compilare multi-arhitectură
- Mediul de motor container cu autentificare pre-completată pentru repository-ul public de imagini țintă

### Flux de publicare cu un singur pas

După intrarea în directorul container, puteți rula după necesitate: previzualizare, push public oficial sau verificare locală pe arhitectură unică:

```bash
cd anydb/docker/anydb

# Previzualizați contextul identificat, numele repository-ului, numărul de versiune și secvența de comenzi de executat
./dist.js --dry-run

# Cross-compilați produsele dual-arhitectură, creați o imagine cu manifest mixt și împingeți-o în repository-ul public
./dist.js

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
- `--dry-run`: afișează doar rezultatele de analiză și planul de comenzi, fără a declanșa compilare reală sau push de imagini

### Construire multi-etapă din sursă, independentă

În medii de integrare continuă fără compiler de cross-compilare preinstalat, puteți rula fișierul de descriere multi-etapă standard din directorul rădăcină al spațiului de lucru al codului pentru a finaliza împachetarea și push-ul:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
