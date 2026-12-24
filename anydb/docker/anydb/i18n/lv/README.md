# AnyDB konteinera attēla izveide un publicēšana publiskajā tīklā

Nodrošina AnyDB vairāku arhitektūru konteinera attēlu definīcijas, pamatpakalpojumu konfigurāciju un automatizētus kompilēšanas un publicēšanas rīkus.

Attēls ir iepakots uz minimālas dinamiskās izpildvides pamata, samazinot izmēru, vienlaikus saglabājot iespēju dinamiski ielādēt ārējos paplašinājuma moduļus. Tas ir gatavs tūlītējai izmantošanai, lai savienotos ar izkliedētu atslēgu–vērtību glabāšanas klasteri un nodrošinātu saderīgu protokola pakalpojumus.

## Kataloga apraksts

- `.dockerignore`: būvēšanas konteksta baltā saraksta fails, kas atļauj tikai šķērskompilēšanas rezultātus un noklusējuma konfigurācijas direktorijas
- `Dockerfile`: vieglas darba vides attēla definīcija dažādu arhitektūru izstrādājumu iepakojumam
- `Dockerfile.source`: neatkarīga daudzposma avota koda būvniecības definīcija bez krusteniskās kompilācijas vides
- `dist.js`: uz Bun balstīts skripts šķērsarhitektūru kompilēšanai, publiskajā repozitorijā publicēšanai un satura lapas sinhronizēšanai
- `conf/anydb.nt`: noklusējuma servera konfigurācijas veidne, kas tiek iekļauta attēlā

## Ātra konteinera klastera palaišana

Izvietojuma repozitorijs ir atbildīgs par PD un TiKV attēlu veidošanu un publicēšanu. AnyDB attēlā tiek iekļauts tikai tā serveris, klients un noklusējuma konfigurācija. Lai palaistu klasteri, pietiek klonēt izvietojuma repozitoriju.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Palaist vienkāršāko demonstrācijas klasteri (dati tiek saglabāti mapēs ./data/pd un ./data/tikv)
./up.js

# Vai arī palaist vietējo vienas klikšķa attīstības vidi, kurā pgAdmin un phpMyAdmin konsoles darbojas bez paroles (automātiski pielāgojas sistēmas valodai)
./dev.js
```

Ja nav pieejams GitHub, klonēšanai var izmantot AtomGit adresi: `https://atomgit.com/anydb/docker.git`. Plašāku informāciju par direktorijām un opcijām skatiet [konteinera nodošanas repozitorijā](https://github.com/anydb-run/docker).

## Attēla izvēle un būvniecības stratēģija

- Izpildvides pamatā tiek izmantots [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) nepilnvarotais variants, kurā saglabātas tikai minimālās dinamiskās izpildvides bibliotēkas un sertifikāti, bet ir izņemti komandu interpretatori un pakotņu pārvaldnieki, vienlaikus saglabājot iespēju dinamiski ielādēt ārējos paplašinājumus
- Kompilācijas fāzē iedarbināta pilna saites laika optimizācija, viena kompilācijas vienība, tieša izņēmuma beigšanas stratēģija un symbolu apgriešana; pēc krusteniskās kompilācijas mājsaimniecības mašīnā divu arhitektūru izpildāmas datnes tiek tieši ievietotas darba vides attēlā
- Procesora instrukciju bāzes ziņā: darbvirsmas un servera platformām jāatbalsta AVX2 un AES instrukciju kopas, iebūvētajām un blīvās serveru platformām — paplašinātas šifrēšanas un vektoru instrukciju kopas

## Kompilēšana un publicēšana publiskajā tīklā

### Vides prasības

- Bun izpildes vide, kas nepieciešama publicēšanas skripta izpildei
- Rīku ķēdes konfigurācija ar noteiktā versijas nakts Rust kompilatoru un standarta bibliotēkas avota koda komponentēm
- Zig un iesaiņotājs būvētājs šķērskompilācijai starp arhitektūrām
- Konteinera dzināja vide, kurā jau ir pabeigta autentifikācija un pieteikšanās mērķa publiskajā attēlu reģistārā

### Publicēšanas process ar vienu klikšķi

Pēc iekļūšanas attēla iepakojuma direktorijā pēc vajadzības varat veikt priekšskatīšanu, oficiālu publicēšanu publiskajā tīklā, atjaunināt tikai satura lapu vai veikt lokālu vienas arhitektūras pārbaudi:

```bash
cd anydb/docker/anydb

# Priekšskatiet atpazīto kontekstu, reģistra nosaukumu, versijas numuru un komandu sēklu, kas jāizpilda
./dist.js --dry-run

# Šķērskompilēt divu arhitektūru rezultātus, izveidot jaukta saraksta attēlu, publicēt publiskajā repozitorijā un sinhronizēt angļu satura lapu
./dist.js

# Sinhronizēt tikai repozitorija angļu satura lapu Docker Hub, neizraisot attēla kompilēšanu un publicēšanu
./dist.js --readme-only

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
- `--readme`: tieši norāda dokumentācijas ceļu, kas tiks izmantots Docker Hub repozitorija satura lapas atjaunināšanai (noklusējuma kārtā priekšroka tiek dota nodošanas repozitorija saknes dokumentācijai; tās nepietiekamības gadījumā tiek izmantota iebūvētā angļu avota dokumentācija)
- `--readme-only`: sinhronizēt un atjaunināt tikai Docker Hub repozitorija satura lapu, izlaižot kompilēšanu un attēla publicēšanu
- `--no-readme`: pēc attēla publicēšanas izlaist Docker Hub repozitorija satura lapas sinhronizēšanu
- `--dry-run`: Tikai izdod analīzes rezultātus un komandu plānu, neizsaukot īstu kompilēšanu vai attēlu pārsūtīšanu

### Neatkarīga avota koda daudzposmu būvniecība

Nepārtrauktās integrācijas vidē, kurā nav iepriekš instalēti šķērskompilētāji, galvenā koda darba zonas saknē var izpildīt standarta daudzposmu apraksta failu, lai pabeigtu iepakojumu un publicēšanu:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
