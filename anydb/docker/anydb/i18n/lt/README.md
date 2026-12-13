# AnyDB konteinerio vaizdo kūrimas ir viešajame registre paskelbimas

Pateikiami AnyDB skirti kelių architektūrų konteinerio vaizdo apibrėžimai, pagrindinių paslaugų konfigūracijos ir automatizuoti kompiliacijos bei paskelbimo įrankiai.

Vaizdas sukurtas remiantis minimalios dinaminės vykdymo aplinkos pagrindu: sumažinus dydį išsaugomas gebėjimas dinamiškai įkelti išorinius papildomus modulius. Iškart tinkamai paruoštas, jis gali integruoti paskirstytą raktų–reikšmių saugyklos klasterį ir teikti suderinamų protokolų paslaugas.

## Katalogų aprašymas

- `.dockerignore`: kūrimo konteksto baltasis sąrašas – leidžiami tik tarparchitektūrinės kompiliacijos produktai ir numatytasis konfigūracijos katalogas
- `Dockerfile`: lengvo vykdymo aplinkos vaizdo apibrėžtis, skirta kelių architektūrų produktams supakuoti
- `Dockerfile.source`: nepriklausomo kelių etapų šaltinio kodo kūrimo apibrėžtis, skirta aplinkoms be kryžminės kompiliacijos
- `dist.js`: remiantis „Bun" sukurtas skriptas, skirtas kelių architektūrų kompiliacijai, paskelbimui viešajame registre ir trumpojo aprašo sinchronizavimui
- `conf/anydb.nt`: į vaizdą įpakavimo metu įtraukiamas numatytasis serverio konfigūracijos šablonas

## Greitas konteinerių klasterio paleidimas

Kasdieniniam naudojimui, demonstraciniam orkestravimui ir vienu spustelėjimu kuriamai vietinei kūrimo aplinkai su valdymo konsole sukurti atskiri subrepozitoriai. Paleidimui tiesiog klonuokite šį diegimo repozitorių:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Paleiskite lengvą demonstracinį klasterį (automatiškai prijungiami ./data/pd ir ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# arba vienu spustelėjimu vykdomu kūrimo ir derinimo skriptu paleiskite pilną vietinę aplinką su integruota valdymo konsole
cd dev && ./up.js
```

Nepavykus pasiekti „GitHub", galima klonuoti naudojant „AtomGit" adresą: `https://atomgit.com/anydb/docker.git`. Daugiau informacijos apie katalogus ir parinktis rasite [konteinerio diegimo repozitorijuje](https://github.com/anydb-run/docker).

## Vaizdų parinkimas ir kūrimo strategija

- Vykdymo pagrindas naudoja [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) privilegijų neturinčią versiją, kurioje paliktos tik minimalios dinaminės vykdymo bibliotekos ir sertifikatai, o komandos interpretatorius bei paketų tvarkyklė pašalinti, kartu išsaugant gebėjimą dinamiškai įkelti išorinius papildomus modulius
- Kompiliacijos metu įjungiami pilni nuorodų optimizavimai, vieno kompiliacijos vieneto režimas, tiesioginis išimčių nutraukimas ir simbolių apkarpymas. Priimančiojoje mašinoje kryžminai sukompiliavus dviejų architektūrų vykdomuosius failus, jie iškart įdedami į bazinį vaizdą
- Kalbant apie procesoriaus instrukcijų bazinę liniją, darbalaukio ir serverių platformoms būtina AVX2 bei AES instrukcijų rinkinių parama, o įterptosioms ir didelės tankumo serverių platformoms – papildomų šifravimo bei vektorinių instrukcijų rinkinių parama

## Kompiliavimas ir skelbimas viešajame tinkle

### Aplinkos reikalavimai

- „Bun" vykdymo aplinka, reikalinga skelbimo scenarijui paleisti
- Įrankių grandinė, nurodanti konkrečios versijos naktinę „Rust" kompiliatoriaus versiją ir standartinės bibliotekos šaltinio kodo komponentus
- „Zig" ir pakavimo kūrimo priemonė, skirta kelių architektūrų kryžminei kompiliacijai
- Konteinerių variklio aplinka, kurioje jau atlikta tikslinės viešojo vaizdų saugyklos autentifikacija ir prisijungimas

### Vieno paspaudimo skelbimo procesas

Įėjus į vaizdo pakavimo katalogą, pagal poreikį galima atlikti peržiūrą, oficialų paskelbimą viešajame registre, tik trumpojo aprašo atnaujinimą arba vietinę vienos architektūros patikrą:

```bash
cd anydb/docker/anydb

# Peržiūrėkite nustatytą kontekstą, saugyklos pavadinimą, versijos numerį ir vykdominų komandų seką
./dist.js --dry-run

# Tarparchitektūriškai kompiliuokite produktus dviem architektūroms, sukurkite mišrojo sąrašo vaizdą, paskelbkite jį viešajame registre ir sinchronizuokite anglų kalbos trumpąjį aprašą
./dist.js

# Tik sinchronizuokite repozitorijos anglų kalbos trumpąjį aprašą su „Docker Hub" – vaizdo kompiliacija ir paskelbimas nebus vykdomi
./dist.js --readme-only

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
- `--readme`: aiškiai nurodo dokumento, skirta „Docker Hub" repozitorijos trumpajam aprašui atnaujinti, kelią (numatyta, kad pirmenybė teikiama diegimo repozitorijos pagrindinio katalogo dokumentui, o siekiant ribą grąžinama prie įsklepto tik anglų kalbos šaltinio dokumento)
- `--readme-only`: tik sinchronizuoja ir atnaujina „Docker Hub" repozitorijos trumpąjį aprašą, praleidžiant kompiliaciją ir vaizdo paskelbimą
- `--no-readme`: paskelbus vaizdą praleidžiamas „Docker Hub" repozitorijos trumpojo aprašo sinchronizavimas
- `--dry-run`: tik atspausdinkite analizės rezultatus ir veiksmų planą, nevykdydami tikrojo kompiliavimo ar vaizdo skelbimo

### Nepriklausomas kelių etapų šaltinio kodo kūrimas

Nepertraukiamojo integravimo aplinkoje, kurioje nėra iš anksto įdiegtų tarparchitektūrinių kompiliatorių, pagrindinės kodo darbo srities pagrindiniame kataloge galima paleisti standartinį daugiapakopio aprašo failą, kad būtų užbaigtas pakavimas ir paskelbimas:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
