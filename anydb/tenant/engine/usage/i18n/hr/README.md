# anydb_usage

CPU vrijeme i promjene spremišta za različite organizacije šešalno se upisuju u TiKV. Zatraški u prvom planu proslijeđuju samo inkremente lokalnom redu. Usluge PostgreSQL i Valkey koriste `UsageReceiver::into_metered` i zabilježavaju isključivo stavke zaračunavanja i napredak potvrde. Dijagnostičke metrike poput uloga za prijavu, mrežnog prometa i broja operacija čitanja i pisanja zadržavaju se u prikazu u memoriji administrativne strane.

## Zbroj CPU po korisniku

Stvarni CPU-nanosekunde potoka akumuliraju se po organizaciji, engineu, primjerku baze podataka, UTC satu i ID-u korisnika baze podataka. Ako više veza, uloga i čvorova koristi isti ID korisnika, spajaju se. Različite organizacije, enginevi ili primjerci baza podataka s istim ID-om ostaju odvojeni. Zatraški bez dodijeljenog ID-a korisnika bilježe se odvojeno. Sustavni zatraški i posvećena administrativna baza podataka ne zaračunavaju se.

`TiKvUsageStore::cpu_usage` čita puno satsko razdoblje jedne baze podataka prema `UsagePeriod`, uključujući početnu točku, a ne uključujući krajnju. Jedan poziv po ključu s paginacijom čita kumulativne nanosekunde za sve korisnike; `None` u povratnoj vrijednosti označava nepridijelenu potrošnju. Ukupno za cijelu bazu podataka izračunava se kao zbroj svih stavki, bez dodatnog spremanja ili zaračunavanja cjelovite baze. Pretvorba jedinica izvodi se samo pri izlazu; dvije izjave po 500 nanosekundi zajedno čine 1 mikrosekundu.

`cpu_usage`, `storage_usage` i `database_usage` su pozadinska sučelja za provjeru i koriste razdoblje koje pozivnik navi. Objava računa koristi `confirmed_usage`, uz istovremenu provjeru trajnog napretka.

## Provjera cijele baze podataka

`TiKvUsageStore::database_usage` čita CPU i kapacitet iz iste TiKV snimke. CPU se čita samo za zadano razdoblje. Kapacitet se čita po vlasniku i satu s paginacijom povijesti promjena te baze podataka, a saldo se obnavlja iz neto promjena prije početka razdoblja. Između stranica zadržava se samo računsko stanje trenutnog vlasnika i već zbrojene korisničke vrijednosti.

Primjerice, ako je prošlog mjeseca upisano 24 bajta, a prvog dana ovog mjeseca nije bilo nikakvih operacija, za cijeli dan ostaje zauzeće od 24 bajta·dana. Pozadinsko čitanje dopunski obračunava to razdoblje bez potrebe za zapisivanjem po satu za neaktivnu bazu podataka. Povijesne promjene služe i za oporavak početnog salda, pa ih prije uvođenja knjižiga prenošenja treba u cijelosti zadržati.

Povratna vrijednost razlikuje `Share` prema ID-u korisnika. CPU pripada izvršitelju, a kapacitet vlasniku. Nepripisane stavke bilježe se odvojeno. Potrošnja na čitanje ne upisuje se u TiKV; što ima više povijesnih promjena, potrebno je više čitanja za ponovni proračun.

## Osvježavanje

- `UsageCollector::flush_in` vraća vrijeme do sljedeće potvrde. Kad je registrirani zapisivač neaktivan, čeka samo sljedeći UTC satni obilazak, bez pokretanja zasebnog tajmera za svaku organizaciju. Sve organizacije istog sakupljača dijele zajednički krajnji rok.
- Stavke i napredak pisanja za PostgreSQL nalaze se u prostoru `<prefix>_pg`, a za Valkey u `<prefix>_valkey`. Promjene u svakom ciljanom prostoru ključeva poredane su po ključu i potvrđuju se u blokovima. Pri ponovnom pokušaju već potvrđene serije, završeni blokovi se preskaču. Rastav ponovnog pokušanja jednak je manjoj vrijednosti između postavljenog razdoblja i 5 sekundi, bez čekanja novog zatraška.
- U mješovitoj instalaciji PostgreSQL i Valkey zasebno zbrašaj potrošnju svih radnih jezgri. Obojica dijele administrativni prikaz, ali odvojeno bilježe napredak potvrde. Administrativni prikaz služi isključivo za promatranje i ne smije se ponovno upisati u knjige.

Kad je red pun, PostgreSQL ponovno pokušava prije sljedećeg mjerenja. Ako je pri ponovnom pokušaju red i dalje pun, nove izjave se odbijaju kako bi se izbjeglo da ugrađeni pozivnik u istom zadatku čeka da sam sebi oslobodi red. Pri promjeni identiteta ili baze podataka Valkey zadržava staro pripisivanje i čeka slobodno mjesto u redu prije isporuke. Vrijeme čekanja ne upisuje se u CPU. Kad trajno spremanje ne uspije i CPU stavke za upis dosegne prag, sakupljač zaustavlja učitavanje novih podataka iz reda i ponovno potvrđuje prema originalnoj seriji. Pri gašenju PostgreSQL preuzima preostale podatke iz reda putem `finish_input`, zatim potvrđuje zadnju seriju. Ponovni pokušaj serije može obrađivati samo zapise koji se i dalje mogu oporaviti; memorijski podaci nepotvrđeni prije neispravnog završetka procesa ne mogu se vratiti.

## Zapisivanje samo promijenjene potrošnje spremišta

Svaki proces samostalno akumulira lokalne promjene kapaciteta. CPU se prema zadanoj postavci šešalno potvrđuje svakih minuta. Kada neto promjena spremišta dosegne 128 MB, potvrda se obavlja na granici minute. Ostale promjene čekaju sljedeći UTC satni obilazak. Baze podataka bez promjena ne generiraju zapise. Redoviti završetak, izričito osvježavanje i tlak kapaciteta omogućuju prijevremenu potvrdu.

## Uklanjanje dupliciranja na više čvorova

Dupliciranje se uklanja samo za ponovni pokušaj iste serije. Dva čvora koja svaka potroše 5 milisekundi ukupno daju 10 milisekundi, čak i ako su vrijednosti identične. Dva čvora koja svaka povećaju za 80 MB ostaju na svojim strojevima i potvrđuju se na sljedećem satnom obilazku; za utvrđivanje prelazi li 128 MB ne upućuje se upit između čvorova.

Dva čvora svaka povećaju za 128 MB, a ukupno treba povećanje za 256 MB. TiKV u istoj transakciji šešalno čita napredak potvrde i izmijenjene retke, spaja ih i zapisuje atomski. Prekoračenje vremena ponovno koristi originalni broj serije. Potvrđeni blokovi preskaču se, a kolizija bloka se ponovno čita. Svaki zapisivač mora imati jedinstveni broj čvora; svaka poslovna promjena proslijeđuje se samo jednom zapisivaču.

- Lokalna procjena prati neto promjene prijavljene sesijom i dodjeljuje ih satu prema vremenu prikupljanja. PostgreSQL privremeno zbrašaj podatke redaka; brisanje indeksa ne daje potpunu veličinu izvorne vrijednosti. Zamjena niza znakova u Valkeyu računa neto razliku prema staroj duljini koju je transakcija pisanja pročitala; serijsko postavljanje istog ključa računa se samo zadnja vrijednost. Kapacitet nepoznatom vlasniku bilježi se odvojeno. Promjene poništene prije prijave sesije ne mogu se obnoviti.
- Kada je svaka promjena dostupna, koristite `StorageBatch::record` s vlasnikom, vremenom potvrde i brojem bajtova prije i poslije promjene. Pozovite `advance` prema minuti potvrđenoj iz izvora, zatim pozovite `flush` sakupljača. Za istu skupinu promjena odaberite jedan izvor.
- `TiKvUsageStore::storage_usage` na temelju početnog kapaciteta i potvrđenog punog satskog razdoblja vraća konačni kapacitet i akumulirane bajt-milisekunde. Upit preskače neaktivna razdoblja i izravno računa prema saldu i intervalu. Nakon povećanja za 100 MB s pražnjenjem pol sata kasnije, ako su obje promjene prijavljene, računa se 50 MB·sat.

## Utvrđivanje potpune prijave

Svaki čvor svakog enginea dijeli redak napretka potvrde. Usluga pri pokretanju poziva `register_writer` i upisuje vremensku oznaku procesa u TiKV. Radna jezgra prima poslovne zatraške tek nakon dovršetka prijave. Brojači serija rastu zasebno po ciljanom prostoru ključeva; ponovna reprodukcija ne ovisi o redoslijedu obrade ostalih engineova. Tijekom postupnog objavljivanja, svaki istovremeno aktivan zapisivač zahtijeva jedinstveni broj čvora.

Svaki puni sat, `flush_metered` prvo obrađuje podatke već u redu; napredak se ažurira tek nakon potvrde svih blokova. Čak i ako čvor nema potrošnje, ažurira se samo ovaj redak. Sakupljač potvrđuje prema isporučenoj inkrementi. CPU isporučena nakon zatvaranja sata svrstava se u još otvoren sat; procjena kapaciteta knjiži se u trenutku prikupljanja. Promjene koje nisu isporučene ili su već poništene ne mogu se obnoviti.

`source_progress` vraća broj čvora i status. Sat je krajnja vrijednost koja nije uključena u potvrđeno razdoblje.

- `Starting` označava da je broj čvora prijavljen i da se provjeravaju vremena potvrde svih čvorova za taj engine. U tom se trenutku ne smije zapisivati potrošnja. Usluška provjere može se ponoviti istim brojem čvora; praznina se ne stvara sama od sebe.
- `Active` označava da je pisanje dopušteno. Nakon prekida veze s čvorom, napredak stoji na zadnjem potvrđenom položaju.
- `Closed` označava dovršeno slanje podataka o zaustavljanju. Dok postoji pisac, nije potrebno čekati zatvorene čvorove. Kada su svi zatvoreni, može se pročitati najviše posljednji potvrđeni cjeloviti sat.
- `Gap` označava izvanredno preuzimanje, neispražnjenje nakon zaustavljanja ili gubitak zapisa o kapacitetu. Prikupljanje može se nastaviti, a ponovno pokretanje neće automatski ukloniti prazninu.
- `Unknown` označava postojanje neregistriranog pisanja. Ako ne postoji nijedan registrirani zapis ili je izvor nepoznat, potvrda se odbija.

`confirmed_usage` u istom snimku TiKV-a čita sve čvorove tog mehanizma te potrošnju pojedinačne baze podataka. Vrijeme potvrde određuje se kao najmanja vrijednost među aktivnim čvorovima i čvorovima s izostavljenim izvješćima. Čvorovi u procesu registracije mogu samo ograničiti to vrijeme, ali ne mogu zasebno dokazati da je potrošnja nula. Praznina na jednom čvoru sprječava sve organizacije u istom mehanizmu da objave podatke za sljedeće razdoblje. Prilikom ispitivanja najprije provjerite broj čvora, vrijeme i izvorne pojedinosti, zadržite napredak slanja te zaustavite obračun pogođenih razdoblja. Popravak praznine i ponovna potvrda još nisu povezani.

Ovaj put prilagođen je binarni format napretka slanja. Tijekom prototipskog zajedničkog testiranja korišten je prazan testni prostor ključeva. Čitanje starog formata dovest će do pogreške; nije moguće izravno izbrisati retke napretka pa ponovno pokrenuti stare serije.

Neposlane podatke iz memorije, ponovljeno prikupljanje istog događaja s više čvorova te ponovno pokretanje nakon promjene broja serije potrebno je uskladiti na nadređenoj razini. Procijenjeni podaci ne uključuju se izravno u obračun.

## Primjer čitanja

`examples/read_cpu.rs` prikazuje kako pouzdana pozadinska usluga čita jedan potvrđeni interval. Primjer čita samo postojeći prostor ključeva i ne stvara resurse. Korisnici na nižoj razini trebaju obavljati upite putem autoriziranog sučelja za čitanje računa, a ne smiju dijeliti vjerodajnice TiKV-a.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Izlaz najprije navodi napredak čvorova čiji se naziv počinje s `source`, a zatim svaki red redom prikazuje broj korisnika baze podataka i nanosekunde CPU-a. Nulti broj korisnika označava da korisnik nije dodijeljen. Broj sata računa se od Unixovog početka, a potvrđeno vrijeme u primjeru treba zamijeniti stvarnim vremenom do kojeg su svi izvori dostavili izvješća.
