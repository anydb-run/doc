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

  Kai kalbama apie neribotas mikrobazes, kuriamas bet kada ir ilgą laiką gulias miegoje, nei aparatūra, nei sąskaitos nebeskaičiuojasi.

- Didelis eksploatacijos sudėtingumas:

  Kai plėtros kustos nuolat mažėja, „vienu saku sukurti svetainę" tampa norma.

  Agentams aplinkos sukūrimas ir raktų konfigūravimas tampa nauja eksploatacijos kusta.

  Duomenų bazės, objektų saugykla, domenai, sertifikatų, el. paštas ir planuotos užduotys – ir t. t.

  Keli paslaugų rinkiniai veikia atskirai, priežiūros kustos dideli.

- Ribotas plėtotumas:

  „[Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/)" pavyzdžiu siūlomas sprendinys pagrįstas „SQLite" ir objektų saugykla – nors pradžioje lengvas, vienos duomenų bazės talpa neviršija 10 GB, o užrašymai apriboti vieno taško seiliu.

  Kai kuri nors atsitiktinai sukurta programėlė patiria srauto sprogį ir duomenų antplūdį, greitai susidūrima su talpos ir pralaidumo architektūriniu stogu.

Naujas laikas reikalauja naujos architektūros.

AnyDB sukurtas būtent tam – „Rust" kalba, nuo nulio.

## Techninė architektūra

AnyDB = objektų saugykla + duomenų bazė + be serverio funkcijų vykdymo aplinka + planuotos užduotys + el. pašto serveris + sertifikatų automatinis prašymas + domeno išryškinimas + …

### Objektų saugyklos sluoksnis

Objektų saugyklos sluoksnis yra visos sistemos trukmumo pagrindas: naudojamas paskirstytų mazgų projektas, leidžiantis pasiekti konsensą be išorinių paslaugų, duomenys saugomi remiantis klaidų korekcijos kodavimu ir sluoksniuotu permatomu suspaudimu, palaikomas tiesioginis karštas plėtimas be sustojimo.

#### S3 protoklo suderinamumas

- Standartiniai sąsai – paruoštos naudojimui iš karto:

  Išorėje natūraliai suderinta su S3 protoklu: palaikomas parašo autentifikavimas, dalinis siuntimas, versijų valdymas, serverio pusės šifravimas, prieigos strategijos, tarpdomenio konfigūravimas ir automatinis gyvavimo ciklo baigimo valymas.

  Egzistuojantys įvairių kalbų S3 klientai ir įrankiai gali prisijungti tiesiogiai be jokių pakeitimų.

- Suvieninta didelių ir mažų objektų optimizacija:

  Maži objektai prieš užrašymą automatiškai supakuojami ir sujungiami, kad masė mažų failų neperkrautų indeksų; dideliems objektams taikomas srautinis skaitymas ir rašymas – visas failas nediagnozuojamas atmintyje.

  Saugyklų ir objektų metaduomenys naudojasi pasidalintojo raktų–reikšmių sluoksniu, o faktiniai duomenų blokai rašomi tiesiai į objektų saugyklos sluoksnį.

#### Klaidų korekcijos kodavimu saugojimas

- Lanksčiai konfigūruojama pagal klasterio dydį:

  Klaidų korekcijos kodavimas duomenų kopiją suskaldo į `K` duomenų blokus, tada apskaičiuoja `M` kontrolinius blokus – iš viso `K+M` skiltelių, išskirstytų į skirtingus mazgus ar diskus.

  Nepriklausomai, ar sugadinti duomenų, ar kontroliniai blokai, kol vienu metu sugadinta ne daugiau kaip `M` skiltelių, bet kurios likusios `K` skiltelės pilnai atkuria pradinį duomenis.

  Pavyzdžiui, `2+1` – iš viso 3 kopijos, sugedus bet kuriai 1, likusios 2 atkuria; `4+2` – iš viso 6 kopijos, net sugedus bet kurioms 2 vienu metu – pilnas atkūrimas.

  Vieno mazgo režimu nutinka tiesioginis rašymas (`1+0`), be jokios papildomos rezervacijos.

  Kuo daugiau klasterio mazgų, tuo kontroliniai blokai paskirstomi ant daugiau duomenų bloków, o vienetinė efektyvaus saugojimo kusta mažėja.

  Mažas 3 mazgų klasteris gali būti konfigūruotas `2+1` – pakanka 1,5 karto talpos, sutaupoma 50 % diskų palyginus su trimis kopijomis; 6 ir daugiau diskų – galima `4+2`, toje pačioje 1,5 karto talpoje toleruojamas du vienu metu sugedusių diskų; 10 ir daugiau diskų didelis klasteris – `8+2` arba `16+4`, pakanka tik 1,25 karto talpos, sutaupoma daugiau nei 58 % diskų palyginus su trimis kopijomis.

- Lėtų diskų apeitina ir konkurencinis skaitymas:

  Sistema realiu laiku seka kiekvieno disko sveikatą, sutikusi lėtą ar sugedusį diską jį automatiškai apeina.

  Skaityti duomenis, keli diskai vienu metu perduoda – surinkus `K` skiltelių, pilni duomenys akimirksniu sudedami, o vieno lėto disko neleidžiama sulėtinti viso atsako.

- Fone savasveikimas ir automatinis kelio atidavimas:

  Fone periodiškai tikrinama ir taisoma sugadintų ar prarastų duomenų skiltelių.

  Kai fiksuojamas intensyvus tiesioginis skaitymas ir rašymas, savasveikimo užduotys automatiškai sulėtėja, nevaržydamos verslo pralaidumo.

#### Sluoksniuotas permatomas suspaudimas

- Karštų ir šalto duomenų suspaudimas:

  Apačia integruoja „Rust" kalba parašytus `mzstd` (Zstandard) ir LZ4.

  Karšti duomenys kompresuoja itin greitai, išlaikydami žemą sklaidymą; šiltesnės ir šaltos duomenys – aukstu santykiu „mzstd" su bendru žodynu; įprastoms duomenų bazės įrašams, JSON, žurnalams ir tekstui – dažniausiai dar sutaupoma 50–75 % vietos.

- Automatiškai praleidžiama nesispaudžiančių duomenų:

  Automatiškai atpažįstami jau suglausti formatai (JPEG, PNG, WebP, MP4, GZIP ir kt.) bei šifruotos didelės entropijos duomenys – jei nespaudžiama, rašoma į diską tokia, kokia yra, neišnaudojant CPU; kai suspaudimas duoda minimalų efektą, saugoma ir pirminė.

- Suminis sutaupymas:

  Klaidų korekcijos kodavimas kartu su permatomu suspaudimu – palyginus su tradiciniu nesuglaistu trijų kopijų sprendimu, įprastų tekstų ir struktūruotų duomenų disko talpa dažniausiai mažėja iki ketvirtojo–aštuntojo pradinio.

#### Tiesioginis karštas plėtimas ir elegantiškas nutraukimas

- Naujo fondo tiesioginis atnaujinimas (pvz., `2+1` į `8+2`):

  Egzistuojančiose saugyklose `K+M` įrašai užrakinti diske – plečiant nereikia išvalyti senų diskų ir perskaičiuoti duomenų.

  Kai klasteris išplėstas iš mažo masto, pakanka naujus kompiuterius priskirti platesniam, ekonomiškesniui santykiui (pvz., `8+2`) kaip naujam fondui; prieš pat sistema patikrina, ar visi nauji mazgai prisijungę, ar diskų skaičius atitinka, ar adresų konflikto nėra – tuomet fondas aktyvuojamas atominis, viso laikotarpio be sustojimo.

  Kiekvienas mazgas fone nuolat stebi klasterio topologijos pokyčius – mazgams pridedant, šalinant ar keičiant adresus, sujungimai automatiškai atnaujinami karštai, be paslaugos paleidimo.

- Pagal svorį nukreipiamas naujas duomenys:

  Kiekvienas fondas gali nepriklausomai keisti rašymo svorį. Naudinant naują fondą – didinkite jo svorį, ir nauji duomenys automatiškai tekės į vietą taupančią naują fondą, o seni duomenys lieka buvusioje fonde, skaityti kaip įprastai.

- Su ribotu greičiu tuštinimas ir saugus seno fondo išėjimas:

  Kai reikiamas seno `2+1` fondo nutraukimas arba senų kompiuterių panaikinimas – seno fonde svoris nustatomas 0, įeinamas tuštinimo būsena.

  Fone su greičio ribojimu seni duomenys perkeliama į naują fondą – palaikomas pertraukos tęsimas ir turinio patikrinimas; pakeitus indeksus, seni duomenys ištrinami; lygiagrečiai rašantys procesai automatiškai užleidžiami, o tuštėjus galima saugiai nutraukti seną fondą arba panaudoti senus kompiuterius.

#### Konsenso protokolas ir nuoseklus maršrutavimas

- QuePaxa liudijamasis konsenas:

  Remiasi savarankiškai sukurtu [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), valdančiu klasterio narius, skiltelių priskyrimą ir pagrindinio bei atsarginio perjungimą, be atskiro metaduomenų klasterio.

  Normaliomis aplinkybėmis vienam tinklo aplankui pakanka patvirtinti įrašymą; susidūrus su tinklo svyravimais ar mazgo gedimu – automatiškai perjungta konvergencija, išvengiama „smegenų dalijimo".

- MementoHash nuoseklus maršrutavimas:

  Remiantis [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), skiltelės tolygiai ženklinamos ant kiekvieno mazgo, be sunkaus virtualių mazgų žiedo priežiūros.

  Mazgams pridedant ar šalinant perkeliama tik paveikta nedidelė duomenų dalis, išvengiant viso tinklo duomenų persikėlimo plečiant.

#### Vietinis katalogas ir „Linux" žaliu disku tiesioginis rašymas

Plėtojant ir lengvoms diegimams duomenys tiesiogiai skaityti/rašomi vietiniame kataloge – paruošta naudoti iškart.

Linux gamybos klasteris gali tiesiogiai valdyti negardintus standžiuosius diskus, apeidamas failų sistemą ir sumažindamas papildomas sąnaudas.

### Santykinių duomenų bazių sluoksnis

Virš objektinės saugyklos sluoksnio sukuriama natyviai su PostgreSQL suderinama paskirstytoji santykinių duomenų bazė, derinanti lengvą vieno serverio veikimą su horizontaliu mastelio didinimu.

#### Suderinamumas su PostgreSQL

- Natyviojo protokolo ir ekosistemos suderinamumas:

  Tiesiogiai suderinama su PostgreSQL linijiniu protokulu, todėl galima sklandžiai prisijungti naudojant `psql` ir esamus įvairių kalbų tvarkyklius, neperrašant verslo kodo.

  Palaikomos pilnos operacijos, užklausų optimizavimas, lentelių keitimas tiesiogiai ir loginis kopijavimas; be veikimo kaip savarankiška pagrindinė duomenų bazė, ji taip pat gali prenumeruoti esamą PostgreSQL loginio kopijavimo srautą, skirtą atsarginėms kopijoms, tik skaitymo srautams arba sklandžiam migravimui.

- Paruošti naudoti įdiegti papildiniai:

  Šiuos dažnai naudojamus PostgreSQL papildinius iš naujo parašėme Rust kalba ir įdiegėme tiesiogiai variklyje, todėl nereikia įdiegti išorinių dinamiškųjų bibliotekų; juos galima įjungti vykdant `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): vektorinių duomenų saugojimas ir panašumo paieška, skirta agentų atminčiai bei semantinei paieškai.
  - [pg_cron](https://github.com/citusdata/pg_cron): duomenų bazėje integruotos suplanuotos užduotys, kurios pagal standartinę Cron sintaksę reguliariai vykdo SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): teksto apytikslis atitikimas ir panašumo paieška, grindžiama trigramais.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): dažnai naudojami šifravimo ir dešifravimo funkcijos, tokios kaip maišos, šifravimas ir slaptažodžių santraukos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): įvairiais standartiniais formatais generuojami pasauliškai unikalūs identifikatoriai UUID.
  - [citext](https://www.postgresql.org/docs/current/citext.html): didžiųjų ir mažųjų raidžių nereikalaujantis eilutės tipas, dažnai naudojamas el. pašto adresams ir naudotojų vardams.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): pašalina diakritinius ženklus iš įvairių kalbų simbolių, kad paieška būtų vienoda.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): apskaičiuoja eilutės redagavimo atstumą ir fonetinį panašumą.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): lengvų raktų ir reikšmių rinkinių saugojimas vienoje stulpelyje.

  Be to, variklis natyviai palaiko pilno teksto paiešką kinų ir daugybe kitų kalbų, taip pat teikia natyviojo C plėtinių suderinamumo sluoksnį, leidžiantį prireikus įkelti išorinius PostgreSQL papildinius.

#### Objektinėje saugykloje sukurtas raktų ir reikšmių variklis

- Objektinei saugyklai pritaikytas paskirstytasis variklis (žr. [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicinės duomenų bazės lenteles ir indeksus tiesiogiai užrašo kaip daugybę vietinių failų, todėl jas riboja vieno serverio talpa ir failų rankenų skaičius.

  AnyDB, remdamasi [SlateDB](https://github.com/slatedb/slatedb) koncepcija, paskirstytąjį LSM variklį tiesiogiai kuria virš objektinės saugyklos sluoksnio: rašomi duomenys pirmiausia įrašomi į išankstinio rašymo žurnalą, o duomenims įrašytiems į diską susiformuoja nekintami, tvarkingai surūšiuoti duomenų failai ir versijų sąrašai, kurie visi išsaugomi objektinėje saugykloje.

  Palyginti su tradicinėmis paskirstytosiomis duomenų bazėmis, naudojančiomis tris kopijas (duomenys saugomi trimis kopijomis, o kiekviena kopija atskirai sujungiama su kitomis), tiesioginis objektinės saugyklos naudojimas natūraliai suteikia erdvės taisymo kodų ir skaidraus suspaudimo pranašumus: standžiojo disko užimama vieta sumažėja daugiau nei perpus, be to, panaikinamos dėl kelių kopijų sujungimo atsirandančios papildomos rašymo ir skaičiavimo galios sąnaudos.

  Fone vykstantį duomenų failų sujungimą ir šiukšlių surinkimą reikia atlikti tik vieną kartą; jį taip pat galima perduoti atskiram procesui `anydb-compactd`, paleistam pigioje mašinoje, kad veiksmas būtų atliekamas asinchroniškai ir neužimtų internetinių užklausų CPU bei disko pralaidumo.

- Objektinės saugyklos ir duomenų bazės variklio integravimas pašalina nuotolinių kvietimo sąnaudas:

  Dažniausiai rinkoje siūlomuose „duomenų bazės ir debesies objektinės saugyklos" sprendimuose kiekvienas žurnalo įrašymas į diską arba šaltų duomenų grąžinimas iš saugyklos turi eiti per HTTPS kvietimą išorinei S3 paslaugai. Įskaitant domeno vardų sprendimą, šifruotą susiejimą, signatūrų autentiškumo patikrą ir tarpinio serverio persiuntimą, viena užklausa paprastai trunka nuo 10 iki 50 milisekundžių, o ilgieji galai dažnai viršija 50–150 milisekundžių; dažnas rašymas taip pat sukelia nemenkas sąskaitas už sąsajos kvietimus.

  AnyDB sujungia objektinę saugyklą ir duomenų bazės variklį į vieną sistemą, visiškai apeidama išorinės S3 tarpinio serverio grandinę:

  Viename serveryje arba skaičiavimo ir saugojimo funkcijas derinančiame mazge duomenų bazės variklis tame pačiame procese tiesiogiai kviečia objektinės saugyklos sluoksnį, todėl nėra tinklo sekializavimo sąnaudų ir duomenys tiesiogiai skaitomi bei rašomi per vietinį NVMe; viena kelionė į priekį ir atgal trunka nuo 0,1 iki 0,5 milisekundės.

  Daugiamažiuose klasteriuose, net ir skaitant bei rašant tarp skirtingų mašinų, mazgai tiesiogiai susisiekia per lengvą QUIC binarinį ilgalaikį ryšį (vidiniame tinkle pagal nutylėjimą perduodama nešifruota, naudojant CRC32C patikrą, o per viešąjį internetą prireikus įjungiamas abipusis TLS šifravimas ir autentifikavimas); vietiniame tinkle kelionė į priekį ir atgal paprastai trunka nuo 0,5 iki 2 milisekundžių.

  Bendru vertinimu, palyginti su architektūra, kurioje objektinė saugykla prijungiama iš išorės, AnyDB dviejose pagrindinėse kryptyse – operacijų žurnalų sinchroniniame įrašyme į diską ir šaltų užklausų duomenų grąžinime – paprastai sumažina delsą nuo 10 iki 50 kartų (nuo kelių dešimčių milisekundžių iki mažiau nei milisekundės arba 1–2 milisekundžių) ir kartu visiškai panaikina išorinės objektinės saugyklos mokesčius už kiekvieną užklausą.

  Atliekant 8 branduolių YCSB etaloninį testą, galinis SQL taškinės paieškos medianinis delsos laikas siekė apie 0,13 milisekundės, o mišrios skaitymo ir rašymo apkrovos medianinis delsos laikas – apie 0,86 milisekundės; bendras reagavimas buvo artimas vietinės duomenų bazės lygiui.

#### Dviejų lygių mišrusi talpykla ir pagal poreikį vykdomas šaltas skaitymas

- Dviejų lygių mišrusi talpyklų sprendimas, apimantis atmintį ir vietinį diską (žr. [foyer](https://github.com/foyer-rs/foyer)):

  Siekiant suderinti mažas objektinės saugyklos sąnaudas ir beveik neribotą talpą su vietinės duomenų bazės maža delsą, variklis, remdamasis [foyer](https://github.com/foyer-rs/foyer), įgyvendino kiekvienam branduoliui skirtą be užraktų veikiančią dviejų lygių mišriąją talpyklą.

  Pirmasis lygis – atmintyje veikianti `S3-FIFO` talpykla, o antrasis – vietinio NVMe disko talpyklos lygis. Dažnio filtras į diską įleidžia tik nuolat pasiekiamus populiarius duomenų blokus, kad retas didelių lentelių nuskaitymas neištuštintų karštosios talpyklos.

  Vieno duomenų bloko sinchroninės grąžinimo iš išorės užklausos taip pat automatiškai sujungiamos ir pašalinamos dublikacijos, kad populiarių duomenų pasibaigimas nesukeltų talpyklos žlugimo.

- Smulkiame granuliacijos lygyje pagal poreikį vykdomas šaltas skaitymas:

  Kai šaltoje užklausoje duomenų nėra talpykloje, nereikia atsisiųsti viso duomenų failo.

  Taškinė paieška tiksliai atsisiunčia duomenis pagal numatytąjį 16 KB duomenų bloką (dydį galima reguliuoti nuo 4 KB iki 64 KB); pirmą kartą skaitant šalto failo galą, indeksas ir filtrai vienu kartu atsisiunčiami 64 KB porcijomis.

  Dėmenų skenavimas automatiškai sujungia gretimus blokus į vientisą skaitymą, kurio dydis neviršija 1 MB, taip derindamas šalto paleidimo delsą su nuoseklia pralaida.

#### Būsenos neturinčių skaičiavimų ir patvaraus išsaugojimo garantijos

- Skaičiavimo sluoksnis yra būsenos neturintis, todėl jį galima bet kada didinti ar mažinti, o mazgo gedimas nesukelia papildomų problemų:

  Už ryšius ir užklausų vykdymą atsakingas SQL šliuzas yra visiškai būsenos neturintis, vietoje neišsaugo jokių patvarių duomenų, todėl mazgų skaičių galima bet kada keisti pagal srautą.

  Raktų ir reikšmių skaičiavimo mazgai, atliekantys dalijimų skaitymą ir rašymą, taip pat nepriklauso nuo vietinės plokštelės kaip autoritetingo duomenų šaltinio: atminties rašymo buferis ir dviejų lygių talpykla yra tik bet kada galimi būti atmesti spartinimo sluoksniai, o mazgai dalijimus prižiūri tik per nuomos principu suteiktas išskirtines teises.

  Net jei bet kuris skaičiavimo mazgas netikėtai atjungiamas nuo maitinimo, užbaikiamas arba tiesiog išvedamas iš tarnybos, nereikia rankinio atkūrimo ar vietinės plokštelės kopijavimo.

  Pasibaigus senojo mazgo nuomai (numatytasis – 15 s, galima konfigūruoti) arba jam savanoriškai perduodant valdymą prieš sustojimą, kiti klasterio mazgai automatiškai perima dalijimus: pirmiausia objekto saugyklos sluoksnyje atomiškai padidinamas epochos numeris, kad būtų pastatytas barjeras, tiesiogiai atmetant galimus vėluojančius senojo mazgo rašymus ir taip užkirtus kelią smegenų suskylimui; po to iš objekto saugyklos nuskaitomas naujausias sąrašas ir iš naujo atliekami dar nurašyti į diską žurnalo įrašai, todėl paslauga greitai atkuriama.

- Patvaraus išsaugojimo garantijos (patvirtintiems sandoriams – nulis duomenų nuostolių):

  Visi santykinių duomenų bazių sandorių patvirtinimai – nesvarbu, ar tai vieno dalijimo, ar kelių dalijimų sandoriai – privalo eiti sinchroninio grupinio patvirtinimo keliu: kelių lygiagrečių sandorių išankstinio rašymo žurnalų įrašai sujungiami į partijas, o klientui patvirtinimo sėkmė grąžinama tik tada, kai įrašai patvariai nurašomi į objekto saugyklą ir gautas patvirtinimas.

  Daugiamazgėje klasterio aplinkoje žurnalų įrašai dublikuojami keliuose mašinuose; jei klientas gauna sėkmingo `COMMIT` patvirtinimą, patvirtinti duomenys nebus prarasti net jei skaičiavimo mazgas kitąją milisekundę bus atjungtas nuo maitinimo (nulis duomenų nuostolių), o nepatvirtinti sandoriai po gedimo atkūrimo bus automatiškai atšaukti.

  Apatinis raktų ir reikšmių variklis taip pat siūlo neprivalomą asinchroninio partinio rašymo į diską režimą, kurį gali pasirinkti talpyklų tipo scenarijai, toleruojantys duomenų praradimą per labai trumpą laiko tarpą ir siekiantys didžiausios pralaidos; standartiniai SQL sandoriai pagal nutylėjimą griežtai garantuoja sinchroninį rašymą į diską.

#### Paskirstytų sandorių įgyvendinimas

- Nėra centrinio laiko tiekimo ir daugialypės versijos momentiniai vaizdai:

  AnyDB nepriklauso nuo atskiro centrinio laiko tiekimo serverio, todėl išvengiama centrinio vienintelio gedimo taško ir papildomų kelionių tarp mazgų laiko žymoms gauti.

  Kiekvienas mazgas naudoja hibridinį loginį laikrodį (HLC) visuotinai monotoniškai didėjančioms versijų laiko žymoms generuoti; visi duomenys saugomi keliomis versijomis pagal raktą ir laiko žymę, skaitymo užklausos tiesiogiai skaito atitinkamą momentinio vaizdo versiją, todėl skaitymas ir rašymas vienas kito nevaržo.

- Vietinis rašymo buferis ir lengvieji išsaugojimo taškai:

  Sandorio vykdymo metu atlikti pakeitimai pirmiausia kaupiami vietiniame viršutiniame sluoksnyje ir prieš patvirtinimą neužteršia apatinės saugyklos.

  Įterptiniai `SAVEPOINT` ir daliniai atšaukimai panaikina tik to pačio pod-sandorio pakeitus raktus, todėl sąnaudos yra proporcingos pod-sandorio pakeitimų apimčiai; tai tinka sudėtingai verslo logikai ir išimtinio atvejo apdorojimui.

- Greitasis vieno dalijimo kelias be koordinavimo:

  Didžioji dauguma vienos duomenų bazės ar vieno dalijimo sandorių nereikalauja sudėtingo dviejų etapų patvirtinimo.

  Patvirtinimo metu, jei visi pakeitimai tenka vienam dalijimui, variklis tame dalijime nuosekliai patikrina rašymo konfliktus ir išankstines sąlygas, o vienu sinchroninio grupinio patvirtinimo žurnalo įrašu pakeitimai atomiškai įsigalioja – papildomų sandorio būsenos įrašų ar tarp mazgų koordinavimo sąnaudų nekyla.

- Dviejų etapų patvirtinimas keliems dalijimams pagal poreikį:

  Kai vienas sandoris vienu metu keičia kelis dalijimus, jis automatiškai pakeliamas į dviejų etapų patvirtinimą, kuriame pagrindinis raktas veikia kaip vienintelis atomiškasis patvirtinimo taškas:

  Pirmasis etapas (pasirengimas): lygiagrečiai visus dalyvaujančius dalijimus įrašomos patvarios ketinimo spynos (su pagrindinio rakto vieta ir galiojimo laiku) bei laukiantys įrašai, sinchroniškai nurašomi į diską; bet kuriam dalijimui aptikus konfliktą, procesas nedelsiant nutraukiamas ir ketinimo spynos išvalomos.

  Antrasis etapas (atominis pagrindinio rakto patvirtinimas): į dalijimą, kuriame yra pagrindinis raktas, įrašoma patvirtinta būsena ir patvirtinimo laiko žymė, sinchroniškai nurašomos į diską. Šiam etapui sėkmingai pasibaigus, visas paskirstytasis sandoris atomiškai įsigalioja; net jei koordinavimo mazgas tuomet sugenda, vėliau gaunančios užklausos, aptikusios likusias ketinimo spynas, automatiškai patikrins pagrindinio rakto būseną – tęs patvirtinimą arba išvalys pasibaigusias spynas.

  Trečiasis etapas (kitų dalijimų įsigaliojimas): lygiagrečiai kituose dalyvaujančiuose dalijimuose ketinimo spynos pakeičiamos oficialiomis duomenų versijomis, o spynų įrašai išvalomi.

- Pilni izoliacijos lygiai ir pesimistinės eilučių spynos:

  Giminingai palaikomi standartiniai PostgreSQL izoliacijos lygiai: `READ COMMITTED` (numatytasis, kiekviena instrukcija skaito naujausią patvirtintą momentinį vaizdą), `REPEATABLE READ` (sandorio lygio momentinio vaizdo izoliacija) ir paskirstytasis `SERIALIZABLE` (patvirtinimo metu tikrinamas skaitymo rinkinys ir predikatų epocha, kad būtų išvengta rašymo posvyrio).

  Taip pat palaikomos pesimistinės eilučių spynos `SELECT ... FOR UPDATE` ir `FOR SHARE`; atnaujinant labai konkuruojamas karštąsias eilutes jos tiesiog stoja į eilę ir gauna spyną, išvengiant bergždžių optimistinių pakartotinių bandymų.

#### Neribotos duomenų bazės ir neribotos lentelės

Standartiniame PostgreSQL kuriant kiekvieną duomenų bazę ar lentelę failų sistemoje sukuriama nauja aplankų struktūra, keli fiziniai failai ir kopijuojami sistemos katalogai; tai užima kelis MB disko vietos bei nemažai nuolatinės atminties ir failų deskriptorių, o sukūrus dešimtis tūkstančių tokių objektų mazgas bus perkrautas.

AnyDB kiekvienas organizacijos, duomenų bazės ir lentelės identifikatorius yra tik lengvas numerinis prefiksas vieningoje tvarkingoje raktų erdvėje; visi eilučių duomenys, indeksai ir sistemos katalogai saugomi naudojant vieningą raktų ir reikšmių kodavimą.

Kuriant duomenų bazes ar lenteles fiziniai failai nesukuriami, atskirų procesų ar fiksuotų atminties baseinų nepriskiriama: sukūrus tuščią organizaciją ar duomenų bazę diske atsiranda tik apie 1 KB metaduomenų, o sukūrus tuščią lentelę – vos keli šimtai baitų lentelės struktūros metaduomenų.

Paleidimo metu metaduomenys ir duomenų blokai įkeliami pagal poreikį, o nebereikalingi automatiškai pašalinami. Net jei klasteryje yra milijonai ilgą laiką neveiklių duomenų bazių ir lentelių, kurias sukūrė intelektiniai agentai, esant užklausoms jų atminties sąnaudos beveik nulinės, o verslo apkrovai smarkiai išaugus tas pats apatinis dalijimų mechanizmas automatiškai horizontaliai didina sistemą.

#### Ilgalaikė plėtra

Vėliau toje pačioje bazėje bus praplėstas Valkey, MariaDB ir Oracle protokolų palaikymas.

Tai nėra paprastas kelių duomenų bazių sujungimas viename procese – tai kyla iš apatinio lyžio atjungto dizaino:

- Protokolų ir saugojimo vykdymo atskyrimas:

  Objekto saugykla, paskirstytų sandorių raktų ir reikšmių mechanizmas, indeksai, visatekstinė paieška bei bendrieji SQL užklausų planavimo ir vykdymo komponentai yra visiškai atjungti nuo konkrečių duomenų bazių protokolo.

  Norint prijungti naują duomenų bazės protokolą, tereikia įgyvendinti atitinkamą tinklo protokolą ir sintaksės tarmės pritaikymą, o patikrintą saugojimo ir vykdymo branduolį galima tiesiog naudoti iš naujo.

- Vieninga kelių nuomotojų ir raktų erdvės izoliacija:

  Tinklo klausymas, organizacijų izoliacija, teisės patikra ir realaus laiko naudojimo apskaita nuo pat projekto pradžios abstrahuotos pagal variklio tipą; skirtingi protokolai duomenis saugo pagal atskirus raktų erdvės prefiksus ir nesikerta.

  Ateityje, įjungus kelis duomenų bazių protokolus, vis tiek prireiks prižiūrėti tik vieną saugojimo klasterį ir vieną eksploatavimo sistemą – kiekvienai duomenų bazei nebereikės atskiro diegimo ir atsarginių kopijų.

### Be serverio funkcijų vykdymo aplanka

Integruotas atvirojo kodo Cloudflare variklis [workerd](https://github.com/cloudflare/workerd) kaip be serverio funkcijų vykdymo aplanka, leidžiantis tiesiogiai vykdyti JavaScript ir WebAssembly kodą, kad intelektiniai agentai bei kūrėjai galėtų verslo logiką diegti šalia duomenų.

- Tiesioginis ryšys su duomenų baze, objekto saugykla ir paštu tame pačiame procese:

  Funkcijos vykdomos toje pačioje AnyDB paslaugų sistemoje, todėl naudojant integruotus susiejimus galima tiesiogiai pasiekti tos pačios organizacijos duomenų bazę (tik skaitymui arba skaitymui ir rašymui), objekto saugyklos talpyklas ir pašto siuntimo galimybes.

  Verslo kodui nebereikia jungti išorinių ryšio eilučių ir daugybės trečiųjų šalių API raktų, taip pat išvengiama papildomos delsos, praeinant užklausas per išorinius tinklo vartus.

  Taip pat teikiamas šifravimo raktų valdymas, standartiniai `fetch` requestai ir išėjimo tinklo politikos kontrolė.

- Atominis diegimas ir sandorių sukeliami įvykiai:

  Kodo paketai diegiami ir perjungiami atomiškai naudojant versijų sąrašus; diegimo metu automatiškai sinchronizuojamos susijusios suplanuotų užduočių konfigūracijos.

  Integruotas įvykių sukelimo mechanizmas, grindžiamas duomenų bazės sandorio išsiuntimo dėže: verslo kodas, rašydamas į duomenų bazę, tame pačiame sandoryje registruoja sukeliamą įvykį, užtikrindamas griežtą duomenų patvirtinimo ir funkcijos paleidimo nuoseklumą; pristatymo nesėkmės atveju įvykis automatiškai bandomas iš naujo pagal eksponentinį delsos algoritmą.

- Kelių nuomotojų izoliacija ir išteklių apsaugos ribos:

  Veikia pasitelkiant V8 izoliuotą smėlinę dėžę, pagal branduolius riboja vienu metu vykdomų egzempliorių skaičių, taip pat nustato vienam egzemplioriui skiriamos atminties (numatytoji – 64 MB) ir vieno vykdymo laiko ribą (numatytoji – 30 sekundžių), kad neįprasti skriptai nesugriautų mazgo.

### Laikinių užduočių sluoksnis

Centralizuotas tvarkymo sluoksnis, sukurtas ant paskirstyto raktų ir reikšmių pagrindo. Vienas variklis apima ir duomenų bazės periodines užduotis, ir serverless funkcijų laikinį aktyvinimą, todėl atskiro išorinio tvarkymo sistemos diegimo nebereikia.

- Suderinama su `pg_cron` ir tarpuslaviniu tvarkymu:

  Duomenų bazėje natyviai palaikoma `pg_cron` 1.6 versija. Standartiniu SQL galima valdyti periodines ir vienkartines laikines užduotis bei peržiūrėti jų vykdymo istoriją.

  Tas pats tvarkymo variklis taip pat gali pagal planą tiesiogiai suaktyvinti serverless funkcijas arba įvykių srautus – tinka reguliariam duomenų valymui, laikiniems ataskaitų apibendrinimams ir protokolinių agentų periodiniam aktyvinimui.

- Paskirstytas pasikartojančio vykdymo išvengimas ir automatinis atkūrimas po gedimo:

  Tvarkymo būsena išsaugoma paskirstytuose raktų ir reikšmių fragmentuose, o vykdymui užduotys perimamos pasitelkiant fragmentų eros barjerus ir užduočių nuomos laikotarpį (numatytoji – 30 sekundžių).

  Kiekvieną terminą pasiekusią užduotį tuo pačiu metu gali perimti tik vienas teisėtas pagrindinis mazgas. Jei vykdantis mazgas netikėtai išsijungia, pasibaigus nuomos laikotarpiui užduotį automatiškai perima kitas mazgas – užduotys nei praleidžiamos, nei vykdomos pakartotinai.

- Įvykių inicijuojamas aktyvinimas ir konkurencijos kontrolė:

  Tvarkymo ciklas tiksliai miega ir atsibunda pagal artimiausią užduoties terminą. Naujai įrašyta užduotis arba fragmento perjungimas sistemą suaktyvina iš karto, todėl išvengiama CPU eikvojimo dėl dažnų tuščių apklausų. Kartu ribojamas didžiausias vieno kompiuterio konkurencijų skaičius, kad masinis užduočių aktyvinimas nesugriautų tolesnių komponentų.

### Paštas, sertifikatai ir domeno vardų skaidymas

Skirta „visos svetainės paleidimas viena komanda" scenarijui – pagal poreikį įjungus papildomas funkcijas, sudaroma įprasta svetainės užpakalinės dalies tinklo ir ryšių infrastruktūra, bendrai naudojant tą patį saugyklą ir kelių nuomininkų leidimų sistemą:

- Pašto paslauga: pagal poreikį galima įjungti įeinamų ir išeinančių laiškų funkcijas bei integruoti su serverless funkcijomis laiškams apdoroti.
- Automatinis sertifikatų paraiškų teikimas: centralizuotai tikrinami, saugomi ir išduodami domenų TLS sertifikatai, todėl paprasčiau prižiūrėti HTTPS keliuose domenuose.
- Autoritetingas domeno vardų skaidymas: integruota UDP/TCP autoritetingo domeno vardų skaidymo paslauga, kuri kartu su duomenų baze ir objektų saugykla leidžia vienoje vietoje užbaigti svetainės talpinimą.

### Kelių nuomininkų valdymo sluoksnis

Vieninga kelių nuomininkų sistema veikia visuose protokoluose ir leidžia daugybei organizacijų saugiai bendrai naudotis tuo pačiu klasteriu.

- Lengva izoliacija:

  Duomenų erdvės ir leidimai izoliuojami pagal organizacijas ir duomenų bazes; neaktyvios organizacijos beveik nenaudoja nuolatinių gijų ar atminties.

- Laiko ribos ir limitai:

  Galima nustatyti keturių lygių laiko ribas – organizacijai, duomenų bazei, vaidmeniui ir sesijai – bei vieningai apriboti PostgreSQL ir S3 išteklių limitus.

- Matavimas realiuoju laiku:

  Nuolat skaičiuojamos organizacijų skaičiavimo, skaitymo, rašymo ir saugojimo sąnaudos, todėl jas galima tiesiogiai susieti su apskaita ir sąnaudų paskirstymu.

### Kaip sluoksniai integruojami

Sluoksniavimas nereiškia, kad keli mikrokomponentai nuolat persiųsta duomenis. AnyDB visas funkcijas integruoja į vientisą sistemą pasitelkdamas du mechanizmus.

- Tiesioginis ryšys tame pačiame procese ir skaidrus perjungimas tarp mazgų:

  Diegiant viename kompiuteryje, sluoksniai tame pačiame procese skambina vieni kitiems tiesiogiai, todėl nekyla tinklo serializavimo sąnaudų.

  Suskirsčius sistemą į kelis kompiuterius, tas pats sąsajos rinkinys automatiškai pereina prie mazgų tarpusavio QUIC tinklo skambučių (vidiniame tinkle numatyta nešifruota komunikacija + CRC32C patikra mažina sąnaudas, o per viešąjį internetą įjungiamas abipusis TLS šifravimas ir autentifikavimas); aukštesnio lygio logika nepasikeičia.

- Modulių parinkimas pagal poreikį ir vaidmenų organizavimas katalogų principu:

  Serveris leidžia kompiliacijos metu pasirinktinai pašalinti modulius, o paleidimo metu pakanka konfigūracijos kataloge įdėti atitinkamą `.nt` failą, kad būtų nustatytas vietos kompiuterio vaidmuo.

  Iš to paties vaizdo galima paleisti universalią vieno mazgo versiją arba suskaidyti sistemą į vien tik saugojimo mazgą, konsensuso liudytojo mazgą, foninio sujungimo mazgą ar be būsenos išlaikantį protokolo šliuzą.

## Architektūros pranašumai

### Didelio tankio mikro duomenų bazės ir itin mažos neaktyvios sąnaudos

- Itin mažas bazinis našumo lygis viename branduolyje:

  Pagrindas – savarankiškai sukurtas vienos gijos vienoje branduolyje vykdomasis laikas [hio](https://atomgit.com/anydb/hio). Vieno branduolio nuolatinė atminties sąnauda – mažesnė nei 64 KB, o vidinis branduolio tvarkymas vykdomas be spynų.

  Atlikant 103 bazinių testų palyginimą 11 skirtingų platformų fiziniuose kompiuteriuose, našumas vidutiniškai padidėjo ×1,4, palyginti su populiariais Rust asinchroniniais vykdomaisiais laikais.

- Didžiulis skaičius neaktyvių ryšių beveik nenaudoja atminties:

  Atlikus bandymą Linux, 20 000 neaktyvių TCP ryšių užėmė tik 311,2 KiB krūvos atminties – vidutiniškai 15 baitų vienam ryšiui (žr. [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Ilgą laiką neaktyvios sesijos automatiškai dehidratuojamos ir užmiegamos, o neapdorojama fizinė atmintis grąžinama operacinei sistemai.

- Neaktyvios mikro duomenų bazės be jokių nuolatinių procesų:

  Organizacijos ir duomenų bazės lengvai izoliuojamos vienoje bendroje raktų erdvėje. Neaktyvioms duomenų bazėms neskiriami atskiri procesai ar fiksuoti atminties baseinai, todėl vienas kompiuteris gali priimti daugybę miegančių duomenų bazių.

### Didelis saugojimo sąnaudų sumažėjimas

- Ištaisymo kodas kartu su skaidriu suspaudimu:

  Ištaisymo kodas pirmiausia sutaupo 50–58 % standžiojo disko vietos, palyginti su tradiciniu trijų kopijų metodu. Pritaikius dar ir sluoksniuotą skaidrų suspaudimą su `mzstd` ir LZ4, struktūruotų bei teksto duomenų faktinė standžiojo disko vieta gali sumažėti iki vieno ketvirtadalio–vieno aštuntadalio tradicinio nesuspausto trijų kopijų sprendimo.

- Nereikia mokėti už išorinę objektų saugyklą:

  Duomenys saugomi tiesiogiai nuosavuose standžiuosiuose diskuose, todėl nebereikia mokėti už išorinės debesies objektų saugyklos užklausas ir išeinančio srauto.

### Vienos duomenų bazės ribos įveikiamos sklandžiai horizontaliai plečiant sistemą

- Pradėti labai paprasta, o duomenų apimčiai augant nereikia perkelti duomenų bazių:

  Kitaip nei sprendimai, kuriuos riboja viena 10 GB dydžio duomenų bazė ir vienas rašymo taškas, AnyDB pagrindas natūraliai grindžiamas paskirstytu fragmentuotu saugojimu.

  Nesunkiai sukurtos mikro duomenų bazės, kilus dideliam srauto šuoliui, automatiškai plečiamos per fragmentus ir mazgus – nereikia stabdyti sistemos, skaidyti duomenų bazių ar migruoti tarp skirtingų variklių.

- Foninis sujungimas ir atskiras internetinių užklausų vykdymas:

  Sunkias diskus apkraunantį duomenų sujungimą ir surinkimą galima perkelti į atskirus nebrangius kompiuterius, todėl esant dideliam konkurencijų skaičiui užklausų delsa išlieka stabili.

### Vienas pagrindas apima visą technologijų krūvą ir mažina administravimo sąnaudas

- Nebereikia jungti kelių išorinių paslaugų:

  Vienas vaizdas vienu metu aprūpina duomenų baze (įskaitant vektorinę ir visatekstę paiešką), S3 objektų saugykla bei pagal poreikį įjungiamais domeno vardų skaidymu, automatiniu sertifikatų paraiškų teikimu, paštu, laikinėmis užduotimis ir serverless funkcijų vykdomuoju laiku.

  Nebereikia nuolat konfigūruoti raktų tarp keliolikos išorinių debesies paslaugų – vienai organizacijai galima vieningai nustatyti leidimus, limitus ir vienu mygtuku atkurti išteklius.

- Natūrali apsauga ir matavimas pagal faktinį naudojimą:

  Keturių lygių laiko ribos, išteklių limitai ir matavimas realiuoju laiku apima visus protokolus – tai ne tik sustabdo nekontroliuojamas užduotis, bet ir leidžia tiesiogiai apskaičiuoti sąnaudas pagal faktinį naudojimą.

## Vieno kompiuterio kūrimo vadovas

Oficialus vaizdas skelbiamas [Docker Hub](https://hub.docker.com/r/anydb/anydb) platformoje (`anydb/anydb`). Siūlomos Linux AMD64 ir ARM64 architektūrų versijos; vaizdas sukurtas remiantis privilegijų neturinčiu `distroless` pagrindu.

Vaizde įdiegtas serveris `anydbd`, klientas `anydb` ir numatytoji vieno mazgo konfigūracija. Paleidus sistemą automatiškai įjungiamos objektų saugykla, PostgreSQL, S3 šliuzas bei administravimo ir stebėsenos sąsajos.

### Paleidimas viena komanda

Atsisiųskite vaizdą ir paleiskite vieno mazgo egzempliorių su patvariu tūriu; žemiau pateiktą slaptažodį pakeiskite savo slaptažodžiu:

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

Numatytos atidarytos vietinės prievartos:

- `127.0.0.1:5432`: PostgreSQL protokolo prieigos taškas. Numatytasis naudotojo vardas ir duomenų bazės pavadinimas – `anydb`.
- `127.0.0.1:9000`: S3 objektų saugyklos prieigos taškas. Numatyta SigV4 signatūros patikra.
- `127.0.0.1:9187`: Administravimo prieigos taškas. Pateikiami `/livez` veiklos patikra, `/healthz` paruoštumo patikra ir `/metrics` stebėsenos rodikliai.

Jei norite duomenis tiesiogiai susieti su priimančiojo kompiuterio katalogu, rekomenduojama nurodyti tą patį `--user`, kurį naudoja dabartinis naudotojas, kad privilegijų neturinčiame konteineryje (numatytoji UID – `65532`) nebūtų trūksta rašymo teisių:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Mazgo sveikatos būklės patikra

Patikrinkite, ar mazgas paruoštas, ir peržiūrėkite rodiklių išvestį:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Taip pat galite tiesiogiai paleisti vaizde integruotą diagnostikos komandą ir patikrinti PostgreSQL protoklo krūvą:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Prisijungti prie duomenų bazės ir patikrinti duomenų išlikimą

Vaizde integruotas klientas `anydb` leidžia tiesiogiai kurti lenteles ir vykdyti užklausas, net jei prieglobos mašinoje nėra įdiegto `psql`:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Jei vietinėje mašinoje įdiegtas `psql` arba bet kurios kalbos PostgreSQL tvarkiklis, prisijunkite standartiniu būdu:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Perpradėkite konteinerį ir patikrinkite, ar duomenys išlikę apatinės grandies objektų segmentų saugykloje:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Išbandyti kelių organizacijų valdymą ir S3 šliuzą

Naudodami integruotą klientą sukurkite organizaciją ir peržiūrėkite organizacijų sąrašą:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Patikrinkite tame pačiame mazge veikiančio S3 šliuzo uostą. Bandant anonimiškai pasiekti šakninį kelią pagal S3 specifikaciją bus grąžinta klaida `403 AccessDenied`, o tai reiškia, kad autentifikavimo grandinė veikia:

```sh
curl -i http://127.0.0.1:9000/
```

Išdavus organizacijai prieigos raktą, bet kurio su S3 suderinamo SDK arba komandinės eilutės įrankio galinę tašką galima nukreipti į `http://127.0.0.1:9000` ir toje pačioje instancijoje skaityti bei rašyti objektus.

### Naudoti Compose vietinei kūrimo aplinkai orkestruoti

Ilgalaikiam vietiniam kūrimui rekomenduojama naudoti `compose.yaml`, kad būtų valdomi slaptažodžiai, duomenų tūriai ir sveikatos patikros:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Paleiskite ir palaukite, kol sveikatos patikra bus sėkminga:

```sh
docker compose up -d --wait
docker compose ps
```

Jei reikia vienu veiksmu sukurti aplinką su be slaptažodžio veikiančia žiniatinklio konsole (pvz., pgAdmin 4, DbGate) arba natyviu PostgreSQL analogu, galite tiesiogiai naudoti atskirą [konteinerių diegimo saugyklą](https://github.com/anydb-run/docker) (Vietos veidrodis: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klasterio diegimo vadovas

Pereinant nuo vieno mazgo prie klasterio nereikia keisti vaizdo nei diegti išorinių koordinavimo komponentų.

Tereikia kiekvienai prieglobos mašinai paruošti [NestedText](https://nestedtext.org/) konfigūracijos katalogą ir jį prijungti prie `/etc/anydb` – taip bus sukurtas trijų mazgų didelio prieinamumo klasteris, kurį vėliau galima suskaidyti į atskirus skaičiavimo ir saugojimo sluoksnius.

### Uostų ir tinklo planavimas

Be išoriniams ryšiams naudojamų uostų (`5432`, `9000`, `9187`), tarp mazgų vykstantis QUIC ryšys užims tris gretimus UDP uostus, pradedant nuo `peer_listen` (numatytieji – nuo `9200` iki `9202`).

Prieš diegdami atidarykite šiuos UDP uostus klasterio vidinio tinklo užkardose.

### Pirmasis scenarijus: simetrinis trijų mazgų didelio prieinamumo klasteris

Tarkime, kad trys vidinio tinklo prieglobos mašinos yra `10.0.0.1` (1 mazgas), `10.0.0.2` (2 mazgas) ir `10.0.0.3` (3 mazgas). Jos kartu sudaro trijų kopijų liudytojų konsensusą ir `2+1` erdvės taisymo kodu objektų baseiną, todėl gali atlaikyti vieno mazgo gedimą neprarasdamos duomenų ir nenutraukdamos paslaugos.

1 mazge sukurkite konfigūracijos katalogą `./conf` ir įrašykite šiuos keturis failus:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

2 ir 3 mazguose naudokite tą patį katalogą, tik `node.nt` faile pakeiskite `node_id` ir `peer_listen` į `2` / `10.0.0.2:9200` bei `3` / `10.0.0.3:9200`.

Kiekvienoje iš trijų prieglobos mašinų prijunkite vietinius konfigūracijos ir duomenų katalogus, tada paleiskite konteinerius prieglobos mašinos tinklo režimu:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Paleidus visus tris mazgus, patikrinkite jų paruoštumo būseną ir konsensuso narius:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Dabar bet kurio mazgo `5432` arba `9000` uostui įrašyti duomenys, naudojant fragmentų maršrutizavimą ir objektų sluoksnį, bus automatiškai išsaugoti kituose mazguose; verslo pusėje prie priekinio skyriaus prijungus įprastą ketvirtojo lygio apkrovos balansuoklį, bus suteiktas vienotas išorinis prieigos taškas.

### Antrasis scenarijus: suskaidymas pagal paskirtį į atskirus skaičiavimo ir saugojimo klasterius

Verslo našumui toliau didėjant, būseną saugantį komponentą ir būsenos neturintį skaičiavimo prieigos tašką galima diegti atskirai, kad kiekvienas sluoksnis būtų masteliuojamas savarankiškai.

- Atskiras būsenos neturintis protokolo šliuzas (pvz., 4 mazgas `10.0.0.4`):

  `node.nt` faile išjunkite vietinį saugojimą ir konsensusą, palikdami tik maršrutų sąrašą į galinį klasterį, o konfigūracijos kataloge laikykite tik `pg.nt` arba `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Atskiras asinchroninis kompaktavimo mazgas:

  Mažos kainos mašinoje sukonfigūruokite `compact.nt` ir paleiskite `anydbd --roles compact` arba atskirą foninį procesą `anydb-compactd`.

  Perkeldite LSM sujungimą ir šiukšlių surinkimą iš internetinių užklausų mazgų.

- Abipusis TLS stiprinimas tarp duomenų centrų:

  Kai mazgai bendrauja per viešąjį internetą, `node.nt` failo `tls` skiltyje būtina nurodyti visus `peer_ca_cert`, `peer_cert` ir `peer_key` parametrus, kad būtų įjungtas abipusis mazgų QUIC autentifikavimas ir šifravimas.

- Tiesioginis rašymas į Linux NVMe įrenginį:

  Gamybinio saugojimo mazge `obj.nt` failo `nvme_li` skiltyje galima nurodyti tiesioginio blokinio įrenginio kelią.

  Pirmą kartą inicijuojant tuščią NVMe diską, būtina aiškiai patvirtinti įrenginio tapatybę naudojant `--roles obj --init-raw-cluster <32 skaitmenų šešioliktainis klasterio identifikatorius> --init-raw-device <pagrindinis numeris:antrinis numeris:baigčių skaičius>`, kad būtų išvengta netyčinio rašymo į sistemos diską.

### Konfigūracijos elementų greitoji nuoroda

Dažniausiai naudojami `node.nt` laukų paaiškinimai:

- `node_id`: vienintelis mazgo numeris klasterio viduje.
- `worker_core_cnt`: darbinis branduolių skaičius. Sistema kiekvienam darbiniam branduoliui priskirs atskirą įvykių ciklą ir papildomai rezervuos infrastruktūros branduolius foniniam atkūrimui bei pokyčių srautams apdoroti.
- `pin_cpu_li`: neprivalomas CPU branduolių pririšimo sąrašas (pvz., `1,2,3,4`), naudojamas gamybinėje aplinkoje branduolių izoliacijai užtikrinti.
- `keyspace_prefix`: logiškas raktų erdvės priešdėlis, bendras visoms varikliams.
- `data_dir`: vietinių objektų segmentų ir katalogų metaduomenų diskavimo kelias.
- `admin_listen`: sveikatos patikros, stebėsenos rodiklių ir valdymo sąsajos klausymosi adresas.
- `peer_listen`: mazgų tarpusavio QUIC vidinio kanalo klausymosi adresas.
- `consensus`: klasterio identifikatorius `cluster_id`, konsensuso nariai `consensus_peer_li`, pradiniai adresai `seed_li`, liudytojų sąrašas `witness_li` ir pradinis fragmentų skaičius `shard_count`.
- `tls`: klientų ir mazgų tarpusavio ryšio saugumo konfigūracija, apimanti `mode` (`disabled`, `allow`, `require`), `cert`, `key`, taip pat abipusiam mazgų autentifikavimui skirtus `peer_ca_cert`, `peer_cert` ir `peer_key`.
- Neprivalomi paskirties failai: tame pačiame kataloge pagal poreikį galima pridėti arba pašalinti `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` ir `mail.nt`.

## Kompiliavimas iš šaltinio kodo

Jei reikia sumažinti binarinio failo dydį pagal pasirinktas paskirtis arba dalyvauti branduolio kūrimo darbuose, pagrindinės saugyklos šakniniame kataloge galite inicijuoti ir kompiliuoti projektą:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Nepriklausomo kompiliavimo pagal paskirtis derinius pavyzdžiai:

```sh
# Sukurti tik saugojimo pagrindą (objektus, raktų-verčių saugyklą, konsensusą ir kompaktavimą)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Sukurti tik PostgreSQL ir S3 šliuzą
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Vieno repositotoriaus darbo aplinkos tikrinimas, testavimas moduliais ir offline kompiliavimo instrukcijos – žr. [Vieno repositotoriaus kompiliavimas ir testavimas](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Susiję repositoriai ir papildomi šaltiniai

- [Docker Hub oficialus atvaizdas](https://hub.docker.com/r/anydb/anydb): Linux AMD64 ir ARM64 dviejų architektūrų iš anksto sukurti atvaizdai.
- [Konteinerių orkastracija ir vieno paspaudimo vystymo aplinka](https://github.com/anydb-run/docker): vieno serverio ir dviejų duomenų bazių vystymo orkastracija, natūralios PostgreSQL palyginimo aplinka ir internetinė konsolė.
- [Suderinamumo testavimo rinkinys](https://atomgit.com/anydb/compat): tikrųjų pavarų ir atviro kodo programų galą-pagalio suderinamumo patikrinimas.
- [Našumo vertinimo darbo aplinka](https://atomgit.com/anydb/bench): YCSB, TPC-H ir objektų saugyklos mišriųjų apkrovų baziniai testai.
