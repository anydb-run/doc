# Kontejnerska namestitev in objava podobe AnyDB

Na voljo so večarhitekturne kontejnerske podobe za AnyDB, lokalni demonstracijski orkestracijski klaster ter orodja za objavo na javnem spletu.

Podoba temelji na minimalnem dinamičnem izvajalnem okolju, ki združuje majhno velikost z možnostjo zunanje razširljivosti; že ob uporabi jo je mogoče povezati s klastrom TiKV in preizkusiti storitve s protokoli PostgreSQL, MariaDB in Valkey.

## Opis imenikov

- `.dockerignore`: seznam dovoljenih elementov gradbenega konteksta, ki omogoča le prevedene izdelke in privzete imenike konfiguracije
- `.env`: spremenljivke okolja za privzete oznake podobe in preslikave vrat gostitelja v demonstracijski orkestraciji
- `Dockerfile`: opredelitev lahke izvajalne podobe za pakiranje večarhitekturnih izdelkov
- `Dockerfile.source`: opredelitev neodvisne večfazne gradnje izvorne kode za okolja brez prečne kompilacije
- `dist.js`: skripta za večarhitekturno kompilacijo in pošiljanje v javno skladišče, napisana v Bunu
- `docker-compose.yml`: datoteka za orkestracijo enojnodnega demonstracijskega klasterja, ki eksplicitno pripenja trajni imenik podatkov
- `conf/anydb.nt`: predloga konfiguracije glavne storitve v kontejnerju, ki privzeto komunicira z vozlišči PD v isti omrežni povezavi
- `conf/pd.toml`: konfiguracija storitve PD z enim samim zapisom
- `conf/tikv.toml`: konfiguracija shranjevanja TiKV z omogočenim vmesnikom druge generacije in TTL-jem

## Izbira podobe in strategija gradnje

- Za izvajalno osnovo se uporablja neprivilegirana različica [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), ki ohranja le najmanjši nabor dinamičnih knjižnic in certifikatov ter odstranjuje interpretator ukazov in upravitelja paketov, s čimer se zmanjša velikost, hkrati pa se ohrani možnost dinamičnega nalaganja zunanjih razširitev za PostgreSQL.
- Med kompilacijo se vključijo popolna optimizacija med povezovanjem, ena sama enota kompilacije, strategija neposredne prekinitve izjem in obrezovanje simbolov. Ko so na gostitelju s prečno kompilacijo izdelani izvedljivi datoteki za dve arhitekturi, se neposredno vključita v osnovno podobo.
- Kar zadeva osnovne nabori navodil procesorja, namizne in strežniške platforme morajo podpirati nabori navodil AVX2 in AES, medtem ko morajo vgrajene platforme in strežniki z visoko gostoto podpirati razširjene šifrirne ter vektorske nabori navodil.

## Zagon demonstracijskega klasterja

Naslednja orkestracija bo hkrati zagnala vozlišče za usmerjanje metapodatkov, vozlišče porazdeljenega shranjevanja ključ–vrednost in glavno storitev, trajni imenik podatkov pa bo neposredno pripenja v delovni imenik gostitelja, kar olajša opazovanje zapisov na disk in ohranja stanje po ponovnem zagonu kontejnerja.

1. Ustvarite trajni pripenjani imenik na gostitelju in v ozadju zaženite klaster:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Povezave med podatkovnimi prostori gostitelja in kontejnerja so naslednje:

- `./data/pd` se pripenja na `/pd-data` v vozlišču za usmerjanje in se uporablja za trajno shranjevanje topologije klasterja ter stanja dodeljevanja časovnih žigov
- `./data/tikv` se pripenja na `/tikv-data` v shranjevalnem vozlišču in se uporablja za trajno shranjevanje osnovnih podatkov ključ–vrednost ter dnevniških podatkov

3. Preverite zdravstveno stanje klasterja in vgrajene preizkusne točke:

```bash
# Ogled delovanja kontejnerjev in stanja preizkusov zdravja
docker compose ps

# Zagon vgrajenega diagnostičnega orodja za preverjanje povezljivosti z vozliščem metapodatkov, shranjevalnim pogonom in poslušalkami protokolov
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Dostop do preizkusnih točk zdravja in življenjske sposobnosti upravljalnega vmesnika
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Povežite se z ustreznimi poslušalkami protokolov in preizkusite branje ter pisanje:

```bash
# Povezava z vrati protokola PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Povezava z vrati protokola MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Povezava z vrati protokola Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Preglejte trajne imenike, ustavite in ponastavite podatke:

```bash
# Pregled datotek trajnih podatkov v pripenjanem imeniku gostitelja
ls -lh data/tikv data/pd

# Ustavite in odstranite le kontejnerje, pri čemer podatki na disku gostitelja ostanejo ohranjeni za naslednjo obnovitev
docker compose down

# Če potrebujete povsem novo inicializacijo klasterja, počistite lokalni imenik podatkov
rm -rf data/pd data/tikv
```

Če je gostitelj omogočil zasebno poimenovani kontekst za demonov proces, pred izvedbo orkestracijskega ukaza dodajte parameter `--context` ali izvozite ustrezno spremenljivko okolja.

## Kompilacija in objava na javnem spletu

### Zahteve okolja

- Izvajalno okolje Bun, potrebno za zagon skripte za objavo
- Konfiguracija orodij z določeno različico nočne različice prevajalnika Rust in sestavnimi deli izvorne kode standardne knjižnice
- Zig in gradbeni ovitek za večarhitekturno prečno kompilacijo
- Okolje kontejnerskega mehanika, v katerem je bila predhodno opravljena avtentikacija in prijava v ciljno javno skladišče podob

### Postopek objave z enim ukazom

Po prehodu v imenik kontejnerja lahko po potrebi izvedete predogled, uradno objavo na javnem spletu ali lokalno preverjanje za eno arhitekturo:

```bash
cd anydb/docker/anydb

# Predogled prepoznanega konteksta, imena skladišča, različice in zaporedja ukazov, ki jih bo treba izvesti
./dist.js --dry-run

# Prečna kompilacija izdelkov za dve arhitekturi, izdelava podobe s kombiniranim seznamom manifestov in pošiljanje v javno skladišče
./dist.js

# Lokalna gradnja podobe samo za trenutno arhitekturo zaradi preverjanja, brez pošiljanja na javni splet
./dist.js --no-push --platforms linux/arm64
```

Pojasnila običajnih možnosti skripte:

- `--image`: nadomesti ime ciljnega skladišča podobe; če ni podano, se najprej prebere spremenljivka okolja ali privzeto skladišče trenutno prijavljenega uporabnika
- `--tag`: doda določeno oznako za objavo podobe; privzeto se objavijo oznaka različice, oznaka različice s povzetkom oddaje in privzeta oznaka najnovejše različice
- `--platforms`: nadomesti seznam ciljnih platform za gradnjo; privzeto so vključene običajne arhitekture procesorjev za osebne računalnike in strežnike v oblaku
- `--glibc`: nadomesti najnižjo različico ciljne osnovne knjižnice, ki jo je treba podpirati
- `--context`: eksplicitno določi ime konteksta kontejnerskega mehanika; če ni podano, se samodejno preverijo vsa živa vozlišča
- `--builder`: nadomesti ime primernika za večarhitekturno gradnjo
- `--skip-build`: preskoči korak gradnje prevajalnika in ponovno zapakira že obstoječe objavljene izdelke v lokalnem ciljnem imeniku
- `--no-push`: onemogoči pošiljanje na javni splet; pri gradnji za eno platformo se podoba neposredno shrani v lokalno knjižnico podob
- `--dry-run`: prikaže le razčlenjene rezultate in načrt ukazov, ne da bi sprožila dejansko kompilacijo ali pošiljanje podobe

### Neodvisna večfazna gradnja iz izvorne kode

V okoljih za neprekinjeno integracijo brez prednameščenih prečnih prevajalnikov lahko v korenskem imeniku delovnega prostora z izvorno kodo izvedete standardno večfazno opredelitev, da dokončate pakiranje in pošiljanje:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
