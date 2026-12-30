<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknite za probu AnyDB distribuirane baze podataka" />
    </picture>
  </a>
</p>

# AnyDB

U doba umjetne inteligencije glavni korisnici baza podataka prelaze s ljudi na agente.

Jedan razgovor, jedan zadatak, jedna generacija aplikacije – baze podataka nastaju bilo kada i bilo gdje, neprekidno rasteju.

Ovaj novi model beskonačnih baza podataka direktno probija tradicionalnu arhitekturu baza podataka:

- Masovne mikrobe koje sustav ne može podnijeti:

  Tradicionalne baze podataka po instanci dodjeljuju procese, podijeljeni memorijski prostor i bazene veza – prazno pokretanje i dalje zauzima veliku količinu memorije.

  Pred beskonačno stvaranim, dugotrajno uleglim mikrobazama ni hardver ni računi ne idu na oklop.

- Visoka operativna složenost:

  Kako se troškovi razvoja neprestano snižavaju, „jedna rečenica izgradi web stranicu" postaje norma.

  Postavljanje okruženja i konfiguracija ključeva za agente postaju novi operativni trošak.

  Baze podataka, objektna pohrana, domene, certifikati, e-pošta i planirani zadaci – itd. itd.

  Više servisa svaki za sebe, visoki trošak održavanja.

- Ograničena skalabilnost:

  Rješenja poput [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) izgrađena na SQLite-u i objektnoj pohrani, iako laka za start, imaju gornju granicu kapaciteta od samo 10 GB po bazi, a upis je ograničen serijskim radom na jednoj točki.

  Čim slučajno stvorena aplikacija doživi nagli porast prometa i eksponencijalni rast podataka, ubrzo nailazi na arhitektonska ograničenja kapaciteta i propusnosti.

Novo doba zahtijeva novu arhitekturu.

AnyDB je stvoren baš za to, izgrađen od nule u Rustu.

## Arhitektura

AnyDB = objektna pohrana + baza podataka + serverless runtime za funkcije + planirani zadaci + poslužitelj e-pošte + automatsko izdavanje certifikata + DNS rezolviranje + …

### Sloj objektnog pohraništa

Sloj objektnog pohraništa je perzistentna podloga cijelog sustava; koristi dizajn parnih čvorova, može uspostaviti konsenzus bez oslonca na vanjske usluge, pohranjuje podatke na temelju korekcijskog koda i slojevite prozirne kompresije, te podržava vruće online proširenje bez prekida uslugi.

#### Kompatibilnost s protokolom S3

- Standardna sučelja spremna za upotrebu iz kutije:

  Nativno kompatibilan s protokolom S3; podržava potpisanu autentifikaciju, višedijelno učitavanje, verzioniranje, kriptiranje na strani poslužitelja, politike pristupa, CORS konfiguraciju i automatsko čišćenje po životnom ciklusu.

  Postojeći S3 klijenti i alati u različitim jezicima mogu se izravno povezati bez ikakvih izmjena.

- Jedinstvena optimizacija za velike i male objekte:

  Mali objekti automatski se pakiraju i spajaju prije upisa, čime se sprječava da masovni sitni datoteke preopterete indeks; veliki objekti koriste strimsko čitanje i pisanje, bez predmemoriranja cijele datoteke.

  Spremnik i metapodaci objekata ponovno koriste distribuirani sloj ključ–vrijednost, a stvarni podaci blokova idu izravno u sloj objektnog pohraništa.

#### Pohrana s korekcijskim kodom

- Fleksibilno konfigurirano prema veličini klastera:

  Korekcijski kod dijeli podatke na `K` podatak blokova, zatim izračuna `M` paritetskih blokova – ukupno `K+M` fragmenata, raspoređenih na različite čvorove ili diskove.

  Bilo da su oštećeni podaci ili pariteti bloka, dok se istovremeno ošteti najviše `M` komada, bilo koje preostale `K` fragmente dovoljne za potpunu rekonstrukciju izvornih podataka.

  Na primjer `2+1` ukupno 3 fragmente – otkrvari bilo koji 1, preostala 2 dovoljna za oporavak; `4+2` ukupno 6 – istovremeno otkrvari bilo koja 2 i dalje omogućuje potpuni oporavak.

  Jedini čvor zadržava izravno pisanje (`1+0`), bez ikakve dodatne redundancije.

  Što više čvorova u klasteru, paritetni se blokovi šire preko većeg broja podatak blokova, a trošak po jedinici efektivne pohrane niži.

  Mali klaster s 3 čvora može koristiti `2+1`, samo 1,5× prostora, štedi 50 % diskova u odnosu na tri replike; 6 i više diskova omogućuje `4+2`, podnosi istovremeni kvar dva diska pri istom 1,5× prostora; veliki klaster s 10+ diskova može koristiti `8+2` ili `16+4`, samo 1,25× prostora, štedi 58 %+ diskova u odnosu na tri replike.

- Preskakanje sporih diskova i paralelno čitanje:

  Sustav u stvarnom vremenu prati zdravlje svakog diska i automatski preskače spore ili otkazale diskove.

  Prilikom čitanja više diskova paralelno šalje podatke; čim se skupi `K` fragmenata, potpuni podaci se odmah rekonstruiraju, bez usporavanja zbog jednog sporog diska.

- Pozadinsko samopopravljanje i automatsko odstupanje:

  Pozadinski procesi redovito pregledavaju i popravljaju oštećene ili nedostajuće podatke fragmente.

  Kada se detektira opterećenje online čitanja/pisanja, zadaci samopopravljanja automatski usporavaju i odstupaju, ne zauzimajući poslovni promet.

#### Slojevita prozirna kompresija

- Kompresija po toplim i hladnim slojevima:

  Osnovni sloj integrira čiste Rust implementacije `mzstd` (Zstandard) i LZ4.

  Topli podaci koriste ultrbrzu kompresiju za nisko kašnjenje, a topli i hladni podaci visokom omjerm `mzstd` s podrškom dijeljenog rječnika; za uobičajene podatke poput zapisa u bazama, JSON-a, logova i teksta obično se još uštedi 50 % do 75 % prostora.

- Automatsko preskakanje nekompresibilnih podataka:

  Automatski prepoznaje JPEG, PNG, WebP, MP4, GZIP i druge već komprimirane formate te kriptirane podatke visoke entropije – ako se ne može komprimirati, izravno se zapiše na disk bez besmislenog trošenja CPU-a; kada je korist kompresije minimalan, automatski se pohrani izvornik.

- Slojena ušteda:

  Korekcijski kod u kombinaciji s prozirnom kompresijom, u usporedbi s tradicionalnim nekomprimiranim rješenjem s tri replike, trošak diskova za uobičajeni tekst i strukturirane podatke obično se može smanjiti na jednu četvrtinu do jednu osminu izvornog.

#### Online vruće proširenje i uredno povlačenje

- Online nadogradnja novog bazena (npr. `2+1` u `8+2`):

  Postojeći bazen pohrane ima `K+M` fiksno na disku; proširenje ne zahtijeva razbijanje starih diskova i preračun podataka.

  Nakon što se klaster proširi s manje veličine, dovoljno je nova računala s širim, prostorno učinkovitijim omjerom (npr. `8+2`) upisati kao novi bazen – sustav unaprijed provjeri da su svi novi čvorovi online, da se broj diskova poklapa i da nema sukoba adresa, zatim atomske aktiviraju, cijeli proces bez prekida uslugi.

  Svaki čvor u pozadini neprekidno prati promjene topologije klastera; pri dodavanju/uklanjanju čvorova ili promjeni adresa automatski osvježava veze bez ponovnog pokretanja usluge.

- Usmjeravanje prometa po težini za nove podatke:

  Svaki bazen može neovisno prilagoditi težinu upisa. Nakon aktiviranja novog bazena povišava se njegova težina, novi podaci automatski teku u prostorno učinkovitiji novi bazen, a stari podaci ostaju u izvornom bazenu i normalno se čitaju.

- Ograničeno pražnjenje i sigurno povlačenje starih bazena:

  Kada treba povući stari `2+1` bazen ili izvanstavliti stara računala, postaviti težinu starog bazena na 0 i ući u stanje pražnjenja.

  Pozadinski procesi ograničene brzine preseljavaju stare podatke u novi bazen, podržavaju nastavak s točke prekida i provjeru sadržaja; nakon preklopa indeksa brišu se stari podaci. Pri susretu s paralelnim upisima automatski odstupaju – nakon pražnjenja stari bazen se može sigurno povući ili stara računala reciklirati.

#### Protokol konsenzusa i konzistentno usmjeravanje

- QuePaxa svjedoki konsenzus:

  Na temelju samorazvijenog [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) upravlja članstvom u klasteru, pripadnošću fragmenata i prebacivanjem primarnog/rezervnog, bez ovisnosti o neovisnom klasteru metapodataka.

  U normalnim uvjetima jedan mrežni krug dovoljan je za potvrdu predaje; pri mrežnim oscilacijama ili kvaru čvora sustav automatski preklopi i konvergira, izbjegavajući split-brain.

- MementoHash konzistentno usmjeravanje:

  Na temelju [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) ravnomjerno mapira fragmente na čvorove, bez potrebe za održavanjem teškog prstena virtuelnih čvorova.

  Dodavanje ili uklanjanje čvorova preseljava samo malu pogođenu porciju podataka, izbjegavajući da proširenje potakne masovno preseljavanje podataka kroz cijelu mrežu.

#### Lokalni direktorij i izravno pisanje na sirove Linux diskove

Razvoj i lagano postavljanje izravno čitaju i pišu u lokalni direktorij, spremno za upotrebu odmah.

Linux proizvodni klasteri mogu izravno upravljati golim diskovima, zaobilazeći datotečni sustav i smanjujući dodatne troškove.

### Sloj relacijske baze podataka

Iznad sloja objektne pohrane izgrađena je distribuirana relacijska baza podataka izvorno kompatibilna s PostgreSQLom, koja istodobno nudi lakoću rada na pojedinom čvoru i mogućnost horizontalnog skaliranja.

#### Kompatibilnost s PostgreSQLom

- Izvorna kompatibilnost protokola i ekosustava:

  Izravno je kompatibilna s PostgreSQLovim linijskim protokolom; putem `psql` i postojećih upravljača za različite jezike omogućuje neometano povezivanje bez prepravljanja poslovnog koda.

  Podržava potpune transakcije, optimizaciju upita, online promjene strukture tablica i logičku replikaciju; osim kao samostalna glavna baza, može se pretplatiti i na postojeći PostgreSQLov tok logičke replikacije radi sigurnosnog kopiranja, odvajanja opterećenja za samočitavanje ili glatke migracije.

- Ugrađeni dodaci spremni za odmah upotrebu:

  Uobičajene PostgreSQLove dodatke ponovno smo napisali u Rustu i izravno ugradili u mehanizam, pa nije potrebno instalirati vanjske dinamičke biblioteke; za aktivaciju dovoljno je izvršiti `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): pohrana vektora i pretraživanje sličnosti, namijenjeno pamćenju agenata i semantičkom pretraživanju.
  - [pg_cron](https://github.com/citusdata/pg_cron): ugrađeni zakazani zadaci u bazi podataka, koji standardnom Cron sintaksom periodično izvršavaju SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): nejasno uparivanje teksta i pretraživanje sličnosti na temelju trigrama.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): uobičajene funkcije šifriranja i dešifriranja, uključujući heširanje, šifriranje i sažetke lozinki.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generiranje globalno jedinstvenih identifikatora (UUID) u više standardnih formata.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tip niza koji zanemaruje velika i mala slova, često upotrebljiv za e-adrese i korisnička imena.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): uklanjanje znakova naglaska iz znakova različitih jezika radi ujednačenog pretraživanja.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): izračunavanje udaljenosti uređivanja i sličnosti izgovora nizova.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): pohrana laganih skupa parova ključ–vrijednost unutar jedne stupce.

  Osim toga, mehanizam izvorno podržava cjelovito pretraživanje teksta na kineskom i drugim jezicima te pruža sloj kompatibilnosti za izvorna C-ova proširenja, omogućujući po potrebi učitavanje vanjskih PostgreSQLovih dodataka.

#### Mehanizam ključ–vrijednost izgrađen iznad sloja objektne pohrane

- Distribuirani mehanizam za objektne pohrane (vidi [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicionalne baze podataka izravno zapisuju tablice i indekse kao skup lokalnih datoteka, pri čemu su ograničene kapacitetom pojedinog stroja i brojem dostupnih datotečnih ručki.

  AnyDB, slijedeći pristup [SlateDB](https://github.com/slatedb/slatedb), izravno izgrađuje distribuirani LSM mehanizam iznad sloja objektne pohrane: zapisi se najprije upisuju u dnevnik unaprijed pisanja, a nakon ispisivanja podataka na disk nastaju nepromjenjive, uređene datoteke podataka i popisi verzija, pri čemu se sve trajno pohranjuje u sloj objektne pohrane.

  Usporedbi s tradicionalnim distribuiranim bazama podataka s tri kopije (podaci se pohranjuju u tri kopije, koje se zasebno i ponavljajuće spajaju), izravno postavljanje na sloj objektne pohrane prirodno nasljeđuje prednosti koda ispravljanja pogrešaka i transparentne kompresije, smanjuje zauzeće diska za više od polovice te uklanja dodatne troškove pisanja i računalne snage koji nastaju zbog ponavljajućeg spajanja više kopija.

  Spajanje datoteka podataka u pozadini i uklanjanje otpada obavljaju se samo jednom, a taj se posao može delegirati zasebnom procesu `anydb-compactd` koji se razmješta na jeftinim strojevima i obavlja asinkrono, bez oduzimanja CPU-a i propusnog opsega diska za upite u stvarnom vremenu.

- Spajanje objektne pohrane i mehanizma baze podataka uklanja troškove udaljenih poziva:

  U uobičajenim rješenjima „baza podataka plus oblak objektnog pohrana", svaki zapis dnevnika na disk ili vraćanje hladnih podataka zahtijeva HTTPS poziv vanjskoj S3 usluzi, koji obuhvaća razrješavanje domene, rukovanje šifriranjem, provjeru autentičnosti potpisom i proslijeđivanje putem prolaza; jedan poziv obično traje od 10 do 50 milisekundi, dok dugi repovi dosežu 50 do 150 milisekundi ili više, a učestalo pisanje dodatno stvara znatne troškove poziva sučelja.

  AnyDB objedinjuje objektne pohrane i mehanizam baze podataka u jedan sustav, potpuno zaobilazeći vanjski lanac S3 prolaza:

  Na pojedinom stroju ili čvoru s objedinjenim računalnim kapacitetom i pohranom, mehanizam baze podataka unutar istog procesa izravno poziva sloj objektne pohrane, bez ikakvog troška mrežne serijalizacije, koristeći izravno lokalno čitanje i zapisivanje na NVMe; jedno putovanje u oba smjera iznosi redom veličine 0,1 do 0,5 milisekundi.

  U klasteru s više čvorova, čak i pri čitanju i zapisivanju između različitih strojeva, čvorovi komuniciraju izravno putem laganih, dugotrajnih binarnih QUIC veza (u internoj mreži podrazumijeva se nešifrirani izravni prijenos uz CRC32C provjeru, a preko javne mreže po potrebi uključuje se dvosmjerno TLS šifriranje i provjera autentičnosti); u lokalnoj mreži jedno putovanje u oba smjera obično iznosi oko 0,5 do 2 milisekundi.

  Prema okvirnoj procjeni, u usporedbi s arhitekturom koja koristi vanjski oblak objektnog pohrana, AnyDB na dvjema ključnim putanjama — sinkroniziranom zapisivanju transakcijskih dnevnika na disk i vraćanju hladnih podataka pri upitima — obično smanjuje kašnjenje od 10 do 50 puta (s nekoliko desetaka milisekundi na manje od milisekunde ili na 1 do 2 milisekunde), istodobno potpuno uklanjajući troškove vanjskog objektnog pohrana naplaćene po pozivu.

  Na YCSB testu s 8 jezgri medijana krajnje-to-krajnje latencije SQL upita za pojedinu stavku iznosila je približno 0,13 milisekunde, dok je medijana latencije pri miješanom opterećenju čitanja i zapisivanja iznosila približno 0,86 milisekunde, što ukupno odgovara razini lokalne baze podataka.

#### Dvostupanjska hibridna predmemorija i hladno čitanje po potrebi

- Dvostupanjska hibridna predmemorija koja spaja memoriju i lokalni disk (vidi [foyer](https://github.com/foyer-rs/foyer)):

  Kako bi se spojili niska cijena i neograničeni kapacitet objektnog pohrana s niskom latencijom lokalne baze podataka, mehanizam je, slijedeći [foyer](https://github.com/foyer-rs/foyer), implementirao dvostupanjsku hibridnu predmemoriju bez zaključavanja po jezgri.

  Prvi stupanj koristi predmemoriju `S3-FIFO` u memoriji, a drugi stupanj predmemoriju na lokalnom NVMe područnom disku; frekvencijski filtar dopušta spremanje na disk samo ponavljano pristupanih vrućih blokova podataka, sprječavajući da povremeno skeniranje velikih tablica isprazni vruću predmemoriju.

  Istodobni zahtjevi za vraćanje istog bloka podataka automatski se spajaju i uklanjaju duplikati, čime se sprječava kolaps predmemorije izazvan neispunjenjem vrućih stavki.

- Hladno čitanje po potrebi s finom zrnatošću:

  Kada hladni upit ne pronađe podatke u predmemoriji, nije potrebno preuzimati cijelu datoteku podataka.

  Upiti za pojedinu stavku preuzimaju točan raspon podataka prema zadanom bloku od 16 KB (podesivom od 4 KB do 64 KB); pri prvom čitanju kraja hladne datoteke indeks i filtar preuzimaju se odjednom u bloku od 64 KB.

  Opsegovno skeniranje automatski spaja susjedne blokove u kontinuirana čitanja veličine do 1 MB, ravnotežno ublažavajući kašnjenje pri hladnom pokretanju i redoslijedni protok.

#### Jamstvo bezstanjskog računanja i trajnosti

- Računalni sloj je bezstanjski, pa ga se može proširivati i smanjivati u bilo kojem trenutku, bez opterećenja prilikom otkazivanja:

  SQL pristupnik zadužen za uspostavljanje veza i izvršavanje upita potpuno je bezstanjski; lokalno ne pohranjuje nikakve trajne podatke, pa se čvorovi mogu dodavati ili uklanjati u bilo kojem trenutku ovisno o opterećenju.

  Čvorovi računalnog sloja koji obavljaju čitanje i zapisivanje po fragmentima također ne ovise o lokalnom disku radi pohrane autoritativnih podataka: memorijski spremnik za zapisivanje i dvostupanjski predmemorijski sustav samo su slojevi ubrzanja koji se mogu u bilo kojem trenutku odbaciti, dok čvorovi fragmente upravljaju isključivo putem usluge ekskluzivnih prava s najamnim rokom.

  Ako se bilo kojem računalnom čvoru neočekivano isključi napajanje, ako se ubije ili se izravno povuče iz mreže, nije potrebna ručna intervencija niti kopiranje lokalnog diska.

  Nakon što istekne najamni rok starog čvora (zadano 15 sekundi, prema potrebi konfigurabilno) ili nakon što ga se namjerno isključi i preda upravljanje, ostali čvorovi u klasteru automatski preuzimaju fragment: najprije atomski povećavaju brojku ere na razini pohrane objekata i postavljaju zaštitnu barijeru, izravno odbijajući moguće zakasnjele zapise koje je stari čvor ostavio iza sebe kako bi spriječili podjelu mozga; zatim s pohrane objekata čitaju najnoviji popis i ponovno izvršavaju dnevnike koji još nisu bili zapisani na disk, čime se usluga brzo obnavlja.

- Jamstvo trajnosti (nulti gubitak već potvrđenih transakcija):

  Sve potvrde transakcija u relacijskoj bazi podataka — bilo da se odnose na jedan fragment ili više njih — obvezno prolaze putem sinkrone grupne potvrde: predhodno zapisani dnevnici više istodobnih transakcija grupiraju se u pakete i moraju se pričekati dok se trajno ne zapišu na razinu pohrane objekata i ne primi potvrda, prije nego što se klijentu javi da je potvrda uspjela.

  U klasteru s više čvorova dnevnici se pohranjuju redundatno na više strojeva na nižoj razini; čim klijent primi uspješnu potvrdu `COMMIT`, već potvrđeni podaci neće se izgubiti čak ni ako se računalni čvor isključi već sljedeće milisekunde (nulti gubitak podataka), dok se nepotvrđene transakcije nakon oporavka od kvara automatski vraćaju.

  Niši ključno-vrijednosni mehanizam također nudi opcionalni asinkroni način grupnog zapisivanja na disk, koji se prema potrebi može odabrati za predmemorijske scenarije koji mogu podnijeti gubitak podataka tijekom vrlo kratkog vremenskog prozora i teže maksimalnom protoku, dok standardne SQL transakcije zadano strogo jamče sinkrono zapisivanje na disk.

#### Implementacija distribuiranih transakcija

- Bez središnjeg usklađivanja vremena i viševerzijski snimci:

  AnyDB ne ovisi o zasebnom središnjem serveru za usklađivanje vremena, čime se izbjegavaju uska grla u središnjem čvoru i dodatna putovanja naprijed-natrag pri dohvaćanju vremenske oznake između čvorova.

  Svaki čvor koristi hibridni logički sat (HLC) za generiranje globalno rastućih vremenskih oznaka verzija; svi se podaci pohranjuju u više verzija uz ključ i vremensku oznaku, a zahtjevi za čitanje izravno čitaju odgovarajući snimak verzije, tako da čitanje i zapisivanje ne ometaju jedno drugo.

- Lokalni predmemorijski spremnik za zapisivanje i lagane točke spremanja:

  Izmjene tijekom izvršavanja transakcije najprije se predmemoriraju u lokalni sloj prekrivanja i prije potvrde ne utječu na nižu pohranu.

  Ugniježđene `SAVEPOINT` i djelomična vraćanja poništavaju samo ključeve koje je izmijenila ta pottransakcija; trošak je proporcionalan opsegu izmjena pottransakcije, što je prikladno za složenu poslovnu logiku i obradu iznimki.

- Brza putanja bez koordinacije za jedan fragment:

  Velika većina transakcija koje se odnose na jednu bazu podataka ili jedan fragment ne zahtijeva pokretanje složene dvostupanjske potvrde.

  Ako se sve izmjene pri potvrđivanju nalaze u istom fragmentu, mehanizam unutar tog fragmenta redom provjerava sukobe pri zapisivanju i preduvjete, a zatim ih atomski primjenjuje jednim sinkronim grupnim zapisivanjem dnevnika; nema dodatnih zapisa o stanju transakcije ni troškova koordinacije između čvorova.

- Dvostupanjska potvrda po potrebi za više fragmenta:

  Kada transakcija istodobno mijenja više fragmenta, automatski se nadograđuje na dvostupanjsku potvrdu čija je jedina atomska točka potvrde primarni ključ:

  Prvi stupanj (priprema): istodobno se u sve uključene fragmente zapisuju trajne zaključke namjere (s položajem primarnog ključa i vremenom isteka) i čekajući zapisi, koji se sinkrono pohranjuju na disk; ako bilo koji fragment otkrije sukob, postupak se odmah prekida, a zaključci namjere čiste.

  Drugi stupanj (atomsko potvrđivanje primarnog ključa): u fragment koji sadrži primarni ključ zapisuju se potvrđeno stanje i vremenska oznaka potvrde, a zatim se sinkrono pohranjuju na disk. Čim ovaj korak uspije, cijela distribuirana transakcija smatra se atomski potvrđenom; čak i ako se koordinacijski čvor u tom trenutku sruši, zahtjevi koji kasnije pronađu preostale zaključke namjere automatski će provjeriti stanje primarnog ključa, nastaviti s potvrđivanjem ili očistiti istekle zaključke.

  Treći stupanj (primjena u pomoćnim fragmentima): zaključci namjere u ostalim uključenim fragmentima istodobno se pretvaraju u službene verzije podataka, a zapisi zaključaka čiste.

- Potpuna razina izolacije i pesimistični zaključci redaka:

  Izravno podržava standardne PostgreSQL razine `READ COMMITTED` (zadano, svaka naredba čita najnoviji potvrđeni snimak), `REPEATABLE READ` (izolacija na razini transakcije pomoću snimka) te distribuiranu `SERIALIZABLE` (pri potvrđivanju provjerava skup pročitanih podataka i vremenske oznake predikata kako bi spriječila iskrivljenost pri zapisivanju).

  Podržava i pesimistične zaključke redaka `SELECT ... FOR UPDATE` te `FOR SHARE`; pri velikom opterećenju ažuriranja popularnih redaka zahtjevi se redaju i odmah zaključavaju, čime se izbjegava uzaludno ponavljanje optimističnih pokušaja.

#### Beskonačne baze podataka i beskonačne tablice

U izvornom PostgreSQLu svaka nova baza podataka ili tablica zahtijeva stvaranje novog direktorija u datotečnom sustavu, više fizičkih datoteka i kopiranje sistemskih kataloga, što zauzima nekoliko megabajta diska te znatnu količinu stalne memorije i datotečnih deskriptora; stvaranje desetaka tisuća takvih objekata može srušiti čvor.

U sustavu AnyDB svaka organizacija, baza podataka i tablica samo su lagani numerički prefiksi u jedinstvenom uređenom prostoru ključeva; svi podaci redaka, indeksi i sistemski katalozi pohranjuju se pomoću jedinstvenog ključno-vrijednosnog kodiranja.

Stvaranje baza podataka i tablica ne stvara fizičke datoteke niti dodjeljuje zasebne procese ili fiksne memorijske skupove: prazna organizacija ili baza podataka na disku povećava količinu metapodataka za samo oko 1 KB, dok prazna tablica dodaje nekoliko stotina bajtova metapodataka strukture tablice.

Metapodaci i blokovi podataka tijekom rada učitavaju se prema potrebi, a neaktivni se automatski uklanjaju. Čak i ako u klasteru miruju milijuni baza podataka i tablica koje su agenti stvorili, a zatim dugo ostale neaktivne, potrošnja memorije bez zahtjeva gotovo je nula; pri zahtjevu sustav odmah reagira, a pri naglom porastu poslovnog opterećenja isti mehanizam fragmentiranja na nižoj razini automatski se horizontalno proširuje.

#### Dugoročno planiranje

U budućnosti će se na istoj osnovi proširiti podrška za protokole Valkey, MariaDB i Oracle.

To nije jednostavno stavljanje više baza podataka u isti proces, nego rezultat razdvojenog dizajna na nižoj razini:

- Razdvajanje protokola i izvršavanja pohrane:

  Pohrana objekata, ključno-vrijednosni sustav distribuiranih transakcija, indeksi, puno-textno pretraživanje te opći planeri i izvršavači SQL upita potpuno su razdvojeni od specifičnih protokola pojedinačnih baza podataka.

  Za uvođenje novog protokola baze podataka dovoljno je implementirati odgovarajuću mrežnu protokolnu i jezičnu prilagodbu, a zatim izravno ponovno upotrijebiti provjenu jezgru za pohranu i izvršavanje.

- Jedinstvena izolacija višestrukih najemnika i prostora ključeva:

  Mrežno preslušavanje, izolacija organizacija, provjera ovlasti i mjerenje potrošnje u stvarnom vremenu od samog početka apstrahirani su prema vrsti mehanizma; različiti protokoli pohranjuju podatke uz zasebne prefikse prostora ključeva, bez međusobnog ometanja.

  Kada se u budućnosti uvede više protokola baza podataka, i dalje će biti potrebno održavati samo jedan skup klastera za pohranu i jedan sustav upravljanja, bez potrebe za zasebnim postavljanjem i sigurnosnim kopiranjem za svaku bazu podataka.

### Sloj izvršavanja funkcija bez poslužitelja

Kao sustav za izvršavanje funkcija bez poslužitelja integriran je Cloudflareov mehanizam otvorenog koda [workerd](https://github.com/cloudflare/workerd), koji omogućuje izravno izvršavanje JavaScript koda i WebAssembly koda, tako da agenti i programeri mogu poslovnu logiku implementirati neposredno uz podatke.

- Izravna veza s bazom podataka, pohranom objekata i poštanskim sustavom u istom procesu:

  Funkcije se izvršavaju unutar istog sustavnog okruženja AnyDB i putem ugrađenih veza mogu izravno pristupiti bazi podataka vlastite organizacije (samo za čitanje ili za čitanje i zapisivanje), spremištima objekata i mogućnostima slanja e-pošte.

  Poslovni kod više ne mora sastavljati vanjske nizove veza i gomilu ključeva za interfejse trećih strana, a ujedno se izbjegava dodatno kašnjenje uzrokovano prolaskom kroz vanjske mrežne pristupnike.

  Istodobno se nude upravljanje šifriranim ključevima, standardni zahtjevi `fetch` i kontrola izlaznih mrežnih pravila.

- Atomsko objavljivanje i pokretanje događaja putem transakcija:

  Paketi koda objavljuju se i zamjenjuju atomski putem popisa verzija, a pri postavljanju automatski se sinkroniziraju povezane konfiguracije zakazanih zadataka.

  Ugrađeni mehanizam pokretanja događaja na temelju poštanskog sandučića transakcija baze podataka omogućuje da se pri zapisivanju podataka u istoj transakaciji istodobno registrira događaj za pokretanje, čime se jamči stroga usklađenost potvrde podataka i izvršavanja funkcije; neuspješna dostava automatski se ponavlja prema eksponencijalnom povlačenju.

- Izolacija višestrukih najemnika i zaštita resursa:

  Radi u izoliranoj pješčanoj kutiji V8, kontrolira broj istodobnih instanci po jezgri te ograničava memoriju po pojedinačnoj instanci (zadano 64 MB) i vrijeme izvršavanja po pojedinačnom pozivu (zadano 30 sekundi), kako bi se spriječilo da neispravni skripte sruše čvor.

### Sloj zakazanih zadataka

Jedinstveni sloj zakazivanja izgrađen na distribuiranoj ključno-vrijednosnoj osnovi; jedan pokretač istodobno obuhvaća periodične zadatke baze podataka i zakazano buđenje funkcija bez poslužitelja, pa više nije potrebno zasebno postavljati vanjski sustav zakazivanja.

- Kompatibilan s `pg_cron` i zakazivanjem između usluga:

  U bazi podataka izvorno je kompatibilan s `pg_cron` 1.6; standardnim SQL-om mogu se upravljati periodični i jednokratni zakazani zadaci, a dostupna je i povijest izvršavanja.

  Isti pokretač zakazivanja može prema rasporedu izravno pokretati funkcije bez poslužitelja ili tokove događaja, što je prikladno za periodično čišćenje podataka, zakazano sastavljanje izvještaja i periodično buđenje agenata.

- Distribuirana zaštita od ponovljenog izvršavanja i samostalno oporavljanje od kvarova:

  Stanje zakazivanja trajno se pohranjuje u distribuirane fragmente ključno-vrijednosnog skladišta, uz primjenu vremenskih ograda fragmenta i najamnih rokova zadataka (zadano 30 sekundi) za preuzimanje izvršavanja.

  Svaki zadatak kojem je istekao rok u istom trenutku preuzima samo jedan valjani glavni čvor; ako izvršni čvor usred rada padne, nakon isteka najamnog roka drugi ga čvorovi automatski preuzimaju, čime se izbjegavaju propuštena i ponovljena izvršavanja.

- Buđenje pokrenuto događajima i kontrola istodobnosti:

  Ciklus zakazivanja precizno se uspavljuje i budi prema najranijem roku; na novi zadatak ili promjenu fragmenta reagira odmah, čime se izbjegava potrošnja CPU-a na česte prazne upite; istodobno se ograničava najveći broj istodobnih izvršavanja po stroju kako bi se spriječilo da masovno pokretanje sruši nizvodne sustave.

### E-pošta, certifikati i rješavanje domena

Namijenjeno scenariju „pokretanja cjelovite web-stranice jednom rečenicom", po potrebi se mogu uključiti komponente koje upotpunjuju uobičajenu mrežnu i komunikacijsku infrastrukturu pozadine web-stranice, uz dijeljenje istog skladišta i sustava ovlasti za više korisnika:

- Usluga e-pošte: po potrebi se mogu uključiti primanje i slanje e-poruka, uz podršku za povezivanje s funkcijama bez poslužitelja radi obrade e-poruka.
- Automatsko pribavljanje certifikata: centralizirano provjerava, pohranjuje i distribuira TLS certifikate za domene, pojednostavljujući održavanje HTTPS-a za više domena.
- Autoritativno rješavanje domena: ugrađena usluga autoritativnog rješavanja domena putem UDP-a i TCP-a, koja se u kombinaciji s bazom podataka i skladištem objekata omogućuje cjelovito hostiranje web-stranice na jednom mjestu.

### Sloj upravljanja višestrukim korisnicima

Jedinstveni mehanizam višestrukih korisnika provlači se kroz sve protokole, omogućujući velikom broju organizacija da sigurno dijele isti klaster.

- Lagana izolacija:

  Prostor podataka i ovlasti izolirani su prema organizaciji i bazi podataka, a neaktivne organizacije gotovo da ne zauzimaju stalne niti ni memoriju.

- Vremenska ograničenja i kvote:

  Podržavaju se vremenska ograničenja na četiri razine — organizacija, baze podataka, uloge i sesije — te se njima objedinjeno ograničavaju kvote resursa za PostgreSQL i S3.

- Mjerenje u stvarnom vremenu:

  Potrošnja računalnih, čitalačkih i pisačkih resursa te pohrane kontinuirano se bilježi po organizaciji, što olakšava izravno povezivanje s naplatom i raspodjelom troškova.

### Kako su slojevi integrirani

Razvrstavanje na slojeve ne znači da višestruki mikroservis međusobno proslijeđuje podatke. AnyDB objedinjuje sve mogućnosti u cjelinu pomoću dvaju mehanizama.

- Izravne veze unutar istog procesa i transparentno prebacivanje između čvorova:

  Pri postavljanju na jednom stroju svi se slojevi izravno pozivaju unutar istog procesa, bez troškova mrežne serializacije.

  Nakon podjele na više strojeva isto se sučelje automatski prebacuje na mrežne pozive QUIC između čvorova (u internoj mreži zadano bez šifriranja + CRC32C provjera radi smanjenja troškova, a preko javne mreže uključeno je dvosmjerno TLS šifriranje i provjera autentičnosti), dok se logika višeg sloja ne mijenja.

- Rezanje po potrebi i orkestracija uloga putem direktorija:

  Poslužitelj podržava rezanje modula po potrebi tijekom kompilacije; tijekom rada dovoljno je u direktorij konfiguracije staviti odgovarajuću datoteku `.nt` kako bi se odredila uloga tog stroja.

  Ista se slika može pokrenuti kao svestrani jednočvorni primjerak ili podijeliti na čvorove za čisto pohranjivanje, svjedoke konsenzusa, pozadinske čvorove za spajanje ili besustavne protokolne pristupne točke.

## Prednosti arhitekture

### Mikro-baze visoke gustoće i iznimno mali troškovi neaktivnosti

- Iznimno niska temeljna potrošnja po jezgri:

  Osnova se temelji na vlastitom vremenu izvršavanja s jednom nitlju po jezgri [hio](https://atomgit.com/anydb/hio); stalna memorija po jezgri manja je od 64 KB, a zakazivanje unutar jezgre ne koristi brave.

  U usporedbi na 103 referentna scenarija na 11 stvarnih uređaja različitih platformi, u odnosu na vodeća asinkrona vremena izvršavanja za Rust ostvareno je prosječno povećanje brzine od ×1,4.

- Ogroman broj neaktivnih veza gotovo da ne zauzima memoriju:

  Na Linuxu je testirano da 20.000 neaktivnih TCP veza zauzima samo 311,2 KiB memorijskog hrpa, što iznosi 15 bajtova po vezi (vidi [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Dugotrajno neaktivne sesije automatski se isušuju i uspavljuju, a oslobođena fizička memorija vraća se operacijskom sustavu.

- Neaktivne mikro-baze nemaju stalne procese:

  Organizacije i baze podataka lagano su izolirane unutar jedinstvenog prostora ključeva; za neaktivne baze ne dodjeljuju se zasebni procesi ni fiksni memorijski bazeni, pa jedan stroj može podržati velik broj uspavanih baza.

### Znatno smanjenje troškova pohrane

- Erasure kod uz transparentnu kompresiju:

  Erasure kod već štedi više od 50 % do 58 % prostora na disku u odnosu na tradicionalne tri kopije, a uz dodatnu višeslojnu transparentnu kompresiju `mzstd` i LZ4 stvarni prostor na disku koji zauzimaju strukturirani i tekstualni podaci može se smanjiti na jednu četvrtinu do jednu osminu prostora potrebnog za tradicionalne tri nekompresirane kopije.

- Nema računa za vanjsko skladište objekata:

  Podaci se pohranjuju izravno na vlastite diske, čime se izbjegavaju naknade za zahtjeve i izlazni promet vanjskog oblaka za skladištenje objekata.

### Nadvladavanje ograničenja pojedinačne baze i glatko horizontalno proširivanje

- Vrlo lagani početak, bez preseljavanja baze pri naglom rastu:

  Za razliku od rješenja s jednom bazom ograničenom na 10 GB i jednim mjestom za upis, AnyDB u osnovi koristi distribuirano fragmentirano skladište.

  Mikro-baze koje se lako stvaraju automatski se proširuju preko fragmenta i čvorova pri naglom porastu prometa, bez potrebe za zaustavljanjem radi podjele ili preseljavanja između pokretača.

- Odvajanje pozadinskog spajanja od upita u stvarnom vremenu:

  Spajanje i recikliranje podataka koji opterećuju disk mogu se premjestiti na zasebne, jeftine strojeve, čime se održava stabilna latencija upita pri velikoj istodobnosti.

### Jedna osnova obuhvaća cijelu tehnologiju i smanjuje troškove održavanja

- Završetak spajanja višestrukih vanjskih usluga:

  Jedna slika objedinjuje bazu podataka (uključujući vektore i puno-textualnu pretragu), S3 skladište objekata te po potrebi uključive usluge rješavanja domena, automatskog pribavljanja certifikata, e-pošte, zakazanih zadataka i vremena izvršavanja funkcija bez poslužitelja.

  Više nije potrebno iznova konfigurirati ključeve između desetak vanjskih oblak usluga; za svaku organizaciju mogu se objedinjeno postavljati ovlasti, kvote i povratna sredstva jednim klikom.

- Izvorna zaštita i mjerenje po potrošnji:

  Kontrola vremenskih ograničenja na četiri razine, kvote resursa i mjerenje potrošnje u stvarnom vremenu obuhvaćaju sve protokole, čime se mogu zaustaviti zadaci koji izmiču kontroli, a istodobno olakšava naplata prema stvarnoj potrošnji.

## Uvod za razvoj na jednom stroju

Službena slika objavljena je na [Docker Hubu](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), dostupna je za Linux AMD64 i ARM64 te je izgrađena na temelju neprivilegirane slike `distroless`.

Slika uključuje poslužitelj `anydbd`, klijent `anydb` i zadanu konfiguraciju za jedan čvor; pokretanjem se odmah uključuju skladište objekata, PostgreSQL, pristupna točka S3 te sučelja za upravljanje i praćenje.

### Pokretanje jednom naredbom

Preuzmite sliku i pokrenite jednočvorni primjerak s trajnim volumenom, zamijenivši lozinku svojom:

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

Zadano se izlažu sljedeći lokalni portovi:

- `127.0.0.1:5432`: ulazna točka za protokol PostgreSQL; zadani korisnik i naziv baze podataka oba su `anydb`.
- `127.0.0.1:9000`: ulazna točka za S3 skladište objekata; zadano je uključena provjera potpisa SigV4.
- `127.0.0.1:9187`: ulazna točka za upravljanje održavanjem, koja pruža provjeru aktivnosti `/livez`, provjeru spremnosti `/healthz` i metričke pokazatelje `/metrics`.

Ako želite podatke izravno povezati s direktorijem hosta, preporučuje se navesti `--user` koji odgovara trenutačnom korisniku kako bi se izbjegao nedostatak ovlasti za pisanje u neprivilegiranom kontejneru (zadani UID `65532`):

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

### Provjera zdravstvenog stanja čvora

Potvrdite da su čvorovi spremni i pregledajte izlaz metrika:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Možete također izravno pokrenuti ugrađene dijagnostičke naredbe u slici za detekciju steka protokola PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Povezivanje s bazom podataka i provjera trajnosti

Slika dolazi s ugrađenim klijentom `anydb`, pa čak i ako na gostitelju nije instaliran `psql`, možete izravno stvarati tablice i izvršavati upite:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ako na lokalnom stroju postoji `psql` ili PostgreSQL upravljački program za bilo koji jezik, povežite se izravno standardnim načinom:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Ponovno pokrenite kontejner i potvrdite jesu li podaci trajno pohranjeni u objektne segmente na nižoj razini:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Upravljanje više organizacija i S3 pristupnik

Stvorite organizaciju pomoću ugrađenog klijenta i pregledajte popis organizacija:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Provjerite port S3 pristupnika na istom čvoru. Anonimni pristup korijenskoj putanji prema S3 specifikaciji vraća `403 AccessDenied`, što znači da je lanac provjere ovlaštenja aktivan:

```sh
curl -i http://127.0.0.1:9000/
```

Nakon izdavanja pristupnih ključeva za organizaciju, krajnju točku bilo kojeg SDK-a ili alata za naredbenu liniju kompatibilnog s S3 možete usmjeriti na `http://127.0.0.1:9000` i čitati/pisati objekte unutar iste instance.

### Organiziranje lokalnog razvojnog okruženja pomoću Composea

Za dugotrajni lokalni razvoj preporučuje se upotreba `compose.yaml` za upravljanje lozinkama, podatkovnim volumenima i provjerama zdravstvenog stanja:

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

Pokrenite i pričekajte prolaz provjere zdravstvenog stanja:

```sh
docker compose up -d --wait
docker compose ps
```

Ako vam je potrebna orkestracija jednim dodirom s web-sučeljem bez lozinke (pgAdmin 4, DbGate itd.) ili izvornim PostgreSQL okruženjem za usporedbu, izravno upotrijebite zasebno [spremište za implementaciju kontejnera](https://github.com/anydb-run/docker) (zrcalo u Kini: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Vodič za implementaciju klastera

Prelazak s jednog stroja na klaster ne zahtijeva zamjenu slike niti uvođenje vanjskih komponenti za koordinaciju.

Dovoljno je za svaki host pripremiti direktorij konfiguracije [NestedText](https://nestedtext.org/) i montirati ga na `/etc/anydb` kako biste pokrenuli visokodostupan klaster s tri čvora ili ga dodatno podijelili na arhitekturu s odvojenom pohranom i računalom.

### Planiranje portova i mreže

Osim vanjskih portova (`5432`, `9000`, `9187`), QUIC komunikacija između čvorova zauzima tri uzastopna UDP porta počevši od `peer_listen` (zadano od `9200` do `9202`).

Prije implementacije omogućite prolazak ove skupine UDP portova kroz vatrozid unutarnje mreže klastera.

### Scenarij 1: Simetrični visokodostupan klaster s tri čvora

Pretpostavimo da su tri hosta u unutarnjoj mreži `10.0.0.1` (čvor 1), `10.0.0.2` (čvor 2) i `10.0.0.3` (čvor 3). Zajedno tvore klaster s tri replike za svjedočanski konsenzus i objektne skupove s `2+1` erazijskim kodom, što podnosi pad jednog čvora bez gubitka podataka ili prekida usluge.

Na čvoru 1 stvorite direktorij konfiguracije `./conf` i upišite sljedeće četiri datoteke:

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

Na čvorovima 2 i 3 upotrijebite isti direktorij, ali u datoteci `node.nt` promijenite `node_id` i `peer_listen` na `2` / `10.0.0.2:9200` odnosno `3` / `10.0.0.3:9200`.

Sva tri hosta zasebno montiraju lokalne direktorije za konfiguraciju i podatke te pokreću kontejnere u mrežnom načinu rada hosta:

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

Nakon pokretanja sva tri čvora, provjerite njihovu spremnost i članove svjedočanskog konsenzusa:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Podaci upisani na port `5432` ili `9000` bilo kojeg čvora automatski se trajno pohranjuju između čvorova putem usmjeravanja po dijelovima i sloja objekata; poslovni dio može se na prednjoj strani povezati s uobičajenim balanserom opterećenja četvrtog sloja kako bi pružio jedinstven vanjski ulaz.

### Scenarij 2: Podjela klastera na odvojenu pohranu i računalom prema ulogama

Kada poslovni protok nastavi rasti, pohranu s održavanjem stanja i računalne ulaze bez održavanja stanja možete implementirati odvojeno, neovisno skalirajući svaki sloj.

- Neovisni protokolarni pristupnik bez održavanja stanja (primjerice čvor 4 `10.0.0.4`):

  U datoteci `node.nt` deaktivirajte lokalnu pohranu i konsenzus, zadržite samo popis ruta prema pozadinskom klasteru te u direktorij konfiguracije stavite samo `pg.nt` ili `s3.nt`.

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

- Neovisni čvor za asinkrono kompaktiranje:

  Na stroju s nižim troškovima konfigurirajte `compact.nt` i pokrenite `anydbd --roles compact` ili zasebni pozadinski proces `anydb-compactd`.

  Premjestite spajanje LSM-a i prikupljanje smeća izvan čvorova za upite u stvarnom vremenu.

- Dvosmjerna TLS zaštita između podrazmjeništa:

  Kada čvorovi komuniciraju preko javne mreže, u odjeljku `tls` datoteke `node.nt` morate konfigurirati potpune `peer_ca_cert`, `peer_cert` i `peer_key` kako biste omogućili dvosmjernu autentičaciju i šifriranje QUIC-a između čvorova.

- Izravno pisanje na sirov NVMe uređaj na Linuxu:

  Na produkcijskim čvorovima za pohranu u odjeljku `nvme_li` datoteke `obj.nt` možete navesti putanju do sirovog blok-uređaja.

  Pri prvoj inicijalizaciji praznog sirovog diska morate izričito odobriti identitet uređaja putem `--roles obj --init-raw-cluster <32-bitni heksadecimalni identifikator klastera> --init-raw-device <glavni uređaj:sporedni uređaj:broj bajtova>` kako biste spriječili slučajno pisanje na sistemski disk.

### Brzi pregled stavki konfiguracije

Objašnjenje često korištenih polja u datoteci `node.nt`:

- `node_id`: Jedinstveni broj čvora unutar klastera.
- `worker_core_cnt`: Broj radnih jezgri. Sustav će za svaku radnu jezgru vezati zaseban ciklus događaja te dodatno rezervirati jezgre za infrastrukturu radi obrade pozadinskog prikupljanja i tokova promjena.
- `pin_cpu_li`: Opcionalni popis vezanih CPU jezgri (npr. `1,2,3,4`), koji se koristi za izolaciju jezgri u produkcijskom okruženju.
- `keyspace_prefix`: Logički prefiks prostora ključeva koji dijele svi mehanizmi.
- `data_dir`: Putanja na disku za lokalne objekte i metapodatke direktorija.
- `admin_listen`: Adresa za nadzor provjere zdravstvenog stanja, metrike i upravljačkih sučelja.
- `peer_listen`: Adresa za nadzor unutarnjeg QUIC kanala između čvorova.
- `consensus`: Identifikator klastera `cluster_id`, članovi konsenzusa `consensus_peer_li`, adrese sjemenki `seed_li`, popis svjedoka `witness_li` i početni broj dijelova `shard_count`.
- `tls`: Sigurnosne postavke prijenosa između klijenata i čvorova, uključujući `mode` (`disabled`, `allow`, `require`), `cert`, `key` te `peer_ca_cert`, `peer_cert` i `peer_key` za dvosmjernu autentičaciju između čvorova.
- Opcionalne datoteke uloga: u istom direktoriju po potrebi možete dodavati ili uklanjati `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` i `mail.nt`.

## Izgradnja iz izvornog koda

Ako želite prilagoditi veličinu binarne datoteke prema ulogama ili sudjelovati u razvoju jezgre, inicijalizirajte i kompajlirajte u korijenskom direktoriju glavnog spremišta:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Primjeri zasebnih izgradnji prema kombinacijama uloga:

```sh
# Izgradnja samo temelja pohrane (objekti, ključ-vrijednost, konsenzus i kompaktiranje)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Izgradnja samo pristupnika PostgreSQL i S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Provjera radnog prostora monorepa, pokretanje testova po modulima i upute za offline izgradnju, vidi [Izgradnja i testiranje monorepa](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Povezani repozitoriji i dodatno čitanje

- [Zvanične slike na Docker Hubu](https://hub.docker.com/r/anydb/anydb): preizgrađene slike za arhitekture Linux AMD64 i ARM64.
- [Orkestracija kontejnera i okruženje za razvoj s jednim klikom](https://github.com/anydb-run/docker): orkestracija razvoja na jedinstvenom stroju i s dvije baze podataka, referentno okruženje s izvornim PostgreSQL te web konzola.
- [Skup za testiranje kompatibilnosti](https://atomgit.com/anydb/compat): end-to-end provjera kompatibilnosti s realnim drajverima i open-source aplikacijama.
- [Radni prostor za ocjenu performansi](https://atomgit.com/anydb/bench): benchmark za mješovita opterećenja s YCSB, TPC-H i pohranom objekata.
