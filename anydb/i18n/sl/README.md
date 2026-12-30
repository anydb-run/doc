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

  Pred neskončno množico mikrobaz podatkov, ki jih lahko kadarkoli ustvarimo in dolgočasi spijo v mirovanju, strojna oprema ne zmore več.

- Visoka kompleksnost upravljanja:

  Z nenehnim zniževanjem stroškov razvoja je »ustvarjanje spletnega mesta z enim stavkom« postalo običajno.

  Ustvarjanje okolij in konfiguriranje ključev za inteligentne agente postajata nov strošek upravljanja.

  Podatkovne zbirke, shrambe objektov, domene, certifikati, e-pošta, časovno določene naloge in tako naprej.

  Več storitev deluje ločeno, zato so stroški vzdrževanja visoki.

- Omejena razširljivost:

  Rešitve, kakršna je [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), temeljijo na SQLiteju in shrambi objektov. Čeprav so zlahka začeti, ima posamezna zbirka zgornjo mejo prostora le 10 GB, zapisovanje pa omejuje tudi zaporedno obdelovanje na eni sami točki.

  Če promet in količina podatkov kakšne naključno ustvarjene aplikacije nenadoma močno narasteta, ta hitro naleti na arhitekturne omejitve prostora in pretočnosti.

Nova doba zahteva novo arhitekturo.

AnyDB je bil ustvarjen prav z namenom – zgrajen od temeljev v jeziku Rust, predstavlja celovito podlago za neskončne baze podatkov v dobi umetne inteligence.

AnyDB = shramba objektov + podatkovna zbirka + izvajalnik funkcij brez strežnika + časovno določene naloge + e-poštni strežnik + samodejno pridobivanje certifikatov + razreševanje domen + …

## Prednosti arhitekture

### Podpora za neskončne baze podatkov in neskončno število tabel

Tradicional

V AnyDB je vsaka organizacija, baza podatkov in tabela le lahka številčna predpona v enotnem prostoru ključev – ne ustvarja se fizičnih datotek, ne dodeljuje pa ločenih procesov ali fiksnih pomnilniških sklopov.

Ustvaritev prazne organizacije ali prazne baze podatkov na disku poveča metapodatke le za približno 1 KB; ustvaritev prazne tabele le za nekaj sto bajtov.

Podatki in metapodatki se nalagajo po potrebi, neaktivni pa se samodejno odstranijo: tudi če v klasterju mirujejo milijoni baz podatkov in tabel, ki so jih agenti ustvarili in so dolgo časa neaktivne, je poraba pomnilnika brez zahtev skoraj nič, ob zahtevi pa se sistem odzove takoj.

### Ena sama osnova pokriva celoten tehnološki sklad in zmanjšuje stroške vzdrževanja

Ena sama slika združuje vse zmogljivosti, ki jih potrebuje zaledni del celotnega spletnega mesta, in jih je mogoče omogočiti po potrebi:

- Porazdeljena relacijska baza podatkov (združljiva s PostgreSQLjem, z vgrajenim vektorskim in polnim besedilnim iskanjem)
- Valkey: branje in zapisovanje ključev in vrednosti, skripti Lua ter samočitne replike (omogočeno po potrebi)
- Objektovna shramba, združljiva s S3
- Brezstrežniško izvajalno okolje za funkcije
- Porazdeljene časovno načrtovane naloge
- E-poštni strežnik
- Samodejno pridobivanje certifikatov
- Avtoritativno razreševanje domen

Ni več treba večkrat nastavljati ključev med več kot desetimi zunanjimi oblak storitvami; za posamezno organizacijo lahko enotno določate pooblastila, omejitve in jih z enim klikom prekličete.

Združitev brezstrežniškega izvajalnega okolja za funkcije, pogona baze podatkov in objektovne shrambe v isti proces neposredno odpravi stroške komunikacije med storitvami in prinese občutno izboljšanje zmogljivosti:

- Odprava stroškov več omrežnih preskokov in prehodov:

  V tradicionalni oblakovni arhitekturi funkcija za poizvedbo v bazo podatkov prek omrežja opravi TLS-jev ročaj in proksijo sklopa povezav (v isti podatkovni sobi običajno 1 do 5 ms, med regijami ali prek HTTP prehodov pogosto 10 do 30 ms); branje in zapis v objektovno shrambo v oblaku pa zahtevata še HTTPS, podpisano avtentikacijo in preusmerjanje prek prehodov (10 do 50 ms na operacijo, v repni porazdelitvi pogosto 50 do 150 ms).

  Če ena poslovna zahteva vsebuje le nekaj poizvedb v bazo in eno ali dve operaciji branja ali zapisa datotek, že omrežna potovanja med storitvami porabijo od nekaj deset do sto ali več milisekund.

- Neposredna povezava znotraj procesa, občutno pospešitev od začetka do konca:

  AnyDB vgrajeno brezstrežniško izvajalno okolje `workerd`, pogon baze podatkov in objektovno shrambo združi v isti proces in deli s skupnim ciklom dogodkov `hio`; funkcije dostopajo do baze podatkov, objektovne shrambe in sprožilcev dogodkov na istem vozlišču neposredno po notranji procesni poti, brez HTTP-ja, brez dodatnih šifrirnih ročajev in brez zunanje preusmeritve prek prehodov.

  Posamezna poizvedba v bazo in branje oziroma zapis objektov na istem vozlišču pade na raven 0,1 do 0,5 ms (tudi neposredna povezava QUIC med vozlišči v klasterju traja le 0,5 do 2 ms).

  V primerjavi s tradicionalno arhitekturo, sestavljeno iz več storitev, se zakasnitev posamezne komunikacije s shrambo in bazo podatkov lahko zmanjša od 10- do 50-krat; pri tipičnih vmesnikih in nalogah agentov, ki v eni zahtevi zaporedoma poizvedujejo bazo, berejo in zapisujejo datoteke ter sprožajo povratne klice, se hitrost odziva od začetka do konca običajno poveča od 5- do 20-krat, repna zakasnitev pri visoki sočasnosti pa se močno skrči.

### Močno zmanjšani stroški shranjevanja

- Objektovna shramba: erazijski kodi z večplastnim prosojnim stiskanjem

  V primerjavi s tradicionalnimi tremi kopijami, ki zahtevajo trikrat toliko prostora na disku, erazijski kodi potrebujejo le 1,5-krat toliko (pri majhnih klasterjih `2+1`, `4+2`) ali celo 1,25-krat toliko (pri velikih klasterjih `8+2`, `16+4`), kar že samo z odvečnostjo prihrani od 50 % do več kot 58 % prostora.

  Če temu dodamo še večplastno prosojno stiskanje `mzstd` in LZ4, implementirano v čistem Rustu, lahko pri dnevnikih, datotekah JSON in besedilnih objektih prihranimo še 50 % do 75 % (že stisnjene zvočne in video datoteke ter slike se samodejno izpustijo, zato se računska moč ne zapravlja).

- Relacijska baza podatkov: občutno znižanje stroškov v primerjavi s tradicionalnimi tremi kopijami PostgreSQLja

  Visoko razpoložljiv PostgreSQL se običajno namesti z enim vodilnim in dvema podrejenima vozliščem, torej z tremi kopijami, pri čemer se podatki tabel, indeksi in dnevniki shranijo v vseh treh kopijah.

  Hkrati PostgreSQL privzeto stisne posamezno vrednost (TOAST, s `pglz` ali `lz4`) le pri velikih poljih, večjih od 2 KB, medtem ko se v običajnih poslovnih tabelah številne majhne vrstice, kratka besedila in indeksne strani večinoma ne stisnejo.

  AnyDB tabele in indekse večplastno stisne kot celote po podatkovnih blokih (vroča plast uporablja LZ4, topla in hladna plast pa `mzstd` z višjo stopnjo stiskanja, ki podpira tudi skupne slovarje), nato jih z erazijskimi kodi (1,5- ali 1,25-krat toliko prostora) shrani na disk, ozadje pa mora opraviti le eno združitev.

  Zaradi skupnega učinka stiskanja in erazijskih kodov je skupna poraba prostora na disku, tudi če poslovni podatki prevladujejo s dolgim besedilom (PostgreSQL že uporablja stiskanje TOAST), običajno le od tretjine do petine prostora, ki ga zahtevajo tradicionalne tri kopije; če prevladujejo običajne majhne vrstice in številni indeksi, se lahko poraba zmanjša celo na petino do desetino.

### Preseganje meja posamezne zbirke podatkov in gladko horizontalno razširjanje

- Zelo lahki začetek brez selitve podatkov ob porastu obsega:

  AnyDB je v osnovi zasnovan na porazdeljeni shrambi, razdeljeni na fragmente.

  Mikroknjižnice, ustvarjene na hitro, se ob nenadnem porastu prometa samodejno razširijo med fragmente in vozlišča, brez izklopa zaradi razdelitve ali selitve med različnimi pogonskimi mehanizmi.

- Brezstanjska računska plast:

  Vsi trajni podatki so shranjeni v objektovni shrambi, lokalno na računskih vozliščih pa ostane le pospeševalni predpomnilnik, ki ga je mogoče kadar koli zavreči.

  Računska vozlišča je mogoče glede na promet kadarkoli dodajati ali odstranjevati; tudi ob nenadnem izpadu ni treba reševati lokalnega diska, po izteku najemne dobe (privzeto 15 s, nastavljivo po potrebi) pa druga vozlišča samodejno prevzamejo nalogo, pri čemer se ne izgubi nobena že potrjena transakcija.

- Podpora vročemu razširjanju zmogljivosti:

  Shrambna vozlišča in shrambne skupine podpirajo online razširjanje brez prekinitve storitev, brez izklopa zaradi prenašanja podatkov ali ponovne gradnje starih podatkov.

  Na primer, če v začetni fazi s tremi stroji ustvarite shrambno skupino `2+1`, lahko ob rasti podatkov in nakupu novih strojev neposredno namestite novo skupino z varčnejšim razmerjem `8+2`; z zvišanjem uteži nove skupine novi podatki samodejno tečejo vanjo.

  Ko staro strojno opremo umaknete iz uporabe, utež stare skupine znižate na 0; ozadje nato samodejno omeji hitrost prenašanja starih podatkov v novo skupino in jim odstopi prednost pred spletnimi branji in zapisi, po popolnem prenosu pa staro skupino varno umaknete.

- Ločevanje združevanja v ozadju od poizvedb v živo:

  Združevanje podatkov in odstranjevanje neuporabnih podatkov, ki močno obremenjujeta disk, je mogoče prenesti na ločene poceni stroje in jih izvajati asinhrono, tako da ne zasedata računske moči in pasovne širine diska za spletne poizvedbe, kar zagotavlja stabilno zakasnitev tudi pri visoki sočasnosti.

### Lastni osnovni časovni prostor in mirovanje povezav

- Lastni asinhroni časovni prostor in omrežne knjižnice:

  Osnova je lastni [hio](https://atomgit.com/anydb/hio), ki v celoti zajema asinhrono načrtovanje, vhodno-izhodno delo z datotekami ter omrežne zbirke TCP, UDP, TLS, HTTP in QUIC; na Linuxu privzeto uporablja `io_uring` in se samodejno ujema z `epoll`.

  Uporablja arhitekturo z enim vlaknom na jedro; delovna vlakna so ena na eno vezana na jedra CPU-ja, vsako jedro pa ima izključno svoj cikel dogodkov in svoj pomnilniški sklop, kar odpravi tekmovanje za zaklep med jedri in menjave konteksta na kritičnih poteh.

  V primerjavi na 11 resničnih strojih z različnimi platformami in 103 merilnih primerih je v povprečju 1,4-krat hitrejše od vodilnih asinhronih tekalnih okolij v Rustu.

- Ogromno število neaktivnih povezav skoraj ne zaseda pomnilnika:

  Meritve na Linuxu kažejo, da 20.000 neaktivnih povezav TCP porabi le 311,2 KiB prostora kopice, kar znaša 15 B na povezavo.

  Ko povezava postane neaktivna, sistem sprosti njeno predpomnilnico za branje in zapis ter izvajalni kontekst, pri čemer ohrani le minimalno oznako za poslušanje vrat, zato ne porablja več nepotrebnega pomnilnika.

  Pri povezavah, ki so dolgo časa neaktivne, se stanje seje dodatno centralizirano zapakira; sproščen fizični pomnilnik se redno ureja in vrne operacijskemu sistemu.

  Ko odjemalec pošlje novo zahtevo, sistem takoj prebudi in obnovi stanje; za poslovni del ostane neopazno.

## Hitri začetek

Z eno samo ukazno vrstico v Dockerju zaženite enovozliščno instanco s trajnim pogonom (geslo nadomestite s svojim geslom):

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

Več o lokalnem razvoju, preverjanju zdravja in orkestraciji s Compose najdete v [razvojnem okolju](./deploy/dev.md); o namestitvi binarnih datotek na gole strežnike v proizvodnem okolju in visoko razpoložljivih klasterjih pa v [spletnem klasterju](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` se uporablja izključno za nastavitev privzetega gesla PostgreSQL; če želite hkrati inicializirati dostopni ključ za shrambo objektov S3, si oglejte [Inicializacija in upravljanje poverilnic](./deploy/init.md).

## Navigacija po dokumentaciji

- [Pregled arhitekture](./arch/overview.md): razvrstitev celotnega tehnološkega nabora po plasteh, upravljanje več najemnikov in mehanizmi integracije posameznih plasti v istem procesu.
- [Plast shrambe objektov](./arch/storage.md): združljivost s protokolom S3, kode za odpravljanje napak, večstopenjsko stiskanje, vroče povečevanje zmogljivosti, konsenzno usmerjanje in neposredno pisanje na surove diske.
- [Plast relacijske zbirke podatkov](./arch/db.md): združljivost s PostgreSQL, ključ-vrednostni motor za shrambo, usmerjeno v objekte, dvostopenjski predpomnilnik, računalništvo brez stanja in porazdeljene transakcije.
- [Časovni izvajalec funkcij in razširitvene storitve](./arch/runtime.md): vgrajen časovni izvajalec funkcij `workerd`, porazdeljene časovne naloge, elektronska pošta, certifikati in razreševanje domen.
- [Razvojno okolje](./deploy/dev.md): hitri zagon enega vozlišča z Dockerjem, preverjanje trajnega shranjevanja, upravljanje več organizacij in orkestracija s Compose.
- [Produkcijski klaster](./deploy/cluster.md): namestitveni paketi v obliki binarnih datotek za Linux in namestitev s systemd, visoka razpoložljivost na treh vozliščih ter klaster z ločenim shranjevanjem in izračuni.
- [Inicializacija in upravljanje poverilnic](./deploy/init.md): geslo za eno vozlišče, inicializacija vseh mehanizmov (PostgreSQL in S3 ključi) ter obnovitev skrbniškega računa.
- [Delitev nalog v nadzorni ploskvi in žetoni](./deploy/control.md): delitev nalog med podatkovno zbirko in vmesnikom HTTP, avtorizacija izvornih vlog ter enoten model žetonov.
- [Vzpostavitev in dovoljenja PostgreSQL](./pg/provision.md): upravljanje več organizacij in več baz podatkov, dodeljevanje vlog ter vgrajene razširitve.
- [Vzpostavitev in avtorizacija Valkeyja](./valkey/provision.md), vključno s [povezovanjem ter branjem in zapisovanjem](./valkey/usage.md), [izvajanjem skriptov Lua](./valkey/lua.md), [samočitnimi replikami](./valkey/replica.md) in [povpraševanjem o porabi](./valkey/metering.md).
- [Vzpostavitev in namestitev shrambe objektov](./storage/provision.md): skladiščne skupine, dostopni ključi, povezovanje odjemalcev in online povečevanje zmogljivosti.
- [Vzpostavitev in namestitev časovnega izvajalca funkcij](./fn/provision.md): objavljanje funkcij, klici sprožilcev in notranje povezovanje procesa.
- [Referenca konfiguracijskih datotek](./deploy/config.md): celovita pojasnila za datoteko `node.nt`, datoteke `.nt` posameznih izbirnih vlog in spremenljivke okolja.
- [Razreševanje domen](./dns/provision.md): avtoritativna območja in zapisi ter dinamično ustvarjanje zapisov za elektronsko pošto.
- [Avtomatizacija certifikatov](./cert/provision.md): samodejno izdajanje in obnavljanje certifikatov prek ACME, vroče nalaganje ter pošiljanje na več končnih točk.
- [Storitev elektronske pošte](./mail/provision.md): vzpostavitev domene za elektronsko pošto, DKIM, preusmerjanje pošiljanja in računi za pošiljanje.

## Gradnja iz izvorne kode

Če želite zmanjšati velikost binarne datoteke glede na vlogo ali sodelovati pri razvoju jedra, lahko neposredno klonirate odprtokodno skladišče `anydb` in ga sestavite (predhodno namestite orodno verigo Rust in [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Prenesite samostojni workerd z določeno različico (potreben za razčlenjevanje odvisnosti delovnega prostora aplikacije)
./sync.js

# Sestavite strežniško komponento (anydbd) in ukazno vrstico (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Privzeta sestava že vključuje PostgreSQL, S3, shrambo objektov, porazdeljeni ključ-vrednostni mehanizem, konsenz, časovne naloge, razreševanje domen in elektronsko pošto, zato Bazel ni treba namestiti. Če želite vključiti tudi brezstrežniški časovni izvajalec funkcij (`workerd`), po namestitvi Bazel omogočite značilnost `worker_workerd`.

Samostojni gradbeni primer za kombinacijo vlog:

```sh
# Gradnja samo shranjevalne osnove (objekti, ključ-vrednost, konsenz in stiskanje)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Gradnja samo PostgreSQL in S3 prehoda
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Če želite sodelovati pri razvoju in zagnati testni komplet, izvedite `./init.sh` za namestitev skupnih razvojnih skriptov, nato pa zaženite `./test.sh`; pred sestavljanjem lahko za predhodno preverjanje delovnega imenika uporabite tudi `./sync.js --dry-run`. Več informacij o preverjanju delovnega prostora, testiranju po modulih in sestavljanju brez povezave najdete v [Sestavljanje in testiranje v enem skladišču](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Sorodni repozitoriji in dodatno branje

- [Uradna slika na Docker Hubu](https://hub.docker.com/r/anydb/anydb): vnaprej zgrajene sliki za arhitekturi Linux AMD64 in ARM64.
- [Orkestriranje vsebin in vzpostavitev razvojnega okolja z enim ukazom](https://github.com/anydb-run/docker): orkestriranje razvoja na eni napravi in z dvema podatkovnima bazama, referenčno okolje z izvornim PostgreSQLjem ter spletna konzola.
- [Komplet za preizkušanje združljivosti](https://atomgit.com/anydb/compat): celovito preverjanje združljivosti z dejanskimi gonilniki in odprtokodnimi aplikacijami.
- [Delovni prostor za merjenje zmogljivosti](https://atomgit.com/anydb/bench): referenčni testi z obremenitvami YCSB, TPC-H in mešanimi obremenitvami objektnega shranjevanja.
