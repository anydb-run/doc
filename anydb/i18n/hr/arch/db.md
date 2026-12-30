# Sloj relacijske baze podataka

Iznad sloja objektnog pohrana izgrađena je distribuirana relacijska baza podataka izvorno kompatibilna s PostgreSQLom, koja istodobno nudi laganu izvedbu na jednom čvoru i mogućnost horizontalnog skaliranja.

## Kompatibilnost s PostgreSQLom

- Izvorna kompatibilnost protokola i ekosustava:

  Izravno je kompatibilna s PostgreSQLovim linijskim protokolom, pa se putem `psql` i postojećih upravljača za različite jezike može neometano povezati bez prepravljanja poslovne kôde.

  Podržava potpune transakcije, optimizaciju upita, online promjene strukture tablica i logičku replikaciju; osim kao samostalna primarna baza, može se pretplatiti i na postojeći logički replikacijski tok PostgreSQLa radi sigurnosnog kopiranja, odvajanja opterećenja za samočitanje ili glatke migracije.

- Ugrađeni dodaci spremni za uporabu:

  Navedene uobičajene PostgreSQLove dopune preinacili smo u Rustu i izravno ugradili u mehanizam, pa nije potrebno instalirati vanjske dinamičke biblioteke; dovoljno je izvršiti `CREATE EXTENSION` kako bi se aktivirale:

  - [pgvector](https://github.com/pgvector/pgvector): pohrana vektora i pretraživanje sličnosti, za pamćenje inteligentnih agenata i semantičko pretraživanje.
  - [pg_cron](https://github.com/citusdata/pg_cron): ugrađeni zakazani zadaci u bazi podataka koji standardnom Cron sintaksom periodično izvršavaju SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): nejasno podudaranje teksta i pretraživanje sličnosti na temelju trigrama.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): uobičajene funkcije šifriranja i dešifriranja, uključujući hasiranje, šifriranje i kriptografske sažetke lozinki.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generiranje UUID-ova, globalno jedinstvenih identifikatora, u više standardnih formata.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tip znakova koji zanemaruje velike i male slove, često upotrebljiv za e-adrese i korisnička imena.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): uklanjanje znakova naglaska iz znakova više jezika radi ujednačenog pretraživanja.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): izračunavanje udaljenosti uređivanja i sličnosti izgovora znakova.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): pohrana laganih skupova parova ključ–vrijednost unutar jedne stupce.

  Osim toga, mehanizam izvorno podržava cjelovito pretraživanje teksta na kineskom i drugim jezicima te pruža sloj kompatibilnosti za proširenja izvorno napisana u C-u, pa se vanjski dodaci PostgreSQLa mogu učitati prema potrebi.

## Mehanizam ključ–vrijednost izgrađen na objektnom pohranu

- Distribuirani mehanizam namijenjen objektnom pohranu (vidi [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicionalne baze podataka izravno zapisuju tablice i indekse u niz lokalnih datoteka, zbog čega su ograničene kapacitetom jednog stroja i brojem otvorenih datotečnih deskriptora.

  AnyDB, slijedeći pristup [SlateDB](https://github.com/slatedb/slatedb), izravno izgrađuje distribuirani LSM mehanizam na sloju objektnog pohrana: zapisi se najprije upisuju u dnevnik unaprijed zapisivanja, a nakon ispuštanja podataka na disk nastaju nepromjenjive, uređene datoteke podataka i popisi verzija, pri čemu se sve trajno pohranjuje u objektnom pohranu.

  U usporedbi s tradicionalnim distribuiranim bazama podataka s tri replike (podaci se pohranjuju u tri kopije koje se zasebno i ponovno spajaju), izravnim postavljanjem na objektni pohran prirodno se preuzimaju prednosti koda za ispravljanje erora i transparentne kompresije, čime se zauzeće diska smanjuje za više od polovice, a uklanja se i dodatno trošenje resursa pri zapisivanju i izračunavanju uzrokovano ponovnim spajanjem više replika.

  Spajanje datoteka podataka i prikupljanje otpada u pozadini potrebno je izvršiti samo jednom, a posao se može prebaciti na zaseban proces `anydb-compactd` pokrenut na jeftinim strojevima i obaviti asinkrono, bez oduzimanja CPU-a i propusnog opsega diska internim upitima.

- Objedinjavanje objektnog pohrana i mehanizma baze podataka uklanja troškove udaljenih poziva:

  U uobičajenim rješenjima „baza podataka plus oblak objektnog pohrana" svaki zapis dnevnika na disk ili vraćanje hladnih podataka iz oblaka zahtijeva HTTPS poziv vanjskoj usluzi S3, koji obuhvaća razrješavanje DNS-a, rukovanje šifriranjem, provjeru autentičnosti potpisom i proslijeđivanje preko mrežnog prolaza; jedan poziv obično traje od 10 do 50 milisekundi, dok dugi repovi dosežu 50 do više od 150 milisekundi, a učestalo zapisivanje dodatno stvara znatne troškove poziva API-ja.

  AnyDB objedinjuje objektni pohran i mehanizam baze podataka u jedan sustav, čime se potpuno zaobilaze vanjski lanac mrežnih prolaza S3:

  Na pojedinačnom stroju ili čvoru koji objedinjuje računalstvo i pohranu, mehanizam baze podataka unutar istog procesa izravno poziva sloj objektnog pohrana, bez troškova mrežne serializacije, te izravno koristi lokalno NVMe čitanje i zapisivanje, pri čemu jedan odlazak i povratak traje od 0,1 do 0,5 milisekundi.

  U klasteru s više čvorova, čak i pri čitanju i zapisivanju između različitih strojeva, čvorovi međusobno komuniciraju izravno putem laganih, dugotrajnih binarnih veza QUIC (u internoj mreži se podrazumijeva nešifrirani izravan prijenos uz CRC32C provjeru, dok se preko javne mreže prema potrebi uključuje dvosmjerno TLS šifriranje i provjera autentičnosti), pa odlazak i povratak u lokalnoj mreži obično traju od 0,5 do 2 milisekunde.

  Prema okvirnim procjenama, u usporedbi s arhitekturom koja koristi vanjski oblak objektnog pohrana, AnyDB na dvjema ključnim putanjama — sinkroniziranom zapisivanju transakcijskih dnevnika na disk i vraćanju hladnih podataka pri upitima — obično smanjuje kašnjenje od 10 do 50 puta (s nekoliko desetaka milisekundi na manje od milisekunde ili na 1 do 2 milisekunde), a istodobno potpuno uklanja troškove vanjskog objektnog pohrana naplaćene po pozivu.

  U stvarnom testiranju standardom YCSB na stroju s 8 jezgri, medijana krajnje do krajnje latencije SQL upita točkastog pristupa iznosila je približno 0,13 milisekunde, dok je medijana latencije pri miješanom opterećenju čitanja i zapisivanja iznosila približno 0,86 milisekundi, što ukupno odgovara razini lokalne baze podataka.

## Dvostupanjski hibridni predmemorijalni spremnik i hladno čitanje prema potrebi

- Dvostupanjski hibridni predmemorijalni spremnik koji kombinira memoriju i lokalni disk (vidi [foyer](https://github.com/foyer-rs/foyer)):

  Kako bi se spojile niska cijena i neograničeni kapacitet objektnog pohrana s niskom latencijom lokalne baze podataka, mehanizam je, slijedeći [foyer](https://github.com/foyer-rs/foyer), implementirao dvostupanjski hibridni predmemorijalni spremnik bez zaključavanja po jezgri.

  Prvi stupanj čini predmemorijalni spremnik `S3-FIFO` u memoriji, a drugi stupanj predmemorijalni spremnik na lokalnom NVMe područnom disku; frekvencijski filtar dopušta spremanje na disk samo ponovno pristupanih vrućih blokova podataka, čime se sprječava da povremena skeniranja velikih tablica isprazne vrući predmemorijalni spremnik.

  Usporedni pozivi za vraćanje istog bloka podataka automatski se spajaju i uklanjaju duplikati, čime se sprječava kolaps predmemorijalnog spremnika izazvan neuspjehom pri pristupu vrućim podacima.

- Hladno čitanje fine granularnosti prema potrebi:

  Kada hladni upit ne pronađe podatke u predmemorijalnom spremniku, nije potrebno preuzimati cijelu datoteku podataka.

  Upiti točkastog pristupa precizno preuzimaju raspon od 16 KB podataka (podesivo od 4 KB do 64 KB); pri prvom čitanju kraja hladne datoteke indeks i filtar vraćaju se zajedno u jednom bloku od 64 KB.

  Skeniranja raspona automatski spajaju susjedne blokove u kontinuirana čitanja veličine do 1 MB, ravnotežno zadovoljavajući latenciju pri hladnom pokretanju i redoslijednu propusnost.

## Računalstvo bez stanja i zajamčena trajnost podataka

- Računarski sloj je bez stanja – može se u bilo kojem trenutku skalirati prema gore ili dole, a ispadanje ne nosi nikakvo opterećenje:

  SQL gateway za upravljanje vezama i izvršavanje upita potpuno je bez stanja; lokalno ne pohranjuje nikakve trajne podatke, pa se čvorovi u bilo kojem trenutku mogu dodavati ili ukloniti prema prometu.

  Čvorovi za izračunavanje koji obrađuju čitanje i pisanje šardova na ključ-vrijednost modelu također ne ovise o lokalnom disku za pohranu autoritativnih podataka: memorijski bufer za pisanje i dvostupanjski predmemorijski su samo slojevi ubrzanja koje se u bilo kojem trenutku mogu odbaciti, a čvorovi šardom upravljaju isključivo putem isključive dozvole s razdobljem važenja.

  Bilo koji čvor za izračunavanje, bilo da nenadano izgubi napajanje, bilo da se proces obije ili da se izravno isključi, ne zahtijeva nikakvu ručnu intervenciju ni kopiranje lokalnog diska.

  Nakon isteka dozvole starog čvora (zadano 15 sekundi, podešivo prema potrebi) ili aktivnog prebacivanja prilikom gašenja, drugi čvorovi u skupini automatski preuzimaju šard: prvo se na sloju objektnog skladišta atomarno poveća vrijednost epohe čime se postavi prepreka, neposredno se odbacuju odgođena pisanja koja bi mogla potjecati sa starog čvora – čime se sprječava split-brain –; zatim se iz objektnog skladišta pročita najnoviji popis i ponovno izvrse dnevničke zapisi koji nisu upisani na disk, čime se usluga brzo uspostavi.

- Jamstvo trajnosti (nikakav gubitak potvrđenih transakcija):

  Svaka potvrda transakcije u relacijskoj bazi podataka – bilo da se odnosi na jedan šard ili na više – obvezno ide putem sinhronizirane skupinske potvrde: prethodni dnevnici pisanja više paralelnih transakcija spajaju se u jednu seriju, a klijentu se potvrda uspješnog potvrđenja vraća tek nakon što se trajno pisanje u sloj objektnog skladišta dovrši i potvrdi.

  U višestrukočvornoj skupini dnevnik se upisuje na disk s višestrukom redundancijom strojeva na podlogi; čim klijent primi uspješnu potvrdu `COMMIT`, čak i ako računski čvor u sljedećoj milisekundi izgubi napajanje, potvrđeni podaci nikada se ne gube (nulti gubitak podataka), a nepotvrđene transakcije automatski se povlače nakon oporavka od kvara.

  Podlogni motor ključ-vrijednost također zadržava opcionalni asinhroni način serijskog upisivanja na disk, dostupan na zahtjev za scenarije tipa predmemorijskog skladišta koja mogu podnijeti vrlo kratki prozor gubitka podataka i težiti vrhunskoj propusnosti, dok standardne SQL transakcije zadano strogo jamče sinhronizirano upisivanje na disk.

## Implementacija distribuiranih transakcija

- Bez središnjeg vremenskog izdavanja i s viševerzijskim preglednim stanjima:

  AnyDB ne ovisi o zasebnom središnjem vremenskom poslužitelju, time izbjegavajući središnju točku zaglavljenja te dodatne povratne zahtjeve za doba vremenskih žigova između čvorova.

  Svaki čvor koristi hibridni logički sat (HLC) za generiranje globalno monotono rastućih vremenskih žigova verzija; svi podaci pohranjuju se viševerzijski po ključu i vremenskom žigu, zahtjevi za čitanje izravno očitavaju odgovarajuću verziju preglednog stanja, a čitanja i pisanja međusobno ne blokiraju.

- Lokalni bufer za pisanje i lagane točke spremanja:

  Izmjene tijekom izvršavanja transakcije prvo se čuvaju u lokalnom sloju nadogradnje, tako da podlogno skladište ostaje netaknuto do potvrde.

  Ugnježdani `SAVEPOINT` i djelomično povlačenje poništavaju isključivo ključeve koje je izmijenila ta podtransakcija sama; trošak je proporcionalan obujmu izmjena u podtransakciji, što odgovara složenoj poslovnoj logici i obradi iznimaka.

- Brzi put bez koordinacije za pojedinačni šard:

  Gotovo sve transakcije na jednoj bazi podataka ili jednom šardu ne zahtijevaju pokretanje složene dvofazne potvrde.

  Ako se prilikom potvrde sve izmjene odnose na isti šard, motor izravno unutar šarda nizno provjerava sukobe pisanja i preduvjete; jednim sinhroniziranim skupinskim upisom dnevnika izmjene postaju atomarno važeće – bez dodatnih zapisa o stanju transakcije i bez troška međučvorne koordinacije.

- Dvofazna potvrda za više šardova po potrebi:

  Kada jedna transakcija istovremeno izmijeni više šardova, automatski se prebacuje na dvofaznu potvrdu u kojoj primarni ključ služi kao jedina atomarna točka potvrde:

  Prva faza (priprema): paralelno se u sve uključene šardove upisuju trajne namjerske zaključave (koje bilježe položaj primarnog ključa i vrijeme isteka) te zapisi u čekanju, sa sinhroniziranim upisom na disk; čim bilo koji šard otkrije sukob, odmah se prekida postupak i čiste namjerske zaključave.

  Druga faza (atomarna potvrda primarnog ključa): u šard u kojem se nalazi primarni ključ upisuje se status potvrde i vremenski žig potvrde, sa sinhroniziranim upisom na disk. Čim ovaj korak uspije, cjelovita distribuirana transakcija proglašava se atomarno važećom; čak i ako koordinacijski čvor u tom trenutku krene, kasniji zahtjevi koji očitaju preostale namjerske zaključave automatski će upitati status primarnog ključa i nastaviti potvrdu ili očistiti istekle zaključave.

  Treća faza (aktivacija na pomoćnim šardovima): paralelno se namjerske zaključave na ostalim uključenim šardovima pretvaraju u službene verzije podataka i brišu zapisi zaključava.

- Potpune razine odvojenosti i pesimističke zaključave retkova:

  Izvorno podržava PostgreSQL standard `READ COMMITTED` (zadano, svaki upit očitava najnovije potvrđeno pregledno stanje), `REPEATABLE READ` (izolacija preglednog stanja na razini transakcije) te distribuirani `SERIALIZABLE` (prilikom potvrde provjerava skup očitanih podataka i epoku predikata, sprječavajući asimetriju pisanja).

  Istodobno podržava pesimističke zaključave retkova putem `SELECT ... FOR UPDATE` i `FOR SHARE`; ažuriranja retkova s visokim natjecanjem izravno se redaju za zaključavanje, čime se izbjegava uzaludno ponavljanje optimističkih pokušaja.

## Beskonačne baze podataka i beskonačne tablice

Izvorni PostgreSQL za svaku novu bazu podataka ili tablicu mora stvoriti nove direktorije u datotečnom sustavu, više fizičkih datoteka te kopirati sustavski katalog – zauzimajući nekoliko MB diska, značajnu rezidentnu memoriju i znatan broj ručki datoteka; izgradnja desetak tisuća takvih objekata može srušiti čvor.

U AnyDB-u svaka organizacija, baza podataka i tablica samo su lagani numerički prefiks u ujednočenom uređenom ključevom prostoru; svi podaci retkova, indeksi i sustavski katalogi pohranjeni su ujednočenim kodiranjem ključ-vrijednost.

Kreiranje baza i tablica ne stvara fizičke datoteke, ne dodjeljuje zasebne procese niti fiksne memorijske skupove: nova prazna organizacija ili prazna baza podataka na disku doda otprilike 1 KB metapodataka, a nova prazna tablica samo stotinjak bajtova metapodataka o strukturi tablice.

Metapodaci i blokovi podataka tijekom rada učitavaju se na zahtjev, a kada su neaktivni automatski se otklanjaju. Čak i ako u skupini leži nekoliko milijuna baza i tablica koje su agenti stvorili, a koje dugo miruju, pri odsutnosti zahtjeva memorijski trošak je gotovo nula, uz zahtjev odgovor dolazi odmah, a kod naglog rasta poslovanja isti podlogni mehanizam šaroviranja automatski širi sustav vodoravno.

## Dugoročni planovi

U nadaljem će se na istom temelju proširiti podrška za protokole Valkey, MariaDB i Oracle.

Radi se o više nego o jednostavnom ubacivanju više baza podataka u isti proces – temelji se na odvojenom dizajnu podlogne arhitekture:

- Razdvojenost protokola i skladišnog izvršenja:

  Objektno skladište, distribuirani transakcijski ključ-vrijednost, indeksi, pretraga punog teksta te ujednočeni SQL upitni plan i izvršitelj – sve je odvojeno od konkretnog protokola baze podataka.

  Za uvođenje nove baze podataka protokola dovoljno je implementirati odgovarajući mrežni protokol i gramatički dijalekt, a zatim izravno iskoristiti već provjenu jezgru skladištenja i izvršenja.

- Ujednočena višestambena odvojenost i odvojenost ključevog prostora:

  Mrežno praćenje, organizacijska odvojenost, provjera ovlasti i mjerenje stvarno vremenske upotrebe od samog početka dizajnirani su prema vrsti pojma; različiti protokoli podatke pohranjuju pod zasebnim prefiksima ključevog prostora, međusobno ne ometajući.

  Kada se u budućnosti aktivira više protokola baza podataka, i dalje će se održavati ista skladišna skupina i sustav održavanja, bez potrebe za zasebnim razmještajem i sigurnosnim kopijama za svaku bazu podataka.

## Sljedeći koraci

- [Vremensko izvršavanje i proširene usluge](./runtime.md): saznajte više o bezservernim funkcijama u istom procesu, programiranim zadacima i infrastrukturnom pozadinskom sloju za web stranice.
- [PostgreSQL – postavke i ovlasti](../pg/provision.md): osnivanje organizacija, baza podataka i uloga te aktiviranje ugrađenih proširenja.
- [Povezivanje i svakodnevno korištenje](../pg/usage.md): korištenje `psql`, jezičnih pokretača, vektorske pretrage, programiranih zadataka i preglada računa.
- [Sklupina u produkciji](../deploy/cluster.md): razmještaj tročvora s visokom dostupnošću ili razdvojene skupine skladištenja i izračunavanja.
