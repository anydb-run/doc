# Kontejnerska postavka i objavljivanje imidži AnyDB

Obezbeđuje višearhitekturne kontejnerske imidže za AnyDB, lokalni demo orkestrirani klaster i alate za objavljivanje na javnoj mreži.

Imidž je baziran na minimalnom dinamičkom runtime okiru i balansira između kompaktne veličine i mogućnosti za spoljno proširenje, a odmah po pokretanju omogućava povezivanje sa TiKV klasterom i korišćenje PostgreSQL, MariaDB i Valkey protokol servisa.

## Opis direktorijuma

- '.dockerignore': Bela lista konteksta za građenje, propušta samo artefakte kompilacije i direktorijume podrazumevanih konfiguracija
- '.env': Podrazumevana oznaka imidža i environment promenljive za mapirane portove domaćinskog sistema, korišćene u demo orkestraciji
- 'Dockerfile': Definicija lagane runtime imidže za pakovanje artefakata za više arhitektura
- 'Dockerfile.source': Nezavisna definicija višefaznog građenja izvornog koda za sredstva bez krstne kompilacije
- 'dist.js': Skripta za krstnu kompilaciju i push na javni repozitorijum, bazirana na Bun runtime
- 'docker-compose.yml': Orkestraciona datoteka za jednočvorni demo klaster, sa eksplicitnim montažom perzistentnog direktorijuma podataka
- conf/anydb.nt': Šablon konfiguracije glavnog servisa u kontejneru, podrazumevano se povezuje sa PD čvorom u istoj mreži
- conf/pd.toml': Konfiguracija PD servisa sa jednom replikom
- conf/tikv.toml': Konfiguracija TiKV skladišta sa uključenim interfejsom druge generacije i TTL-om

## Izbor imidža i strategija građenja

- Osnovna platforma koristi [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) nestatičnu varijantu, koja zadržava samo minimalne dinamičke biblioteke i certifikate, a uklanja shell interpreter i paket menadžer, čime se smanjuje veličina uz zadržavanje mogućnosti dinamičkog učitavanja spoljnih PostgreSQL ekstenzija
- U fazi kompilacije uključuje se puno link-time optimizacije, jedan kompilačni unit, direktno prekidanje izuzetaka i rezanje simbola; nakon krstne kompilacije na domaćinskom sistemu dobijaju se izvršne datoteke za dve arhitekture koje se direktno ubacuju u osnovnu imidžu
- Po pitanju baze procesorskih instrukcija, desktop i server platforme zahtevaju podršku za AVX2 i AES instrukcijske sete, dok embedded i visokogustinski server platforme zahtevaju podršku za proširene enkripcijske i vektorske instrukcijske sete

## Pokretanje demo klastera

Prateća orkestracija istovremeno pokreće metadata scheduling čvor, distribuirani key-value storage čvor i glavni servis, a perzistentni direktorijum se direktno montira u radni direktorijum domaćinskog sistema, kako bi se olakšalo posmatranje zapisa na disk i zadržavanje stanja nakon rekonstrukcije kontejnera.

1. Kreiranje perzistentnog montažnog direktorijuma na domaćinskom sistemu i pokretanje klastera u pozadini:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mapiranje podataka između domaćinskog sistema i kontejnera je sledeće:

- './data/pd' se montira na '/pd-data' scheduling čvora, za perzistentno čuvanje topologije klastera i stanja distribucije vremenskih oznaka
- './data/tikv' se montira na '/tikv-data' storage čvora, za perzistentno čuvanje key-value podataka i logova

3. Provera zdravlja klastera i ugrađenih probe:

```bash
# Prikaz statusa rada kontejnera i provera zdravlja
docker compose ps

# Pokretanje ugrađenog dijagnostičkog alata za provera konektivnosti metadata čvora, storage engine-a i protokol listener-a
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Pristup administrativnim health i liveness probe-ovima
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Povezivanje na listener portove za svaki protokol za testiranje čitanja i pisanja:

```bash
# Povezivanje na PostgreSQL protokol port
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Povezivanje na MariaDB protokol port
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Povezivanje na Valkey protokol port
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Prikaz perzistentnih direktorijuma, zaustavljanje i resetovanje podataka:

```bash
# Provera perzistentnih podataka u montiranom direktorijumu domaćinskog sistema
ls -lh data/tikv data/pd

# Zaustavljanje i demontaža kontejnera sa čuvanjem podataka na disku domaćinskog sistema za kasniju obnovu
docker compose down

# Čišćenje lokalnih direktorijuma podataka pri potrebi za potpuno novom inicijalizacijom klastera
rm -rf data/pd data/tikv
```

Ako je na domaćinskom sistemu aktiviran daemon sa zasebnim context nazivom, dodajte `--context` parametar ili izvozite odgovarajuću environment promenljivu pre pokretanja orkestracionih komandi.

## Kompilacija i objavljivanje na javnu mrežu

### Zahtevi sredstva

- Bun runtime za pokretanje skripti za objavljivanje
- Konfiguracija alatnog lanca koja određuje noćnu verziju Rust kompajlera i izvore standardne biblioteke
- Zig i wrapper builder za krstnu kompilaciju između arhitektura
- Kontejnerski engine sredstvo sa unapred završenom autentifikacijom na ciljni javni imidž repozitorijum

### Proces objavljivanja jednim klikom

Nakon ulaska u kontejnerski direktorijum, po potrebi možete izvršiti pregled, formalno javno push-ovanje ili lokalnu jednoplatformsku verifikaciju:

```bash
cd anydb/docker/anydb

# Pregled prepoznatog konteksta, naziva repozitorijuma, verzije i niza komandi koji će se izvršiti
./dist.js --dry-run

# Krstna kompilacija artefakata za dve arhitekture, kreiranje hybrid manifest imidža i push na javni repozitorijum
./dist.js

# Lokalno građenje imidža samo za trenutnu arhitekturu za verifikaciju, bez push-a na javnu mrežu
./dist.js --no-push --platforms linux/arm64
```

Objašnjenje čestih opcija skripti:

- '--image': Prepisivanje naziva ciljnog imidž repozitorijuma; ako nije naveden, prioritet ima environment promenljiva ili default repozitorijum trenutno logovanog nalogu
- '--tag': Dodavanje označene imidž oznake za objavljivanje; podrazumevano se istovremeno objavljuju verzionarska oznaka, oznaka verzije sa commit sažetkom i default najnovija oznaka
- '--platforms': Prepisivanje liste ciljnih build platformi; podrazumevano obuhvata uobičajene arhitekture procesora za personalne računare i cloud hostove
- '--glibc': Prepisivanje sufiksa minimalno kompatibilne verzije target biblioteke
- '--context': Eksplicitno nalaže naziv kontejnerskog engine konteksta; ako nije naveden, automatski se detektuju aktivni nodovi jedan po jedan
- '--builder': Prepisivanje naziva višearhitekturnog build instance-a
- '--skip-build': Preskakanje koraka kompajliranja; direktno se koriste već postojeći release artefakti iz lokalnog ciljnog direktorijuma za ponovno pakovanje
- '--no-push': Isključivanje javnog push-a; kod jednoplatformskog građenja direktno se ubacuje u lokalnu imidž biblioteku
- '--dry-run': Isključivo štampanje rezultata parsinga i plana komandi, bez pokretanja stvarne kompilacije ili push-a imidža

### Nezavisno višefazno građenje izvornog koda

U CI sredstvu bez unapred instaliranog krstnog kompajlera, u korenom direktorijumu radnog prostora koda možete pokrenuti standardnu višefaznu orkestracionu datoteku za završetak pakovanja i push-a:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
