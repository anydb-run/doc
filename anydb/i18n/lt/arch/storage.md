# Objektų saugyklos sluoksnis

Objektų saugyklos sluoksnis – visos sistemos tvarumo pagrindas: sukurtas pagal tarpusavio mazgų (peer-to-peer) architektūrą, jis leidžia įgyvendinti konsensusą be išorinių paslaugų, duomenis saugo taikant taisyklinius kodus ir sluoksniuotą skaidrųjį suspaudimą, o taip pat palaiko nepriklausomą nuo aptarnavimo pertraukų karštą skaliavimą.

## Suderinamumas su S3 protokolu

- Standartinės sąsajos iškart veikia:

  Išorėje natyviai suderinama su S3 protokolu; palaikomas parašų autentifikavimas, dalijamasis įkėlimas, versijų valdymas, serverio šifravimas, prieigos politikos, tarpdomeninė konfigūracija ir automatinis galiojimo pabaigos valymas.

  Esami įvairių kalbų S3 klientai ir įrankiai veikia be jokių pakeitimų.

- Mažų ir didelių objektų optimizavimas:

  Maži objektai prieš įrašant automatiškai sujungiami, kad didelis mažų failų skaičius neprastumtų indeksų per ribas; dideliems objektams taikomas srautinis skaitymas ir rašymas – visas failas į atmintį nekraunamas.

  Saugyklų ir objektų metaduomenys naudoja pasidalintą raktų-reikšmių sluoksnį, o faktiniai duomenų blokai tiesiogiai dedami į objektų saugyklos sluoksnį.

## Taisyklinių kodų saugojimas

- Lanksti konfigūracija pagal klasterio dydį:

  Taisyklinis kodas duomenis skaido į `K` duomenų blokus ir apskaičiuoja `M` patikros blokus – iš viso gaunama `K+M` fragmentų, išdėstomų skirtinguose mazguose ar diskuose.

  Nepriklausomai nuo to, ar sugadintas duomenų ar patikros blokas, kol vienu metu sugadinta ne daugiau kaip `M` fragmentų, iš likusių bet kurių `K` fragmentų pilnai atkuriama pradinė duomenų kopija.

  Pavyzdžiui, `2+1` – iš viso 3 fragmentai, sugedus bet kuriam 1 – likę 2 pakanka atkurti; `4+2` – iš viso 6 fragmentai, vienu metu sugedus bet kuriems 2 vis tiek pilnai atkuriama.

  Vienam mazgui numatyta tiesioginis rašymas (`1+0`) – be papildomo rezervavimo.

  Kuo daugiau klasterio mazgų, tuo tolygiau patikros blokai pasiskirsto tarp duomenų blokų, ir mažesnė vienetinė efektyvios talpos kaina.

  Mažas 3 mazgų klasteris – `2+1`, reikia tik 1,5× erdvės, tai 50 % mažiau diskų nei su trimis kopijomis; 6 ir daugiau diskų – `4+2`, tokia pati 1,5× erdvė, bet vienu metu toleruodamas dviejų diskų gedimą; 10 ir daugiau diskų – `8+2` arba `16+4`, reikia tik 1,25× erdvės, tai 58 % ir daugiau diskų taupymo lyginant su trimis kopijomis.

- Lėtųjų diskų apėjimas ir lygiagretus skaitymas:

  Sistema realiuoju laiku seka kiekvieno disko būklę – lėtus ar sugedusius diskus automatiškai apžiūri ir apeina.

  Skaitymo metu duomenys perkeliami iš kelių diskų vienu metu; surinkus `K` fragmentų pilna duomenų kopija iškart sudėliojama, nepaisant vieno lėto disko.

- Fono savaigis atkūrimas ir automatinis nusileidimas:

  Fono režimu periodiška apžiūra ir sugadintų arba prarastų duomenų fragmentų atkūrimas.

  Kai fiksuojama intensyvi operatyvinė skaitymo-rašymo apkrova, savaigio atkūrimo užduotys automatiškai sulėtėja ir nusileidžia, neima verslo pralaidumo.

## Sluoksniuotas skaidrus suspaudimas

- Šilto/šalto duomenų suspaudimo lygių paskirstymas:

  Žemiau integruota gryname Ruste įgyvendinta `mzstd` (Zstandard) ir LZ4.

  Šilti duomenys – greitas suspaudimas žemo vėluojimo; šaltas ir vidutinio aktyvumo duomenys – didelio suspaudimo `mzstd`, palaikantis bendrų žodynų; duomenų bazių įrašams, JSON, žurnalams ir tekstui dažniausiai dar sutaupoma 50–75 % erdvės.

- Automatinis nespaustinų duomenų praleidimas:

  Automatiškai atpažįstami JPEG, PNG, WebP, MP4, GZIP ir kiti jau suspausti formatai bei šifruoti aukšto entropijos duomenys – jei suspausti nepavyksta, tiesiog rašoma originali forma, CPU nešlėpiamas; kai suspaudimo nauda labai maža, automatiškai saugomas originalas.

- Kaštų mažinimas dviem kryptim:

  Taisykliniai kodai kartu su skaidriu suspaudimu, palyginti su tradicine nespausta trijų kopijų schema, dažnai naudojamų tekstinių ir struktūrinių duomenų disko užpildymą galima sumažinti iki ketvirtadalio – aštuntadalio.

## Online karštas skaliavimas ir elegantiškas išjungimas

- Naujų pool'ų online atnaujinimas (pvz., `2+1` į `8+2`):

  Eksistuojančių saugojimo pool'ų `K+M` diske užrakintas – skaliavimui senus diskus ir duomenis peršakoti nereikia.

  Klasteriui išaugus, pakanka naujus mazgus pagal platesnį proporcinį (pvz., `8+2`) įtraukti į naują pool'ą; sistema patikrina, ar visi nauji mazgai prisijungę, diskų skaičius atitinka ir adresai nesikerta, ir atomiškai paleidžia, nepažeidžiant operatyvinės veiklos.

  Kiekvienas mazgas fone stebi klasterio topologijos pokyčius – mazgams pridedant, šalinant ar adresus keičiant prisijungimai automatiškai atnaujami, paslaugų perjungti nereikia.

- Pagal svorį nukreipti naujus duomenis:

  Kiekviename poale įrašymo svoris reguliuojamas nepriklausomai. Naujam pool'ui paleidus, svoris didinamas – nauji duomenys automatiškai krenta į taupesnį pool'ą, o seni lieka savo poale ir normaliai skaitomi.

- Riboto greičio ištuštinimas ir saugus senų pool'ų panaikinimas:

  Senam `2+1` pool'ui panaikinti ar senoms mašinoms atleisti, senas pool'as nustatomas į 0 svorį – eina ištuštinimo būsenoje.

  Fone riboto greičiu seni duomenys perkami į naują pool'ą, palaikomas tęstinis perkėlimas ir turinio patikra; persijungus indeksui senas duomenys ištrinami; sutikę su lygiagretu įrašymu – automatiškai atleidžiami; ištuštinus – senas pool'as saugiai panaikinamas ar senos mašinos atleidžiamos.

## Konsensuso protoklas ir nuosekli maršrutizacija

- QuePaxa liudijimų konsensusas:

  Remiantis savarankiškai sukurtu [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), valdomi klasterio nariai, fragmentų priklausomybė ir pagrindinio/backup perjungimas, be atskiro metaduomenų klasterio.

  Normaliomis sąlygomis vieną tinklo apžvalgą pakanka patvirtinti įrašymui; tinklo svyravimams arba mazgo gedimui – automatiškai konverguojama, vengiama split-brain situacijos.

- MementoHash nuosekli maršrutizacija:

  Remiantis [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmentai tolygiai paskirstomi tarp mazgų, be sunkaus virtualaus mazgo rato priežiūros.

  Mazgams pridedant ar šalinant, migruojama tik ta dalis duomenų, kuri paveikta, išvengiant masinio duomenų perkėlimo skaliavimo metu.

## Vietinės katalogo ir Linux grynasis disko tiesioginis rašymas

Programuotojams ir lengvam diegimui – tiesioginis vietinių katalogų skaitymas ir rašymas, paruošta iškart.

Linux produktinėje aplinkoje klasteris gali tiesiogiai valdyti grynus diskus, apeinant failų sistemą ir mažinant papildomą kaštą.

## Kitas žingsnis

- [Realių duomenų bazės sluoksnis](./db.md): susipažinkite su objektų saugyklos pagrindu pastatytu pasidalintu raktų-reikšmių varikliu, dviejų lygmių kešiu ir PostgreSQL suderinamu įgyvendinimu.
- [Objektų saugyklos paleidimas ir diegimas](../storage/provision.md): konfigūruokite saugojimo pool'us ir prieigos raktus.
- [Skaitymas, rašymas ir klientų prieigos](../storage/usage.md): naudokite AWS CLI ir SDK, kad skaitytumėte ir rašytumėte objektus.
- [Online skaliavimas ir priežiūra](../storage/ops.md): preliminarinė patikra, naujo pool'o prijungimas, svorio nukreipimas ir senų pool'ų ištuštinimas.
- [Konfigūracijos failo nuoroda](../deploy/config.md): peržiūrėkite `obj.nt` ir `s3.nt` pilnas konfigūracijos paraiškų aprašymą.
