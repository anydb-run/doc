# Santykinių duomenų bazių sluoksnis

Virš objektinės saugyklos sluoksnio sukuriama natyviai su PostgreSQL suderinama paskirstytoji santykinių duomenų bazė, derinanti lengvą vieno serverio diegimą ir horizontalaus mastelio plėtimo galimybes.

## Suderinamumas su PostgreSQL

- Natyviojo protokolo ir ekosistemos suderinamumas:

  Tiesiogiai suderinama su PostgreSQL linijiniu protokulu; galima be problemų prisijungti naudojant `psql` ir esamus įvairių kalbų tvarkyklius, nereikia keisti verslo programinio kodo.

  Palaiko visavertes transakcijas, užklausų optimizavimą, lentelių keitimą tiesiogiai ir loginį kopijavimą; be veikimo kaip savarankiška pagrindinė duomenų bazė, ji taip

- Įmontuoti iškart pasiekiami papildiniai:

  Šiuos dažnai naudojamus PostgreSQL papildinius iš naujo parašėme Rust kalba ir tiesiogiai įterpiame juos į varą – nereikia diegti išorinių dinaminių bibliotekų, pakanka paleisti `CREATE EXTENSION`, kad jie būtų įjungti:

  - [pgvector](https://github.com/pgvector/pgvector): vektorių saugojimas ir panašumo paieška, skirtas agentų atminties ir semantinės paieškos poreikiams.
  - [pg_cron](https://github.com/citusdata/pg_cron): duomenų bazeje integruoti laikmatžiai, standartinės Cron kalbos pagalba periodiškai vykdomi SQL užklausos.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigramomis pagrįsta nepilna teksto paieška ir panašumo aptikimas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): dažnai naudojamos šifravimo ir dešifravimo funkcijos – reiškiai, šifravimas ir slaptų duomenų santraukos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): įvairių standartinių formatų globaliai unikalų identifikatorių UUID generavimas.
  - [citext](https://www.postgresql.org/docs/current/citext.html): raidžių dydį ignoruojantis eilutės tipas, dažnai naudojamas el. pašto adresams ir vartotojų vardams.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): daugiakalbių rašto ženklų diakritinių ženklo panaikinimas, siekiant vieningos paieškos.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): eilučių redagavimo atstumo ir tarimo panašumo skaičiavimas.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): lengvų raktų ir reikšmių porų kaupimas vienoje stulpelyje.

  Be to, varas natūraliai palaiko kinų ir daugiakalbę visą tekstą ieškančią paiešką, taip pat siūlo C plėtinių suderinamumo sluoksnį, leidžiantį pagal poreikį įkelti išorinius PostgreSQL papildinius.

## Raktų ir reikšmių varas, veikiantis ant objektų saugyklos

- Pasidalintas varas, orientuotas į objektų saugyklą (žr. [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicinės duomenų bazės tiesiogiai sužrašo lenteles ir indeksus į lokalų failų rinkinį, ribotą vieneto talpa ir failų rankinių skaičiumi.

  AnyDB, remdamasis [SlateDB](https://github.com/slatedb/slatedb) idėja, pastato pasidalintą LSM varą tiesiogiai ant objektų saugyklos sluoksnio: įrašai pirmiausia krenta į išankstinį žurnalą, o duomenims išplukdomams ant disko susidaro nekintami eilutiniai duomenų failai ir versijų sąrašai, viskas kaupiama objektų saugykloje.

  Palyginti su tradicinėmis trijų kopijų pasidalintomis duomenų bazėmis (duomenys saugomi trimis kopijomis, kiekviena atskirai atlieka dubliuojamąjį sujungimą), tiesioginis įrašymas į objektų saugyklos sluoksnį natūraliai paveldi ištrynimo kodavimo ir skaidraus suspaudimo pranašumus – disko užpildo sumažėja daugiau nei per pusę, taip pat pašalinamas papildomas įrašymas ir skaičiavimo išlaidos dėl daugelio kopijų dubliuojamojo sujungimo.

  Fone duomenų failų sujungimas ir šlamšto surinkimas atliekamas tik vieną kartą, be to, gali būti perkeltas atskiram procesui `anydb-compactd`, veikiančiam nebrangiuose serveriuose asinchroniškai, nepaisant tiesioginių užklausų CPU ir disko juostos pločio.

- Objektų saugyklos ir duomenų bazių varo integravimas, panaikinantis nuotolinių kvietimų kaštus:

  Rinkoje plačiai naudojami „duomenų bazė + debesies objektų saugykla" sprendimai: kiekvieną kartą, kai žurnalas rašomas ant disko ar šalti duomenys atkeliama, tenka eiti HTTPS kvietimus į išorinę S3 paslaugą – per domeno išspaudimą, šifro rankų paspaudimą, parašo autentiškumo patikrinimą ir šliuosto forwardavimo, viena užklausa paprastai užtrunka 10–50 milisekundžių, o ilga uodega siekia 50–150 milisekundžių ar daugiau; aukšto dažnio įrašymai taip pat sukelia pastebimus API kvietimų mokesčius.

  AnyDB sujungia objektų saugyklą ir duomenų bazių varą vienoje sistemoje, visiškai apeidamas išorinį S3 šliuosto maršrutą:

  Vieno kompiuterio arba saugyklos-skaičiavimo mišrios konfigūracijos mazgelyje duomenų bazių varas to paties proceso viduje tiesiogiai kviečia objektų saugyklos sluoksnį, be jokių tinklo serijavimo kaštų, tiesiogiai naudojant lokalų NVMe skaitymą ir rašymą; vieno eismo laikas – 0,1–0,5 milisekundės.

  Klasteryje, net skaityti ir rašyti tarp įrenginių, mazgai vienas kitą aptarnauja lengvu QUIC binariu ilgaamžiu tiesioginiu ryšiu (vidiniame tinkle standartiškai – be šifro tiesioginis perdavimas su CRC32C patikrinimu, internete – pagal poreikį dviškopas TLS šifro autentiškumas); vietinio tinklo eismo laikas paprastai apie 0,5–2 milisekundes.

  Bendra apskaičiavimu, palyginti su išorine debesies objektų saugyklos architektūra, AnyDB dviejose pagrindinėse keliose – sandorio žurnalo sinchroninio užrašymo ir šaltų užklausų atklimavimui – uždelžimas paprastai sumažėja 10–50 kartų (nuo kelių dešimčių milisekundžių iki submilisekundai arba 1–2 milisekundes), tuo pa visiškai panaikinama išorinės objektų saugyklos už kiekvieną užklausą mokami mokesčiai.

  8 branduolių YCSB etaloniniuose matavimuose galutinės SQL taškinės užklausos medianinis uždelžimas – apie 0,13 milisekundės, skaitymo-rašymo mišros apkrovos medianinis uždelžimas – apie 0,86 milisekundės, bendras atsakas artimas lokalios duomenų bazių lygiui.

## Dviejų lygmių hibridinė talpykla ir šaltas skaitymas pagal poreikį

- Dviejų lygmių hibridinė talpykla – atmintis plus lokalus diskas (žr. [foyer](https://github.com/foyer-rs/foyer)):

  Siekiant turėti tiek objektų saugyklos žemą kainą ir begalinę talpą, tiek lokalių duomenų bazių žemą uždelžimą, varas, remdamasis [foyer](https://github.com/foyer-rs/foyer), įdiegia per branduolį nemūsinę dviejų lygmių hibridinę talpyklą.

  Pirmoji lygis naudoja atmintyje esantį `S3-FIFO` talpyklą, antroji – lokalų NVMe regioninio disko talpyklą, o dažnio filtras leina į diską patekti tik kartotinai lankomoms karštoms duomenų blokus, išvengiant atsitiktinių didelių lentelių nuskaitymų ištuščiančių karštąją talpyklą.

  Tie pato duomenų bloko konkurentiniai atklimavimo užklausos automatiškai sujungiamos ir deduplikuojamos, apsaugant nuo karštos talpyklos praledimo, kuris sukeltų talpyklos skardinimą.

- Smulkaus grūdelėto šaltas skaitymas pagal poreikį:

  Kai šalta užklausa nepataiko į talpyklą, nereikia atsisiųsti viso duomenų failo.

  Taškinė užklausa pagal numatytuosius 16 KB duomenų blokus (reguliuojami nuo 4 KB iki 64 KB) tiksliai ištraukia reikiamą sritį; pirmą kartą skaitant šalto failo galą, indeksas ir filtrai vienu 64 KB paketu atsiunčiami sujungtus.

  Srities skenavimas automatiškai sujungia gretimus blokus į nepertraukiamus skaitymo segmentus iki 1 MB, subalansuodamas šalto paleidimo delsą ir nuoseklų duomenų srautą.

## Be būsenos skaičiavimas ir užtikrintas saugojimas

- Apskaičiavimo sluoksnis be būsenos – mastą galima keisti bet kada, gedimui nereikia jokios papildomos įtartos:

  SQL vartai, atsakingi už prisijungimus ir užklausų vykdymą, yra visiškai be būsenos, lokaliai nesaugo jokio nuolatinio duomenų, todėl mazgus galima bet kada pridėti arba pašalinti pagal srauto lygį.

  Raktų ir reikšmių apskaičiavimo mazgai, atliekantys dalių skaitymą ir rašymą, taip pat nesi remia vietiniu disku autorityviems duomenims saugoti: atminties rašymo buferis ir dviejų lygių talpykla yra tik bet kada atmetamos pagreitimo sluoksniai, mazgai dalims aptarnauja tik per nuomą su išskirtiniais teisėmis.

  Ar apskaičiavimo mazgas netikėtai praranda maitinimą, ar sustabdomas, ar tiesiog išimamas iš darbo – jokių rankinių gelbėjimo ar vietinio disko kopijavimo priemonių nereikia.

  Senojo mazgo nuomai pasibaigus (numatyta – 15 s, galima konfigūruoti pagal poreikį) arba aktyvaus išjungimo perdavimui įvykus, kiti klasterio mazgai automatiškai perima dalį: pirmiausia objektų saugyklos lygmenyje atomiškai padidinama epochos numeris ir pastatomas apsauginis barjeras, tiesiogiai atmetaimi galimi senojo mazgo likę vėluojantys įrašai, išvengiant dvigalvės bėdos; paskui iš objektų saugyklos nuskaitoma naujausia manifestas ir paleidžiami neišsaugoti žurnalai, tarnyba greitai atstatoma.

- Tvarumo garantija (nulinis patvirtintų sandorių praradimas):

  Visi santykinės duomenų bazės sandorių patvirtinimai – tiek vienos dalies, tiek tarpdaliniai – privalomai vyksta per sinchroninį grupinio patvirtinimo kelią: kelių lygiagrečių sandorių išankstinio įrašymo žurnalai sujungiami į partijas, ir tik palaukus nuolatinio įrašo į objektų saugyklos sluoksnį bei gauta patvirtinimo, klientui grąžinamas sėkmingas patvirtinimas.

  Daugiamazgyje sistemoje žurnalai praeina per pagrindinę daugiamachetę redundantų disko rašymą; kol klientas gauna sėkmingą `COMMIT` atsakymą, net jei apskaičiavimo mazgas kitą milisekundę praranda maitinimą, patvirtinti duomenys niekada neprarandami (nulinis duomenų praradimas), o nepatvirtinti sandoriai po gedimo atstatymo automatiškai grąžinami.

  Pagrindinis raktų ir reikšmių variklis taip pat turi neprivalomą asinchroninę grupinę disko rašymo režimą, skirtą talpykliniams scenarijams, kurie toleruoja labai trumpas duomenų praradimo langas ir siekia maksimalaus pralaidumo, renkasi pagal poreikį, o standartiniai SQL sandoriai numatytai griežtai garantuoja sinchroninį disko rašymą.

## Skirstyto sandorių įgyvendinimas

- Be centralaus laiko šaltinio ir daugiaversių nuotraukų:

  „AnyDB" nesiremia nepriklausomu centralaus laiko serveriu, išvengiant centrinio vienataško perkrovos ir papildomo tarp mazgų suktinio, norint gauti laiko ženklo.

  Kiekvienas mazgas naudoja mišrąją loginių laikrodžių sistemą (HLC) generuoti globaliai viena krypimi didėjančius versijų laiko ženklus, visi duomenys saugomi daugiaversiškai pagal raktą ir laiko ženklą, skaitymo užklausos tiesiogiai skaito atitinkamą nuotraukos versiją, skaitymas ir rašymas vienas kitam netrukdo.

- Vietinis rašymo buferis ir lengvi išsaugojimo taškai:

  Pakeitimai, atliekami sandorio vykdymo metu, pirmiausia talpinami vietiniame antgulto sluoksnyje, nepaisydami pagrindinės saugyklos prieš patvirtinimą.

  Sulankstyti `SAVEPOINT` ir dalinis grąžinimas atšaukia tik to pobando sandorio pats pakeistus raktus, išlaidos proporcingos pobando sandorio pakeitimų apimčiai, tinka sudėtingai verslo logikai ir išimčių apdorojimui.

- Vienos dalies be koordinavimo greitas kelias:

  Didžioji dauguma vienos duomenų bazės ar vienos dalies sandorių nereikalauja sudėtingo dviejų fazų patvirtinimo paleidimo.

  Patvirtinimo metu, jei visi pakeitimai tenka tai pačiai daliai, variklis tiesiogiai toje dalyje serialiai patikrina rašymo konfliktus ir išankstines sąlygas, vieno sinchroninio grupinio patvirtinimo žurnalo įrašas įgyja atominiu efektu, be papildomų sandorio būsenos įrašų ir tarpmazgio koordinavimo išlaidų.

- Tarpdalinis pagal poreikį dviejų fazų patvirtinimas:

  Kai sandoris vienu metu keis kelias dalis, automatiškai pakylama į dviejų fazų patvirtinimą, kuriame pagrindinis raktas veikia kaip vienas atominis patvirtinimo taškas:

  Pirmoji fazė (paruošimas): lygiagrečiai rašomi nuolatiniai ketinimo užrakimo (fiksuojant pagrindinio rakto vietą ir galiojimo pabaigos laiką) ir laikiniai įrašai į visas dalyvaujančias dalis, sinchroniškai įrašomi į diską; jei bet kuri dalis aptinka konfliktą, nedelsiant nutraukiama ir valomi ketinimo užrakimai.

  Antroji fazė (pagrindinio rakto atominis patvirtinimas): į dalį, kurioje yra pagrindinis raktas, rašomas patvirtintos būsenos ir patvirtinimo laiko ženklo įrašas, sinchroniškai įrašomas į diską. Ka tik ši žingsnis sėkmingai baigiamas, visą paskirstytą sandorį paskelbiama atominiu efektu; net jei koordinavimo mazgas tuo metu gedas, vėlesni užklausai, skaitydami likusius ketinimo užrakimo, automatiškai tikrins pagrindinio rakto būseną, tęsdami patvirtinimą ar valydami pasenusius užrakimus.

  Trečioji fazė (palankos dalies įsigaliojimas): lygiagrečiai kitų dalyvaujančių dalių ketinimo užrakimo virsta oficialiomis duomenų versijomis ir užrašo įrašai valomi.

- Pilni izoliacijos lygiai ir pesimistiniai eilučių užrakimo:

  Gimta „PostgreSQL" standarto `READ COMMITTED` (numatyta, kiekviena komanda skaito naujausią patvirtintą nuotrauką), `REPEATABLE READ` (sandorio lygio nuotraukos izoliacija) ir paskirstyto `SERIALIZABLE` (patvirtinimo metu patikrinamas skaitymo rinkinys ir predikato epocha, apsaugant nuo rašymo paspaudo) palaikymas.

  Taip pat palaikomi `SELECT ... FOR UPDATE` ir `FOR SHARE` pesimistiniai eilučių užrakimo, didelio konfliktu karštų eilučių atnaujinimai tiesiogiai į eilę pridedami užrakino, išvengiant optimistinių bandymų tuščio sukimosi.

## Neribotos duomenų bazės ir neribotos lentelės

Gimtoji „PostgreSQL" kiekvieną kartą sukūrus duomenų bazę ar lentelę, failų sistemoje reikia sukurti naują katalogą, kelis fizinus failus ir kopijuoti sistemos katalogą, užimant kelis MB disko ir reikšmingą nuolatinės atminties bei failų rankenų, sukuriant dešimtis tūkstančių perkrūvija mazgą.

„AnyDB" kiekviena organizacija, duomenų bazė ir lentelė yra tik lengvas numeruotas prefiksu vieningoje tvarkingoje rakto erdvėje, visos eilučių duomenys, indeksai ir sistemos katalogai saugomi vieningoje rakto ir reikšmių kodavimo.

Duomenų bazės ir lentelės kūrimas nesukuria fizinių failų, nepriskiria nepriklausomų procesų ar fiksuotų atminties kauplių: nauja tuščia organizacija ar tuščia duomenų bazė diske prideda tik apie 1 KB metaduomenų; nauja tuščia lentelė prideda tik kelis šimtus baitų lentelės struktūros metaduomenų.

Veikimo metu metaduomenys ir duomenų blokai įkeliami pagal poreikį, laukiant automatiškai išmetami. Net jei klasteryje yra milijonai agentų sukurtų, ilgą laiką miegojančių duomenų bazių ir lentelių, be užklausų atminties išlaidos beveik lygios nuliui, su užklausomis atsakoma akimirksniu, verslo sprogimo metu tas pats pagrindinis dalių mechanizmas automatiškai plečiasi horizontaliai.

## Ilgalaikiai planai

Vėliau tame pačiame pagrindiniame platformoje bus plėtojamas „Valkey", „MariaDB" ir „Oracle" protokolo palaikymas.

Tai ne paprastai sudėti kelias duomenų bazes į tą patį procesą, o kyla iš pagrindinio nuvalkymo dizaino:

- Protokolo ir saugyklos vykdymo atskyrimas:

  Objektų saugykla, paskirstytų sandorių raktų ir reikšmių, indeksai, pilno teksto paieška bei bendras SQL užlauskų planuotojas ir vykdytojas – visi atskirti nuo konkretaus duomenų bazės laiko protokolo.

  Norint prijungti naują duomenų bazės protokolą, reikia tik įgyvendinti atitinkamą tinklo protokolą ir sintaksės dialektos pritaikymą, tiesiogiai iš naujo naudojant patikrintą saugyklos ir vykdymo branduolį.

- Vieningas daugiabūrio ir rakto erdvės izoliavimas:

  Tinklo klausymas, organizacijų izoliavimas, teisių patikrinimas ir realaus laiko naudojimo matavimas nuo pat dizaino pradžios abstrahuojami pagal variklio tipą, skirtingi protokoli duomenis saugo nepriklausomais rakto erdvės prefiksais, vienas kitam netrukdydami.

  Atėjus laikui paleidus kelis duomenų bazių protokolus, vis tiek reikia prižiūrėti tik tą pačią saugyklos klasterį ir eksploatacijos sistemą, nereikia kiekvienai duomenų bazei atskira diegti ir daryti atsarginę kopiją.

## Kitas žingsnis

- [Funkcijų veikimo aplinka ir plėtinių tarnybos](./runtime.md): susipažinkite su to paties proceso be serverio funkcijomis, planuotomis užduotimis ir svetainės backend infrastruktūra.
- [„PostgreSQL" atidarymas ir teisės](../pg/provision.md): organizacijų, duomenų bazių, vaidmenų kūrimas ir įmontuotų plėtinių įjungimas.
- [Prisijungimas ir kasdienis naudojimas](../pg/usage.md): `psql` naudojimas, kalbų pavaros, vektorių paieška, planuotos užduotys ir sąskaitų užklausos.
- [Prie interneto klasteris](../deploy/cluster.md): trijų mazgų didelės prieinamumo arba saugyklos ir apskaičiavimo atskirto klasterio diegimas.
