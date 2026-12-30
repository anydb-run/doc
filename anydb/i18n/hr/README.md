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

  Suočeni s neograničenim mikro-bazama podataka koje se mogu u svakom trenutku stvoriti, a zatim dugo mirovati, hardver brzo doseže svoje granice i postaje nedovoljan.

- Visoka operativna složenost:

  Kako se troškovi razvoja neprestano snižavaju, „jedna rečenica izgradi web stranicu" postaje norma.

  Postavljanje okruženja i konfiguracija ključeva za agente postaju novi operativni trošak.

  Baze podataka, objektna pohrana, domene, certifikati, e-pošta i planirani zadaci – itd. itd.

  Više servisa svaki za sebe, visoki trošak održavanja.

- Ograničena skalabilnost:

  Rješenja poput [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) izgrađena na SQLite-u i objektnoj pohrani, iako laka za start, imaju gornju granicu kapaciteta od samo 10 GB po bazi, a upis je ograničen serijskim radom na jednoj točki.

  Čim slučajno stvorena aplikacija doživi nagli porast prometa i eksponencijalni rast podataka, ubrzo nailazi na arhitektonska ograničenja kapaciteta i propusnosti.

Novo doba zahtijeva novu arhitekturu.

AnyDB stvoren je upravo za to: izgrađen od nule u jeziku Rust, predstavlja sveobuhvatnu temeljnu platformu za neograničene baze podataka u eri umjetne inteligencije.

AnyDB = objektna pohrana + baza podataka + serverless runtime za funkcije + planirani zadaci + poslužitelj e-pošte + automatsko izdavanje certifikata + DNS rezolviranje + …

## Prednosti arhitekture

### Podrška za neograničene baze podataka i neograničene tablice

Kod tradicionalnih baza podataka svaka nova baza ili tablica zahtijeva stvaranje novog direktorija i više fizičkih datoteka u datotečnom sustavu te kopiranje sistemskih direktorija, pri čemu se zauzima nekoliko MB diska, kao i znatna količina memorije i datotečnih deskriptora; nakon stvaranja desetaka tisuća takvih objekata čvor se može potpuno srušiti.

U AnyDB-u svaka organizacija, baza podataka i tablica predstavljaju samo lagani numerički prefiks u jedinstvenom prostoru ključeva; ne stvaraju se fizičke datoteke niti se dodjeljuju zasebni procesi ili fiksni memorijski bazeni.

Izrada prazne organizacije ili prazne baze podataka na disku povećava metapodatke za samo oko 1 KB; izrada prazne tablice povećava ih za svega nekoliko stotina bajtova.

Podaci i metapodaci učitavaju se prema potrebi, a neaktivni se automatski ispuštaju: čak i ako u klasteru miruju milijuni baza podataka i tablica koje su stvorili agenti, a koje dugo leže neaktivne, potrošnja memorije bez zahtjeva gotovo je nula, dok se pri zahtjevu odgovara istog trenutka.

### Jedna osnova obuhvaća cijelu tehnologiju i smanjuje troškove održavanja

Jedna slika objedinjuje sve sposobnosti potrebne za pozadinski dio web-stranice, a pojedinačne komponente mogu se uključiti prema potrebi:

- Distribuirana relacijska baza podataka (kompatibilna s PostgreSQLom, s ugrađenom podrškom za vektore i punotekstno pretraživanje)
- Valkey čitanje i zapisivanje ključeva i vrijednosti, Lua skripte te samočitljive replike (omogućenje prema potrebi)
- Objektne pohrane kompatibilne sa S3-om
- Vrijednosno okruženje za funkcije bez poslužitelja
- Distribuirani zakazani zadaci
- Pošanski poslužitelj
- Automatsko pribavljanje certifikata
- Autoritativno rješavanje domenskih imena

Više nije potrebno iznova konfigurirati ključeve između desetak vanjskih oblak usluga; za svaku organizaciju mogu se objedinjeno postavljati ovlasti, kvote i povratna sredstva jednim klikom.

Objedinjavanjem vrijednosnog okruženja za funkcije bez poslužitelja, mehanizma baze podataka i objektne pohrane u isti proces mogu se izravno ukloniti troškovi komunikacije između usluga, čime se postiže značajno poboljšanje performansi:

- Uklanjaju se troškovi višestrukih mrežnih skokova i prolaska kroz mrežne prolaze:

  U tradicionalnoj oblak-arhitekturi funkcija koja pristupa bazi podataka mora proći kroz mrežu, TLS rukovanje i proxy skupa veza (unutar istog podatkovnog centra obično 1 do 5 milisekundi, a između regija ili preko HTTP mrežnog prolaza često 10 do 30 milisekundi); čitanje ili zapis u objektne pohrane u oblaku dodatno zahtijeva HTTPS, ovjeru potpisom i proslijeđivanje preko mrežnog prolaza (10 do 50 milisekundi po pozivu, a u dugom repu često 50 do 150 milisekundi).

  Ako jedan poslovni zahtjev obuhvaća samo nekoliko upita bazi podataka te jedno ili dva čitanja ili zapisa datoteka, samo mrežna putovanja između usluga mogu potrošiti od nekoliko desetaka do više od stotinu milisekundi.

- Izravna veza unutar procesa znatno ubrzava komunikaciju od početka do kraja:

  AnyDB objedinjuje ugrađeno vrijednosno okruženje za funkcije `workerd`, mehanizam baze podataka i objektne pohrane u isti proces te im dijeli isti `hio` ciklus događaja; funkcije koje pristupaju bazi podataka, objektnoj pohrani i okidačima događaja na istom čvoru koriste izravne kanale unutar procesa, bez HTTP-a, bez dodatnog TLS rukovanja i bez proslijeđivanja preko vanjskog mrežnog prolaza.

  Jedan upit bazi podataka ili čitanje/zapis u objektne pohrane unutar istog čvora smanjuje se na razinu od 0,1 do 0,5 milisekundi (čak i međusobna komunikacija između čvorova u klasteru putem unutarnje mreže i izravne QUIC veze traje samo 0,5 do 2 milisekunde).

  U usporedbi s tradicionalnom arhitekturom sastavljenom od više usluga, kašnjenje jedne komunikacije s pohranom ili bazom podataka može se smanjiti od 10 do 50 puta; kod tipičnih sučelja i zadataka agenata koji u jednom zahtjevu uzastopno upituju bazu podataka, čitaju ili zapisuju datoteke te pokreću povratne pozive, brzina odgovora od početka do kraja obično se povećava od 5 do 20 puta, dok se dugi rep kašnjenja pri velikoj istodobnosti također značajno sužava.

### Znatno smanjenje troškova pohrane

- Objektne pohrane: erasure kodiranje uz transparentnu višerazinsku kompresiju

  Nasuprot tradicionalnim trostrukim kopijama koje zauzimaju 3 puta više prostora na disku, erasure kodiranje zahtijeva samo 1,5 puta više prostora (za male klustere `2+1` i `4+2`), pa čak i 1,25 puta više (za velike klustere `8+2` i `16+4`); već se samim pristupom zasnovanim na redundanciji štedi 50 % do 58 % ili više prostora.

  Dodatnom primjenom transparentne višerazinske kompresije `mzstd` i LZ4, implementirane u čistom Rustu, za logove, JSON i tekstualne objekte obično se može uštedjeti još 50 % do 75 % (već komprimirani audio- i videozapisi te slike automatski se izostavljaju kako se ne bi uzalud trošila računalna snaga).

- Relacijske baze podataka: značajno niži troškovi u usporedbi s tradicionalnim trostrukim kopijama PostgreSQL-a

  Visokodostupni PostgreSQL tradicionalno se implementira s jednim primarnim i dva sekundarna čvora, odnosno s tri kopije, pri čemu se podaci tablica, indeksi i logovi moraju pohraniti u svim trima kopijama.

  Osim toga, PostgreSQL zadnje pokreće kompresiju pojedinačnih vrijednosti (TOAST, uz `pglz` ili `lz4`) samo za velika polja veća od 2 KB; u uobičajenim poslovnim tablicama brojne male retke, kratke tekstualne vrijednosti i stranice indeksa uglavnom se uopće ne komprimiraju.

  AnyDB višerazinski komprimira tablice i indekse kao cjeline, koristeći LZ4 za topli sloj te `mzstd` s višim omjerom kompresije za tople i hladne slojeve, uz mogućnost dijeljenja rječnika; zatim se podaci pohranjuju uz erasure kodiranje (1,5 ili 1,25 puta više prostora), a pozadinski sustav mora izvršiti samo jednu operaciju spajanja.

  Kombinacijom kompresije i erasure kodiranja: čak i kada poslovni podaci uglavnom sadrže velike tekstualne vrijednosti (za koje je PostgreSQL već pokrenuo TOAST kompresiju), ukupan prostor na disku obično iznosi tek jednu trećinu do jednu petinu prostora potrebnog za tradicionalne trostruke kopije; ako prevladavaju uobičajeni mali retci i brojni indeksi, potreban prostor može se smanjiti čak na jednu petinu do jednu desetinu.

### Nadvladavanje ograničenja pojedinačne baze i glatko horizontalno proširivanje

- Vrlo lagani početak, bez preseljavanja baze pri naglom rastu:

  AnyDB u svojoj osnovi prirodno je zasnovan na distribuiranoj pohrani podijeljenoj na fragmente.

  Mikro-baze koje se lako stvaraju automatski se proširuju preko fragmenta i čvorova pri naglom porastu prometa, bez potrebe za zaustavljanjem radi podjele ili preseljavanja između pokretača.

- Besstanično računski sloj:

  Svi trajni podaci pohranjuju se u sloju objektne pohrane, dok računalni čvorovi lokalno zadržavaju samo privremene predmemorije koje se mogu u svakom trenutku odbaciti.

  Računalni čvorovi mogu se dodavati ili uklanjati prema opterećenju; čak i ako se slučajno sruše, nije potrebno spašavati lokalne diskove — nakon isteka najma (zadano 15 sekundi, prema potrebi konfigurabilnog) drugi čvorovi automatski preuzimaju posao, a potvrđene transakcije ne gube se.

- Podrška za vruće proširivanje:

  Čvorovi pohrane i bazeni pohrane tijekom cijelog procesa podržavaju proširivanje bez prekida rada, bez potrebe za zaustavljanjem sustava, premještanjem baza podataka ili ponovnom izradom postojećih podataka.

  Primjerice, u početnoj fazi može se s 3 stroja stvoriti bazen pohrane `2+1`; kako podaci rastu i dodaju se novi strojevi, može se izravno montirati novi bazen prema prostorno učinkovitijem omjeru `8+2`, a povećavanjem težine novog bazena novi se podaci automatski usmjeravaju u njega.

  Kada je potrebno povući stare strojeve, težina starog bazena smanjuje se na 0, nakon čega pozadinski sustav automatski usporava prijenos, premješta stare podatke u novi bazen i oslobađa resurse za trenutačne zahtjeve za čitanje i zapis; nakon što se podaci potpuno premjeste, stari bazen može se sigurno povući iz uporabe.

- Odvajanje pozadinskog spajanja od upita u stvarnom vremenu:

  Spajanje podataka i uklanjanje otpada, koji zahtijevaju puno diska, mogu se izdvojiti u zasebne jeftine strojeve i obavljati asinkrono, bez oduzimanja računalne snage i propusnosti diska internim upitima, čime se održava stabilno kašnjenje pri velikoj istodobnosti.

### Vlastiti temeljni izvršni sustav i uspavljivanje veza

- Vlastiti asinkroni izvršni sustav i mrežne biblioteke:

  Temelj sustava čini vlastita biblioteka [hio](https://atomgit.com/anydb/hio), koja u cijelosti obuhvaća asinkrono raspoređivanje, ulazno-izlazne operacije s datotekama te mrežne hrpe TCP, UDP, TLS, HTTP i QUIC; na Linuxu se zadaje `io_uring` i automatski osigurava kompatibilnost s `epoll`.

  Koristi se arhitektura s jednim vlaknom po jezgri, pri čemu su radna vlakna jedno-na-jedno povezana s CPU jezgrama, a svaka jezgra ima vlastiti ciklus događaja i memorijski bazen; time se uklanjaju utrke za zaključavanje između jezgara i preskakanja konteksta na kritičnim putanjama.

  U usporedbi na 103 referentna scenarija na 11 stvarnih uređaja različitih platformi, u odnosu na vodeća asinkrona vremena izvršavanja za Rust ostvareno je prosječno povećanje brzine od ×1,4.

- Ogroman broj neaktivnih veza gotovo da ne zauzima memoriju:

  Na Linuxu je mjerenjem utvrđeno da 20.000 neaktivnih TCP veza zauzima samo 311,2 KiB memorije na hrpi, što iznosi 15 bajtova po vezi.

  Čim veza postane neaktivna, sustav oslobađa njezine predmemorije za čitanje i zapis te izvršni kontekst, zadržavajući samo vrlo malu oznaku koja sluša na priključku, čime se sprečava daljnje uzaludno trošenje memorije.

  Ako veza dulje vrijeme ostane neaktivna, njezino stanje sesije dodatno se centralizirano pakira, a oslobođena fizička memorija redovito se uređuje i vraća operacijskom sustavu.

  Čim klijent pošalje novi zahtjev, sustav trenutačno ponovno aktivira vezu i vraća njezino stanje, a poslovna logika toga uopće ne primijeti.

## Brzo isprobavanje

Jednom Docker naredbom pokrenite primjerak s jednim čvorom i trajnim volumenom (zamijenite lozinku vlastitom):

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

Više informacija o lokalnom razvoju, provjerama zdravstvenog stanja i orkestraciji s Composeom potražite u [razvojnom okruženju](./deploy/dev.md); za instalaciju binarnih datoteka na fizičkim strojevima u proizvodnom okruženju i visokodostupne klustere pogledajte [klaster u produkciji](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` služi isključivo za postavljanje zadane lozinke za PostgreSQL; ako želite istodobno inicijalizirati pristupne ključeve za S3 objektno pohranište, pogledajte [Inicijalizacija i upravljanje vjerodajnicama](./deploy/init.md).

## Navigacija kroz dokumentaciju

- [Pregled arhitekture](./arch/overview.md): pozicioniranje slojeva cijelog steka, upravljanje višestrukim najamnicima i mehanizmi integracije svih slojeva u istom procesu.
- [Sloj objektnog pohraništa](./arch/storage.md): kompatibilnost sa S3 protokolom, kodovi za ispravljanje grešaka, višeslojno komprimiranje, dinamičko povećanje kapaciteta, konsenzusno usmjeravanje i izravno pisanje na sirovi disk.
- [Sloj relacijske baze podataka](./arch/db.md): kompatibilnost s PostgreSQLom, ključno-vrijednosni mehanizam za objektno pohranište, dvostupanjska predmemorija, računalstvo bez stanja i distribuirane transakcije.
- [Vrijeme izvršavanja funkcija i proširive usluge](./arch/runtime.md): ugrađeno vrijeme izvršavanja funkcija `workerd`, distribuirani zakazani zadaci, e-pošta, certifikati i rješavanje naziva domena.
- [Razvojno okruženje](./deploy/dev.md): brz pokretanje jednog čvora uz Docker, provjera trajnog pohraništa, upravljanje višestrukim organizacijama i orkestracija uz Compose.
- [Produkcijski klaster](./deploy/cluster.md): Linux instalacijski paketi u binarnom obliku i implementacija uz systemd, visoka dostupnost s tri čvora te klasteri s odvojenim pohraništem i računalnim resursima.
- [Inicijalizacija i upravljanje vjerodajnicama](./deploy/init.md): lozinka za pojedinačni čvor, inicijalizacija svih mehanizama (PostgreSQL i S3 ključevi) te oporavak root administratora.
- [Podjela poslova upravljačke ravnine i tokeni](./deploy/control.md): podjela poslova između baze podataka i HTTP sučelja, izvorna autorizacija uloga te jedinstveni model tokena.
- [Uspostava i ovlaštenja za PostgreSQL](./pg/provision.md): upravljanje višestrukim organizacijama i bazama podataka, dodjela uloga i ugrađeni moduli.
- [Uspostavljanje i autorizacija Valkeyja](./valkey/provision.md), uključujući [povezivanje te čitanje i zapisivanje](./valkey/usage.md), [izvršavanje Lua skripti](./valkey/lua.md), [samočitljive replike](./valkey/replica.md) i [upit potrošnje](./valkey/metering.md).
- [Uspostava i implementacija objektnog pohraništa](./storage/provision.md): bazeni za pohranu, pristupni ključevi, povezivanje klijenata i dinamičko povećanje kapaciteta.
- [Uspostava i implementacija vremena izvršavanja funkcija](./fn/provision.md): objavljivanje funkcija, pozivi okidača i povezivanje unutar procesa.
- [Referenca konfiguracijskih datoteka](./deploy/config.md): potpuni opis datoteke `node.nt`, datoteka `.nt` za svaku odabranu ulogu te varijabli okruženja.
- [Rješavanje naziva domena](./dns/provision.md): autoritativne zone i zapisi te dinamički generirani zapisi za e-poštu.
- [Automatizacija certifikata](./cert/provision.md): automatsko izdavanje i obnavljanje certifikata putem ACME-a, dinamičko učitavanje te raspodjela na više točaka.
- [Usluga e-pošte](./mail/provision.md): uspostava domena za e-poštu, DKIM, usmjeravanje i računi za slanje poruka.

## Izgradnja iz izvornog koda

Ako želite smanjiti veličinu binarne datoteke prilagođavanjem odabranim ulogama ili sudjelovati u razvoju jezgre, možete izravno klonirati spremište otvorenog koda `anydb` i izvršiti izgradnju (prethodno instalirajte Rustov alatni lanac i [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Preuzimanje zasebnog workerd-a s fiksiranom verzijom (potrebno za rješavanje ovisnosti radnog prostora aplikacije)
./sync.js

# Izgradnja poslužiteljskog dijela (anydbd) i naredbenog alata (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Zadana izgradnja već uključuje PostgreSQL, S3, objektno pohranište, distribuirani ključno-vrijednosni mehanizam, konsenzus, zakazane zadatke, rješavanje naziva domena i mogućnosti e-pošte, pa Bazel nije potrebno instalirati. Ako želite uključiti i bezposlužno vrijeme izvršavanja funkcija (`workerd`), nakon instalacije Bazel-a samo omogućite značajku `worker_workerd`.

Primjeri zasebnih izgradnji prema kombinacijama uloga:

```sh
# Izgradnja samo temelja pohrane (objekti, ključ-vrijednost, konsenzus i kompaktiranje)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Izgradnja samo pristupnika PostgreSQL i S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ako želite sudjelovati u razvoju i pokrenuti skup testova, izvršite `./init.sh` za instalaciju zajedničkih razvojnih skripti, a zatim `./test.sh`; prije izgradnje možete upotrijebiti i `./sync.js --dry-run` za preliminarnu provjeru direktorija radnog prostora. Više informacija o provjeri radnog prostora, testiranju po modulima i izgradnji bez pristupa mreži potražite u [Izgradnja i testiranje u jednom spremištu](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Povezani repozitoriji i dodatno čitanje

- [Zvanične slike na Docker Hubu](https://hub.docker.com/r/anydb/anydb): preizgrađene slike za arhitekture Linux AMD64 i ARM64.
- [Orkestracija kontejnera i okruženje za razvoj s jednim klikom](https://github.com/anydb-run/docker): orkestracija razvoja na jedinstvenom stroju i s dvije baze podataka, referentno okruženje s izvornim PostgreSQL te web konzola.
- [Skup za testiranje kompatibilnosti](https://atomgit.com/anydb/compat): end-to-end provjera kompatibilnosti s realnim drajverima i open-source aplikacijama.
- [Radni prostor za ocjenu performansi](https://atomgit.com/anydb/bench): benchmark za mješovita opterećenja s YCSB, TPC-H i pohranom objekata.
