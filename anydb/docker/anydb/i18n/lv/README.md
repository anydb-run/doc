# AnyDB konteinerizēta izvietojuma un attēlu publicēšana

Sniegti AnyDB domāti dažādu arhitektūru konteineru attēli, lokāla demonstrācijas orķestrēšanas klastera un publiskās izplatīšanas rīki.

Attēls balstīts uz minimāla dinamiskā darba vides apvalku, apvienojot kompaktu apjomu ar ārējo paplašinājumu iespējām; tūlīt gatavs pieslēgt TiKV klasteri un izmantot PostgreSQL, MariaDB un Valkey protokola pakalpojumus.

## Kataloga apraksts

- `.dockerignore`: būvniecības konteksta atļaušanas saraksts, kas ļauj tikai kompilācijas izstrādājumus un noklusēto konfigurācijas katalogu
- `.env`: demonstrācijas orķestrēšanai izmantotās noklusētās attēla etiķetes un mājsaimniecības mašinas atspoguļoto portu vides mainīgie
- `Dockerfile`: vieglas darba vides attēla definīcija dažādu arhitektūru izstrādājumu iepakojumam
- `Dockerfile.source`: neatkarīga daudzposma avota koda būvniecības definīcija bez krusteniskās kompilācijas vides
- `dist.js`: uz Bun balstīts dažādu arhitektūru kompilācijas un publiskā repositoija pārsūtīšanas skripts
- `docker-compose.yml`: vienzīmes demonstrācijas klastera orķestrēšanas fails ar skaidri pievienotiem noturības datu katalogiem
- `conf/anydb.nt`: konteinera galvenā pakalpojuma konfigurācijas veidne, noklusēti vērsta uz PD mezglu tajā pašā tīklā
- `conf/pd.toml`: vienkopijas PD pakalpojuma konfigurācija
- `conf/tikv.toml`: TiKV krātuves konfigurācija ar otrais paaudzes saskarni un TTL

## Attēla izvēle un būvniecības stratēģija

- Darba vide izmanto [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) atļauju versiju, saglabājot tikai minimālās dinamiskās darba vides bibliotēkas un sertifikātus, noņemot komandu interpretatoru un paketes pārvaldnieku, samazinot apjomu vienlaikus saglabājot spēju dinamiski ielādēt ārējos PostgreSQL paplašinājumus
- Kompilācijas fāzē iedarbināta pilna saites laika optimizācija, viena kompilācijas vienība, tieša izņēmuma beigšanas stratēģija un symbolu apgriešana; pēc krusteniskās kompilācijas mājsaimniecības mašīnā divu arhitektūru izpildāmas datnes tiek tieši ievietotas darba vides attēlā
- Procesora instrukciju bāzes ziņā: darbvirsmas un servera platformām jāatbalsta AVX2 un AES instrukciju kopas, iebūvētajām un blīvās serveru platformām — paplašinātas šifrēšanas un vektoru instrukciju kopas

## Demonstrācijas klastera palaišana

Šī orķestrācija vienlaikus palaiž metadatu plānošanas mezglu, izkliedētās atslēgu-vērtību krātuves mezglu un galveno pakalpojumu, kā arī noturības datu katalogus tieši pievieno mājsaimniecības mašinas darba katalogam, lai varētu novērot diska rakstīšanu un saglabātu stāvokli pēc konteineru atjaunošanas.

1. Izveidojiet mājsaimniecības mašinas noturības pievienojuma katalogu un fonā palaidiet klasteri:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mājsaimniecības mašinas un konteinera datu tilpumu atbilstība:

- `./data/pd` pievienots plānošanas mezglam `/pd-data` noturīgai klastera topoloģijas un laika zīmogu piešķiršanas stāvokļa saglabāšanai
- `./data/tikv` pievienots krātuves mezglam `/tikv-data` noturīgai pamatnes atslēgu-vērtību un žurnāla datu saglabāšanai

3. Pārbaudiet klastera veselības stāvokli un iebūvētos diagnostikas atskaites punktus:

```bash
# Skatīt konteinera darbības un veselības pārbaudes stāvokli
docker compose ps

# Palaist iebūvētos diagnostikas rīkus, lai pārbaudītu metadatu mezglu, krātuves dzinēju un protokla klausīšanās savienojamību
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Piekļūt administrācijas saskarnes veselības un dzīvotspējas atskaites punktiem
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Savienojieties ar katru protokla klausīšanās portu, lai izmēģinātu lasīšanu un rakstīšanu:

```bash
# Savienojieties ar PostgreSQL protokola portu
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB protola portu savienojums
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protola portu savienojums
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Skatiet pastāvīgās datu katalogu, apturiet un atiestatiet datus:

```bash
# Pārbaudiet pastāvīgo datu failus hosta piesaistītajā katalogā
ls -lh data/tikv data/pd

# Apturiet un atvienojiet konteineri, saglabājot hosta diska datus nākamajai atjaunošanai
docker compose down

# Notīriet lokālo datu katalogu, ja ir jāizveido pilnīgi jauns klasteris
rm -rf data/pd data/tikv
```

Ja hostā ir iespējots neatkarīgi nosaukts daemons konteksts, pievienojiet `--context` parametru vai eksportējiet atbilstošo vides mainīgo pirms orķestrācijas komandas izpildes.

## Kompilēšana un publicēšana publiskajā tīklā

### Vides prasības

- Bun izpildes vide, kas nepieciešama publicēšanas skripta izpildei
- Rīku ķēdes konfigurācija ar noteiktā versijas nakts Rust kompilatoru un standarta bibliotēkas avota koda komponentēm
- Zig un iesaiņotājs būvētājs šķērskompilācijai starp arhitektūrām
- Konteinera dzināja vide, kurā jau ir pabeigta autentifikācija un pieteikšanās mērķa publiskajā attēlu reģistārā

### Publicēšanas process ar vienu klikšķi

Pārvietojoties uz konteinera katalogu, pēc vajadzības var izpildīt priekšskatījumu, oficiālu publiskā tīkla pārsūtīšanu vai lokālu vienas arhitektūras validāciju:

```bash
cd anydb/docker/anydb

# Priekšskatiet atpazīto kontekstu, reģistra nosaukumu, versijas numuru un komandu sēklu, kas jāizpilda
./dist.js --dry-run

# Šķērskompilējiet divu arhitektūru produktus, izveidojiet jauktu manifestas attēlu un nosūtiet to publiskajā reģistārā
./dist.js

# Tikai lokāli uzbūvējiet pašreizējās arhitektūras attēlu validācijai, nepārsūtot to publiskajā tīklā
./dist.js --no-push --platforms linux/arm64
```

Bieži izmantoto skripta opciju apraksts:

- `--image`: Pārtver mērķa attēlu reģistra nosaukumu; ja nav norādīts, prioritāri tiek lasīts vides mainīgais vai esošā pieteikta konta noklusētais reģistrs
- `--tag`: Pievieno norādītā izdevuma attēla etiķeti; ja nav norādīta, vienlaikus publicē versijas etiķeti, versijas ar kopa apakšsummas etiķeti un noklusēto jaunāko etiķeti
- `--platforms`: Pārtver mērķa būvniecības platformu sarakstu; noklusēti ietver visbiežāk sastopamās personālā datora un mākoņu servera procesoru arhitektūras
- `--glibc`: Pārtver mērķa pamatbibliotēkas minimālās saderības versijas sufiksu
- `--context`: Eksplicīti norāda konteinera dzināja konteksta nosaukumu; ja nav norādīts, automātiski pa vienam meklē aktīvos mezglos
- `--builder`: Pārtver daudzu arhitektūru būvētāja instance nosaukumu
- `--skip-build`: Izlaiž kompilatora būvniecības soli, tieši atkārtoti izmanto jau esošos izdevuma produktus lokālajā mērķa katalogā un tos atjauc
- `--no-push`: Atslēdz publiskā tīkla pārsūtīšanas darbību; vienas platformas būvniecībā tieši ielādz lokālajā attēlu bibliotēkā
- `--dry-run`: Tikai izdod analīzes rezultātus un komandu plānu, neizsaukot īstu kompilēšanu vai attēlu pārsūtīšanu

### Neatkarīga avota koda daudzposmu būvniecība

Nepārtrauktās integrācijas vidē bez iepriekš instalēta šķērskompilatora, koda darba platnes saknes katalogā var izpildīt standartizētu daudzposmu apraksta failu, lai pabeigtu iepakošanas un pārsūtīšanas procesu:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
