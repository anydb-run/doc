# Santykinių duomenų bazių sluoksnis

Virš objektinės saugyklos sluoksnio sukuriama natyviai su PostgreSQL suderinama paskirstytoji santykinių duomenų bazė, derinanti lengvą vieno serverio diegimą ir horizontalaus mastelio didinimo galimybes.

## Suderinamumas su PostgreSQL

- Natyviojo protokolo ir ekosistemos suderinamumas:

  Tiesiogiai suderinama su PostgreSQL linijiniu protokolu, todėl galima sklandžiai prisijungti naudojant `psql` ir esamus įvairių kalbų tvarkyklius, neperrašant verslo programinės įrangos kodo.

  Palaiko visavertes transakcijas, užklausų optimizavimą, lentelių keitimą tiesiogiai veikiant sistemai ir loginį kopijavimą; be veikimo kaip savarankiška pagrindinė duomenų bazė, ji taip pat gali prenumeruoti esamą PostgreSQL loginio kopijavimo srautą, skirtą atsarginėms kopijoms, tik skaitymo srautams arba sklandžiam migravimui.

- Paruošti naudoti įdiegti papildiniai:

  Naujai perrašėme šiuos dažnai naudojamus PostgreSQL papildinius Rust kalba ir įdiegėme juos tiesiogiai variklyje, todėl nereikia įdiegti išorinių dinamiškųjų bibliotekų – pakanka įvykdyti `CREATE EXTENSION`, kad juos įgalintumėte:

  - [pgvector](https://github.com/pgvector/pgvector): vektorinių duomenų saugojimas ir panašumo paieška, skirta agentų atminčiai bei semantinei paieškai.
  - [pg_cron](https://github.com/citusdata/pg_cron): duomenų bazės integruotų užduočių pagal grafiką suderinimas su `cron` režimu, leidžiantis standartine Cron sintakse reguliariai vykdyti SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): teksto apytikslis atitikimas ir panašumo paieška, grindžiama trigramomis.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): dažnai naudojami kriptografijos funkcijos, tokios kaip maišos funkcijos, šifravimas ir slaptažodžių santraukos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): įvairiais standartiniais formatais generuojami pasauliškai unikalūs identifikatoriai UUID.
  - [citext](https://www.postgresql.org/docs/current/citext.html): didžiųjų ir mažųjų raidžių neregiistrinant eilutės rūšis, dažnai naudojama el. pašto adresams ir naudotojų vardams.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): daugiakalbių simbolių diakritinių ženklų šalinimas, palengvinantis vienodą paiešką.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): eilutės redagavimo atstumo ir tarimo panašumo skaičiavimas.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): lengvų raktų ir reikšmių rinkinių saugojimas vienoje stulpelyje.

  Be to, variklis natyviai palaiko kinų ir daugiakalbę visatekstę paiešką, taip pat teikia natyviojo C plėtinių suderinamumo sluoksnį, leidžiantį prireikus įkelti išorinius PostgreSQL papildinius.

## Ant objektinės saugyklos sukurtas raktų ir reikšmių variklis

- Objektinei saugyklai pritaikytas paskirstytasis variklis (žr. [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicinės duomenų bazės lenteles ir indeksus tiesiogiai užrašo kaip daugybę vietinių failų, todėl jas riboja vieno serverio talpa ir failų rankenų skaičius.

  AnyDB, remdamasi [SlateDB](https://github.com/slatedb/slatedb) koncepcija, paskirstytąjį LSM variklį tiesiogiai kuria ant objektinės saugyklos sluoksnio: rašomi duomenys pirmiausia patenka į išankstinio rašymo žurnalą, o išvalę į diską jie tampa nekintamais, tvarkingai surūšiuotais duomenų failais ir versijų sąrašais, kurie visi išsaugomi objektinėje saugykloje.

  Palyginti su tradicinėmis paskirstytosiomis duomenų bazėmis, naudojančiomis tris kopijas (duomenys saugomi trimis kopijomis, kurios kiekviena atskirai sujungiamos), tiesioginis objektinės saugyklos naudojimas natūraliai suteikia erdvės taisymo kodų ir skaidraus suspaudimo pranašumus: standžiojo disko užimama vieta sumažėja daugiau nei perpus, be to, panaikinamas papildomas rašymo ir skaičiavimo išteklių švaistymas, kurį sukelia kelių kopijų sujungimas.

  Foninis duomenų failų sujungimas ir šiukšlių surinkimas atliekamas tik vieną kartą; juos taip pat galima perduoti atskiram procesui `anydb-compactd`, įdiegtam pigioje mašinoje, kad šis juos atliktų asinchroniškai, neužimdami tiesioginių užklausų CPU ir disko pralaidumo.

- Objektinės saugyklos ir duomenų bazės variklio integravimas pašalina nuotolinių kviestų sąnaudas:

  Paprastai rinkoje siūlomuose sprendimuose „duomenų bazė + debesies objektinė saugykla" kiekvienas žurnalo įrašymas į diską arba šaltų duomenų sugrąžinimas turi eiti per HTTPS kviestą išorinei S3 paslaugai. Įskaitant domeno vardų sprendimą, šifruotą susiejimą, signatūrų autentifikavimą ir tarpinio serverio persiuntimą, viena užklausa paprastai trunka nuo 10 iki 50 milisekundžių, o ilgieji galai dažnai siekia 50–150 milisekundžių ar daugiau; dažnas rašymas taip pat sukelia nemenkas sąskaitas už sąsajos kvietimus.

  AnyDB sujungia objektinę saugyklą ir duomenų bazės variklį į vieną sistemą, visiškai apeidama išorinės S3 tarpinio serverio grandinę:

  Viename serveryje arba skaičiavimo ir saugojimo hibridiniame mazge duomenų bazės variklis tame pačiame procese tiesiogiai kviečia objektinės saugyklos sluoksnį, todėl nėra tinklo sekializavimo sąnaudų – duomenys tiesiogiai skaitomi ir rašomi vietiniu NVMe, o vieno kelionės ciklo trukmė siekia 0,1–0,5 milisekundės.

  Daugiamazgiame klasteryje, net ir skaitant bei rašant tarp skirtingų mašinų, mazgai naudoja lengvą, ilgalaikį QUIC binarinį ryšį tiesiogiai bendrauti (vidiniame tinkle pagal nutylėjimą perduodami nešifruoti duomenys su CRC32C patikra, o per viešąjį internetą prireikus įjungiamas abipusis TLS šifravimas ir autentifikavimas); vietiniame tinkle kelionės ciklas paprastai trunka 0,5–2 milisekundes.

  Remiantis bendru įvertinimu, palyginti su architektūra, kurioje objektinė saugykla prijungiama iš išorės, AnyDB dviem pagrindiniais keliais – transakcinių žurnalų sinchroninio įrašymo į diską ir šaltų užklausų duomenų sugrąžinimu – paprastai sumažina delsimą 10–50 kartų (nuo kelių dešimčių milisekundžių iki mažiau nei milisekundės arba 1–2 milisekundžių), kartu visiškai panaikindama išorinės objektinės saugyklos mokesčius už kiekvieną kviestą.

  8 branduolių YCSB etaloniniame teste galinių galų SQL taškinės paieškos mediana siekė apie 0,13 milisekundės, o mišrios skaitymo ir rašymo apkrovos mediana – apie 0,86 milisekundės; bendras reagavimas artimas vietinės duomenų bazės lygiui.

## Dviejų lygių hibridinė talpykla ir skaitymas pagal poreikį

- Dviejų lygių hibridinė talpykla, apimanti operatyviąją atmintį ir vietinį diską (žr. [foyer](https://github.com/foyer-rs/foyer)):

  Siekiant suderinti mažas objektinės saugyklos sąnaudas ir beveik neribotą talpą su vietinės duomenų bazės mažu delsimu, variklis, remdamasis [foyer](https://github.com/foyer-rs/foyer), įgyvendino kiekvienam branduoliui skirtą be užraktų veikiančią dviejų lygių hibridinę talpyklą.

  Pirmasis lygis – operatyviojoje atmintyje esanti `S3-FIFO` talpykla, antrasis – vietiniame NVMe diske esanti talpykla; dažnio filtras į diską įleidžia tik nuolat pasiekiamus karštus duomenų blokus, kad retas didelių lentelių nuskaitymas neištuštintų karštosios talpyklos.

  Vieno duomenų bloko sinchroninės sugrąžinimo užklausos taip pat automatiškai sujungiamos ir pašalinami dublikatai, kad karštų duomenų praradimas nesukeltų talpyklos žlugimo.

- Smulkiai grūduotas skaitymas pagal poreikį:

  Kai šaltoje užklausoje duomenų nėra talpy

  Taškinė užklausa pagal numatytąjį 16 KB duomenų bloką (reguliuojamas nuo 4 KB iki 64 KB) tiksliai intervalais išgauna duomenis; pirmą kartą skaitant šalto failo pabaigą, 64 KB dydžio bloku vienu kartu sujungiant atgaunami indeksas ir filtras.

  Intervalų nuskaitymas gretimus blokus automatiškai sujungia į nepertraukiamą skaitymą, kurio didžiausias dydis 1 MB, taip derinant šalto paleidimo delsą ir nuoseklų pralaidumą.

## Būsenos neturintis skaičiavimas ir patikimas duomenų išsaugojimas

- Skaičiavimo sluoksnis neturi būsenos, todėl jį galima bet kada mastelisoti aukštyn ar žemyn, o gedimai nesukelia papildomos naštos:

  SQL vartai, atsakantys už ryšius ir užklausų vykdymą, yra visiškai bebūseniai – jie lokaliai nesaugo jokių patvarų duomenų, todėl mazgų skaičių galima bet kada didinti ar mažinti pagal srautą.

  Raktų ir reikšmių skaičiavimo mazgai, apdorojantys fragmentų skaitymą ir rašymą, taip pat nepriklauso nuo lokalaus disko, kuriame būtų saugomi autoritetingi duomenys: atminties rašymo buferiai ir dviejų lygių talpyklos tėra bet kada galintys būti atmesti spartinimo sluoksniai, o mazgai fragmentus aptarnauja tik per nuoma pagrįstas išskirtines teises.

  Jei bet kuris skaičiavimo mazgas netikėtai atjungiama nuo elektros, sustabdomas arba tiesiog pašalinamas iš tinklo, nereikia nei rankinio gelbėjimo, nei lokalaus disko kopijavimo.

  Senam mazgui pasibaigus nuomos laikotarpiui (numatyta – 15 s, galima konfigūruoti) arba savanoriškai sustabdžius veiklą ir perduodant atsakomybę, kiti klasterio mazgai automatiškai perima fragmentą: pirmiausia objektų saugojimo sluoksnyje atomiškai padidinus epochos numerį įrengiamas apsauginis barjeras, tiesiogiai atmetantis galimus vėluojančius seno mazgo įrašus ir neleidžiantis susidaryti smegenų plyšimui; po to iš objektų saugojimo nuskaitomas naujausias sąrašas ir iš naujo atkuriami dar nenurašyti į diską žurnalo įrašai, kad paslauga būtų greitai atkurta.

- Patikimo išsaugojimo garantija (nulinis patvirtintų sandorių praradimas):

  Visi santykinės duomenų bazės sandorių patvirtinimai – nesvarbu, ar jie atliekami viename fragmente, ar keliuose – privalomai vykdomi sinchroninio grupinio patvirtinimo keliu: kelių vienu metu vykstančių sandorių išankstinio rašymo žurnalo įrašai sujungiami į partijas, ir sėkmingo patvirtinimo atsakymas klientui grąžinamas tik tada, kai duomenys patvariai įrašomi į objektų saugojimo sluoksnį ir gaunamas patvirtinimas.

  Daugiamazgiame klasteryje žurnalo duomenys keliuose mašinose saugomi pertekliniu būdu; jei klientas gauna sėkmingą `COMMIT` atsakymą, patvirtinti duomenys neprarandami net tuo atveju, jei skaičiavimo mazgas atjungiama nuo elektros kitą milisekundę (nulinis duomenų praradimas), o nepatvirtinti sandoriai gedimo atkūrimo metu automatiškai atšaukiami.

  Pagrindinis raktų ir reikšmių variklis taip pat siūlo pasirenkamą asinchroninio partinio rašymo į diską režimą, kurį pagal poreikį gali pasirinkti talpyklos tipo scenarijai, galintys toleruoti duomenų praradimą per itin trumpą laiko intervalą ir siekiantys maksimalaus pralaidumo, tuo tarpu standartiniai SQL sandoriai pagal nutylėjimą griežtai užtikrina sinchroninį rašymą į diską.

## Paskirstytųjų sandorių įgyvendinimas

- Decentralizuotas laiko suteikimas ir kelių versijų momentiniai vaizdai:

  AnyDB nepriklauso nuo atskiro centrinio laiko suteikimo serverio, todėl išvengiama centrinio taško našumo ribos ir papildomų kelionių pirmyn ir atgal, reikalingų laiko žymoms gauti iš kitų mazgų.

  Kiekvienas mazgas naudoja hibridinį loginį laikrodį (HLC) visuotinai monotoniškai didėjančioms versijų laiko žymoms generuoti; visi duomenys saugomi keliomis versijomis pagal raktą ir laiko žymę, todėl skaitymo užklausos tiesiogiai skaito atitinkamą momentinio vaizdo versiją, o skaitymas ir rašymas vienas kitam netrukdo.

- Lokalus rašymo buferis ir lengvieji išsaugojimo taškai:

  Pakeitimai, atlikti sandorio vykdymo metu, pirmiausia kaupiami lokaliame viršutiniame sluoksnyje ir prieš patvirtinimą neužteršia pagrindinės saugyklos.

  Įterptiniai `SAVEPOINT` ir dalinis atšaukimas panaikina tik to sub-sandorio pakeistus raktus, todėl sąnaudos proporcingos sub-sandorio pakeitimų apimčiai; tai tinka sudėtingai verslo logikai ir klaidų apdorojimui.

- Greitas kelias be koordinavimo viename fragmente:

  Daugumai vienos duomenų bazės ar vieno fragmento sandorių nereikia pradėti sudėtingo dviejų etapų patvirtinimo.

  Jei patvirtinimo metu visi pakeitimai tenka tam pačiam fragmentui, variklis fragmento viduje nuosekliai patikrina rašymo konfliktus ir išankstines sąlygas, o po vieno sinchroninio grupinio patvirtinimo įrašo į žurnalą duomenys atomiškai įsigalioja; papildomos sandorio būsenos neregistruojamos ir nereiškia papildomos koordinavimo sąnaudų tarp mazgų.

- Dviejų etapų patvirtinimas per kelis fragmentus pagal poreikį:

  Kai vienas sandoris vienu metu keičia kelis fragmentus, procesas automatiškai atnaujinamas į dviejų etapų patvirtinimą, kurio vienintelis atominis patvirtinimo taškas yra pagrindinis raktas:

  Pirmasis etapas (pasirengimas): vienu metu į visus dalyvaujančius fragmentus įrašomos patvarios ketinimo spynos (nurodant pagrindinio rakto vietą ir galiojimo laiką) bei laukiantys įrašai, kurie sinchroniškai nurašomi į diską; bet kuriam fragmentui aptikus konfliktą, procesas nedelsiant nutraukiamas ir ketinimo spynos pašalinamos.

  Antrasis etapas (atominis patvirtinimas pagal pagrindinį raktą): pagrindinį raktą turinčiame fragmente įrašoma patvirtinta būsena ir patvirtinimo laiko žymė, o duomenys sinchroniškai nurašomi į diską. Šiam etapui sėkmingai pasibaigus, visas paskirstytasis sandoris atomiškai įsigalioja; net jei koordinavimo mazgas tuo metu sugenda, vėliau gavusios užklausos, aptikusios likusias ketinimo spynas, automatiškai patikrins pagrindinio rakto būseną, tęs patvirtinimą arba pašalins pasibaigusias spynas.

  Trečiasis etapas (įsigaliojimas kituose fragmentuose): vienu metu kitų dalyvaujančių fragmentų ketinimo spynos paverčiamos oficialiomis duomenų versijomis, o spynų įrašai pašalinami.

- Pilni izoliacijos lygiai ir pesimistinės eilutės spynos:

  Nativiškai palaikomi standartiniai PostgreSQL izoliacijos lygiai `READ COMMITTED` (numatyta – kiekvienas sakinys skaito naujausią jau patvirtintą momentinį vaizdą), `REPEATABLE READ` (sandorio lygio momentinio vaizdo izoliacija) ir paskirstytasis `SERIALIZABLE` (patvirtinimo metu tikrinamas skaitymo rinkinys ir predikatų epocha, kad būtų išvengta rašymo posvyrio).

  Taip pat palaikomos pesimistinės eilutės spynos `SELECT ... FOR UPDATE` ir `FOR SHARE`; atnaujinant itin konkuruojamas karštas eilutes jos tiesiogiai stoja į eilę ir gauna spynas, todėl išvengiama bergždžių optimistinių bandymų iš naujo.

## Neribotos duomenų bazės ir neribotos lentelės

Standartiniame PostgreSQL sukūrus kiekvieną duomenų bazę ar lentelę, failų sistemoje reikia sukurti naują katalogą, kelis fizinius failus ir nukopijuoti sistemos katalogus; tai užima kelis MB disko vietos, nemažai nuolatinės atminties bei failų deskriptorių, o sukūrus dešimtis tūkstančių tokių objektų mazgas gali būti perkrautas.

AnyDB atveju kiekviena organizacija, duomenų bazė ir lentelė tėra lengvas numeriuotas prefiksas vienoje tvarkingoje raktų erdvėje; visi eilučių duomenys, indeksai ir sistemos katalogai saugomi naudojant vienodą raktų ir reikšmių kodavimą.

Kuriant duomenų bazes ir lenteles nesukuriama fizinių failų, neskiriamas atskiras procesas ar fiksuotas atminties baseinas: sukūrus tuščią organizaciją ar duomenų bazę diske atsiranda tik maždaug 1 KB metaduomenų, o sukūrus tuščią lentelę – vos keli šimtai baitų lentelės struktūros metaduomenų.

Metaduomenys ir duomenų blokai paleidimo metu įkeliami pagal poreikį, o laisvi automatiškai pašalinami. Net jei klasterio mazguose slypi milijonai agentų sukurtų, bet ilgą laiką neveikiančių duomenų bazių ir lentelių, nesant užklausų jų atminties sąnaudos yra beveik nulinės; gavus užklausą jos reaguoja akimirksniu, o smarkiai išaugus apkrovai tas pats pagrindinis fragmentavimo mechanizmas automatiškai išplečia klasterį horizontaliai.

## Kaip PostgreSQL ir Valkey dalijasi pagrindiniais gebėjimais

PostgreSQL ir Valkey naudoja skirtingus klientų protokolus, tačiau dalijasi nuomininkų katalogų, sandorių saugojimo ir naudojimo apibendrinimo mechanizmu. Abiejų sistemų duomenys atskiriami pagal raktų prefiksus, todėl programoms nereikia kiekvienam nuomininkui diegti atskiro Valkey pavyzdžio.

Administratorius PostgreSQL sistemoje sukviečia `anydb.valkey_enable()`, kad įjungtų išteklius, o per tik skaitymui skirtas sistemos lenteles tikrina prieigos teises ir dubliavimo konfigūraciją. Programa per Valkey prievadą skaito ir rašo raktų-reikšmių duomenis, o skriptų komandos naudoja tą pačią sandorį.

MariaDB ir Oracle protokolai vis dar planavimo etape.

## Kitas žingsnis

- [Funkcijų vykdymo laikas ir papildomos paslaugos](./runtime.md): Sužinokite apie be serverio funkcijas tame pačiame procese, suplanuotas užduotis ir svetainės užpakalinės dalies infrastruktūrą.
- [PostgreSQL įdiegimas ir prieigos teisės](../pg/provision.md): Kurkite organizacijas, duomenų bazes, vaidmenis ir įjunkite integruotas papildinius.
- [Sujungimas ir kasdienis naudojimas](../pg/usage.md): Naudokite `psql`, kalbų tvarkykles, vektorinę paiešką, suplanuotas užduotis ir sąskaitų užklausas.
- [Valkey įdiegimas ir įgaliojimai](../valkey/provision.md)
- [Gyvojo tinklo klasteris](../deploy/cluster.md): Įdiekite trijų mazgų didelio prieinamumo arba atskirtų skaičiavimo ir saugojimo išteklių klasterį.
