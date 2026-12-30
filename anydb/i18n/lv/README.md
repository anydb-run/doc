<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Noklikšķiniet, lai izmēģinātu AnyDB sadalīto datubāzi" />
    </picture>
  </a>
</p>

# AnyDB

Mākslīgā intelekta ērā galvenie datubāzu lietotāji pakāpeniski pāriet no cilvēka uz inteliģentiem aģentiem.

Viena saruna, viens uzdevums, viena lietojumprogrammas ģenerēšana — datubāzes tiek izveidotas jebkurā laikā un vietā, nepārtraukti pieaugot to skaits.

Šis jauns neierobežotu datubāzu modelis tieši sabruka tradicionālo datubāzu arhitektūru:

- Neizturama masu mikrodatabāzu slodze:

  Tradicionālās datubāzes katram instancei piešķir procesus, kopīgo atmiņu un savienojumu krājtuvus, un pat tukšgājienā tās ieņem lielu atmiņas apjomu.

  Skatoties pret bezgalīgām mikrodatabāzēm, kuras var izveidot jebkurā brīdī un kuras ilgu laiku guļ, aparatūra ir nepietiekama — paliek vien bezspēcības sajūta.

- Operatīvās uzturēšanas sarežģītība ir augsta:

  Kad attīstības izmaksas nemainīgi samazinās, «viens teikums — viena tīmlapa» kļūst par standarta praksi.

  Vides izveidošana un atsevišķo atslau konfigūrešana inteliģentiem aģentiem kļūst par jaunu operatīvās uzturēšanas izmaksu.

  Datubāzes, objektu glabātava, domēni, sertifikāti, e-pasts un planētie uzdevumi, un tā tālāk, un tā tālāk.

  Daudzas pakalpojumu kopa strādā katra pa sev, un uzturēšanas izmaksas ir augstas.

- Izpēles iespējas ir ierobežotas:

  Piedāvājumi, piemēram, [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), balstās uz SQLite un objektu glabātavu — sākumā ir viegli, taču vienas datubāzes tilpuma limits ir tikai 10 GB, un rakstīšana ir ierobežota ar vienpunkta secību.

  Lai tikai kāda nejauši izveidota lietojumprogramma sāk pēkšņi saņemt lielu trafiku vai dati strauji pieaug — ļoti drīz tiks saskarts ar kapacitātes un caurlaidspējas arhitektūras griestiem.

Jaunā laikmetā ir vajadzīga jauna arhitektūra.

AnyDB ir radīts tieši tam — būvēts no nulles uz Rust, pilnstacka pamatne, kas atbalsta bezgalīgās datubāzes mākslīgā intelekta laikmetā.

AnyDB = objektu glabātava + datubāze + serverless funkciju izpildes vide + planētie uzdevumi + e-pasta servers + sertifikātu automātiska pieprasīšana + domēnu rezolūcija + …

## Arhitektūras priekšrocības

### Atbalsts bezgalīgām datubāzēm un bezgalīgām tabulām

Tradicionālās datubāzēs katra jauna datubāze vai tabula prasa izveidot jaunus katalogus un vairākus fiziskos failus failu sistēmā, kopēt sistēmas katalogus, aizņemt vairākus MB diska telpas un ievērojamu apjumu atmiņas un failu desmitoru. Sasniedzot desmitus tūkstošu, mezgls vairs nespēj noturēties.

AnyDB katra organizācija, datubāze un tabula ir tikai viegls numurēts prefikss vienotā atslau telpā — netiek izveidoti fiziski faili, ne arī piešķirti atseviški procesi vai fiksāti atmiņas pulci.

Jaunas tukšas organizācijas vai tukšas datubāzes izveide pie diska pievieno tikai apmēram 1 KB metadatu; jaunas tukšas tabulas izveide — tikai dažas desmitu bajtu metadatas.

Dati un metadati tiek ielādāti pēc pieprasījuma un atbrīvojumi, kad nav aktīvi: pat ja klasterī atrodas miljoni datubāzu un tabulu, ko izveidojuši inteliģenti aģenti un kuras ilgu laiku guļ, bez pieprasījumiem atmiņas izmaksas ir gandrīz nulas, bet saņemot pieprasījumu atbilde ir momentāna.

### Viena pamatsistēma aptver visu kaudzi un samazina uzturēšanas izmaksas

Vienots attēls nes visas spējas, kas nepieciešamas pilnai tīmekļa vietnes aizmugurai, un tās var aktivizēt pēc vajadzības:

- Izkliedētā relācijas datubāze (saderīga ar PostgreSQL, ar iebūvētu vektora un pilnteksta meklēšanu)
- S3 saderīga objektu krātuve
- Bezservera funkciju izpildes vide
- Izkliedētā plānotie uzdevumi
- E-pasta serveris
- Automatizēta sertifikātu saņemšana
- Autoritatīva domēnu nosaukumu rezolūcija

Vairs nav atkārtoti jākonfigurē atslēgas starp vairākiem desmitiem ārējo mākoņpakalpojumu; vienas organizācijas ietvaros var vienoti iestatīt autorizāciju, ierobežojumus un viena klikšķa atgūšanu.

Bezservera funkciju izpildes vides, datubāzes dzinēja un objektu krātuves apvienošana vienā procesā tieši novēlmo starpdienestu komunikācijas izmaksas, nodrošinot ievērojamu veiktspējas uzlabojumu:

- Novēršot daudzhopu tīkla un vārtu izmaksas:

  Tradicionālajā mākoņa arhitektūrā funkcijas datubāzes vaicājumiem jāiet caur tīklu, TLS rokasspāri un savienību pulka starpnieku (tajā pašā servera telpā parasti 1–5 ms, starpzonu vai caur HTTP vārtiem bieži 10–30 ms); funkciju vai datubāzes rakstīšana/lasišana mākoņa objektu krātuvē prasa HTTPS, paraksta autifikāciju un vārtu pārsūtīšanu (viens reizes 10–50 ms, garajā aste bieži 50–150 ms).

  Viens biznesa pieprasījums, kas satur dažus datubāzes vaicājumus un vienu vai divu failu lasīšanu/rakstīšanu, tikai starpdienestu tīkla ietieni patērē desmitus līdz simtiem milisekunžu.

- Procesa iekšējs tiešs savienojums, galapunkta ievērojama paātrinājums:

  AnyDB apvieno iebūvēto `workerd` funkciju izpildes vidi, datubāzes dzinēju un objektu krātuvi vienā procesā, koplietojot vienu `hio` notikumu ciklu. Funkcijas piekļuve šī mezgla datubāzei, objektu krātvei un notikumu trigerim iet tieši caur procesa iekšējo kanālu — nulle HTTP, nulle papildu šifrēšanas rokasspāru, nulle ārējo vārtu pārsūtīšana.

  Šī mezgla viena datubāzes vaicājuma un objekta lasīšanas/rakstīšanas laiks samazinās līdz 0,1–0,5 ms līmenim (klastera starpmezglu savienojumi caur iekšējo tīklu QUIC arī tikai 0,5–2 ms).

  Salīdzinot ar tradicionālo daudzdienu arhitektūru, vienas krātuves un datubāzes komunikācijas latence samazinās 10–50 reižu; tipiskam API vai aģenta uzdevumam, kas satur virknes datubāzes vaicājumus, failu lasīšanu/rakstīšanu un atpakaļsaites izsaukšanu, galapunkta atbilžu ātrums parasti palielinās 5–20 reižu, un augstas paralēlas slodzes garās astes latence ievērojami saruk.

### Ievērojams glabāšanas izmaksu samazinājums

- Objektu krātuve: kļūdu izslēgšanas kodi un slāņota caurspīdīga saspiešana

  Tradicionālā trīs kopiju pieeja prasa 3 reižu diska telpu, bet kļūdu izslēgšanas kodi — tikai 1,5 reižu (mazos klasteros `2+1`, `4+2`) vai pat 1,25 reižu (lielos klasteros `8+2`, `16+4`) — tādējādi vien ar rezerves veidu ietaupot 50–58 % telpas.

  Pieskaitot tīri Rust implementēto `mzstd` un LZ4 slāņoto caurspīdīgo saspiešanu, žurnāliem, JSON un teksta objektiem parasti var ietaupīt vēl 50–75 % (jasaspiesti audio/video un attēli tiek automātiski laiski, neiztērējot papildu aprēķinu jaudu).

- Relācijas datubāze: ievērojamas izmaksu samazinājums salīdzinājumā ar tradicionālo PostgreSQL trīs kopiju pieeju

  Tradicionālā augstās pieejamības PostgreSQL parasti tiek izvietots ar vienu primāro un divām sekundārajām kopijām (trīs kopiju konfigurācija), un tabulas dati, indeksi un žurnāli tiek glabāti trīs kopijās.

  Turklāt PostgreSQL pēc noklusējuma aktivizē vienvērtības saspiešanu (TOAST, izmantojot `pglz` vai `lz4`) tikai laukiem, kas pārsniedz 2 KB; parastajās biznesa tabulās lielākā daļa mazo rindu, īso tekstu un indeksa lapu praktiski netiek saspiesti.

  AnyDB saspiež tabulas un indexus pēc datu blokiem slāņotā veidā (karajam slānim LZ4, siltajam un aukstajam slānim `mzstd` ar augstāku saspiešanas koeficientu un kopīgas leksikas atbalstu), pēc tam raksta uz diska pēc kļūdu izslēgšanas kodiem (1,5 reizes vai 1,25 reizes); fona uzdevumiem pietiek ar vienu reizes sapulcināšanu.

  Kopējais saspiešanas koeficients un kļūdu izslēgšanas kodu priekšrocības: pat ja biznesa dati ir galvenokārt lieli teksti (PostgreSQL jau ir aktivizējis TOAST saspiešanu), kopējā diska telpas lietošana parasti ir tikai trešdaļa līdz piektdaļa no tradicionālās trīs kopiju pieejas; ja galvenokārt ir parastas mazas rindas un daudz indeksu, diska telpas lietošana var samazināties līdz piektdaļai līdz desmitdaļai.

### Pārsniedz vienas datubāzes robežas un nodrošina vienmērīgu horizontālo paplašināšanu

- Ļoti viegls starts, un apjoma pieauguma gadījumā datubāzes nav jāpārvieto:

  AnyDB pamatā ir iebūvēta izkliedētā shemu datu glabāšana.

  Ātri izveidotas mikrodatubāzes, palielinoties datplūsmai, automātiski paplašinās pāri fragmentiem un mezgliem, bez nepieciešamības apturēt darbību, dalīt datubāzes vai migrēt starp dzinējiem.

- Nestāvotais aprēķinu slānis:

  Visi pastāvīgie dati tiek akumulēti objektu krātuves slānī; aprēķina mezglos lokāli paliek tikai brīvi izmetami paātrināšanas kešatmiņas.

  Aprēķina mezgli var tikt palielināti vai samazināti atbilstoši plūsmai jebkurā brīdī; pat negaidīta krišana neprasa lokālā diska glābšanu — kad līgums beidzas (noklusējumā 15 sekundes, pielāgojams pēc vajadzības), citi mezgli automātiski pārņem, un apstiprināto transakciju zaudējumi ir nulle.

- Atbalsts karajam paplašinājumam:

  Krātuves mezgli un krātuves pulci pilnā ceļā atbalsta bez apturēšanas tiešsaistes paplašināšanu — bez slēgšanas laika, datu migrācijas vai veco datu atjaunošanas.

  Piemēram, sākumā ar 3 mašīnām izveidots `2+1` krātuves pulks; pieaugot datu apjomm un pievienojot jaunas mašīnas, var tieši pēc telpas taupīgāka `8+2` proporcijas pievienot jaunu pulku — palielinot jaunā pulka svaru, jaunie dati automātiski plūst uz jauno pulku.

  Lai noņemtu vecās mašīnas, senā pulka svaru samazina līdz 0; fona process automātiski ar ātruma ierobežojumu pārvieto vecos datus uz jauno pulku, ļaujot tiešsaistes lasīšanas/rakstīšanas plūsām iet priekšplānā, un, pārvietojot, veco pulku var droši noņemt no darba.

- Fona apvienošanas un tiešsaistes vaicājumu atdalīšana:

  Datu sapulcināšana un atkritumu izšūšana, kas prasa intensīvu disku darbību, var tikt atdalīta uz atsevišķām zemām izmaksu mašīnām un izpildīta asinhroni, neaptverot tiešsaistes vaicājumu aprēķinu un disku joslas platuma, nodrošinot stabilu latenci augstā paralēlā slodzē.

### Pašu izstrādāts pamatnes izpildes vide un savienojumu guļošana

- Pašu izstrādāta asinhronā izpildes vide un tīkla bibliotēka:

  Pamats izveidots uz pašu izstrādātā [hio](https://atomgit.com/anydb/hio), kas pilnībā aptver asinhrono plānošanu, failu I/O, kā arī TCP, UDP, TLS, HTTP un QUIC tīkla stekus; Linux vidē pēc noklusējuma aktivizēts `io_uring` ar automātisku `epoll` saderību.

  Arhitektūra ar vienu dredzi uz kodolu: darba dredzes ir vienpusēji saistītas ar CPU kodoliem, katram kodolam ir sava neatkarīga notikumu cilpa un atmiņas pulks, novēršot karajās ceļās starpkodolu slēdzeņu konkurenci un konteksta pārslēgumus.

  11 dažādu platformu reālo mašīnu un 103 veiktspējas testu salīdzinājumā vidējais paātrinājums pret populāriem Rust asinhronajiem izpildlaikiem sasniedz ×1.4.

- Liels neaktīvo savienojumu skaits gandrīz neaizņem atmiņu:

  Linux vidē reāla mērījumi: 20 000 brīvas TCP savienojums aizņem tikai 311,2 KiB kaudes atmiņas, vai 15 bajti uz vienu savienojumu.

  Kad savienojums nonāk neapstrādāta stāvoklī, sistēma atbrīvo tā lasīšanas/rakstīšanas kešatmiņu un izpildes kontekstu, atstājot tikai ļoti mazu marķieri, lai klausītos portu, vairs neiztērējot atmiņu.

  Ilgu laiku nekustīgos savienojumos sesijas stāvoklis tiek tālāk centralizēts un pako; atbrīvotā fiziskā atmiņa tiek regulāri sakopota un atdota operētājsistēmai.

  Tiklīdz klients sūta jaunu pieprasījumu, sistēma momentāli pamodina un atjauno scenāriju — biznesa līmenī tas nav pamanāms.

## Ātra pieredze

Ar vienu Docker komandu palaiet viena mezgla instanci ar noturīgu disku (vietā paroli ievadiet savu):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Vairāk par lokālo attīstību, veselības pārbaudi un Compose orķestrāciju skatīt [Attīstības vide](./deploy/dev.md); produkcijas plāksnī diska bināru uzstādīšana un augstās pieejamības klasteris skatīt [Produkcijas klasteris](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` tiek izmantots tikai, lai iestatītu noklusēto PostgreSQL paroli; ja vienlaikus ir jāiestata S3 objektu krātuves piekļuves atslēgas, skatiet [Inicializācija un kredenciālu pārvaldība](./deploy/init.md).

## Dokumentācijas navigācija

- [Arhitektūras pārskats](./arch/overview.md): pilnās pilnsteka slāņu novietošana, daudzu nomaksātāju pārvaldība un visu slāņu kopīgā procesa integrācijas mehānismi.
- [Objektu krātuves slānis](./arch/storage.md): S3 protokola saderība, kļūdu korekcijas kodi, slāņu kompresija, karšā kapacitātes palielināšana, konsensa maršrutēšana un tieša rakstīšana uz neapstrādātu disku.
- [Relacionālās datubāzes slānis](./arch/db.md): PostgreSQL saderība, objektiem orientētas krātuves atslēgu–vērtību dzinējs, divu līmeņu kešatmiņa, bezstāvokļa aprēķini un sadalītas transakcijas.
- [Funkciju izpildes vide un paplašinātie pakalpojumi](./arch/runtime.md): iebūvēta `workerd` funkciju izpildes vide, sadalīti laika plānoti uzdevumi, e-pasts, sertifikāti un domēnu vārdu rezolūcija.
- [Attīstības vide](./deploy/dev.md): Docker viena mezla ātrā palaišana, noturības validācija, daudzu organizāciju pārvaldība un Compose orķestrēšana.
- [Produktīvā klasteris](./deploy/cluster.md): Linux bināru pakotnes un systemd izvietošana, trīs mezlu augstās pieejamības un krātuves–aprēķinu atdalīšanas klasteris.
- [Inicializācija un kredenciālu pārvaldība](./deploy/init.md): vienmezla parole, visu dzinēju inicializācija (PostgreSQL un S3 atslēgas) un saknes administratora atjaunošana.
- [Kontroles plāna lomu sadalījums un žetoni](./deploy/control.md): datu bāzes un HTTP saskarņu lomu sadalījums, kā arī vienots žetonu modelis.
- [PostgreSQL atvēršana un tiesības](./pg/provision.md): daudzu organizāciju un datu bāzu pārvaldība, lomu pilnvarojumi un iebūvēti paplašinājumi.
- [Objektu krātuves atvēršana un izvietošana](./storage/provision.md): krātuves pulki, piekļuves atslēgas, klientu pievienošana un tiešsaistes palielināšana.
- [Funkciju izpildes vides atvēršana un izvietošana](./fn/provision.md): funkciju publicēšana, sakas izsaukšana un procesa iekšējā saistīšana.
- [Konfigurācijas failu atsauce](./deploy/config.md): pilnīgs `node.nt` un katras izvēles lomas `.nt` failu, kā arī vides mainīgo apraksts.
- [Domēnu vārdu rezolūcija](./dns/provision.md): autoritatīvas zonas un ieraksti, dinamiski veidotie e-pasta ieraksti.
- [Sertifikātu automatizācija](./cert/provision.md): ACME automātiska izsniegšana un atjaunināšana, karšā ielādēšana un vairāku galapunktu pārsūtīšana.
- [E-pasta pakalpojums](./mail/provision.md): e-pasta domēna atvēršana, DKIM, maršrutēšanas pārvirzīšana un sūtītāja konti.

## Būvēšana no pirmkoda

Ja jāsamazina bināra izmērs atkarībā no lomām vai jāpiedalās kodola attīstībā, var tieši klonēt atvērtā koda repozitoriju `anydb` un kompilēt (iepriekš instalējot Rust rīku komplektu un [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Fiksētās versijas neatkarīgā workerd iegūšana (nepieciešama, lai atrisinātu lietojumprogrammas darba platnes atkarības)
./sync.js

# Servera komponentes (anydbd) un komandrinda rīka (anydb) kompilēšana
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Noklusējuma kompilējums jau ietver PostgreSQL, S3, objektu krātuvi, sadalīto atslēgu–vērtību, konsensu, laika plānotus uzdevumus, domēnu vārdu rezolūciju un e-pasta funkcionalitāti; Bazel instalācija nav nepieciešama. Ja bezserveru funkciju izpildes vidi (`workerd`) ir jāiekļauj kompilācijā, instalējiet Bazel un ieslēgiet `worker_workerd` funkciju.

Neatkarīgas būvēšanas piemēri ar dažādu lomu kombinācijām:

```sh
# Uzbūvēt tikai glabāšanas pamatu (objektus, atslēgu-vērtību pārus, konsensu un kompaktēšanu)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Uzbūvēt tikai PostgreSQL un S3 vārteju
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ja jāpiedalās attīstībā un jāizpilda testu kopums, palaidiet `./init.sh`, lai instalētu kopīgos attīstības skriptus, pēc tam palaidiet `./test.sh`; pirms kompilēšanas var izmantot arī `./sync.js --dry-run`, lai iepriekš pārbaudītu darba platnes katalogus. Plašāka informācija par darba platnes validāciju, moduļu testēšanu un kompilēšanu bezsaistē: [Vienas repozitorijas kompilēšana un testēšana](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Saistītie repozitoriji un papildu lasāmviela

- [Docker Hub oficiālie tēli](https://hub.docker.com/r/anydb/anydb): Linux AMD64 un ARM64 arhitektūru iepriekšveidoti tēli.
- [Konteinoru orķestrēšana un izstrādes vide ar vienu klikšķi](https://github.com/anydb-run/docker): vienserversa un divu datubāzu izstrādes orķestrēšana, natīva PostgreSQL salīdzinājuma vide un tīmekļa konsole.
- [Savietojamības testu komplekts](https://atomgit.com/anydb/compat): galu galu savietojamības validācija, izmantojot reālus draiverus un atvērtā koda lietojumprogrammas.
- [Veiktspējas novērtēšanas darba vide](https://atomgit.com/anydb/bench): YCSB, TPC-H un objektu krātuves jaukto slodžu etalontesti.
