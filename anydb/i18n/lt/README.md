<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Spustelėkite ir išbandykite AnyDB skirstomąją duomenų bazę" />
    </picture>
  </a>
</p>

# AnyDB

Dirbtinio intelekto epochoje pagrindiniai duomenų bazės naudotojai keičiasi – vietoj žmonių tampa agentais.

Vienas pokalbis, viena užduotis, vienas programėlės sukūrimas – duomenų bazės kuriamos bet kada ir bet kur, nuolat didėja.

Šis neribotų duomenų bazių naujasis modelis tiesiogiai sprogo tradicinę duomenų bazės architektūrą:

- Neįveikiamas masinių mikrobazių srautas:

  Tradicinės duomenų bazės kiekvienam pavydžiui priskiria procesus, bendrinę atmintį ir sujungimų poolus – net tuščiąja eiga užima didelį atminties kiekį.

  Susidūrę su begaline mikro duomenų bazių sankaupa, kurios bet kada gali būti sukurtos ir ilgam pereiti į ramybės režimą, aparatinės įrangos ištekliai tiesiog nepakanka – belieka tik apgailestauti.

- Didelis eksploatacijos sudėtingumas:

  Kai plėtros kustos nuolat mažėja, „vienu saku sukurti svetainę" tampa norma.

  Agentams aplinkos sukūrimas ir raktų konfigūravimas tampa nauja eksploatacijos kusta.

  Duomenų bazės, objektų saugykla, domenai, sertifikatų, el. paštas ir planuotos užduotys – ir t. t.

  Keli paslaugų rinkiniai veikia atskirai, priežiūros kustos dideli.

- Ribotas plėtotumas:

  „[Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/)" pavyzdžiu siūlomas sprendinys pagrįstas „SQLite" ir objektų saugykla – nors pradžioje lengvas, vienos duomenų bazės talpa neviršija 10 GB, o užrašymai apriboti vieno taško seiliu.

  Kai kuri nors atsitiktinai sukurta programėlė patiria srauto sprogį ir duomenų antplūdį, greitai susidūrima su talpos ir pralaidumo architektūriniu stogu.

Naujas laikas reikalauja naujos architektūros.

AnyDB sukurtas būtent šiam tikslui: pastatytas nuo nulio Rust kalba, specialiai dirbtinio intelekto amžiui pritaikyta visos krūvos pagrindinė platforma, palaikanti begalines duomenų bazes.

AnyDB = objektų saugykla + duomenų bazė + be serverio funkcijų vykdymo aplinka + planuotos užduotys + el. pašto serveris + sertifikatų automatinis prašymas + domeno išryškinimas + …

## Architektūros pranašumai

### Palaiko begalines duomenų bazes ir begalines lenteles

Tradicinėse duomenų bazėse, kuriant kiekvieną duomenų bazę ar lentelę, failų sistemoje būtina sukurti naujus katalogus ir kelis fizinius failus, nukopijuoti sistemos katalogus, dėl ko sunaudojama kelios MB disko vietos, nemažai operatyviosios atminties ir failų deskriptorių; sukūrus dešimtis tūkstančių tokių objektų mazgas tiesiog negali pakelti.

AnyDB kiekviena organizacija, duomenų bazė ir lentelė yra tik lengvas numeruotas prefiksas vieningoje raktų erdvėje – fizinių failų nesukuriama, atskirų procesų ar fiksuotų atminties baseinų taip pat nepriskiriama.

Sukūrus tuščią organizaciją ar tuščią duomenų bazę, diske atsiranda tik apie 1 KB metaduomenų; sukūrus tuščią lentelę – vos keli šimtai baitų metaduomenų.

Duomenys ir metaduomenys įkelami tik prireikus, o neaktyvūs automatiškai išmeta: net jei klasterio mazguose ilsisi milijonai agentų sukurtų ir ilgą laiką neaktyvių duomenų bazių bei lentelių, nesant užklausų jų naudojama atmintis beveik nulinė, o gavus užklausą atsakas teikiamas akimirksniu.

### Vienas pagrindas apima visą technologijų krūvą ir mažina administravimo sąnaudas

Viena konteinerio kopija apjungia visus visos svetainės užnugario reikalingus gebėjimus, kuriuos galima įjungti tik prireikus:

- Paskirstyta santykinių duomenų bazė (suderinama su „PostgreSQL", integruota vektorinė ir visatekstinė paieška)
- Valkey raktų vertių skaitymas ir rašymas, Lua scenarijai bei tik skaitymo kopijos (įjungiamos pagal poreikį)
- Su S3 suderinama objektinė saugykla
- Be serverio funkcijų vykdymo aplinka
- Paskirstytos suplanuotos užduotys
- Pašto serveris
- Automatizuotas sertifikatų išdavimas
- Autoritetingas domeno vardų skaidymas

Nebereikia nuolat konfigūruoti raktų tarp keliolikos išorinių debesies paslaugų – vienai organizacijai galima vieningai nustatyti leidimus, limitus ir vienu mygtuku atkurti išteklius.

Sujungus be serverio funkcijų vykdymo aplinką, duomenų bazės variklį ir objektinę saugyklą viename procese, galima tiesiogiai panaikinti tarp paslaugų ryšio sąnaudas ir gerokai padidinti našumą:

- Atsisakoma kelių tinklo šuolių ir šliuzų sąnaudų:

  Tradicinėje debesies architektūroje funkcijai kreipiantis į duomenų bazę reikia įveikti tinklo kanalus, TLS rankos paspaudimą ir ryšių baseino tarpininkavimą (tame pačiame duomenų centre paprastai trunka 1–5 ms, o tarp regionų arba per HTTP šliuzą – 10–30 ms); funkcijai ar duomenų bazei skaitant ar rašant į debesies objektinę saugyklą dar reikia HTTPS, signatūros autentiškumo patikrinimo ir šliuzo persiuntimo (vienas kartas trunka 10–50 ms, o ilgieji galai siekia 50–150 ms).

  Jei viena verslo užklausa apima vos kelis duomenų bazės užklausimus ir vieną ar du failų skaitymo ar rašymo veiksmus, vien tarp paslaugų tinklo kelionė pirmyn ir atgal gali užtrukti nuo keliolikos iki šimto milisekundžių.

- Tiesioginis ryšys proceso viduje – gerokai greičiau nuo pradžios iki pabaigos:

  AnyDB integruotą `workerd` funkcijų vykdymo aplinką, duomenų bazės variklį ir objektinę saugyklą sujungia viename procese, kuriame naudojamas bendras `hio` įvykių ciklas. Funkcijoms kreipiantis į vietinio mazgo duomenų bazę, objektinę saugyklą ar įvykių trigerius, ryšys užmezgamas tiesiogiai proceso viduje – be jokio HTTP, be papildomo šifravimo rankos paspaudimo, be išorinio šliuzo persiuntimo.

  Vietiniame mazge vieno duomenų bazės užklausos ir objektų skaitymo bei rašymo trukmė nukrenta iki 0,1–0,5 ms lygio (net tarp klasterio mazgų, naudojant vidinio tinklo tiesioginį QUIC ryšį, trunka tik 0,5–2 ms).

  Palyginti su tradicine, iš kelių paslaugų surinkta architektūra, vieno saugojimo ar duomenų bazės užklausimo vėlavimas gali sumažėti 10–50 kartų. Tipiniuose sąsajų ir agentų užduočių srautuose, kuriuose viena užklausa nuosekliai atlieka duomenų bazės užklausas, failų skaitymą ar rašymą bei sukelia grįžtamuosius skambučius, bendras atsako greitis paprastai padidėja 5–20 kartų, o esant dideliam konkurencingam srautui gerokai susiaurėja ir ilgieji vėlavimo galai.

### Didelis saugojimo sąnaudų sumažėjimas

- Objektinė saugykla: ištrynimo kodai ir sluoksniuota skaidri kompresija

  Palyginti su tradicine trimis kopijomis sistema, kuriai reikia trigubai daugiau disko vietos, ištrynimo kodams pakanka 1,5 karto daugiau (mažuose klasteriuose – `2+1`, `4+2`), o dideliuose klasteriuose – net 1,25 karto (`8+2`, `16+4`). Vien dėl perteklinumo sutaupoma 50–58 % ar daugiau vietos.

  Pritaikius dar ir visiškai Rust parašytą sluoksniuotą skaidriąją `mzstd` bei LZ4 kompresiją, žurnalų, JSON ir teksto objektams paprastai galima sutaupyti papildomus 50–75 % (jau suglaudytos garso ir vaizdo įrašų bei paveikslėlių kopijos automatiškai praleidžiamos, kad nebūtų švaistomas skaičiavimo pajėgumas).

- Santykinių duomenų bazė: palyginti su tradicine trimis kopijomis grindžiamąja PostgreSQL, sąnaudos gerokai sumažinamos

  Tradicinė didelį prieinamumą užtikrinanti PostgreSQL paprastai diegiama vienu pagrindiniu ir dviem pakaitiniais mazgais – trimis kopijomis, todėl lentelių duomenys, indeksai ir žurnalai turi būti saugomi visais trimis egzemplioriais.

  Be to, PostgreSQL pagal numatytuosius nustatymus vieno vertės kompresiją (TOAST, naudojant `pglz` arba `lz4`) aktyvina tik dideliems laukams, viršijantiems 2 KB. Įprastose verslo lentelėse esančios daugybės mažų eilučių, trumpo teksto ir indeksų puslapių iš esmės nesuglaudžiama.

  AnyDB lentelės ir indeksus sluoksniuotai suglaudžia pagal visus duomenų blokus (karštajam sluoksniui naudojamas LZ4, o šiltajam ir šaltajam – didesnio suspaudimo koeficiento `mzstd`, palaikantis bendrinamus žodynus), o paskui išsaugo juos diske pagal ištrynimo kodus (1,5 arba 1,25 karto daugiau vietos). Fone pakanka atlikti tik vieną sujungimo operaciją.

  Derinant kompresijos ir ištrynimo kodų pranašumus, net jei verslo duomenys daugiausia yra ilgas tekstas (kai PostgreSQL jau aktyvino TOAST kompresiją), bendras disko naudojimas paprastai sudaro tik trečdalį iki penktadalio tradicinių trijų kopijų naudojamos vietos. Jei dominuoja įprastos mažos eilutės ir daugybė indeksų, disko naudojimas gali sumažėti net iki penktadalio ar dešimtadalio.

### Vienos duomenų bazės ribos įveikiamos sklandžiai horizontaliai plečiant sistemą

- Pradėti labai paprasta, o duomenų apimčiai augant nereikia perkelti duomenų bazių:

  AnyDB pagrindas iš prigimties grindžiamas paskirstyta fragmentuota saugykla.

  Nesunkiai sukurtos mikro duomenų bazės, kilus dideliam srauto šuoliui, automatiškai plečiamos per fragmentus ir mazgus – nereikia stabdyti sistemos, skaidyti duomenų bazių ar migruoti tarp skirtingų variklių.

- Būsenos neturintis skaičiavimo sluoksnis:

  Visi patvarūs duomenys saugomi objektinės saugyklos sluoksnyje, o skaičiavimo mazguose lokaliai paliekama tik spartinimo talpykla, kurią bet kada galima atmesti.

  Skaičiavimo mazgų skaičių galima didinti ar mažinti bet kuriuo metu pagal srautą. Net netikėtai sugedus mazgui nereikia gelbėti jo lokalaus disko: pasibaigus nuomos laikotarpiui (pagal numatytuosius nustatymus – 15 sekundžių, bet jį galima konfigūruoti), kitas mazgas automatiškai perima darbą, o jau patvirtinti transakcijų duomenys neprarandami.

- Palaikomas karštasis mastelio didinimas:

  Saugojimo mazgus ir saugojimo baseinus galima plėsti tiesiogiai, neuždarant sistemos – nereikia stabdyti duomenų bazių perkėlimo ar senų duomenų atkūrimo.

  Pavyzdžiui, pradiniam etapui naudojant 3 mašinas sukurtas `2+1` saugojimo baseinas, duomenims augant ir įsigijus naujų mašinų, galima tiesiog prijungti naują baseiną pagal erdvę taupančią `8+2` schemą. Pakėlus naujo baseino svorį, nauji duomenys automatiškai pradės būti nukreipiami į jį.

  Kai senas mašinas reikia išjungti, seno baseino svoris sumažinamas iki 0. Fonas automatiškai sulėtina duomenų perkėlimą į naująjį baseiną ir atlaisvina išteklius internetiniams skaitymo bei rašymo veiksmams. Senajam baseinui ištuštėjus, jį galima saugiai išjungti.

- Foninis sujungimas ir atskiras internetinių užklausų vykdymas:

  Daug disko vietos reikalaujančius duomenų sujungimo ir šiukšlių surinkimo procesus galima perkelti į atskiras nebrangias mašinas ir vykdyti asinchroniškai. Taip neužimamas skaičiavimo pajėgumas ir diskų pralaidumas, skirti internetinėms užklausoms, todėl esant dideliam konkurencingam srautui vėlavimas išlieka stabilus.

### Nuosavas pagrindinis vykdymo laikas ir ryšio ramybės režimas

- Nuosavas asinchroninis vykdymo laikas ir tinklo biblioteka:

  Pagrindas – nuosava [hio](https://atomgit.com/anydb/hio) biblioteka, apimanti visą asinchroninio planavimo, failų I/O bei TCP, UDP, TLS, HTTP ir QUIC tinklo krūvos dalį. Linux ji pagal numatytuosius nustatymus naudoja `io_uring` ir automatiškai prisitaiko prie `epoll`.

  Naudojama vienos gijos vienam branduoliui architektūra: darbo gijos pririšamos atskirai prie kiekvieno CPU branduolio, o kiekvienas branduolys turi savą įvykių ciklą ir atminties baseiną. Taip pašalinama karštųjų kelių kryžminio branduolio spynų konkurencija ir konteksto keitimas.

  Atlikant 103 bazinių testų palyginimą 11 skirtingų platformų fiziniuose kompiuteriuose, našumas vidutiniškai padidėjo ×1,4, palyginti su populiariais Rust asinchroniniais vykdomaisiais laikais.

- Didžiulis skaičius neaktyvių ryšių beveik nenaudoja atminties:

  Atliekant bandymus Linux, 20 000 neaktyvių TCP ryšių užima tik 311,2 KiB krūvos atminties – tai vidutiniškai 15 baitų vienam ryšiui.

  Ryšiui tapus neaktyviam, sistema išlaisvina jo skaitymo ir rašymo talpyklas bei vykdymo kontekstą, palikdama tik mažą žymenį, stebintį prievadą, ir daugiau nebesunaudoja tuščios atminties.

  Jei ryšys ilgą laiką lieka neaktyvus, jo sesijos būsena toliau centralizuotai supakuojama, o atlaisvinta fizinė atmintis reguliariai sutvarkoma ir grąžinama operacinei sistemai.

  Klientui išsiuntus naują užklausą, sistema akimirksniu atgaivina ryšį ir atkuria buvusią būseną, todėl verslo logika to nepastebi.

## Greita pradžia

Vienu Docker komanda paleiskite vieno mazgo instanciją su patvariu tūriu (slaptažodį pakeiskite savo):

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

Daugiau informacijos apie vietinę kūrimo aplinką, sveikatos patikrą ir Compose orkestravimą rasite [kūrimo aplinkos dokumentacijoje](./deploy/dev.md); apie binarinių failų diegimą gamybos aplinkoje ant fizinių mašinų ir didelį prieinamumą užtikrinantį klasterį – [internetinio klasterio dokumentacijoje](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` naudojamas tik numatinei PostgreSQL slaptažodžio reikšmei nustatyti; jei kartu reikia inicijuoti S3 objektų saugyklos prieigos raktus, peržiūrėkite [Inicijavimas ir kredencialų valdymas](./deploy/init.md).

## Dokumentacijos navigacija

- [Architektūros apžvalga](./arch/overview.md): visos krūvos sluoksnių paskirtis, kelių nuomotojų valdymas ir kiekvieno sluoksnio integracija tame pačiame procese.
- [Objektų saugyklos sluoksnis](./arch/storage.md): S3 protokolo suderinamumas, ištrynimo kodas, sluoksniuotas suspaudimas, karštasis mastelio didinimas, konsensusinis maršrutizavimas ir tiesioginis rašymas į fizinius diskus.
- [Reliacinių duomenų bazių sluoksnis](./arch/db.md): PostgreSQL suderinamumas, objektinį saugojimą palaikantis raktų ir reikšmių variklis, dviejų lygių talpykla, skaičiavimas be būsenos ir paskirstytosios transakcijos.
- [Funkcijų vykdymo aplinka ir papildomos paslaugos](./arch/runtime.md): integruota `workerd` funkcijų vykdymo aplinka, paskirstytos užduotys pagal laiką, el. paštas, sertifikatai ir domeno vardų skaidymas.
- [Kūrimo aplinka](./deploy/dev.md): greitas paleidimas vienu Docker mazgu, išlaikomumo patikrinimas, kelių organizacijų valdymas ir Compose orkestravimas.
- [Gyvoji klasterio aplinka](./deploy/cluster.md): Linux binarinių paketų diegimas ir naudojimas su systemd, trijų mazgų didelis patikimumas bei skaičiavimo ir saugojimo atskyrimas.
- [Inicijavimas ir kredencialų valdymas](./deploy/init.md): vieno įrenginio slaptažodis, visų variklių inicijavimas (PostgreSQL ir S3 raktai) bei root administratoriaus paskyros atkūrimas.
- [Kontrolinio paviršiaus funkcijų pasidalijimas ir žetonai](./deploy/control.md): duomenų bazių ir HTTP sąsajų funkcijų pasidalijimas, natūralių vaidmenų autorizacija bei vieningas žetonų modelis.
- [PostgreSQL įgalinimas ir teisės](./pg/provision.md): kelių organizacijų ir kelių duomenų bazių valdymas, vaidmenų suteikimas ir integruoti papildiniai.
- [Valkey įdiegimas ir autorizavimas](./valkey/provision.md), apimantis [prisijungimą bei duomenų skaitymą ir rašymą](./valkey/usage.md), [Lua scenarijų vykdymą](./valkey/lua.md), [tik skaitymo kopijas](./valkey/replica.md) ir [naudojimo apimties užklausas](./valkey/metering.md).
- [Objektų saugyklos įgalinimas ir diegimas](./storage/provision.md): saugojimo baseinai, prieigos raktai, klientų prisijungimas ir mastelio didinimas veikiant sistemai.
- [Funkcijų vykdymo aplinkos įgalinimas ir diegimas](./fn/provision.md): funkcijų skelbimas, trigerių kvietimai ir prisijungimas tame pačiame procese.
- [Konfigūracijos failų nuoroda](./deploy/config.md): išsamus `node.nt` ir kiekvieno pasirenkamo vaidmens `.nt` failų bei aplinkos kintamųjų aprašymas.
- [Domeno vardų skaidymas](./dns/provision.md): autoritetinės zonos ir įrašai, dinamiškai generuojami el. pašto įrašai.
- [Sertifikatų automatizavimas](./cert/provision.md): automatinis ACME sertifikatų išdavimas ir atnaujinimas, karštasis įkėlimas bei platijimas į kelis galinius punktus.
- [El. pašto paslauga](./mail/provision.md): el. pašto domeno įgalinimas, DKIM, maršrutizavimas ir persiuntimas bei siuntimo paskyros.

## Kompiliavimas iš šaltinio kodo

Jei reikia sumažinti binarinio failo dydį pagal vaidmenį arba prisidėti prie branduolio kūrimo, galite tiesiogiai klonuoti atvirojo kodo saugyklą `anydb` ir ją sukurti (iš anksto įdiekite Rust įrankių grandinę ir [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Atsisiųskite fiksuotos versijos atskirą `workerd` (reikalinga programos darbo erdvės priklausomybėms išskirti)
./sync.js

# Sukurkite serverio dalį (anydbd) ir komandinės eilutės įrankį (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Numatytasis kūrimas apima PostgreSQL, S3, objektų saugyklą, paskirstytąjį raktų ir reikšmių saugojimą, konsensą, užduotis pagal laiką, domeno vardų skaidymą ir el. pašto funkcijas, todėl Bazel diegti nereikia. Jei norite įtraukti be serverių veikiančią funkcijų vykdymo aplinką (`workerd`), įdiekite Bazel ir įjunkite funkciją `worker_workerd`.

Nepriklausomo kompiliavimo pagal paskirtis derinius pavyzdžiai:

```sh
# Sukurti tik saugojimo pagrindą (objektus, raktų-verčių saugyklą, konsensusą ir kompaktavimą)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Sukurti tik PostgreSQL ir S3 šliuzą
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Jei norite prisidėti prie kūrimo ir paleisti testavimo rinkinį, pirmiausia paleiskite `./init.sh`, kad įdiegtumėte bendrus kūrimo skriptus, o tada paleiskite `./test.sh`; prieš kuriant taip pat galite naudoti `./sync.js --dry-run` darbo erdvės katalogo išankstinei patikrai. Daugiau informacijos apie darbo erdvės tikrinimą, testavimą pagal modulius ir kūrimą be interneto rasite [Vienos saugyklos kūrimo ir testavimo dokumentacijoje](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Susiję repositoriai ir papildomi šaltiniai

- [Docker Hub oficialus atvaizdas](https://hub.docker.com/r/anydb/anydb): Linux AMD64 ir ARM64 dviejų architektūrų iš anksto sukurti atvaizdai.
- [Konteinerių orkastracija ir vieno paspaudimo vystymo aplinka](https://github.com/anydb-run/docker): vieno serverio ir dviejų duomenų bazių vystymo orkastracija, natūralios PostgreSQL palyginimo aplinka ir internetinė konsolė.
- [Suderinamumo testavimo rinkinys](https://atomgit.com/anydb/compat): tikrųjų pavarų ir atviro kodo programų galą-pagalio suderinamumo patikrinimas.
- [Našumo vertinimo darbo aplinka](https://atomgit.com/anydb/bench): YCSB, TPC-H ir objektų saugyklos mišriųjų apkrovų baziniai testai.
