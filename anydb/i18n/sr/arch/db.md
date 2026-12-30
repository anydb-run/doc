# Слој релационе базе података

Изнад слоја објектног складишта гради се дистрибуирана релациона база података изворно компатибилна са PostgreSQL-ом, која истовремено нуди лаган рад на једној машини и могућност хоризонталног проширења.

## Компатибилност са PostgreSQL-ом

- Компатибилност изворног протокола и екосистема:

  Директно је компатибилан са PostgreSQL-овим линијским протоколом, па се помоћу `psql` и постојећих драјвера за различите језике може безабеањски повезати без преписивања пословног кода.

  Подржава потпуне трансакције, оптимизацију упита, измене табеле уживо и логичку репликацију; осим што може да ради као самостална главна база, може и да се претплати на постојећи ток логичке репликације PostgreSQL-а ради резервне копије, одвајања оптерећења за читање или несметане миграције.

- Уграђени додаци спремни за употребу одмах:

  Следеће често коришћене PostgreSQL-ове додатке преписали смо у Rust-у и директно уградили у енџин, тако да није потребно инсталирати спољне динамичке библиотеке; довољно је извршити `CREATE EXTENSION` да би се омогућили:

  - [pgvector](https://github.com/pgvector/pgvector): складиштење вектора и претрага сличности, за памћење агента и семантичку претрагу.
  - [pg_cron](https://github.com/citusdata/pg_cron): уграђени заказани послови у бази података, који помоћу стандардне Cron синтаксе редовно извршавају SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): нејасно упоређивање текста и претрага сличности на основу триграма.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): уобичајене функције шифровања и дешифровања, као што су хашовање, шифровање и генерисање резимеа лозинки.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): генерисање глобално јединствених идентификатора UUID у више стандардних формата.
  - [citext](https://www.postgresql.org/docs/current/citext.html): тип низа који занемарује разлику између великих и малих слова, често коришћен за адресе е-поште и корисничка имена.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): уклањање акцената из знакова на више језика ради уједињене претраге.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): израчунавање уредничке удаљености низова и сличности у изговору.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): складиштење лаганих скупова парова кључ-вредност у једној колони.

  Поред тога, енџин изворно подржава пунотекстну претрагу на кинеском и другим језицима, а пружа и изворни слој компатибилности за C проширења, тако да се спољни PostgreSQL-ови додаци могу учитати по потреби.

## Енџин за парове кључ-вредност изграђен на објектном складишту

- Дистрибуирани енџин оријентисан ка објектном складишту (видети [SlateDB](https://github.com/slatedb/slatedb)):

  Традиционалне базе података директно записују табеле и индексе у низ локалних датотека, па су ограничене капацитетом једне машине и бројем дескриптора датотека.

  AnyDB, следећи идеју из [SlateDB](https://github.com/slatedb/slatedb), директно гради дистрибуирани LSM енџин на слоју објектног складишта: записи се најпре уносе у дневник преписивања, а након избрисавања података на диск формирају се непроменљиве, уређене датотеке података и спискови верзија, при чему се све трајно чува у слоју објектног складишта.

  У поређењу са традиционалним дистрибуираним базама података са три копије (подаци се чувају у три копије, а свака се засебно и поновљено спаја), директно постављање на слој објектног складишта природно наслеђује предности кодова за елиминацију грешака и прозирну компресију, смањујући заузетост диска за више од половине и уклањајући додатно расипање ресурса за записивање и обраду које доноси спајање више копија.

  Позадинско спајање датотека података и одлагање непотребних података извршавају се само једном, а могу се поверити и засебном процесу `anydb-compactd` распоређеном на јефтиној машини ради асинхроног обављања, без одузимања CPU-а и пропусног опсега диска од онлајн упита.

- Фузија објектног складишта и енџина базе података уклања трошкове удаљених позива:

  У уобичајеним решењима на тржишту која спајају базу података са облачним објектним складиштем, сваки запис дневника на диск или враћање хладних података мора да прође кроз HTTPS позив спољног S3 сервиса, укључујући резолуцију домена, руковање шифровањем, потписну аутентификацију и прослеђивање преко гејтвеја. Један захтев обично траје од 10 до 50 милисекунди, док дуги реп често достиже 50 до 150 милисекунди или више, а учестало записивање доводи и до значајних трошкова позива интерфејса.

  AnyDB спаја објектно складиште и енџин базе података у један систем, потпуно заобилазећи спољни S3 гејтвеј:

  На једној машини или чвору који обједињује рачунање и складиштење, енџин базе података у оквиру истог процеса директно позива слој објектног складишта, без трошкова мрежне серијализације и директно користећи локално NVMe читање и записивање; једно путовање траје у опсегу од 0,1 до 0,5 милисекунди.

  У кластеру са више чворова, чак и при читању и записивању између различитих машина, чворови комуницирају директно преко лагане QUIC бинарне дуготрајне везе (у локалној мрежи се подразумевано користи директан пренос без шифровања уз CRC32C проверу, док се преко јавног интернета по потреби укључује двосмерно TLS шифровање и аутентификација), па повратно путовање у локалној мрежи обично траје око 0,5 до 2 милисекунде.

  Према приближној процени, у поређењу са архитектуром која користи спољно облачно објектно складиште, AnyDB на два кључна пута — синхронизованом записивању трансакционих дневника на диск и враћању хладних података при упитима — обично смањује кашњење од 10 до 50 пута (са неколико десетина милисекунди на мање од милисекунде или на 1 до 2 милисекунде), а истовремено уклања све трошкове спољног објектног складишта на основу броја захтева.

  У YCSB референтном тесту са 8 језгара, медијано кашњење од краја до краја за SQL упите по кључу износи око 0,13 милисекунде, док медијано кашњење при мешовитом оптерећењу читања и записивања износи око 0,86 милисекунде, па укупан одзив приближава ниво локалне базе података.

## Двослојна мешовита кеш меморија и хладно читање по потреби

- Двослојна мешовита кеш меморија са меморијом и локалним диском (видети [foyer](https://github.com/foyer-rs/foyer)):

  Да би се истовремено искористиле ниска цена и неограничен капацитет објектног складишта, као и ниско кашњење локалне базе података, енџин је, следећи [foyer](https://github.com/foyer-rs/foyer), реализовао двослојну мешовиту кеш меморију без закључавања по језгру.

  Први слој користи `S3-FIFO` кеш меморију у меморији, док други слој користи локалну NVMe област за кеширање; филтер учесталости улази само податковне блокове који се поновљено приступају, спречавајући да повремена скенирања великих табела празне врућу кеш меморију.

  Истовремени захтеви за враћање истог податковног блока такође се аутоматски спајају и уклањају дупликати, чиме се спречава колапс кеш меморије изазван губитком врућих података.

- Хладно читање по потреби с фином грануларношћу:

  Када хладни упит не пронађе податке у кеш меморији, није потребно преузимати целу датотеку података.

  Упите по кључу преузимају прецизно одређени опсег од подразаумеваног блока података од 16 KB (подесивог од 4 KB до 64 KB); при првом читању краја хладне датотеке, индекс и филтер враћају се заједно у једном пакету од 64 KB.

  Скенирање опсега аутоматски спаја суседне блокове у непрекидно читање до максимално 1 MB, балансирајући кашњење при хладном покретању и секвенцијалну пропусност.

## Рачунање без стања и гаранције перзистентности

- Računski sloj je bezdržan – skaliranje i povlačenje u bilo kom trenutku, bez opterećenja prilikom pada:

  SQL veznik zadužen za konekcije i izvođenje upita potpuno je bezdržan, ne čuva nikakve trajne podatke lokalno, a čvorovi se mogu dodavati ili uklanjati bilo kada u skladu sa prometom.

  Čvorovi ključ-vrednosti za obračunavanje, koji primenjuju čitanje i pisanje šarada, takođe ne oslanjaju se na lokalni disk za čuvanje autoritativnih podataka: upisni pufer u memoriji i dvonivonski keš predstavljaju samo ubrzavajuće slojeve koje se mogu u bilo kom trenutku odbaciti, a čvor služi šard isključivo putem isključivog prava sa izdacom.

  Negođeno gašenje struje bilo kog računskog čvora, njegovo ubijanje ili direktno isključivanje ne zahteva ni ručno spašavanje ni kopiranje lokalnog diska.

  Po isteku izdataka starog čvora (podrazumevano 15 sekundi, podesivo po potrebi) ili aktivnom prekidu i prenošenju, ostali čvorovi u klastru automatski preuzimaju šard: prvo se u sloju objektnog skladišta atomarno poveća broj ere čime se uspostavlja barijera, direktno odbijajući eventualno ostale kašnjene upise starog čvora i sprečavajući split-brain; zatim se iz objektnog skladišta očitava najnovija lista i ponovo izvršava dnevnik koji nije trajno zapisan, čime se usluga brzo vraća u rad.

- Garancija trajnosti (nula gubitka za potvrđene transakcije):

  Sve potvrde transakcija u relacijskoj bazi podataka – bilo da se radi o jednom ili o više šarada – prisilno prolaze putem sinhronog grupnog potvrđivanja: uprеdne zapisi dnevnika (WAL) više paralelnih transakcija se grupišu u partiju, a obavezno se čeka trajni upis u sloj objektnog skladišta i potvrda, pre nego što se klijentu vrati uspeh potvrde.

  U klastru sa više čvorova, dnevnik se trajno zapisuje kroz višestruku redundansu na donjem nivou; čim klijent primi uspešan `COMMIT`, čak i ako računski čvor padne za jednu milisekundu, potvrđeni podaci se nikada ne gube (nula gubitka podataka), a nepotvrđene transakcije se automatski povlače nakon oporavka od kvara.

  Jedrino ključ-vrednosti na donjem nivou takođe podržava opcioni asinhroni režim trajnog zapisa u batchu, namenjen keširajućim scenarijima koji mogu podneti izuzetno kratak prozor gubitka podataka u interesu ekstremlnog protoka, dok standardne SQL transakcije podrazumevano strogo garantuju sinhroni trajni zapis.

## Implementacija distribuiranih transakcija

- Bez centralnog dodeljivanja vremena i sa viševerzijskim snapšotom:

  AnyDB ne zavisi od nezavisnog centralnog servera za dodeljivanje vremena, izbegavajući centralnu jedinstvenu tačku kvara i dodatni prelaz za očitavanje vremenskih oznaka između čvorova.

  Svaki čvor koristi hibridni logički sat (HLC) za generisanje globalno monotono rastućih vremenskih oznaka verzija; svi podaci se čuvaju viševerzijski po ključu i vremenskoj oznaci, zahtevi za čitanje direktno očitavaju odgovarajuću verziju snapšota, a čitanje i pisanje međusobno ne blokiraju.

- Lokalni upisni pufer i lagani savepoint:

  Izmene tokom izvršavanja transakcije prvo se keširaju u lokalnom overlay sloju, bez kontaminacije donjeg nivoa skladišta pre potvrde.

  Ugneždeni `SAVEPOINT` i lokalni rollback poništavaju samo ključeve izmenjene u toj potranzakciji; trošak je proporcionalan količini izmena u potranzakciji, pogodno za složenu poslovnu logiku i obradu izuzetaka.

- Brz put bez koordinacije za pojedinačni šard:

  Velika većina transakcija u jednoj bazi ili jednom šardu ne zahteva pokretanje složenog potvrđivanja u dve faze.

  Pri potvrđivanju, ako se sve izmene odnose na isti šard, jedrino direktno u šardu serialno validiše konflikt upisa i preduslove, i jednom sinhronim grupnim potvrđivanjem upisuje u dnevnik – atomarno stupa na snagu – bez dodatnih zapisa stanja transakcije niti troška koordinacije između čvorova.

- Potvrđivanje u dve faze između šarada po potrebi:

  Kada jedna transakcija istovremeno menja više šarada, automatski se nadograđuje u potvrdu u dve faze sa glavnim ključem kao jedinom atomarnom tačkom potvrde:

  Prva faza (priprema): paralelno se u sve učesničke šarde upisuju trajni lock namere (sa lokacijom glavnog ključa i vremenom isteka) i privremeni zapisi, sa sinhronim trajnim zapisom; bilo koji šard koji detektuje konflikt odmah prekida i čisti lock namere.

  Druga faza (atomarna potvrda glavnog ključa): u šard gde se nalazi glavni ključ upisuje se potvrđeni status i vremenska oznaka potvrde sa sinhronim trajnim zapisom. Čim ovaj korak uspe, čitava distribuirana transakcija proglašava se atomarno važećom; čak i ako koordinatorov čvor padne u tom trenutku, kasniji zahtevi koji očitaju ostali lock namere automatski će proveriti status glavnog ključa i nastaviti potvrdu ili očistiti istekle lockove.

  Treća faza (važenje na podređenim šardovima): paralelno se lockovi namere na ostalim učesničkim šardovima pretvaraju u zvanične verzije podataka i brišu se zapisi o lockovima.

- Potpuni nivoi izolacije i pesimistički zaključci redova:

  Ugrađena podrška PostgreSQL standardima `READ COMMITTED` (podrazumevano, svaki izraz čita najnoviji potvrđeni snapšot), `REPEATABLE READ` (izolacija na nivou snapšota transakcije) i distribuirani `SERIALIZABLE` (pri potvrdi validira skup čitanja i eru predikata, sprečavajući write skew).

  Istovremeno podržava pesimističke zaključke redova `SELECT ... FOR UPDATE` i `FOR SHARE`; ažuriranje visoko konkurentnih vrućih redova direktno se vrši u redu čekanja za lock, izbegavajući uzaludno optimističko ponavljanje.

## Neograničen broj baza podataka i tabela

U izvirnom PostgreSQL-u, svako stvaranje baze ili tablice zahteva kreiranje novog direktorijuma, više fizičkih datoteka i dupliranje sistemskih kataloga na filesystemu, zauzimajući nekoliko MB diska, značajnu rezidentnu memoriju i brojne file handle; kreiranje desetine hiljada takvih objekata srušiti će čvor.

U AnyDB-u, svaka organizacija, baza podataka i tabela su samo lagani numerički prefiksi u jedinstvenom uređenom ključnom prostoru; svi redovi, indeksi i sistemski katalogi čuvaju se u jedinstvenom ključ-vrednosnom kodiranju.

Kreiranje baza i tabela ne stvara fizičke datoteke, ne dodeljuje nezavisne procese niti fiksne poolove memorije: novi prazan entitet ili prazna baza podataka na disku dodaje samo oko 1 KB metapodataka; nova prazna tabela dodaje samo nekoliko stotina bajtova strukturnih metapodataka.

Metapodaci i blokovi podataka u radu učitavaju se po potrebi, a neaktivni se automatski isključuju. Čak i ako u klastru leže stotine hiljada baza i tabela koje su agenti kreirali i koje dugo spavaju, trošak memorije je gotovo nula kada nema zahteva, uz zahtev se odgovara odmah, a pri naglom skoku posla isti donji mehanizam šardovanja automatski horizontalno skalira.

## Dalji plan

U narednom periodu na istoj platformi proširiće se podrška za Valkey, MariaDB i Oracle protokole.

Ovo nije jednostavno stavljanje više baza podataka u isti proces, već proizilazi iz odvojenog dizajna na donjem nivou:

- Raspodela protokola od skladišta i izvršavanja:

  Objektno skladište, distribuirane transakcije ključ-vrednosti, indeksi, pretraga punog teksta kao i univerzalni SQL plan i izvršilac upita – sve je odvojeno od konkretnih protokol linija baza podataka.

  Za priključanje novog protokola baze podataka dovoljno je implementirati odgovarajući mrežni protokol i adaptaciju sintaksnog dijalekta, direktno koristeći provereno jezgro skladišta i izvršavanja.

- Ujednačena multitenancy i izolacija ključnog prostora:

  Mrežno slušanje, organizaciona izolacija, provera ovlašćenja i realno merenje upotrebe od samog početka dizajna apstrahovani su po tipu jedra; različiti protokoli čuvaju podatke pod nezavisnim prefiksima ključnog prostora, međusobno ne ometajući.

  Kada se u budućnosti aktivira više protokola baza podataka, i dalje je dovoljno održavati jedan klastr skladišta i operativni sistem, bez zasebnog deploy-a i backup-a za svaku bazu.

## Sledeći koraci

- [Runtime funkcija i proširene usluge](./runtime.md): upoznavanje sa bezservernim funkcijama u istom procesu, planiranim zadacima i infrastrukturom za backend sajtova.
- [Otvore i ovlašćenja PostgreSQL](../pg/provision.md): kreiranje organizacija, baza podataka, uloga i aktiviranje ugrađenih ekstenzija.
- [Konekcije i svakodnevno korišćenje](../pg/usage.md): korišćenje `psql`, jezičkih drajvera, vektorske pretrage, planiranih zadataka i upita o računima.
- [Klasterska produkcija](../deploy/cluster.md): deploy klastera sa tri čvora visoke dostupnosti ili sa razdvojenim skladištenjem i obračunavanjem.
