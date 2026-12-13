# AnyDB-konteïnerimplementasie en beeldpublikasie

Bied multiduie arkitektuurkonteïnerbeelde vir AnyDB, plaaslike demokluster-orkestrasie en openbare netwerkpublikasie-instrumente.

Beelde is gebaseer op 'n minima dinamiese runtime-omskepeling wat kompakte grootte met eksterne uitbreidingsvermoë in balans hou; out-of-the-box kan dit gebruik word om 'n TiKV-kluister te koppel en toegang tot PostgreSQL-, MariaDB- en Valkey-protokolbedienings te verkry.

## Gidsverklaring

- `.dockerignore`: kompileringkonteks-witlys; slegs produkkompilering en verstelde konfigurasiegids word toegelaat
- `.env`: verstelde beeldetikette en hostmasien-gekaarte poorte-omgewingsverwysers wat vir demokluster-orkestrasie gebruik word
- `Dockerfile`: ligte runtime-beelddefinisie vir kruis-arkitektuurprodukpakkete
- `Dockerfile.source`: onafhanklike multiduie bronkode-kompilieringdefinisie vir omgewings sonder kruiskompilering
- `dist.js`: op Bun-gebaseerde kruis-arkitektuurgeskiedknie en openbare netwerkrepousitoe-drukkieskript
- `docker-compose.yml`: enkelpunt demokluster-orkestrasiebestand, wat die permanente data-gids uitdruklik aan die hostmasien koppel
- `conf/anydb.nt`: hooftdienskonfigurasiesjabloon binne die konteïner, koppel standaard aan die PD-knoop in dieselfde netwerk
- `conf/pd.toml`: enkelskiet PD-dienskonfigurasie
- `conf/tikv.toml`: TiKV-bergkonfigurasie met tweedee generasie koppelvlak en TTL aktief

## Beeldkeuse en boustrategie

- Die runtime-basis gebruik die niegeprivileerde variante van [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), behou slegs die minima dinamiese runtimebibliotieke en sertifikate, skakel die opdragtolk en pakketbestuurder uit, en verminder grootte terwyl die vermoë om eksterne PostgreSQL-ekstensies dinamies te laai behou word
- Tydens kompilering word voltydse skakeltyd-optimalisering, enkele kompileringseenheid, direkte onderbrekingsstrategie en simboolafsnit aktief; die dubbel-arkitektuur uitvoerbare lêers wat op die hostmasien deur kruiskompilering geproduseer word, word direk in die basisbeeld gelaa
- Op prosessorinstruksie-baseline-vlak vereis desktop- en bedienerplatforms ondersteuning vir AVX2- en AES-instruksiegroepe, terwyl ingesluit en hoëdigte bedienerplatforms uitgebreide enkripsie- en vektorinstruksiegroepe vereis

## Demokluster begin

Die volgende orkestrasie sal gelyktydig die metadata-bedienknoop, gedistribueerde sleutel-waarde-bergknoop en die hooftdiens aktiveer, en die permanente data-gids word direk aan die hostmasien-werkligging gekoppel, sodat skrywings na die skakel waargeneem kan word en die toestand behou word nadat die konteïner herbou is.

1. Skep die hostmasien-permanente koppelgids en begin die kluister in die agtergrond:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Die hostmasien- en konteïner-datalêerkaartverhouding is soos volg:

- `./data/pd` word aan die bedienknoop se `/pd-data` gekoppel, vir permanente stoor van kluister-topologie en tydstempel-toewysingsstatus
- `./data/tikv` word aan die bergknoop se `/tikv-data` gekoppel, vir permanente stoor van onderliggende sleutel-waarde- en logdata

3. Kontroleer die kluister-gesondheid en ingeboude ontdekkingsproet:

```bash
# Konteïner-draaistatus en gesondheidstoetse besigtig
docker compose ps

# Bieboude diagnostiese gereedskap uitvoer, verifieer metadata-knuoppunte, berginjin en protokol-monitor-verbinding
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Beheernood gesondheid- en lewenskragproet toegang
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Koppel aan die protokol-monitorpoorte vir lees-skryf-ervaring:

```bash
# Koppel aan die PostgreSQL-protokolport
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Verbind die MariaDB-protokolport
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Verbind die Valkey-protokolport
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Beskik die persistensiegids, stop en herstel die data:

```bash
# Inspecteer die persistensiedata-lêers onder die gelaaide gids van die gasheerstelsel
ls -lh data/tikv data/pd

# Stop en laai die kontener af, behou die gasheer-diskdata vir die volgende herstel
docker compose down

# Skoon die plaaslike datagids af wanneer 'n nuwe kluster-inisialisering vereis word
rm -rf data/pd data/tikv
```

As die gasheerstelsel 'n onafhanklik benoemde hoorganger-konteks geaktiveer het, voeg die `--context`-parameter by of eksporteer die ooreenstemmende omgewingsveranderlike voordat die orkestrasie-opdragte geloods word.

## Kompilering en publikasie op die publieke netwerk

### Omgewingsvereistes

- Die Bun-runtime wat nodig is om die publikasieskryf te laat loop
- Die gereedskatketting-konfigurasie wat 'n gespesifieerde weergawe van die nagbou-Rust-kompilier en standaardbibliotek-bronkodekomponente instel
- Zig en die omskakelbouwer vir kru-argitektuur-kompilering
- 'n Konteinermoteer-omgewing waar die outentisering-inlogging by die teikenpublieke beelddepot reeds voltooi is

### Een-klik-publikasiestroom

Nadat jy die konteinergids betree het, kan jy volgens behoefting 'n voorskou, 'n formele publiek-netwerkstoot of 'n plaaslike enkel-argitektuur-verifikasie uitvoer:

```bash
cd anydb/docker/anydb

# Voorskou die herkende konteks, depotnaam, weergaenummer en die op te uitvoer opdragreeks
./dist.js --dry-run

# Kru-kompileer dubbel-argitektuur-artefakte, skep 'n gemengde manifest-beeld en stoot na die publieke netwerkdepot
./dist.js

# Bou slegs die huidige argitektuurbeeld plaaslik vir verifikasie, stoot nie na die publieke netwerk nie
./dist.js --no-push --platforms linux/arm64
```

Verduidelikings van algemene skryfopsies:

- `--image`: Oorsteek die teikenbeelddepotnaam; indien nie oorgedra word nie, word die omgewingsveranderlike of die tipes depot van die tans aangemelde rekening gelees
- `--tag`: Voeg die gespesifieerde publikasiebeeldetiket by; as geen opgegee word nie, word die weergave-etiket, die weergawe-plussamentvatting-etiket en die tipes nuutste etiket gelyktydig gepubliseer
- `--platforms`: Oorsteek die teikenboulplatformlys; tipes dek algemene persoonlike rekenaars en wol-gasheer-prossessorargitekture
- `--glibc`: Oorsteek die teikenbasisbiblioteek se minimum-kompatibiliteitsweerga-suffiks
- `--context`: Wyses die konteinermoteer-kontekstnaam eksplisiet; indien nie oorgedra word nie, word aktiewe knoppes outomaties een vir een opgespoor
- `--builder`: Oorsteek die multi-argitektuur-bouwer-instantienaam
- `--skip-build`: Slaan die kompilierbou-stap oor en hergebruik direk die bestaande versie-artefakte in die plaaslike teikengids om te repak
- `--no-push`: Deaktiveer die publiek-netwerkstoot-aksie; by enkelplatformbou word die beeld direk in die plaaslike beeldmagasyn gelaai
- `--dry-run`: Druk slegs die ontbindingsresultate en opdragplan, aktiveer geen werklike kompiling of beeldstoot nie

### Onafhanklike bronkode-meestapsbou

In 'n aanhoudende integrasie-omgewing sonder vooraf geïnstalleerde kru-kompilers kan die standaard meestaps-beskryfingskryf in die kode-werkruimte se wortelgids geloods word om pakkies te stoot:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
