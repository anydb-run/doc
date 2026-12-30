# Plast relacijskih zbirk podatkov

Nad plastjo objektnega shranjevanja je zgrajena porazdeljena relacijska zbirka podatkov, izvorno združljiva s PostgreSQLom, ki združuje majhno obremenitev posameznega vozlišča s sposobnostjo horizontalnega razširjanja.

## Združljivost s PostgreSQLom

- Izvorna združljivost s protokolom in ekosistemom:

  Neposredno združljiva s klicnim protokolom PostgreSQLa, zato se lahko prek `psql` in obstoječih gonilnikov za različne programe za jezike nemoteno poveže z njimi, ne da bi bilo treba spreminjati poslovno kodo.

  Podpira popolne transakcije, optimizacijo poizvedb, spreminjanje shem v živo in logično replikacijo; poleg samostojnega delovanja kot glavna instanca se lahko naroči tudi na obstoječi tok logične replikacije PostgreSQLa za varnostno kopiranje, razdeljevanje poizvedb samo za branje ali nebolečo migracijo.

- Vgrajeni vtičniki, pripravljeni za takojšnjo uporabo:

  Naslednje pogosto uporabljane vtičnike za PostgreSQL smo prepisali v Rustu in neposredno vgradili v pogon. Zunanje dinamične knjižnice ni treba namestiti – omogočite jih z ukazom `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): shranjevanje vektorjev in iskanje podobnosti, namenjeno spominu inteligenentnih agentov ter semantičnemu iskanju.
  - [pg_cron](https://github.com/citusdata/pg_cron): vgrajene časovno načrtovane naloge v zbirki podatkov, ki s standardno Cron sintakso redno izvajajo ukaze SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): nejasno iskanje besedil in določanje podobnosti na podlagi trigramov.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): pogoste funkcije za šifriranje in dešifriranje, vključno s hasiranjem, šifriranjem in ustvarjanjem kriptografskih povzetkov.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): ustvarjanje globalno edinstvenih identifikatorjev UUID v več standardnih oblikah.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tip znake, ki ne upošteva razlike med velikimi in malimi črkami, pogosto uporabljan za e-poštne naslove in uporabniška imena.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): odstranjevanje diakritičnih znakov v večjezičnih besedilih, kar olajša poenoteno iskanje.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): izračun urejevalne razdalje med nizi in podobnosti njihovega izgovora.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): shranjevanje lahkih zbirk parov ključ–vrednost v eni sami celici.

  Poleg tega pogonski mehanizem izvorno podpira polno besedilno iskanje v kitajščini in drugih jezikih ter ponuja sloj izvorne združljivosti za razširitve v jeziku C, prek katerega je mogoče po potrebi naložiti zunanje vtičnike PostgreSQLa.

## Mehanizem tipa ključ–vrednost, zgrajen na objektnem shranjevanju

- Porazdeljeni mehanizem, zasnovan za objektno shranjevanje (glej [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicionalne zbirke podatkov tabele in indekse neposredno zapišejo kot množico lokalnih datotek, zato so omejene s kapaciteto posameznega računalnika in številom odprtih datotečnih ročej.

  AnyDB sledi pristopu projekta [SlateDB](https://github.com/slatedb/slatedb) in porazdeljeni mehanizem LSM neposredno gradi nad plastjo objektnega shranjevanja: zapisi se najprej zapišejo v dnevnik predhodnega zapisa, po izpisu podatkov na disk pa nastanejo nespremenljive urejene podatkovne datoteke in seznam različic, ki se v celoti shranijo v plast objektnega shranjevanja.

  V primerjavi s tradicionalnimi porazdeljenimi zbirkami podatkov s tremi replikami (kjer se podatki shranijo v treh kopijah, ki se vsakokrat samostojno združujejo), neposredno pisanje v sloj objektnega pomnilnika naravno deduje prednosti kode za odpravljanje napak in prosojnega stiskanja – poraba prostora na disku se zmanjša za več kot polovico, hkrati pa se odpravi tudi dodatno pisanje in poraba obdelovalne moči, ki ju povzročajo večkratna združevanja replik.

  Združevanje podatkovnih datotek in odstranjevanje neuporabnih podatkov v ozadju se izvede le enkrat; lahko se prenese tudi neodvisnemu procesu `anydb-compactd`, ki ga je mogoče namestiti na cenovno ugodnih strojih in asinhrono izvajati, ne da bi zasedal enot za obdelavo ali diskovno pasovno širino, namenjeno poizvedbam v živo.

- Integracija objektnega pomnilnika in podatkovnega pogona odpravi stroške oddaljenih klicev:

  Pogoste rešitve na trgu v slogu »zbirka podatkov + oblak objektnega pomnilnika« pri vsakem zapisu dnevnika na disk ali vračanju hladnih podatkov klicajo zunanjo S3 storitev prek HTTPS, kar vključuje razreševanje imen domen, šifrirno ročevanje, overjanje s podpisom in posredovanje prek brvi – en sam zahtevek običajno zahteva od 10 do 50 milisekund, časi v repu pa pogosto dosegajo od 50 do več kot 150 milisekund. Pogosto pisanje pri tem povzroči tudi znatne stroške klicev API.

  AnyDB objektivno shranjevanje in pogonski mehanizem zbirke podatkov združuje v en sam sistem ter s tem popolnoma zaobide zunanjo povezavo prek prehoda S3:

  Na posameznem vozlišču ali vozlišču z združenimi zmoglostmi za računanje in shranjevanje pogonski mehanizem zbirke podatkov v istem procesu neposredno kliče plast objektnega shranjevanja, brez kakršnih koli stroškov omrežne serializacije, s čimer podatki neposredno potujejo prek lokalnega NVMe; ena sama pot v obe smeri znaša od 0,1 do 0,5 milisekunde.

  V večvozliščnem klasterju vozlišča med seboj komunicirajo prek lahkih trajnih binarnih povezav QUIC, tudi če se branje in pisanje izvajata na različnih strojih (v notranjem omrežju se privzeto prenajeta neposredno brez šifriranja s preverjanjem CRC32C, prek javnega omrežja pa se po potrebi vključi obojestransko šifriranje in preverjanje identitete s TLS); čas potovanja v obe smeri v lokalnem omrežju običajno znaša od 0,5 do 2 milisekunde.

  Po celoviti oceni se v primerjavi z arhitekturo z zunanjim oblakom objektnega pomnilnika v sistemu AnyDB zakasnitev na dveh ključnih poteh – sinhroniziranem zapisovanju transakcijskega dnevnika na disk in vračanju hladnih podatkov pri hladnih poizvedbah – običajno zmanjša od 10- do 50-krat (z nekaj milisekund na submilisekunde oziroma 1 do 2 milisekundi), hkrati pa se v celoti odpravijo stroški zunanjega objektnega pomnilnika na podlagi števila zahtevkov.

  V dejanskem merjenju YCSB na 8 jedrih je mediana končne zakasnitve točkovnih SQL poizvedb približno 0,13 ms, mediana pri mešanih bralno-pisalnih obremenitvah pa približno 0,86 ms – celoten odzivni čas se tako uvršča na raven lokalne zbirke podatkov.

## Dvostopenjska mešana predpomnilna enota in hladno branje po potrebi

- Dvostopenjska mešana predpomnilna enota, ki združuje pomnilnik in lokalni disk (glej [foyer](https://github.com/foyer-rs/foyer)):

  Da bi združila nizke stroške in neomejeno zmogljivost objektnega shranjevanja z nizko zakasnitvijo lokalne zbirke podatkov, je mehanizem po zgledu projekta [foyer](https://github.com/foyer-rs/foyer) implementiral dvostopenjsko mešano predpomnilno enoto brez blokad na posamezno jedro.

  Prva stopnja uporablja predpomnilnik `S3-FIFO` v pomnilniku, druga pa predpomnilnik na lokalnem disku NVMe; frekvenčni filter prepušča na disk le podatkovne bloke, ki se večkrat dostopajo, s čimer prepreči, da bi občasni obsežni pregledi tabel izpraznili vroči predpomnilnik.

  Sočasne zahteve za vračanje istega podatkovnega bloka se samodejno združijo in odstranijo podvajanja, kar prepreči zlom predpomnilnika zaradi izpoda vročih podatkov.

- Podrobno branje hladnih podatkov po potrebi:

  Ko hladna poizvedba ne najde zadetka v predpomnilniku, ni treba prenesti celotne datoteke s podatki.

  Točkovne poizvedbe natančno pridobijo podatke v območju privzetega 16 KB bloka (prilagodljivo od 4 KB do 64 KB). Ob prvem branju konca hladne datoteke se indeks in filtri združeno prenesejo v eni operaciji velikosti 64 KB.

  Obsegovno iskanje sosednje bloke samodejno združi v zaporedno branje z največjo velikostjo 1 MB, s čimer se izravnotežita zakasnitev hladnega zagona in zaporedna prepustnost.

## Brezstanjsko računanje in zagotovilo trajnosti

- Računalniški sloj je brez stanja – razširjanje in krčenje kadar koli, pade brez obremenitve:

  SQL vrata za povezave in izvajanje poizvedb so popolnoma brez stanja; lokalno ne shranjujejo nobenih trajnih podatkov, vozli pa se po prometu kadarkoli zmanjšujejo ali povečevajo.

  Ključ-vrednostni računalniški vozli, ki nosijo branje in pisanje po segmentih, prav tako ne računajo na lokalni disk za shranjevanje avtoritativnih podatkov: pišeči pomnilniški bufer in dvojni predpomnilnik sta samo pospeševalni plasti, ki jih lahko kadar koli zavrzemo; vozli segmente servisira izključno prek izključnih pravic z najemnino.

  Pri nenadnem izklopu, končanem ali neposredno umaknjenem računalniškem vozlu ni potrebe po ročnem reševanju ali kopiranju lokalnega diska.

  Ko najemnina starega vozla poteče (privzeto 15 s, nastavljivo po potrebi) ali se vozlo prostovoljno izklopi za izmenjavo, ostali vozli v clusterju samodejno prevzamejo segment: najprej v plasti predmetnega shranjevanja atomsko povečajo epochno številko in vzpostavijo zavoro, s čimer neposredno zavržemo morebitne zamudne zapisave starega vozla in preprečimo razcep možganov; nato iz predmetnega shranjevanja preberemo najnovejši katalog in predelamo še neizpraznjeni dnevnik, kar omogoči hiter ponovni vstop v storitev.

- Zajem trajnosti (brez izgube posnetih transakcij):

  Posnitve vseh transakcij v relacijski bazi – ne glede na to, ali gre za en sam ali več segmentov – so obvezno usmerjene po poti sinhroniziranega skupinskega posnitve: dnevniki predpisanja več hkrati tekocih transakcij se združijo v sklop in morajo počakati, dokler se trajno zapišejo v plast predmetnega shranjevanja in se prejme potrditev, preden se stranki vrne uspešna posnitva.

  V clusterju z več vozli dnevnik preide skozi večstrodno redundanco na nižji ravni; ko stranka preje uspešno potrditev `COMMIT`, že posneti podatki niso izgubljeni niti, ko se računalniško vozlo izklopi naslednjo milisekundo (brez izgube podatkov), neposneti transakcije pa se po obnovi iz napake samodejno povrne.

  Temeljni ključ-vrednostni pogon ohranja tudi izbirni asinhroni sklopljeni način pisanja na disk, namenjen stategijam vrstilnega tipa, kjer je sprejemljiv zelo kratek okno za izgubo podatkov in se cilja na maksimalen pretok; standardne SQL transakcije privzeto strogo zagotavljajo sinhrono pisanje na disk.

## Izvedba porazdeljenih transakcij

- Brez centralnega urjenja in večverzijskih posnetkov:

  AnyDB ne odvisuje na ločeni centralni urjni strežnik, s čimer se izogiba centralni točki okvare in dodatnim kroženjem med vozli za pridobitev časovnih žigov.

  Vsako vozlo uporablja hibrično logično uro (HLC) za generiranje globalno naraščajočih verskih časovnih žigov; vsi podatki se hranijo v več verzijah s ključem in časovnim žigom, bralne zahteve pa neposredno preberejo ustrezno verzijo posnetka, brez medsebojnega blokiranja branja in pisanja.

- Lokalni pišeči bufer in lahkotne točke shranjevanja:

  Spremembe med izvajanjem transakcije najprej se shranijo v lokalni prekrivni plast, ki spodnje plasti shranjevanja pred posnetjem ne onesnažijo.

  Gnezdenje `SAVEPOINT` in lokalni povrat prekliceta samo spremembe, ki jih je naredila podtransakcija sama; strošek je sorazmeren količini sprememb v podtransakciji, kar je primerno za kompleksno poslovno logiko in ravnanje z izjemami.

- Hitra pot brez usklajevanja za en sam segment:

  Prevelika večina transakcij z eno samo bazo ali enim segmentom ne zahteva zagona kompleksne dvofazne posnitve.

  Če se ob posnitvi vse spremembe ujemajo z enim in istim segmentom, pogon neposredno znotraj segmenta zaporedno preveri pišeče konflikte in predpogoje; en sam sklop sinhroniziranega pisanja v dnevnik atomsko zahteva vstop, brez dodatnih posredkov stanja transakcije in brez stroškov medvoznega usklajevanja.

- Dvofazna posnitva prek več segmentov po potrebi:

  Ko transakcija hkrati spreminja več segmentov, se samodejno dvigne v dvofazno posnitvo z glavnim ključem kot edino atomsko točko posnitve:

  Prva faza (priprava): hkrati v vse udeležene segmente zapišemo trajne namenske ključavnice (zabeležimo lego glavnega ključa in rok zapadlosti) ter odložene zapiske in sinhrono zapišemo na disk; če katerikoli segment zazna konflikt, se takoj prekine in se počistijo namenske ključavnice.

  Druga faza (atomska posnitva glavnega ključa): v segment, kjer leži glavni ključ, zapišemo posneto stanje in časovni žig posnitve ter sinhrono zapišemo na disk. Ko ta korak uspe, je celotna porazdeljena transakcija uradno atomska in zahtevana; tudi, ko koordinacijsko vozlo odpove, bodo naslednje zahteve, ki najdejo preostale namenske ključavnice, samodejno izvedle preverjanje stanja glavnega ključa in nadaljevale posnitvo ali očistile zapadle ključavnice.

  Tretja faza (zahtevanje na stranskih segmentih): hkrati pretvorimo namenske ključavnice v drugih udeleženih segmentih v uradne verzije podatkov in počistimo zapise ključavnic.

- Celovite ravni ločenosti in pesimistične vrstne ključavnice:

  Samodejno podpira standard PostgreSQL: `READ COMMITTED` (privzeto – vsaka izjava prebere najnovejši posneti posnetek), `REPEATABLE READ` (ločenost posnetka na ravni transakcije) in porazdeljeno `SERIALIZABLE` (ob posnitvi preveri berljivo množico in epoho predikatov, da prepreči pišeči skok).

  Podprt so tudi pesimistične vrstne ključavnice `SELECT ... FOR UPDATE` in `FOR SHARE`; posodobitve gorih vrst z visoko tekmovalnostjo se neposredno postavijo v vrsto za ključavnicami, s čimer se izognemo praznemu vrtenju optimističnih ponovitev.

## Neomejene baze in neomejene tabele

V izvornem PostgreSQLu vsaka novo zgrajena baza ali tabela zahteva ustvarjanje novega imenika, več fizičnih datotek in kopiranje sistemskih katalogov; zasede več MB prostora na disku ter opazno količino trajnega pomnilnika in datotečnih ročic, ob desettisoč vrst pa zahteva zahteva zahteva.

V AnyDB je vsak organizem, baza in tabela samo lahka numerična predpona v enotnem urejenem ključevem prostoru; vse vrstne podatke, indekse in sistemske kataloge hranimo v enotnem ključ-vrednostnem kodiranju.

Zgradba baze in tabele ne ustvarja fizičnih datotek ne dodeli ločenega procesa ali fiksnega pomnilniškega bazena: novo zgrajen prazen organizem ali prazna baza na disku zasede le približaj 1 KB metapodatkov; novo zgrajena prazna tabela doda le nekaj stotičih bajtov tabličnih metapodatkov.

Metapodatki in podatkovni bloki v delovanju se napolnijo po potrebi in se v praznem času samodejno odvržejo. Tudi, ko v clusterju leži milijonov baze in tabel, ki so jih ustvarili pametni agent in so dolgo časa v stanju mirovanja, je ob odsotnosti zahtev obremenitev pomnilnika skoraj nič, ob zahtevi pa se odgovori takoj; ob vrhunskem prometu ista temeljna mehanika segmentacije samodejno vodoravno razširi sistem.

## Dolgoročni načrti

Naprej bomo na isti osnovi razširili podporo protokolom Valkey, MariaDB in Oracle.

Ne gre za preprosto stiskanje več baz v isti proces, temveč izhaja iz razvezane oblikovanja na nižji ravni:

- Razveza protokola in izvajanja shranjevanja:

  Predmetno shranjevanje, porazdeljeni transakcijski ključ-vrednostni podatki, indeksi, iskanje po celotnem besedilu ter splošni načrtovalnik in izvajalnik SQL poizvedb – vse je razvezano od konkretnega žičnega protokola baze.

  Priklop novega protokola baze zahteva le izvedbo ustreznega omrežnega protokola in prilagoditve sintaktične variante ter neposredno izkorišča preverjeno jedro shranjevanja in izvajanja.

- Enotna večstanarska ločenost in ločenost ključevih prostorov:

  Omrežno poslušanje, ločitev organizmov, preverjanje dovoljenj in meritve uporabe v realnem času so od začetka oblikovanja abstrahirani glede na vrsto pogona; različni protokoli podatke hranijo v ločenih predponah ključevih prostorov, brez medsebojnega motenja.

  Ko bomo v prihodnosti omogočili več protokolov baz, bo treba vzdrževati le isti cluster shranjevanja in operativni sistem, brez ločenega namestitve in varnostnih kopij za vsako bazo.

## Naslednji koraki

- [Pogonsko okolje za funkcije in razširitvene storitve](./runtime.md): spoznajte funkcije brez strežnika v istem procesu, razporejene naloge in infrastrukturno ozadje spletnih mest.
- [Ustvarjanje in dovoljenja PostgreSQL](../pg/provision.md): ustvarjanje organizmov, baz, vlog in omogočanje vgrajenih razširitev.
- [Povezovanje in vsakdanja uporaba](../pg/usage.md): uporaba `psql`, jezikovnih gonilnikov, vektorskega iskanja, razporejenih nalog in vpraševanjih računov.
- [Online cluster](../deploy/cluster.md): namestitev tri-voznega visoko zanesljivega ali clusterja z razdeljenim shranjevanjem in izračunom.
