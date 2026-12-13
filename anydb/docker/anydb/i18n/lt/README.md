# AnyDB konteinerizavimas ir vaizdų skelbimas

Suteikiami kelių architektūrų AnyDB konteinerių vaizdai, vietinis demonstracinis orkestravimo klasteris ir viešojo tinklo skelbimo įrankiai.

Vaizdai sukurti remiantis minimaliu dinaminės vykdymo aplinkos paketu, derinančiu kompaktišką dydį su išorinės plėtros galimybėmis. Juos iškart galima prijungti prie TiKV klasterio ir išbandyti PostgreSQL, MariaDB bei Valkey protokolų paslaugas.

## Katalogų aprašymas

- `.dockerignore`: kūrimo konteksto baltasis sąrašas, leidžiantis naudoti tik kompiliacijos rezultatus ir numatytuosius konfigūracijos katalogus
- `.env`: demonstraciniam orkestravimui naudojami numatytieji vaizdų žymenys ir priimančiosios mašinos priskirtų uostų aplinkos kintamieji
- `Dockerfile`: lengvo vykdymo aplinkos vaizdo apibrėžtis, skirta kelių architektūrų produktams supakuoti
- `Dockerfile.source`: nepriklausomo kelių etapų šaltinio kodo kūrimo apibrėžtis, skirta aplinkoms be kryžminės kompiliacijos
- `dist.js`: pagal „Bun" sukurtas kelių architektūrų kompiliavimo ir skelbimo viešojoje saugykloje scenarijus
- `docker-compose.yml`: vieno mazgo demonstracinio klasterio orkestravimo failas, aiškiai prijungiantis patvaraus duomenų katalogo vietą
- `conf/anydb.nt`: pagrindinės paslaugos konfigūracijos šablonas konteineryje, numatytuoju būdu jungiamas su to paties tinklo PD mazgais
- `conf/pd.toml`: vienos kopijos PD paslaugos konfigūracija
- `conf/tikv.toml`: TiKV saugojimo konfigūracija, įjungianti antrosios kartos sąsają ir TTL

## Vaizdų parinkimas ir kūrimo strategija

- Vykdymo pagrindas – [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) privilegijų neturintis variantas, kuriame paliktos tik minimalios dinaminės vykdymo aplinkos bibliotekos ir sertifikatai, o komandų interpretatorius bei paketų valdytojas pašalinti. Taip sumažinamas dydis, tačiau išsaugoma galimybė dinamiškai įkelti išorinius PostgreSQL plėtinius
- Kompiliacijos metu įjungiami pilni nuorodų optimizavimai, vieno kompiliacijos vieneto režimas, tiesioginis išimčių nutraukimas ir simbolių apkarpymas. Priimančiojoje mašinoje kryžminai sukompiliavus dviejų architektūrų vykdomuosius failus, jie iškart įdedami į bazinį vaizdą
- Kalbant apie procesoriaus instrukcijų bazinę liniją, darbalaukio ir serverių platformoms būtina AVX2 bei AES instrukcijų rinkinių parama, o įterptosioms ir didelės tankumo serverių platformoms – papildomų šifravimo bei vektorinių instrukcijų rinkinių parama

## Demonstracinio klasterio paleidimas

Šis orkestravimas vienu metu paleis metaduomenų planavimo mazgą, paskirstytą raktų ir reikšmių saugyklą bei pagrindinę paslaugą. Patvaraus duomenų katalogo vieta bus tiesiogiai prijungta prie priimančiosios mašinos darbo katalogo, kad būtų galima stebėti duomenų įrašymą į diską ir išsaugoti būseną pertvarkius konteinerį.

1. Sukurkite priimančiosios mašinos patvaraus prijungimo katalogą ir paleiskite klasterį fone:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Priimančiosios mašinos ir konteinerio duomenų tūrių atitikimas yra toks:

- `./data/pd` prijungiamas prie planavimo mazgo katalogo `/pd-data` ir naudojamas klasterio topologijai bei žymų paskirstymo būsenai patvariai išsaugoti
- `./data/tikv` prijungiamas prie saugojimo mazgo katalogo `/tikv-data` ir naudojamas pagrindiniams raktų ir reikšmių bei žurnalo duomenims patvariai išsaugoti

3. Tikrinkite klasterio sveikatos būseną ir įskieptus sveikatos patikros taškus:

```bash
# Peržiūrėkite konteinerių veikimo ir sveikatos patikros būseną
docker compose ps

# Paleiskite įskieptą diagnostikos įrankį ir patikrinkite metaduomenų mazgo, saugojimo variklio bei protokolų klausymosi jungiamumą
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Pasiekite valdymo skydelio sveikatos ir veikimo patikros taškus
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Prijunkite prie įvairių protokolų klausymosi uostų ir išbandykite duomenų skaitymą bei rašymą:

```bash
# Prijunkite prie PostgreSQL protokolo uosto
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Prijunkite prie MariaDB protokolo uosto
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Prijunkite prie Valkey protokolo uosto
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Peržiūrėkite patvarų katalogą, sustabdykite ir išvalykite duomenis:

```bash
# Patikrinkite priimančiosios mašinos prijungtame kataloge esančius patvaraus duomenų saugojimo failus
ls -lh data/tikv data/pd

# Tik sustabdykite ir atjunkite konteinerius, išsaugodami priimančiosios mašinos disko duomenis kitam atkūrimui
docker compose down

# Kai reikia visiškai naujo klasterio inicijavimo, išvalykite vietinį duomenų katalogą
rm -rf data/pd data/tikv
```

Jei priimančiojoje mašinoje įjungtas atskirai pavadintas demono kontekstas, prieš paleisdami orkestravimo komandą pridėkite parametrą `--context` arba eksportuokite atitinkamą aplinkos kintamąjį.

## Kompiliavimas ir skelbimas viešajame tinkle

### Aplinkos reikalavimai

- „Bun" vykdymo aplinka, reikalinga skelbimo scenarijui paleisti
- Įrankių grandinė, nurodanti konkrečios versijos naktinę „Rust" kompiliatoriaus versiją ir standartinės bibliotekos šaltinio kodo komponentus
- „Zig" ir pakavimo kūrimo priemonė, skirta kelių architektūrų kryžminei kompiliacijai
- Konteinerių variklio aplinka, kurioje jau atlikta tikslinės viešojo vaizdų saugyklos autentifikacija ir prisijungimas

### Vieno paspaudimo skelbimo procesas

Įėję į konteinerio katalogą, pagal poreikį galite atlikti peržiūrą, oficialų skelbimą viešajame tinkle arba vietinę vienos architektūros patikrą:

```bash
cd anydb/docker/anydb

# Peržiūrėkite nustatytą kontekstą, saugyklos pavadinimą, versijos numerį ir vykdominų komandų seką
./dist.js --dry-run

# Kryžminai sukompiliuokite dviejų architektūrų produktus, sukurkite mišrojo sąrašo vaizdą ir paskelbkite jį viešojoje saugykloje
./dist.js

# Vietoje sukurkite tik dabartinės architektūros vaizdą patikrai, nepaskelbdami jo viešajame tinkle
./dist.js --no-push --platforms linux/arm64
```

Dažniausiai naudojamų scenarijaus parinkčių aprašymas:

- `--image`: pakeiskite tikslo vaizdų saugyklos pavadinimą; jei nenurodyta, pirmiausia naudojamas aplinkos kintamasis arba dabartinės prisijungusios paskyros numatytoji saugykla
- `--tag`: pridėkite nurodytą skelbiamo vaizdo žymenį; pagal nutylėjimą skelbiami versijos žymuo, versijos ir komitų santraukos žymuo bei numatytasis naujausios versijos žymuo
- `--platforms`: pakeiskite tikslinių kūrimo platformų sąrašą; pagal nutylėjimą apimamos įprastos asmeninių kompiuterių ir debesies serverių procesorių architektūros
- `--glibc`: pakeiskite tikslos bazinės bibliotekos minimalios suderinamos versijos galūnę
- `--context`: aiškiai nurodykite konteinerių variklio konteksto pavadinimą; jei nenurodyta, automatiškai aptinkami veikiantys mazgai
- `--builder`: pakeiskite kelių architektūrų kūrimo priemonės instancijos pavadinimą
- `--skip-build`: praleiskite kompiliatoriaus kūrimo etapą ir iš naujo supakuokite jau esančius išleidimo produktus vietiniame tikslo kataloge
- `--no-push`: išjunkite skelbimo viešajame tinkle veiksmą; kuriant vienos platformos vaizdą jis tiesiogiai įdedamas į vietinę vaizdų biblioteką
- `--dry-run`: tik atspausdinkite analizės rezultatus ir veiksmų planą, nevykdydami tikrojo kompiliavimo ar vaizdo skelbimo

### Nepriklausomas kelių etapų šaltinio kodo kūrimas

Nuolatinės integracijos aplinkoje, kurioje nėra iš anksto įdiegtos kryžminės kompiliacijos priemonės, projekto šaltinio katalogo viršutinėje aibėje galite paleisti standartinį kelių etapų apibrėžties failą, kad užbaigtumėte pakavimą ir skelbimą:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
