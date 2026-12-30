<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknite za preizkus porazdeljene podatkovne zbirke AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

V dobi umetne inteligence se glavni uporabniki podatkovnih zbirk spreminjajo iz ljudi v inteligentne agente.

En pogovor, ena naloga, ena ustvarjena aplikacija – podatkovne zbirke nastajajo kadar koli in kjer koli ter nenehno rastejo.

Ta nov model neomejenih podatkovnih zbirk neposredno presega zmogljivosti tradicionalne arhitekture podatkovnih zbirk:

- Nezadržljiva množica mikrozbirk:

  Tradicionalne podatkovne zbirke procesom, skupnemu pomnilniku in sklopu povezav razdeljujejo po primerkih, zato tudi prazno delovanje zavzame veliko pomnilnika.

  Ob neomejenem številu mikrozbirk, ki nastajajo kadar koli in nato dolgo mirovajo, se stroški strojne opreme in računov ne da več obvladovati.

- Visoka kompleksnost upravljanja:

  Z nenehnim zniževanjem stroškov razvoja je »ustvarjanje spletnega mesta z enim stavkom« postalo običajno.

  Ustvarjanje okolij in konfiguriranje ključev za inteligentne agente postajata nov strošek upravljanja.

  Podatkovne zbirke, shrambe objektov, domene, certifikati, e-pošta, časovno določene naloge in tako naprej.

  Več storitev deluje ločeno, zato so stroški vzdrževanja visoki.

- Omejena razširljivost:

  Rešitve, kakršna je [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), temeljijo na SQLiteju in shrambi objektov. Čeprav so zlahka začeti, ima posamezna zbirka zgornjo mejo prostora le 10 GB, zapisovanje pa omejuje tudi zaporedno obdelovanje na eni sami točki.

  Če promet in količina podatkov kakšne naključno ustvarjene aplikacije nenadoma močno narasteta, ta hitro naleti na arhitekturne omejitve prostora in pretočnosti.

Nova doba zahteva novo arhitekturo.

AnyDB je bil ustvarjen prav za to in je bil od začetka zgrajen v Rustu.

## Tehnična arhitektura

AnyDB = shramba objektov + podatkovna zbirka + izvajalnik funkcij brez strežnika + časovno določene naloge + e-poštni strežnik + samodejno pridobivanje certifikatov + razreševanje domen + …

### Plast shrambe objektov

Plast shrambe objektov je trajna temeljna plast celotnega sistema. Uporablja zasnovo z enakovrednimi vozlišči, ki lahko vzpostavijo soglasje brez zunanje podpore, podatke pa shranjuje na podlagi Erlichovih kod in večstopenjske pregledne stiskanje ter podpira razširjanje med delovanjem brez prekinitev.

#### Združljivost s protokolom S3

- Standardni vmesnik je pripravljen za uporabo že ob namestitvi:

  Nativno je združljiv s protokolom S3 ter podpira overjanje z digitalnimi podpisi, deljeno nalaganje, nadzor različic, šifriranje na strežniku, politike dostopa, konfiguracijo meddomenskega dostopa in samodejno odstranjevanje predmetov po izteku življenjskega cikla.

  Obstoječe odjemalce in orodja S3 za različne jezike je mogoče neposredno povezati brez sprememb.

- Skupna optimizacija velikih in majhnih objektov:

  Majhni objekti se pred zapisom samodejno združijo v pakete, da množica majhnih datotek ne preobremeni kazalnikov; veliki objekti pa se berejo in pišejo pretokovno, zato se celotna datoteka ne shranjuje v pomnilniku.

  Metapodatki posod in objektov ponovno uporabljajo porazdeljeno plast ključ–vrednost, medtem ko dejanski podatkovni bloki neposredno pristanejo v plasti shrambe objektov.

#### Shranjevanje z Erlichovimi kodami

- Prilagodljiva konfiguracija glede na velikost klasterja:

  Erlichove kode eno podatkovno celico razdelijo na `K` podatkovnih blokov in nato izračunajo `M` blokov za popravke, kar skupaj tvori `K+M` delnic, shranjenih na različnih vozliščih ali diskih.

  Ne glede na to, ali so poškodovani podatkovni bloki ali bloki za popravke, je mogoče izvirne podatke v celoti obnoviti iz poljubnih preostalih `K` delnic, če hkrati niso poškodovane več kot `M` delnice.

  Na primer pri 3 delnicah (`2+1`) je mogoče obnoviti podatke, če je poškodovana katera koli 1 delnica, saj zadostujeta preostali 2; pri 6 delnicah (`4+2`) je mogoče podatke v celoti obnoviti tudi, če sta hkrati poškodovani poljubni 2 delnici.

  Na posameznem stroju je privzeti način neposrednega zapisa (`1+0`), brez dodatne odvečnosti.

  Več ko je vozlišč v klasterju, več podatkovnih blokov lahko razdeli bloke za popravke, zato so stroški na enoto uporabnega prostora nižji.

  Majhen klaster s 3 vozlišči je mogoče konfigurirati kot `2+1`, kar zahteva le 1,5-kratnik prostora in 50 % manj prostora na disku kot tri kopije; pri 6 ali več diskih je mogoče uporabiti `4+2`, ki ob enakem 1,5-kratniku prostora prenese okvaro dveh diskov; veliki klasterji z 10 ali več diski pa lahko uporabljajo `8+2` ali `16+4`, za kar potrebujejo le 1,25-kratnik prostora, kar je več kot 58 % manj prostora na disku kot pri treh kopijah.

- Preskakovanje počasnih diskov in sočasno branje:

  Sistem v realnem času spremlja stanje vsakega diska in počastne ali okvarjene diske samodejno preskoči.

  Pri branju se podatki z več diskov pridobivajo sočasno; takoj ko je zbranih `K` delnic, se podatki sestavijo v celoto, zato posamezen počasen disk ne upočasnjuje celotnega odziva.

- Samodejno popravljanje v ozadju in prednost za poslovne naloge:

  Ozadje redno preverja ter popravlja poškodovane ali manjkajoče podatkovne delnice.

  Ob zaznavi velike obremenitve pri branju in zapisovanju samodejno zmanjša hitrost opravil popravljanja, da ne zavzame pasovne širine, namenjene poslovnim nalogam.

#### Večstopenjsko pregledno stiskanje

- Stiskanje glede na stopnjo aktivnosti:

  Spodnja plast združuje `mzstd` (Zstandard) in LZ4, ki sta v celoti implementirana v Rustu.

  Za vroče podatke se uporablja izjemno hitro stiskanje, ki ohranja nizko zakasnitev, za tople in hladne podatke pa visoko stiskanje z `mzstd`, ki podpira tudi skupne slovarje; pri običajnih podatkih, kot so zapisi podatkovnih zbirk, JSON, dnevniki in besedilo, se običajno prihrani še 50 % do 75 % prostora.

- Samodejno preskakovanje nestisljivih podatkov:

  Sistem samodejno prepozna že stisnjene formate, kot so JPEG, PNG, WebP, MP4 in GZIP, pa tudi šifrirane podatke z visoko entropijo, ter jih, če jih ni mogoče stisniti, shrani v izvirni obliki, da ne zapravlja procesorske moči; tudi če je korist stiskanja zelo majhna, se podatki samodejno shranijo v izvirni obliki.

- Podvojeno zniževanje stroškov:

  Erlichove kode v kombinaciji s preglednim stiskanjem lahko pri običajnem besedilu in strukturiranih podatkih zmanjšajo porabo prostora na disku na četrtino do ene osmine prostora, potrebnega za tradicionalne, nestisnjene tri kopije.

#### Razširjanje med delovanjem in urejeno umikanje iz uporabe

- Samodejna nadgradnja obstoječih skladišč med delovanjem (na primer iz `2+1` na `8+2`):

  Podatki v obstoječem skladišču se z `K+M` delnicami zaklenejo na disku, zato pri razširjanju ni treba odstranjevati starih podatkov in jih znova izračunavati.

  Ko se klaster razširi, je treba nove stroje le vključiti v novo skladišče z ugodnejšim razmerjem prostora (na primer `8+2`). Sistem najprej preveri, ali so vsa nova vozlišča na voljo, ali se število diskov ujema in ali naslovi niso sporni, nato pa jih atomsko vključi v omrežje brez prekinitev storitve.

  Vsako vozlišče v ozadju nenehno spremlja spremembe topologije klasterja ter ob dodajanju ali odstranjevanju vozlišč ali spremembi naslovov samodejno osveži povezave, brez ponovnega zagona storitev.

- Usmerjanje novih podatkov glede na utež:

  Vsakemu skladišču je mogoče neodvisno dodeliti utež zapisa. Ko je novo skladišče vključeno, se njegova utež poveča, zato novi podatki samodejno tečejo v prostor, ki zavzame manj prostora, medtem ko se stari podatki še naprej berejo iz prvotnega skladišča.

- Omejevanje hitrosti, praznjenje in varno umikanje starega skladišča:

  Če je treba staro skladišče `2+1` umakniti ali odstraniti stare stroje, se njegova utež nastavi na 0, s čimer se preide v stanje praznjenja.

  Ozadje nato omeji hitrost in prenese stare podatke v novo skladišče. Podpira nadaljevanje prenosov po prekinitvi in preverjanje vsebine; ko se kazalnik preklopi, se stari podatki odstranijo. Če pride do sočasnih zapisov, se prenos samodejno umakne, po popolnem praznjenju pa je mogoče staro skladišče varno umakniti ali stare stroje ponovno uporabiti.

#### Protokol soglasja in usmerjanje z konsistentnim hashanjem

- Soglasje s pričevanjem QuePaxa:

  Lastniški [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) upravlja člane klasterja, pripadnost delnic in preklop med glavnim ter rezervnim vozliščem, ne da bi bil odvisen od ločenega klasterja metapodatkov.

  V običajnih razmerah je za potrditev oddaje dovolj en krog omrežnega odziva; ob omrežnih nihanjih ali okvarah vozlišč se sistem samodejno prilagodi in prepreči možgansko razcepitev.

- Usmerjanje z konsistentnim hashanjem MementoHash:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) enakomerno preslika delnice na posamezna vozlišča, zato ni treba vzdrževati obsežnega kroga virtualnih vozlišč.

  Ob dodajanju ali umikanju vozlišč se prenese le majhen del podatkov, ki ga zadeva sprememba, zato razširjanje ne povzroči množičnega seljenja podatkov po celotnem omrežju.

#### Lokalni imenik in neposredni zapis na diske Linux

Za razvoj in lahke namestitve se podatki neposredno berejo in pišejo v lokalne imenike, zato je rešitev pripravljena za uporabo že ob namestitvi.

Proizvodni Linux klasterji lahko neposredno prevzamejo gole diske in obidejo datotečni sistem, s čimer zmanjšajo dodatne stroške.

### Relacijska plast baze podatkov

Nad plastjo skladišča predmetov zgradimo porazdeljeno relacijsko bazo podatkov, nativno združljivo s PostgreSQL, ki hkrati omogoča lahkotnost na posameznem stroju in vodoravno razširljivost.

#### Združljivost s PostgreSQL

- Nativna združljivost protokola in ekosistema:

  Neposredna združljivost s PostgreSQL žičnim protokolom; z `psql` in obstoječimi gonilniki za različne jezike se brezseamsko povezuje, brez potrebe po prenovi poslovne kode.

  Podpira popolne transakcije, optimizacijo poizvedb, online spreminjanje tabel in logično repliciranje; poleg delovanja kot samostojna glavna baza se lahko tudi naroči na obstoječe logične replicirne toke PostgreSQL za varnostno kopiranje, usmerjanje samo-berilnega prometa ali gladko migracijo.

- Vgrajeni vtičniki, pripravljeni za takojšnjo uporabo:

  Pogoste PostgreSQL vtičnike smo v Rustu ponovno napisali in neposredno vgradili v pogon – brez namestitve zunanjih dinamičnih knjižnic – aktivacija poteka z `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): shranjeovanje vektorjev in iskanje podobnosti za spomin agentov in semantično iskanje.
  - [pg_cron](https://github.com/citusdata/pg_cron): vgrajeni načrtovani nalogi baze podatkov, ki s standardno Cron sintakso redno izvajajo SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): neprecizno ujemanje besedila in iskanje podobnosti na podlagi trigramov.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): pogoste funkcije za šifriranje in razšifriranje – hashi, šifriranje in samodejni povzetki.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generiranje globalno edinstvenih identificatorjev UUID v več standardnih oblikah.
  - [citext](https://www.postgresql.org/docs/current/citext.html): vrsta niza, ki ne loči med velikimi in majhnimi črkami; pogosto uporabljena za e-pošto in uporabniške imena.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): odstranjevanje poudarkov iz znakov v več jezikih za usklajeno iskanje.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): izračun urejevalne razdalje nizov in glasovne podobnosti.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): shranjeovanje lahkih množic parov ključ-vrednost v eni sami stolpci.

  Poleg tega pogon nativno podpira celotno besedilno iskanje v kitajščini in v drugih jezikih ter ponuja nativno združljivo plasti za C razširitve, ki omogoča nalaganje zunanjih PostgreSQL vtičnikov po potrebi.

#### Ključ-vrednostni pogon na podlagi skladišča predmetov

- Porazdeljeni pogon za skladišče predmetov (glej [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicionalne baze podatkov tabele in indekse neposredno zapišejo kot množico lokalnih datotek, omejenih s kapaciteto posameznega stroja in številom datotečnih ročkov.

  AnyDB po zgledu [SlateDB](https://github.com/slatedb/slatedb) porazdeljeni LSM pogon zgradi neposredno nad plastjo skladišča predmetov: zapisave najprej padejo v dnevnik predpisovanja (WAL), po prepisu podatkov na disk pa nastanejo nemutne urejene podatkovne datoteke in versijski seznami, ki se vse usedejo v skladišče predmetov.

  V primerjavi s tradicionalnimi porazdeljenimi bazami s tremi podvojkami (podatki shranjeni v treh kopijah, vsaka s samostojnim združevanjem), neposredno skladiščenje v skladišču predmetov nativno deduje prednosti kodiranja z izpuščanjem in preglednega stiskanja, za trde diske zahteva več kot polovico manj prostora ter odpravi dodatne stroške zapisovanja in obdelave, ki jih prinese ponovno združevanje podvojk.

  Sponovno združevanje podatkovnih datotek in zbiranje smeti v ozadju se izvede le enkrat, lahko pa se prenese v ločen proces `anydb-compactd`, nameščen na poceni strojih in izveden asinhrono, brez omejevanja CPU in diskovne pasovne širine online poizvedb.

- Združitev skladišča predmetov in pogona baze podatkov odpravi stroške daljinskega klicanja:

  Pogoste rešitve na trgu »baza podatkov + cloudske skladišče predmetov« vsak zapis v dnevnik ali iskanje hladnih podatkov iz izvora pošljejo skozi HTTPS klic zunanji S3 storitvi, prek reševanja domenskega imena, šifriranega usklajevanja, avtentikacije z podpisom in preusmerjanja naprej; ena sama zahteva običajno traja 10 do 50 milisekund, rep pa pogosto doseže 50 do 150 milisekund ali več, pogosto zapisovanje pa povzroči opazen strošek klicev API.

  AnyDB združi skladišče predmetov in pogon baze podatkov v en sam sistem ter popolnoma obide zunanjo S3 verigo:

  Na enojem ali mešanem vozlišču shranjevanja in izračuna pogon baze podatkov v istem procesu neposredno kliče plast skladišča predmetov, brez mrežnih serijalizacijskih stroškov, direktno po lokalnem NVMe; ena sama potovanja traja 0,1 do 0,5 milisekundo.

  V veččlenskih klasterjih, kljub prenosu podatkov med stroji, vozlišča uporabljajo lahek QUIC binarni dolgoročni neposredni zveze (v notranji omrežju privzeto brez šifriranja s CRC32C preverjanjem, čez javno omrežje pa po potrebi dvostransko TLS šifriranje in avtentikacijo); v lokalni omrežju potovanje običajno traja 0,5 do 2 milisekundi.

  Po skupni oceni v primerjavi z arhitekturo zunanjega cloudske skladišča predmetov, AnyDB na dveh ključnih poteh – sinhrono zapisovanje transakcijskega dnevnika in iskanje hladnih podatkov iz izvora – zmanjša latentnost za 10 do 50-krat (iz desetih milisekund na podmilisekundno ali 1 do 2 milisekundi), hkrati pa popolnoma odpravi stroške po-zahtevnih plačil zunanjega skladišča predmetov.

  Pri 8-jedrnem YCSB benchmarku je mediana končne SQL točkovnega iskanja približno 0,13 milisekundi, mešana brana/pisana obremenitev pa ima mediano približno 0,86 milisekundo; skupni odziv je blizu nivoju lokalnih baz podatkov.

#### Dvorazredni hibridni predpomnilnik in hladno branje po potrebi

- Dvorazredni hibridni predpomnilnik iz pomnilnika in lokalnega diska (glej [foyer](https://github.com/foyer-rs/foyer)):

  Da bi hkrati dosegli nizek strošek in neomejeno kapaciteto skladišča predmetov ter nizko latentnost kot pri lokalni bazi podatkov, pogon po zgledu [foyer](https://github.com/foyer-rs/foyer) implementira brezključni dvorazredni hibridni predpomnilnik na jedro.

  Prvi razred uporablja pomnilniški `S3-FIFO` predpomnilnik, drugi razred pa lokalni NVMe področni predpomnilnik; prek frekvenčnega filtra na disk vstopijo samo ponovno dostopana topla podatkovna bloka, da se prepreči, da bi posamično iskanje velikih tabel izpraznilo tople predpomnilnike.

  Hkrati izvedene zahteve za iskanje iz izvora za isti podatkovni blok se samodejno združijo in odstranijo podvojitve, da se prepreči, da bi iztekanje toplega predpomnilnika povzročilo probov predpomnilnika.

- Hladno branje po potrebi z fine granulacije:

  Kadar hladno iskanje ne zadane predpomnilnika, ni treba prenesti celotne podatkovne datoteke.

  Točkano iskanje po privzeti 16 KB podatkovni blok (nastavljivo od 4 KB do 64 KB) natančno naloži po obsegu; prvo branje repa hladne datoteke združeno naloži 64 KB indekse in filtre.

  Obsegovni pregled pa sosednje bloke samodejno združi v zaporedna branja z največ 1 MB, s čimer uravnoteži zakasnitev hladnega zagona in zaporedno prepustnost.

#### Izračun brez stanja in zagotovilo trajnosti

- Izračunska plast je brez stanja, zato jo je mogoče kadar koli razširiti ali zožiti, padec vozlišč pa ne povzroča obremenitve:

  Vrata SQL, ki skrbijo za povezave in izvajanje poizvedb, so popolnoma brez stanja; lokalno ne shranjujejo nobenih trajnih podatkov, zato je mogoče število vozlišč poljubno povečevati ali zmanjševati glede na promet.

  Tudi vozlišča za izračun ključ–vrednost, ki skrbijo za branje in zapisovanje po fragmentih, ne zaupajo lokalnim diskom pri shranjevanju avtoritativnih podatkov: pomnilniški predpomnik za zapis in dvostopenjski predpomnik sta zgolj pospeševalni plasti, ki ju je mogoče kadar koli zavreči; vozlišča fragmente upravljajo izključno prek izključnih pravic z najemno dobo.

  Če katero koli izračunsko vozlišče nepričakovano izgubi napajanje, ga končajo ali ga neposredno umaknejo iz omrežja, ni treba ročno posredovati niti kopirati lokalnega diska.

  Ko se najemna doba starega vozlišča izteče (privzeto po 15 sekundah, nastavljivo glede na potrebe) ali po prostovoljnem izklopu pride do prevzema, druga vozlišča v klasterju samodejno prevzamejo fragment: najprej na ravni shrambe objektov atomsko povečajo števec epoh in s tem postavijo oviro, ki neposredno zavrne morebitne zakasnjene zapise starega vozlišča ter prepreči razcepitev; nato iz shrambe objektov preberejo najnovejši seznam in ponovno predvajajo dnevnike, ki še niso bili zapisani na disk, s čimer hitro obnovijo storitev.

- Zagotovilo trajnosti (nič izgub pri že potrjenih transakcijah):

  Vse potrditve transakcij v relacijski podatkovni bazi – bodisi znotraj enega fragmenta bodisi med več fragmenti – so prisiljene uporabljati pot sinhronizirane skupinske potrditve: predhodno zapisani dnevniki več hkratnih transakcij se združijo v sklope, sistem pa mora počakati, dokler niso trajno zapisani v shrambo objektov in prejme potrditev, preden odjemalcu vrne uspešno potrditev.

  V večvozliščnem klasterju se dnevniki na nižji ravni redundantno zapišejo na več strojev; ko odjemalec prejme uspešno potrditev `COMMIT`, že potrjeni podatki nikoli ne izginejo, tudi če se izračunsko vozlišče naslednjo milisekundo izklopi (nič izgub podatkov), nepotrjene transakcije pa se po obnovitvi okvare samodejno vrnejo v prvotno stanje.

  Spodnji mehanizem ključ–vrednost obenem ohranja tudi neobvezni način asinhronega skupinskega zapisovanja na disk, ki ga lahko po potrebi izberejo predpomnilniški scenariji, pri katerih je sprejemljiva izguba podatkov v zelo kratkem časovnem oknu in je cilj skrajna prepustnost; standardne transakcije SQL pa privzeto strogo zagotavljajo sinhrono zapisovanje na disk.

#### Izvedba porazdeljenih transakcij

- Brez osrednjega dodeljevanja časa in s posnetki več različic:

  AnyDB ni odvisen od neodvisnega osrednjega strežnika za dodeljevanje časa, s čimer se izognemo osrednji točki zastoja in dodatnim povratnim potovanjem med vozlišči pri pridobivanju časovnih žigov.

  Vsako vozlišče uporablja mešane logične ure (HLC) za ustvarjanje globalno monotono naraščajočih časovnih žigov različic; vsi podatki se shranjujejo v več različicah na podlagi ključa in časovnega žiga, poizvedbe za branje pa neposredno berejo ustrezno različico posnetka, zato branje in zapisovanje ne ovirajo drug drugega.

- Lokalni predpomnik za zapis in lahke točke ohranjanja:

  Spremembe med izvajanjem transakcije se najprej predpomnijo v lokalni plast prek pisanja, pred potrditvijo pa ne onesnažijo spodnje shrambe.

  Vgnjezdni `SAVEPOINT` in delno vračanje nazaj prekliceta samo ključe, ki jih je spremenila sama podtransakcija; stroški so sorazmerni z obsegom sprememb podtransakcije, zato sta primerna za zapleteno poslovno logiko in obravnavanje izjem.

- Hitra pot brez usklajevanja znotraj enega fragmenta:

  Velika večina transakcij z eno samo podatkovno bazo ali fragmentom ne potrebuje zapletenega dvofaznega potrjevanja.

  Če so vse spremembe ob potrditvi znotraj istega fragmenta, mehanizem znotraj fragmenta zaporedoma preveri spore pri zapisovanju in predhodne pogoje; z enim sinhroniziranim skupinskim zapisom dnevnika transakcija atomsko začne veljati, brez dodatnega beleženja stanja transakcije in brez stroškov usklajevanja med vozlišči.

- Dvofazno potrjevanje po potrebi med fragmenti:

  Ko transakcija hkrati spreminja več fragmentov, se samodejno nadgradi na dvofazno potrjevanje, pri katerem je primarni ključ edina točka atomske potrditve:

  Prva faza (priprava): hkrati se v vse sodelujoče fragmente zapišejo trajni zaklepki namere (z zapisom položaja primarnega ključa in roka veljavnosti) ter čakajoči zapisi, ki se sinhrono zapišejo na disk; če kateri koli fragment odkrije spor, postopek takoj prekine in očisti zaklepke namere.

  Druga faza (atomska potrditev po primarnem ključu): v fragment, kjer se nahaja primarni ključ, se zapišeta stanje potrditve in časovni žig ter sinhrono zapišeta na disk. Ko ta korak uspe, porazdeljena transakcija atomsko začne veljati; tudi če se usklajevalno vozlišče takoj zatem sesuje, bodo poznejše poizvedbe, ki najdejo preostale zaklepke namere, samodejno preverile stanje primarnega ključa ter nadaljevale potrditev ali očistile iztečene zaklepke.

  Tretja faza (začetek veljavnosti v pomožnih fragmentih): hkrati se zaklepke namere v drugih sodelujočih fragmentih spremenijo v uradne različice podatkov in očistijo zapisi zaklepkov.

- Popolne ravni izolacije in pesimistični zaklepki vrstic:

  Izvirno podpira standardne ravni PostgreSQL `READ COMMITTED` (privzeto, vsaka izjava bere najnovejši potrjeni posnetek), `REPEATABLE READ` (izolacija na ravni transakcije s posnetkom) ter porazdeljeno `SERIALIZABLE` (ob potrditvi preveri množico prebranih podatkov in epoho predikatov ter prepreči poševne zapise).

  Podpira tudi pesimistične zaklepke vrstic `SELECT ... FOR UPDATE` in `FOR SHARE`; pri visoki konkurenci se posodobitve priljubljenih vrstic neposredno uvrstijo v čakalno vrsto za pridobitev zaklepa, s čimer se prepreči zaman ponavljanje optimističnih poskusov.

#### Neomejene podatkovne baze in neomejene tabele

Pri izvornem PostgreSQL je treba za vsako novo podatkovno bazo ali tabelo v datotečnem sistemu ustvariti nov imenik, več fizičnih datotek in kopirati sistemske imenike, kar zavzame več MB prostora na disku ter precej stalne pomnilniške porabe in odprtih datotek; pri več deset tisoč takih objektih se vozlišče sesuje.

V AnyDB so vsaka organizacija, podatkovna baza in tabela zgolj lahki numerični predponi v enotnem urejenem prostoru ključev; vsi podatki vrstic, kazalci in sistemi se shranjujejo v enotni kodirji ključ–vrednost.

Ustvarjanje podatkovnih baz in tabel ne ustvarja fizičnih datotek ter ne dodeljuje neodvisnih procesov ali fiksnih pomnilniških skladov: prazna organizacija ali podatkovna baza na disku poveča metapodatke le za približno 1 KB; prazna tabela le za nekaj sto bajtov metapodatkov o strukturi tabele.

Metapodatki in podatkovni bloki se med delovanjem nalagajo po potrebi, neuporabni pa se samodejno odstranijo. Tudi če v klasterju mirujejo milijoni podatkovnih baz in tabel, ki so jih ustvarili inteligentni agenti in so dolgo časa neaktivne, je poraba pomnilnika brez zahtev skoraj nič; ob zahtevi se sistem takoj odzove, ob nenadni rasti obsega pa isti spodnji mehanizem fragmentov samodejno horizontalno razširi zmogljivost.

#### Dolgoročno načrtovanje

V prihodnje bomo na isti osnovni arhitekturi razširili podporo za protokole Valkey, MariaDB in Oracle.

Ne gre zgolj za združevanje več podatkovnih baz v isti proces, temveč za posledico razvezanega načrtovanja spodnje arhitekture:

- Ločitev protokola od izvajanja shrambe:

  Shramba objektov, mehanizem ključ–vrednost za porazdeljene transakcije, kazalci, poliskeno iskanje ter splošni načrti in izvajalci poizvedb SQL so popolnoma ločeni od konkretnih žičnih protokolov posameznih podatkovnih baz.

  Za vključitev novega protokola podatkovne baze je treba implementirati le ustrezen omrežni protokol in prilagoditi jezikovne posebnosti; preizkušena jedra shrambe in izvajanja se lahko neposredno ponovno uporabijo.

- Enotna izolacija več najemnikov in prostora ključev:

  Omrežno poslušanje, izolacija organizacij, preverjanje pravic in merjenje porabe v realnem času so že od začetka zasnovani kot abstrakcije glede na vrsto mehanizma; podatki različnih protokolov se shranjujejo z ločenimi predponami prostora ključev in se ne vmešavajo drug v drugega.

  Ko bomo v prihodnje uvedli več protokolov podatkovnih baz, bo treba vzdrževati le eno samo shrambno gručo in sistem upravljanja, namesto da bi za vsako podatkovno bazo posebej vzpostavljali in varnostno kopirali okolje.

### Plast za izvajanje funkcij brez strežnika

Integrirali bomo odprtokodni mehanizem Cloudflare [workerd](https://github.com/cloudflare/workerd) kot okolje za izvajanje funkcij brez strežnika, ki omogoča neposredno izvajanje kode JavaScript in WebAssembly ter inteligentnim agentom in razvijalcem omogoča, da poslovno logiko namestijo neposredno ob podatkih.

- Neposredna povezava s podatkovno bazo, shrambo objektov in e-pošto v istem procesu:

  Funkcije se izvajajo znotraj istega sistema AnyDB in lahko prek vgrajenih vezi neposredno dostopajo do podatkovne baze svoje organizacije (samo za branje ali za branje in zapis), skladov shrambe objektov ter možnosti pošiljanja e-pošte.

  Poslovna koda tako ne potrebuje več sestavljanja zunanjih nizov povezav in kopice ključev za vmesnike tretjih oseb, poleg tega pa odpravi dodatno zakasnitev prehajanja prek zunanjih omrežnih vrat.

  Zagotavlja tudi upravljanje šifrirnih ključev, standardne zahteve `fetch` ter nadzor politik odhodnega omrežja.

- Atomska objava in sprožanje dogodkov s transakcijami:

  Paketi kode se objavljajo in menjajo atomsko prek seznama različic, med namestitvijo pa se samodejno sinhronizirajo tudi povezane konfiguracije časovno določenih opravil.

  Vgrajen mehanizem sprožanja dogodkov na podlagi poštnega predala transakcij podatkovne baze omogoča, da se ob zapisu poslovnih podatkov v isti transakciji zabeleži tudi sprožilni dogodek; s tem se zagotovi stroga usklajenost med potrditvijo podatkov in sprožitvijo funkcije, neuspešne dostave pa se samodejno ponovijo po eksponentnem odlogu.

- Izolacija več najemnikov in omejevanje virov:

  Deluje v izolirani peskovni skrinjici V8, število sočasnih primerkov nadzoruje glede na število jeder ter omejuje pomnilnik na primer (privzeto 64 MB) in čas izvedbe posamezne funkcije (privzeto 30 sekund), da nenormalni skripti ne sesujejo vozlišča.

### Raven časovnih opravil

Enotna raven uravnavanja, zgrajena na porazdeljeni ključno-vrednostni osnovi. En sam pogonski mehanizem pokriva tako periodična opravila zbirke podatkov kot časovno sprožene klice funkcij brez strežnika, zato ni treba posebej vzpostavljati zunanjega sistema uravnavanja.

- Združljiv s `pg_cron` in uravnavanjem med storitvami:

  V zbirki podatkov je izvorno združljiv s `pg_cron` 1.6. S standardnim SQL-om lahko upravljate periodična in enkratna časovna opravila ter pregledujete zgodovino izvedb.

  Enak mehanizem uravnavanja lahko po urniku neposredno sproži funkcije brez strežnika ali tokove dogodkov, kar je primerno za redno čiščenje podatkov, časovno pripravljanje poročil in periodično aktiviranje inteligentnih agentov.

- Porazdeljena preprečitev ponovne izvedbe in samodejno odpravljanje okvar:

  Stanje uravnavanja se trajno shrani v porazdeljene fragmente ključno-vrednostnega skladišča, izvedbo pa prevzamejo z najemom opravil (privzeto 30 sekund) v povezavi z mejniki različic fragmentov.

  Vsako opravilo, ki mu je potekel rok, lahko v istem trenutku prevzame le eno veljavno glavno vozlišče. Če vozlišče med izvedbo odpove, ga po poteku najema samodejno prevzame drugo vozlišče, tako da se opravila ne izpustijo niti ne izvedejo dvakrat.

- Sprožitev na podlagi dogodkov in nadzor sočasnosti:

  Uravnavalni cikel se natančno uskladi z najzgodnejšim rokom, zato miruje in se prebudi ob pravem času. Ob dodajanju novih opravil ali preklopu fragmentov se odzove takoj, kar preprečuje porabo CPU-ja zaradi pogostega praznega izpraševanja. Hkrati omejuje največje število sočasnih izvedb na posameznem stroju, da koncentrirani sprožitveni val ne sesuje odvisnih sistemov.

### E-pošta, certifikati in razreševanje domen

Namenjeno scenariju »celotno spletno mesto v enem ukazu«; po potrebi jih lahko omogočite in tako dopolnite običajno omrežno ter komunikacijsko infrastrukturo zaledja spletnega mesta, pri čemer se delijo isto skladišče in sistem dovoljenj za več najemnikov:

- Storitev e-pošte: po potrebi omogočite sprejemanje in pošiljanje e-pošte ter jo povežite s funkcijami brez strežnika za obdelavo sporočil.
- Samodejna pridobitev certifikatov: centralno preverjajte, shranjujte in izdajajte TLS-certifikate za domene ter poenostavite upravljanje HTTPS za več domen.
- Avtoritativno razreševanje domen: vgrajena storitev za avtoritativno razreševanje domen prek UDP-ja in TCP-ja v povezavi z zbirko podatkov in skladiščem objektov omogoča celovito gostovanje spletnih mest.

### Raven upravljanja več najemnikov

Enoten mehanizem za več najemnikov se prepleta z vsemi protokoli in omogoča, da nešteto organizacij varno deli isti klaster.

- Lahka izolacija:

  Prostor podatkov in dovoljenja so ločeni po organizacijah in zbirkah podatkov, neaktivne organizacije pa skoraj ne zasedajo stalnih niti ali pomnilnika.

- Časovne omejitve in kvote:

  Podpira časovne omejitve na štirih ravneh – organizacija, zbirka podatkov, vloga in seja – ter enotno omejuje kvote virov za PostgreSQL in S3.

- Merjenje v realnem času:

  Za vsako organizacijo nenehno beleži porabo računske moči, branja, pisanja in shranjevanja, kar omogoča neposredno povezavo z obračunavanjem in razdelitvijo stroškov.

### Kako so posamezne ravni združene

Razdelitev na ravni ne pomeni, da več mikrostoritev nenehno preusmerja zahteve med seboj. AnyDB vse zmogljivosti z dvema mehanizmoma združi v celoto.

- Neposredne povezave znotraj istega procesa in prosojni preklopi med vozlišči:

  Pri namestitvi na enem stroju se ravni neposredno kličejo znotraj istega procesa, zato ni stroškov omrežne serializacije.

  Po razdelitvi na več strojev isti vmesnik samodejno preklopi na omrežne klice QUIC med vozlišči: v notranjem omrežju privzeto brez šifriranja in s CRC32C za zmanjšanje stroškov, prek javnega interneta pa z dvosmernim šifriranjem in preverjanjem identitete TLS. Logika višje ravni ostane nespremenjena.

- Prilagajanje po potrebi in urejanje vlog prek imenika:

  Strežnik omogoča izbor modulov med sestavljanjem, med izvajanjem pa je za določitev vloge tega stroja dovolj, da v imenik konfiguracije shranite ustrezno datoteko `.nt`.

  Z eno samo sliko lahko zaženete vsestransko enovozliščno instanco ali jo razdelite na vozlišča zgolj za shranjevanje, vozlišča za spremljanje konsenza, vozlišča za združevanje v ozadju ali brezstanjske protokolne prehode.

## Prednosti arhitekture

### Mikroknjižnice z visoko gostoto in izjemno nizkimi stroški neaktivnosti

- Izjemno nizka osnovna obremenitev na jedro:

  Osnova temelji na lastnem enonitnem tekalnem okolju na jedro [hio](https://atomgit.com/anydb/hio), ki na posameznem jedru zaseda manj kot 64 KB stalnega pomnilnika in uporablja brezključno uravnavanje znotraj jedra.

  V primerjavi na 11 resničnih strojih z različnimi platformami in 103 merilnih primerih je v povprečju 1,4-krat hitrejše od vodilnih asinhronih tekalnih okolij v Rustu.

- Ogromno število neaktivnih povezav skoraj ne zaseda pomnilnika:

  Na sistemu Linux 20.000 neaktivnih povezav TCP v testu zaseda le 311,2 KiB pomnilnika kupčije, kar znaša 15 bajtov na povezavo (glejte [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Dolgotrajno neaktivne seje se samodejno dehidrirajo in uspavajo, neaktivni fizični pomnilnik pa se vrne operacijskemu sistemu.

- Neaktivne mikroknjižnice ne zadržujejo stalnih procesov:

  Organizacije in zbirke podatkov so lahko ločene znotraj enotnega prostora ključev. Za neaktivne zbirke podatkov se ne dodeljujejo samostojni procesi ali stalni pomnilniški skladi, zato lahko en stroj sprejme veliko število uspavanih zbirk.

### Močno zmanjšani stroški shranjevanja

- Erzijske kode v kombinaciji s prosojno stiskanjem:

  Erzijske kode že same po sebi prihranijo od 50 % do več kot 58 % prostora na disku v primerjavi s tradicionalnimi tremi kopijami. Ob dodatnem dvonivelskem prosojnem stiskanju z `mzstd` in LZ4 se dejanska poraba prostora na disku za strukturirane podatke in besedilo zmanjša na eno četrtino do eno osmino tradicionalne porabe pri treh nestisnjenih kopijah.

- Brez računov za zunanje skladišče objektov:

  Podatki se shranjujejo neposredno na lastne diske, zato odpadejo pristojbine za zahteve in izhodni promet pri zunanji oblaki storitvi skladiščenja objektov.

### Preseganje meja posamezne zbirke podatkov in gladko horizontalno razširjanje

- Zelo lahki začetek brez selitve podatkov ob porastu obsega:

  Za razliko od rešitev, kjer posamezno zbirko omejujeta 10 GB prostora in ena sama točka za pisanje, je AnyDB že v osnovi zasnovan na porazdeljenem fragmentiranem skladišču.

  Mikroknjižnice, ustvarjene na hitro, se ob nenadnem porastu prometa samodejno razširijo med fragmente in vozlišča, brez izklopa zaradi razdelitve ali selitve med različnimi pogonskimi mehanizmi.

- Ločevanje združevanja v ozadju od poizvedb v živo:

  Zahtevno združevanje in čiščenje podatkov na disku se lahko prenese na ločene, poceni stroje, kar ohranja stabilno zakasnitev poizvedb tudi pri veliki sočasnosti.

### Ena sama osnova pokriva celoten tehnološki sklad in zmanjšuje stroške vzdrževanja

- Končajte s sestavljanjem iz več zunanjih storitev:

  Ena sama slika združuje zbirko podatkov (vključno z vektorskim in polneslovnim iskanjem), skladišče objektov S3 ter po potrebi omogočene storitve razreševanja domen, samodejne pridobitve certifikatov, e-pošte, časovnih opravil in tekalnega okolja za funkcije brez strežnika.

  Ni več treba večkrat nastavljati ključev med več kot desetimi zunanjimi oblak storitvami; za posamezno organizacijo lahko enotno določate pooblastila, omejitve in jih z enim klikom prekličete.

- Izvorno varovanje in merjenje po porabi:

  Časovne omejitve na štirih ravneh, kvote virov in merjenje porabe v realnem času zajemajo vse protokole. Tako lahko ustavite nekontrolirana opravila ter hkrati obračunavate stroške neposredno glede na dejansko porabo.

## Vodenje za razvoj na enem stroju

Uradna slika je objavljena na [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), zagotavlja arhitekturi Linux AMD64 in ARM64 ter je zgrajena na podlagi neprivilegiranega `distroless`.

Slika vsebuje strežnik `anydbd`, odjemalec `anydb` in privzeto konfiguracijo za eno vozlišče. Ob zagonu se omogočijo skladišče objektov, PostgreSQL, prehod S3 ter vmesnik za upravljanje in spremljanje.

### Zagon z enim ukazom

Prenesite sliko in zaženite enovozliščno instanco s trajnim pogonom. Nadomestite geslo s svojim:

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

Privzeto so odprte naslednje lokalne vrata:

- `127.0.0.1:5432`: vhod za protokol PostgreSQL; privzeto sta uporabniško ime in ime zbirke podatkov `anydb`.
- `127.0.0.1:9000`: vhod za skladišče objektov S3; privzeto je vklopljeno preverjanje podpisov SigV4.
- `127.0.0.1:9187`: vhod za upravljanje in vzdrževanje, ki zagotavlja preverjanje delovanja `/livez`, preverjanje pripravljenosti `/healthz` in meritve za spremljanje `/metrics`.

Če želite podatke neposredno povezati z imenikom gostiteljskega stroja, priporočamo uporabo enakega `--user` kot trenutni uporabnik, saj lahko neprivilegirani vsebnik (privzeto UID `65532`) zaradi pomanjkanja pravic ne more pisati:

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

### Preverjanje zdravstvenega stanja vozlišča

Preverite pripravljenost vozlišča in izpis metrik:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Lahko tudi neposredno izvedete diagnostični ukaz, vgrajen v obrazec, za preverjanje protokolnega sklada PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Povezava z bazo podatkov in preverjanje trajnosti

Obrazec že vključuje odjemalca `anydb`, zato lahko neposredno ustvarjate tabele in izvajate poizvedbe, tudi če na gostiteljskem sistemu ni nameščenega `psql`:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Če je na lokalnem sistemu nameščen `psql` ali katerikoli gonilnik za PostgreSQL, se povežite na standarden način:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Ponovno zaženite kontejner in potrdite, da so podatki trajno shranjeni v segmentno shranjevanje objektov:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Upravljanje več organizacij in S3 prehoda

S vgrajenim odjemalcem ustvarite organizacijo in prikazite seznam organizacij:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Preverite port S3 prehoda na istem vozlišču. Anonimen dostop do korenne poti bo v skladu s specifikacijo S3 vrnil `403 AccessDenied`, kar potrjuje delovanje verige preverjanja pristojnosti:

```sh
curl -i http://127.0.0.1:9000/
```

Ko za organizacijo izdate dostopni ključ, lahko poljubno S3 združljiv SDK ali ukazno orodje usmerite na `http://127.0.0.1:9000` in v isti instanci izvajate branje ter pisanje objektov.

### Orkestracija lokalnega razvojnega okolja s Compose

Za dolgoročni lokalni razvoj priporočamo orodje `compose.yaml` za upravljanje gesel, podatkovnih delov in preverjanj zdravja:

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

Zaženite in počakajte, dokler preverjanje zdravja ne uspe:

```sh
docker compose up -d --wait
docker compose ps
```

Če potrebujete enoklikno orkestracijo s spletnim nadzornim orodjem brez gesel (pgAdmin 4, DbGate ipd.) ali referenčnim okoljem s pogostim PostgreSQL, neposredno uporabite samostojno [shranjevalno celico za razporeditev kontejnerjev](https://github.com/anydb-run/docker) (kitajsko zrcalo: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Navodila za razporeditev kopice

Prehod s posameznega stroja na kopicu ne zahteva zamenjave obrazca ali uvajanja zunanjih usklajevalnih komponent.

Za vsakega gostitelja pripravite le konfiguraciono mapo [NestedText](https://nestedtext.org/) in jo priključite na `/etc/anydb`, da lahko zagnate visoko razpoložljivo kopico treh vozlišč ali pa jo nadalje razdelite na ločeno arhitekturo shranjevanja in izračuna.

### Načrtovanje vrat in omrežja

Poleg zunanjih vrat (`5432`, `9000`, `9187`) medvozliščna komunikacija po QUIC zasede tri zaporedne UDP vrata, ki se začnejo pri `peer_listen` (privzeto od `9200` do `9202`).

Pred razporejitvijo odprite to skupino UDP vrat na požarni steni notranjega omrežja kopice.

### Scenario 1: Simetrična visoko razpoložljiva kopia treh vozlišč

Predpostavimo, da tri notranje gostje z naslovi `10.0.0.1` (vozlišče 1), `10.0.0.2` (vozlišče 2) in `10.0.0.3` (vozlišče 3) skupaj tvorijo sistem s tremi kopijami za svetnijski konsenz in `2+1` kodo za popravilo napak v objektorskem bazenu, ki omogoča odpoved enega vozlišča brez izgube podatkov ali prekinitev storitve.

Na vozlišču 1 ustvarite konfiguraciono mapo `./conf` in vanjo vpišite naslednje štiri datoteke:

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

Na vozliščih 2 in 3 uporabite isto mapo, pri čemer v `node.nt` spremenite le `node_id` in `peer_listen` oziroma v `2` / `10.0.0.2:9200` ter `3` / `10.0.0.3:9200`.

Na vsakem od treh gostiteljev priključite lokalni konfiguraciono in podatkovno mapo ter kontejnerje zaženite v načinu gostiteljskega omrežja:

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

Ko so vsa tri vozlišča zagnana, preverite pripravljenost vozlišč in člane svetnijskega konsenza:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Če v tem trenutku pišete podatke na vstop `5432` ali `9000` poljubnega vozlišča, se bodo prek usmerjanja po kosih in objektorske plasti samodejno trajno shranila na medvozliščni način; poslovna stran na sprednjem koncu samo poveže običajen obremenjevalni uskladijovalnik 4. plasti, da zagotovi enoten zunanji vstop.

### Scenario 2: Razdelitev po vlogah v ločeno shranjevalno in izračavno kopico

Ko poslovna pretočnost narašča, lahko stanjsko shranjevanje in brezstanjski izračavni vstop točke ločeno razporedite, pri čemer se vsaka plast samostojno razširja ali krči.

- Samostojen brezstanjski protokolni prehod (npr. vozlišče 4 `10.0.0.4`):

  V `node.nt` izklopite lokalno shranjevanje in konsenz, ohranite le usmerjevalni seznam, ki kaže na končno kopico, v konfiguracioni mapi pa postavite samo `pg.nt` ali `s3.nt`.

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

- Samostojno asinhrono stiskalno vozlišče:

  Na cenejši stroji nastavite `compact.nt`, izvedite `anydbd --roles compact` ali samostojni stražarski gonilnik `anydb-compactd`.

  LSM združevanje in pobiranje smeti prestavite iz vozlišč za vprašanja v živo.

- Povečana vzajemna TLS varnost med podatkovnimi centri:

  Ko vozlišča komunicirajo čez javno omrežje, morate v razdelku `tls` v `node.nt` nastaviti polne `peer_ca_cert`, `peer_cert` in `peer_key`, da omogočite vzajemno preverjanje identitete in šifriranje med vozlišči po QUIC.

- Neposredno pisanje na gola NVMe plošča v sistemu Linux:

  Shranjevalna vozlišča v produkciji v polju `nvme_li` v `obj.nt` razglasijo pot do golih blokovskih naprav.

  Pri prvi inicializaciji prazne gole plošče morate z `--roles obj --init-raw-cluster <32-mestni šestnajsterični identifikator kopice> --init-raw-device <glavna naprava:podnaprava:številka bajtov>` eksplicitno potrditi identiteto naprave, da se izognete nenamernemu pisanju na sistemsko ploščo.

### Hitri pregled postavitvenih elementov

Pojasnila pogostih polj v `node.nt`:

- `node_id`: enolična številka vozlišča v kopici.
- `worker_core_cnt`: število delovnih jedrov; sistem za vsako delovno jedro dodeli neodvisen dogodkovni krog, dodatno pa pridrža jedro za infrastrukturo, ki obdeluje ozadno pobiranje smeti in tok sprememb.
- `pin_cpu_li`: poljubni seznam pripetih jeder procesorja (npr. `1,2,3,4`), namenjen izolaciji jeder v produkcijskem okolju.
- `keyspace_prefix`: logična predpona ključevskega prostora, skupna vsem pogonom.
- `data_dir`: pot za lokalno trajno shranjevanje objektovkih segmentov in meta podatkov o imenikih.
- `admin_listen`: naslov za preverjanje zdravja, spremljanje metrik in administrativni vmesnik.
- `peer_listen`: naslov za notranji medvozliščni QUIC kanal.
- `consensus`: identifikator kopice `cluster_id`, konsenzni partnerji `consensus_peer_li`, semenske naslove `seed_li`, svetniški seznam `witness_li` in začetno število kosov `shard_count`.
- `tls`: nastavitve varnosti prenosa med odjemalci in vozlišči, vključno z `mode` (`disabled`, `allow`, `require`), `cert`, `key` ter za vzajemno preverjanje med vozlišči `peer_ca_cert`, `peer_cert` in `peer_key`.
- Poljubne vloga datoteki: v isti mapi lahko po potrebi dodajate ali odstranjujete `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` in `mail.nt`.

## Gradnja iz izvorne kode

Če želite binarno datoteko razrezati po vlogah ali sodelovati pri razvoju jedra, v korenu glavnega skladišča inicializirajte in prevedite:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Samostojni gradbeni primer za kombinacijo vlog:

```sh
# Gradnja samo shranjevalne osnove (objekti, ključ-vrednost, konsenz in stiskanje)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Gradnja samo PostgreSQL in S3 prehoda
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Pojasnila o preverjanju delovnega prostora v enem repozitoriju, izvajanju testov po modulih in gradnji brez povezave najdete v dokumentu [Gradnja in testiranje v enem repozitoriju](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Sorodni repozitoriji in dodatno branje

- [Uradna slika na Docker Hubu](https://hub.docker.com/r/anydb/anydb): vnaprej zgrajene sliki za arhitekturi Linux AMD64 in ARM64.
- [Orkestriranje vsebin in vzpostavitev razvojnega okolja z enim ukazom](https://github.com/anydb-run/docker): orkestriranje razvoja na eni napravi in z dvema podatkovnima bazama, referenčno okolje z izvornim PostgreSQLjem ter spletna konzola.
- [Komplet za preizkušanje združljivosti](https://atomgit.com/anydb/compat): celovito preverjanje združljivosti z dejanskimi gonilniki in odprtokodnimi aplikacijami.
- [Delovni prostor za merjenje zmogljivosti](https://atomgit.com/anydb/bench): referenčni testi z obremenitvami YCSB, TPC-H in mešanimi obremenitvami objektnega shranjevanja.
