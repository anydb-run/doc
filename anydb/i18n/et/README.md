<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klõpsa ja proovi AnyDB jaotatud andmebaasi" />
    </picture>
  </a>
</p>

# AnyDB

AI ajastul muunduvad andmebaaside peamised kasutajad inimestest intelligentseteks agenditeks.

Üks vestlus, üks ülesanne, üks rakenduse generatsioon – andmebaasid tekivad igal ajal ja kohal ning kasvavad pidevalt.

See piiramatute andmebaaside uus mudel rikub otsestelt traditsioonilised andmebaasiarhitektuurid:

- Valumikroandmebaaside ülekoormus:

  Traditsioonilised andmebaasid jagavad protsesse, jagatud määri ja ühenduste pae instantsi kaupa ning ka tühja käiguga tarbivad suurt määri.

  Lõputute mikubaaside – mis igal ajal luuakse ja pikka aega puhkeseisundis viibivad – ees jääb riistvara puudu ning süda kahaneb.

- Kõrge operaatori keerukus:

  Kui arenduskulud langevad pidevalt, muutub „üks lause üheks veebisaidiks" tavapäraseks.

  Aagentide keskkonna loomine ja võtmete seadistamine on muutunud uueks hoolduskuluks.

  Andmebaasid, objektiladustus, domeenid, sertifikaadid, e-kiri ja ajastatud ülesanded jne. jne.

  Mitmed teenused töötavad iganenult eraldatult, hoolduskulud on kõrged.

- Skaleeritavuse piirangud:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) ja sarnased lahendused on ehitatud SQLite-le ja objektiladustusele; hoolimata kergest stardist on üksiku baasi maht piiratud 10 GB-ga ja kirjutamine toimub üksikpunktist seerias.

  Kui juhuslikult loodud rakendus kohe kogeb liikluse või andmete järsu kasvu, tabab kiiresti arhitektuuri mahtude ja läbilaskevõime piire.

Uus aeg nõuab uut arhitektuuri.

AnyDB on loodud just selleks – ehitatud nullist alates Rust keeles ning spetsiaalselt kujundatud kunstliku intelligentsi ajastule mõeldud kõigikihi aluseks, mis toetab lõputuid andmebaase.

AnyDB = objektiladustus + andmebaas + serverita funktsioonide käitaja + ajastatud ülesanded + e-kirja server + sertifikaatide automaapakkumine + DNS-i lahendus + …

## Arhitektuuri eelised

### Lõputute andmebaaside ja lõputute tabelite toetus

Traditsioonilises andmebaasis tuleb iga uue baasi või tabeli loomisel failsüsteemis luua uus kaust ja mitu füüsilist faili, kopeerida süsteemikatalooge ning hõivata mitu MB kettamahtu ja märkimisväärne hulk mälu ning failikäsitajaid – kümnetuhandeni loomisel sõlm ammendub.

AnyDB-s on iga organisatsioon, andmebaas ja tabel lihtsalt ühtse võtmerauma kergekaaluline numeeritud eesliide – füüsilisi faile ei luua, eraldi protsesse ega fikseeritud mälupuid ei jagata.

Uue tühja organisatsiooni või tühja andmebaasi loomine lisab kettale vaid umbes 1 KB metaandmeid; uue tühja tabeli loomine lisab vaid mõnesada baiti metaandmeid.

Andmed ja metaandmed laaditakse vajadusel ning vabalt seisevad eemaldatakse automaatselt: isegi kui klastris seisab miljoneid agentide loodud ja pikka aega puhkeseisundis olevaid andmebaase ja tabeleid, on mälukulu ilma taotlusteta peaaegu null ning taotluse saabudes reageeritakse koheselt.

### Üks aluskiht katseb täie stacki, vähendades arenduskulusid

Üks pilt hõlmab ühtlasi täieliku veebisaidi tagakontori vajalikke võimekusi – luba vastavalt vajadusele:

- Jaotatud relatsionaalne andmebaas (PostgreSQLiga sobiv, sisseehitatud vektori ja täistekstiga otsinguga)
- S3-ga sobiv objektsalvestus
- Serverita funktsioonide rakenduskeskkond
- Jaotatud ajastatud ülesanded
- E-posti server
- Sertifikaatide automaatne väljaandmine
- Autoritatiivne domeeniresolutsioon

Ei ole enam vaja ühtegi kümnendat välist pilve teenust korduvalt konfigureerida; ühe organisatsiooni ümber on võimalik ühtlustada volitused, kvoodid ja ühe klõpsuga tagasivõtt.

Serverita funktsioonide rakenduskeskkonna, andmebaasimootori ja objektsalvestuse ühendamine samasse protsessi kõrvaldab otseselt teenustevahelise suhtluskoormuse ning toob kaasa märkimisväärse jõudluse tõstuse:

- Mitmesammulise võrgu ja väravakoormuse vabanemine:

  Traditsioonilises pilvearhitektuuris peab funktsioon andmebaasi pärimisel läbima võrgu, TLS-läbirääkimise ja ühenduspaagi lüüsi (samas masinaruumis tavaliselt 1–5 ms, piirkondade vahel või HTTP värava kaudu sageli 10–30 ms); funktsiooni või andmebaasi loe- ja kirjutamiste pilveobjektsalvestusse peab minema HTTPS, signatuuriga autentimine ja väravapoole suunamine (ühel korral 10–50 ms, pikk saba sageli 50–150 ms).

  Üks ainuke äriülekünnine, mis sisaldab vaid mõnda andmebaasi päringut ja ühte või kahte faili lugemist/kirjutamist, kulutab üksnes teenustevaheliste võrgureisi pealt juba mitukümmend kuni sajaga millisekundi.

- Protsessisisesed otseühendused, märkimisväärne lõpust-lõpuni kiirendus:

  AnyDB ühendab sissepõimitatud `workerd` funktsioonide rakenduskeskkonna, andmebaasimootori ja objektsalvestuse samasse protsessi ning jagavad ühist `hio` sündmuselüüki; funktsioonide otse juurdepääs käesoleva sõlme andmebaasile, objektsalvestusele ja sündmuslülidile toimub protsessisiseste kanalite kaudu – null HTTP-d, null lisakrüptograafilisi läbirääkimisi, null välise värava suunamist.

  Käesolevas sõlmes on üksik andmebaasi päring ja objekti loe-/kirjutus langenud 0,1–0,5 ms tasemele (klastris sõlmede vahel sisevõrgu QUIC otseühendus on vaid 0,5–2 ms).

  Traditsioonilise mitmeseenuse kokkupandud arhitektuuri võrreldes on võimalik ühe salvestus- ja andmebaasitsiklingu latentsust vähendada 10 kuni 50 korda; tüüpiliste liidesede ja agentide ülesannete puhul, mis ühes taotluses teevad järjest andmebaasi päringuid, failide lugemist/kirjutamist ning käivitavad tagasiühendusi, saab lõpust-lõpuni reageerimiskiirust tavaliselt tõsta 5 kuni 20 korda, kõrge paralleelsuse korral pikk saba latentsus kitseneb oluliselt.

### Salvestuskulude oluline langus

- Objektsalvestus: paranduskoodid ja kihiline läbipaistev kompressioon

  Traditsioonilise kolmekopega salvestuse nõuab kolmekordset kettamahtu; paranduskoodide puhul piisab 1,5-kordsest (väikeses klastris `2+1`, `4+2`) või isegi 1,25-kordsest (suures klastris `8+2`, `16+4`) – üksnes reductseerimisviisiga säästetakse 50–58% või rohkem kettamahtu.

  Selle peale lisatud puhtas Rustis kirjutatud `mzstd` ja LZ4 kihiline läbipaistev kompressioon võimaldab logi-, JSON- ja tekstiobjektide puhul tavaliselt veel 50–75% säästa (juba kompressioonis olevad audio-, video- ja pildifailid vaadatakse automaatselt vahele, arvutusressursse ei raiska).

- Relatsionaalne andmebaas: märkimisväärne kulude vähenemine võrreldes traditsioonilise PostgreSQL kolme kopega

  Traditsiooniline kõrge kättesaadavusega PostgreSQL kasutab tavaliselt ühe peaprotsessi ja kahe järeleprotsessi kokku kolme kopa kujundist; tabeli andmed, indeksi ja logid peavad kõik olema salvestatud kolmes koobas.

  Samal ajal aktiveerib PostgreSQL vaikimisi ühe väärtuse kompressiooni (TOAST, kasutades `pglz`-i või `lz4`-i) ainult üle 2 KB suuruse väljade kohta; tavalistes äritabelites on paljud väikesed read, lühikesed tekstid ja indeksi lehed põhimõtteliselt kompressioonita.

  AnyDB rakendab tabelitele ja indeksitele andmeblokkide tervikuna kihilist kompressiooni (kuum kiht kasutab LZ4, soe-jahane kiht kasutab kõrgema kompressioonikoefadiga `mzstd`-i, toetades jagatud sõnaraamatut), seejärel kirjutatakse ketta paranduskoodide (1,5-kordne või 1,25-kordne) kaudu, taustal on ühendamine vajalik ainult üks kord.

  Kompressioonikoefadiga ja paranduskoodide eeliste koosmõjul: isegi kui äri sisaldab peamiselt suurt teksti (PostgreSQL on juba käivitanud TOAST-kompressiooni), on kogu kettamaht tavaliselt vaid traditsioonilise kolmekopa kolmandikust viiendikuni; kui peamine sisu on tavalised väikesed read ja mitu indeksi, võib kettamaht langeda isegi viiendikust kümmandikuni.

### Ühe andmebaasi piiri ületamine ja sileda horisontaalse skaleerimise

- Alustamine väga kerge, liikluse järsu suurenemise puhul andmebaasi migratsioonieta:

  AnyDB aluskiht toetub loomupärane jagatud lugude salvestusele.

  Loodud mikrosega andmebaasid laienevad automaatselt šardide ja sõlmte vahel liikluse järsu suurenemise korral, ilma peatamata jagamata ega liikluseta muu mootori vahel.

- Olekust vaba arvutuskiht:

  Kogu püsiv andmestik paikneb objektsalvestuse kihis; arvutussõlmes kohalikus mälus hoitakse ainult kiirendusvaru, mida on igal ajal võimalik ära visata.

  Arvutussõlme saab vastavalt koormusele igal ajal suurendada või vähendada; isegi ootamatu mahaajumise korral pole kohalikku ketta päästmine vajalik – pärast leaseaegumist (vaikimisi 15 sekundit, konfigureeritav vastavalt vajadusele) võtavad teised sõlmed automaatselt üle, commititud tehingute kaotus on null.

- Toetab soojas skaaleerimist:

  Salvestussõlmed ja salvestuspood toetavad kogu teel teenuse seiskamata online laiendamist – seiskamist andme teisaldamiseks või vanade andmete uuesti loomiseks ei ole vaja.

  Näiteks algfaasis on kolme masinaga ehitatud `2+1` salvestuspood; kui andmed kasvavad ja uusi masinaid lisatakse, saab uue poe otse ruumikasutamise säästvamalt `8+2` suhteliga kinnitada – uue poe kaalu suurendamine suunab uued andmed automaatselt uuele poole.

  Kui vanu masinaid on vaja võrgust eemaldada, seat vanale poole kaal 0 – taustaprotsess teisaldab vanad andmed automaatselt kiiruspiiranguga uuele poole, andes kohalikeks lugemiseks ja kirjutamiseks teed; tühjenemise järel saab vana poe ohutult väljaviida.

- Tagakülje kokkupressimine ja online päringud lahutatud:

  Kettakoguselt rasked andmete ühendamine ja jätekogumine saab ära eraldada eraldi odavamateks masinate asünkroonseks käitamiseks, ilma kohalike päringute arvutusjõudu ja ketata laiale liigendamata, tagades kõrge paralleelsuse korral stabiilse latentsuse.

### Omadeveloptud aluskihi rakenduskeskkond ja ühenduse magamine

- Omadeveloptud asünkroonne rakenduskeskkond ja võrguteek:

  Aluskiht toetub omadeveloptud [hio](https://atomgit.com/anydb/hio) peal, hõlmates täielikult asünkroonset ajastamist, failide I/O-d ning TCP, UDP, TLS, HTTP ja QUIC võrgukihi; Linuxis on vaikimisi aktiveeritud `io_uring`, automaatne `epoll`-ühilduvus lisatud.

  Kasutatakse ühe lõnga tuuma kohta arhitektuuri, töölõngad on ühe-ühe seotud CPU tuumadega; iga tuum omab eraldiseisvat sündmuselüüki ja mälupool, kõrvaldades kuumadel radadel tuumade vahelise lukustuse konkurentsi ja kontekstikahveteid.

  11 platvormiülese pärismasina ja 103 mõõdupunkti võrdluses saavutatakse peamiste Rust asünkroonsete täitmisega võrreldes keskmiselt ×1.4 kiirus.

- Suure hulk tühjaoleku ühendused kasutavad peaaegu nulli mälu:

  Linuxis mõõdetult hõivavad 20 000 vaba TCP-ühenduse vaid 311,2 KiB lahtse mälukogu, mis vastab 15 baidile ühenduse kohta.

  Kui ühendus on vaba, vabastab süsteem selle lugemiskirjutusvaru ja tegevuse konteksti, jättes alles vaid väga väikese märgi portidele kuulamiseks – enam mälukulu ei teki.

  Pikaajaliselt vaikide ühenduste sessiooni olek koondatakse ja pakitakse veelgi tihedamalt; vabaks jääv füüsiline mälu koristatakse regulaarselt ja tagastatakse operatsioonisüsteemile.

  Niipea kui klient saadab uue taotluse, ärkab süsteem hetkega üles ja taastab olukorra – äri seda ei tunda.

## Kiire proovimine

Käivita üks sõlme eksemplar püsiva salvestusmahu abil ühe Dockeri käsureaga (asenda parool oma parooliga):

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

Rohkem kohalikku arendamist, tervisekontrolli ja Compose orkestratsiooni leiate [arenduskeskkonnast](./deploy/dev.md); tootmiseks paljale seadmele binääristalatsiooni ja kõrge kättesaadavusega klatri leiate [toote klatri](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` on ette nähtud ainult vaikimisi PostgreSQL parooli määramiseks; S3 objektipäritu juurdepääsuvõtmete inicialiseerimiseks vaadake lehte [Inicialiseerimine ja volitustehaldus](./deploy/init.md).

## Dokumentatsiooni ülevaade

- [Arhitektuuri ülevaade](./arch/overview.md): täiskomplekti kihilise arhitektuuri paigutus, mitmelüüsi haldamine ja iga kihi protsessisisene integratsioon.
- [Objektipäritu kiht](./arch/storage.md): S3-protokoliga ühilduvus, kustutuskodeerimine, kihiline kompressioon, kuumlaienemine, konsensuse suunamine ja toore ketta ottekirjutamine.
- [Relatsioonideandubaasi kiht](./arch/db.md): PostgreSQLiga ühilduvus, objektipõhise salvestuse võtmetekvääri mootor, kassetasemeline vahemälu, olemta arvutamine ja jaotatud tehingud.
- [Funktsioonide ajam ja laiendusteenused](./arch/runtime.md): sisseehitatud `workerd` funktsioonide ajam, jaotatud ajatamistööd, e-post, sertifikaadid ja domeenilahendus.
- [Arenduskeskkond](./deploy/dev.md): Dockeri üksiksõlme kiirkäivitamine, persisteerimise kontroll, mitmeorganisatsiooni haldamine ja Compose'orkestratsioon.
- [Töökeskkonna kobar](./deploy/cluster.md): Linuxi binäripakett ja systemd paigaldamine, kolmesõlmeli kõrge saadavus ning salvestuse ja arvutuse eraldatud kobar.
- [Inicialiseerimine ja volitustehaldus](./deploy/init.md): üksiksõlme parool, kõigi mootorite inicialiseerimine (PostgreSQL ja S3 võtmed) ning juuradministraatori taastamine.
- [Kontrollplani jagunemine ja tokenid](./deploy/control.md): andmebaasi ja HTTP-liideste vaheline jagunemine ning ühtne tokenimudel.
- [PostgreSQLi jagamine ja õigused](./pg/provision.md): mitmeorganisatsiooni mitmeandmebaasi haldamine, rollide volitused ja sisseehitatud laiendused.
- [Objektipäritu jagamine ja paigaldamine](./storage/provision.md): salvestuspangad, juurdepääsuvõtmed, kliendi ühendamine ja veebipõhine laiendamine.
- [Funktsioonide ajami jagamine ja paigaldamine](./fn/provision.md): funktsioonide avaldamine, triggerite käivitamine ja protsessisisene sidumine.
- [Konfiguratsioonifailide viited](./deploy/config.md): `node.nt` ja valikuliste rollide `.nt` failid ning keskkonnamuutujate täielik kirjeldus.
- [Domeenilahendus](./dns/provision.md): volitatud tsoonid ja kirjed, e-posti dünaamilised sünteeskirjed.
- [Sertifikaatide automatiseerimine](./cert/provision.md): ACME automaatne väljastamine ja uuendamine, kuumlaadimine ja mitme otspunkti poole edastamine.
- [E-posti teenus](./mail/provision.md): e-posti domeeni aktiveerimine, DKIM, suunamisedastamine ja saatmisekontod.

## Allikakoodist ehitamine

Kui peate binaari suurust rolli järgi kärpima või osalema tuumatarkvara arendamises, kloneerige otse avatud lähtekoodiga repoo `anydb` ja ehitage seda (paigaldage eelnevalt Rusti tööriistahelk ja [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Kinnitatud versiooni sõltumatu workerd'i laadimine (rakenduse tööruumi sõltuvuste lahutamiseks vajalik)
./sync.js

# Serveri poole (anydbd) ja käsurea tööriista (anydb) ehitamine
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Vaikimisi ehitus sisaldab juba PostgreSQLi, S3-i, objektipäritu, jaotatud võtmetekvääri, konsensuse, ajatamistööde, domeenilahenduse ja e-posti võimetusi; Bazel'i paigaldamine pole vajalik. Kui soovite ka serverlessi funktsioonide ajami (`workerd`) kompileerida, paigaldage Bazel ja lülitage sisse `worker_workerd` funktsioon.

Näited sõltumatuteks ehitusteks rollide järgi:

```sh
# Ehitage ainult salvestuse alus (objektid, võtmearuum, konsensus ja tihendamine)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Ehitage ainult PostgreSQLi ja S3-värav
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Arendamises osalemiseks ja testisüsteemi käitamiseks täitke `./init.sh`, et paigaldada jagatud arendusskriptid, seejärel käitke `./test.sh`; enne ehitamist saate ka kasutada `./sync.js --dry-run`, et eelkontrollida tööruumi kausta. Täiendavaid tööruumi valideerimise, moodulipõhiste testide ja võrguühenduseta ehitamise juhiseid leiate lehelt [Ühe repoo ehitamine ja testimine](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Seotud hoidlad ja lisalugemine

- [Docker Hubi ametlikud kuvapildid](https://hub.docker.com/r/anydb/anydb): Linuxi AMD64 ja ARM64 kahe arhitektuuri eelkoostatud kuvapildid.
- [Konteinerite orkestreerimine ja üheklõpsuga arenduskeskkond](https://github.com/anydb-run/docker): ühe arvuti ja kahe hoidla arendusorkestreerimine, võrdluskeskkond loomuliku PostgreSQLiga ning veebipõhine konsool.
- [Ühilduvuse testkomplekt](https://atomgit.com/anydb/compat): lõpust lõpuni ühilduvuse kontrollimine reaalsete draiverite ja avatud lähtekoodiga rakenduste suhtes.
- [Jõudluse hindamise tööruum](https://atomgit.com/anydb/bench): YCSB, TPC-H ja objektsalvestuse hübriidkoormusega võrdlustestid.
