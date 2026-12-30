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

  Lõputute mikroandmebaaside vastu, mis tekivad igal ajal ja puhkavad pikka aega, ei kattu ei riistvara ega arved.

- Kõrge operaatori keerukus:

  Kui arenduskulud langevad pidevalt, muutub „üks lause üheks veebisaidiks" tavapäraseks.

  Aagentide keskkonna loomine ja võtmete seadistamine on muutunud uueks hoolduskuluks.

  Andmebaasid, objektiladustus, domeenid, sertifikaadid, e-kiri ja ajastatud ülesanded jne. jne.

  Mitmed teenused töötavad iganenult eraldatult, hoolduskulud on kõrged.

- Skaleeritavuse piirangud:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) ja sarnased lahendused on ehitatud SQLite-le ja objektiladustusele; hoolimata kergest stardist on üksiku baasi maht piiratud 10 GB-ga ja kirjutamine toimub üksikpunktist seerias.

  Kui juhuslikult loodud rakendus kohe kogeb liikluse või andmete järsu kasvu, tabab kiiresti arhitektuuri mahtude ja läbilaskevõime piire.

Uus aeg nõuab uut arhitektuuri.

AnyDB loodi just selleks, ehitatud nullist alates Rust keeles.

## Tehniline arhitektuur

AnyDB = objektiladustus + andmebaas + serverita funktsioonide käitaja + ajastatud ülesanded + e-kirja server + sertifikaatide automaapakkumine + DNS-i lahendus + …

### Objektiladustuse kiht

Oleksalvestuse kiht on kogu süsteemi püsivuse alus. Võrdsete sõlmude arhitektuur võimaldab konsensust saavutada ilma väliste teenusteta; andmed salvestatakse korrigeeriva kodeeringu ja kihtse läbipaistva kompressiooni abil ning toetakse pausita online sooju laiendamist.

#### S3 protokoli ühilduvus

- Standardliidesed on kohe kasutuskõlblikud:

  Väljapoole natiivne S3 protokoli ühilduvus: allkirastatud autentimine, mitmeosast üleslaadimine, versioonihaldus, serveripools kriptsioon, juurdepääsustrateegiad, piiridevaheline konfiguratsioon ja elutsükli automaatne aegumise puhastus.

  Olemasolevad S3 kliendid ja tööriistad kõigis keeltes ühenduvad otse muudatusteta.

- Väikeste ja suurte objektide ühtne optimeerimine:

  Väikesed objektid pakitakse kirjutamise eel automaatselt kokku ja liidetakse, vältides tohutult paljude väikeste failide indeksi ülekoormamist; suured objektid kasutavad vooltlikku lugemist ja kirjutamist, ilma kogu faili mäll puhverdamata.

  Kaustate ja objektide metandmed taaskasutavad jaotatud võtme-väärtuse kiht; tegelikk andmeblokid kirjutatakse otse objektiladustuse kihti.

#### Paranduskoodi salvestus

- Lõikuv seadistamine vastavalt klastrile:

  Paranduskood jagab andmepakki `K` andmeblokki, arvutab `M` kontrollblokki – kokku `K+M` fragmendist – ja jaotab need eri sõlmede või ketaste peale.

  Sõltumata sellest, kas kahjustatud on andmekillud või kontrollkillud, kui korraga on rikutud mitte rohkem kui `M` tükki, on algne andmed täielikult taastatav mis tahes ülejäänud `K` kildust.

  Näiteks `2+1` annab kokku 3 fragmendit – ühe kaotus taastub ülejäänud kahest; `4+2` annab 6 fragmenti – kahe samaaegse kaotuse korral on taastamine endiselt võimalik.

  Ühe sõlme vaikimisi otsekirjutus (`1+0`), zero lisakordust.

  Mida rohkem sõlmi kodus, seda enam kontrollkilde saab jagada suurema hulgale andmekilde, alandades üksiku efektiivse salvestuse maksumust.

  3 sõlme väikese kodus saab seada `2+1` kujule, mis vajab ainult 1,5 korda rohkem ruumi, säästes 50% ketta võrreldes kolme koopiaga; 6 või rohkem ketta puhul saab seada `4+2` kujule, mis sama 1,5-kordse ruumiga talub kahe ketta samaaegset rikke; 10 või rohkem ketta suure kodus saab seada `8+2` või `16+4` kujule, mis vajab ainult 1,25 korda rohkem ruumi, säästes kolme koopia võrreldes üle 58% ketta.

- Aeglaste ketaste ümberminek ja samaaegne lugemine:

  Süsteem jälgib reaalajas iga ketta seisundit ning vältib aeglasi või rikkega kettaid automaatselt.

  Lugemisel võetakse mitmelt ketalt andmeid parallsel ning kui on kokku toodud `K` kildi, taastatakse täielikud andmed kohe, ilma et üks aeglane kett aeglustaks üldist reaktsiooniaega.

- Taustal iseendane parandus ja automaatne teeandmine:

  Taustal toimub perioodiline kontroll, mis parandab või taastab kahjustatud või puuduvaid andmefragmente.

  Kui tuvastatakse, et elus andmevoog on koormatud, lülitab isearenduse ülesanne oma kiiruse automaatselt alla, et mitte äri liikluse laiust ära võtta.

#### Kihistatud läbipaistev kompressioon

- Kuum/külm kihtide kompressioon:

  Aluskorruses on integreeritud puhtalt Rustis kirjutatud `mzstd` (Zstandard) ja LZ4.

  Kuumad andmed kasutavad kiireimat kompressiooni latentsi hoidmiseks; soojad ja külmad andmed kasutavad kõrgema suhte `mzstd` ja toetavad jagatud sõnarehni; andmebaasi salvestuste, JSON, logide ja teksti jms tavaliste andmete puhul säästakse sageli veel 50–75% ruumi.

- Automaatne kompressioonivastase andme ümberminek:

  Tuvastatakse automaatselt juba komressitud formaadid nagu JPEG, PNG, WebP, MP4, GZIP ning krüpteeritud kõrge entropia andmed – kui kompressioon ei anna efekti, kirjutatakse andmed ketale originaalses kujus ilma CPU raiskamist; kui kompressiooni kasu on väga väike, salvestatakse automaatselt algne tekst.

- Ühis kulu vähenemine:

  Korrigeeriva kodeeringuga koos läbipaistva kompressiooniga, võrreldes traditsioonilise kompressioonita kolme koopia lahendusega, saab levinud teksti ja struktureeritud andmete ketta hõivt tavaliselt vähendada neljandikule või kaheksandikule algsest.

#### Online soojaskealeerimine ja graadiline väljalülitamine

- Uue pargi lisamine online (nt `2+1` → `8+2`):

  Olemasoleva salvestuspaagi `K+M` ketale kirjutamine on fikseeritud; laiendamiseks ei ole vaja vanaid kettaid ära visata ega andmeid uuesti arvutada.

  Kodus laiendamisel piisab uute masinate liitmist uue paagi, kasutades rohkem ruumi säästvat suhet (nt `8+2`); süsteem kontrollib ette, et kõik uued sõlmed on vöös, ketade arv sobib ja aadressid ei konflikti, seejärel saadetakse paik atomiliselt vöös, kogu protsessil ei ole pausi.

  Iga sõlm jälgib taustal pidevalt kodus topoloogia muutusi; sõlme lisamisel, eemutamisel või aadressi muutmisel uuendatakse ühendusi automaatselt soojalt, ilma teenust taaskäivitamata.

- Kaalu põhine uute andmete suunamine:

  Iga paagi kirjutamise kaalust saab sõltumatult reguleerida. Uue paagi käivitamisel tõstetakse selle kaal, et uued andmed suunduksid automaatselt ruumi säästvale uuele paigile, samal ajal vanad andmed jäävad algpaiku ja loetakse tavapäraselt.

- Kiirusega tühistamine ja vana pargi ohutu väljalülitamine:

  Kui vanat `2+1` paaki või vanad masinad tuleb väljastada, seatakse vana paigi kaal 0, et see minna tühjendamise olekku.

  Taustal teisaldatakse vanad andmed uuele paigile kiirusepiiranguga, toetades katkestamise jätkamist ja sisu kontrolli; indeksi vahetuse järel kustutatakse vanad andmed; paralleelsel kirjutamisel vältib süsteem konflikti, pärast tühjendamist on võimalik vana paiki ohutult välja võtta või vanad masinad taastada.

#### Konsensuse protokoll ja konsistentsne marsruuditus

- QuePaxa tunnistaja konsensus:

  Kodus liikmete, kildude omaduste ja primaar-kopiliste vahetuse haldamine põhineb isearendatud [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) ka, ilma eraldi meetaandme kodus sõltuvusega.

  Tavaliselt kinnitatakse esitamine ühe võrgusõiduga; võrgu kõnkumisel või sõlme rikke korral toimub automaatne üleminek kokkulangevale, vältides aju lõhe.

- MementoHash konsistentsne marsruuditus:

  Kilud jagatakse ühtlaselt sõlmedele, kasutades [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), ilma raskete virtuaalsete sõlmede tsüklite hooldamiseta.

  Sõlme lisamisel või väljavõtmisel teisaldatakse ainult mõjutatud väike osa andmetest, vältides laiendamisel kogu võrgu andmete suurt liigutust.

#### Kohalik kaust ja Linuxi toore keta otsekirjutus

Arenduse ja kerge paigalduse puhul loetakse ja kirjutatakse otse kohalikesse kaustadesse, kasutusvalmis kohest.

Linuxi tootmisklaster suudab otse võtta kasutusele paljad kõvaketad, vältides failisüsteemi ja vähendades lisakulu.

### Suhtlusandmebaasi kiht

Objektipõhise salvestuskihi kohale ehitatakse PostgreSQLi suhtes loomulikult ühilduv hajutatud suhtlusandmebaas, mis ühendab ühe masina kerguse ja horisontaalse laiendatavuse.

#### Ühilduvus PostgreSQLiga

- Loomuliku protokollide ja ökosüsteemi ühilduvus:

  Ühildub otse PostgreSQLi jooneprotokolliga ning võimaldab `psql`-i ja eri keelte olemasolevaid draivereid sujuvalt ühendada, ilma et ärikoodi oleks vaja ümber kirjutada.

  Toetab täielikke transaktsioone, päringute optimeerimist, tabelite muutmist online-režiimis ja loogilist replikatsiooni; lisaks iseseisva peamise andmebaasina töötamisele saab tellida olemasolevat PostgreSQLi loogilist replikatsioonivoolu varundamiseks, ainult-lugemisega koormuse hajutamiseks või sujuvaks migreerimiseks.

- Kohe kasutuselevõtmiseks valmis sisseehitatud pistikprogrammid:

  Kirjutasime järgmised levinud PostgreSQLi pistikprogrammid Rustis uuesti ja lõimime need otse mootorisse. Väliseid dünaamilisi raamatukogusid pole vaja installida ning aktiveerimiseks piisab käsu `CREATE EXTENSION` täitmisest:

  - [pgvector](https://github.com/pgvector/pgvector): vektorite salvestus ja sarnasuse otsing, mida kasutatakse agentide mälu ning semantilise otsingu jaoks.
  - [pg_cron](https://github.com/citusdata/pg_cron): andmebaasi sisseehitatud ajastatud ülesanded, mis täidavad standardse Croni süntaksiga SQL-i kindlaksmääratud ajaintervallide järgi.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigrammide põhine teksti ebamäärane sobitamine ja sarnasuse otsing.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): levinud krüpteerimis- ja dekrüpteerimisfunktsioonid, sealhulgas hašimine, krüpteerimine ja paroolide kokkuvõtted.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): mitmes standardvormingus globaalselt unikaalsete UUID-identifikaatorite genereerimine.
  - [citext](https://www.postgresql.org/docs/current/citext.html): suurtähti eirates töötav stringitüüp, mida kasutatakse sageli e-posti aadresside ja kasutajanimede jaoks.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): mitmekeelsete märkide diakriitiliste märkide eemaldamine, et ühtlustada otsingut.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): stringide redigeerimiskauguse ja häälduslikkuse arvutamine.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): kergete võtm-väärtuspaaride kogumite salvestamine ühte veergu.

  Lisaks toetab mootor loomulikult hiina- ja mitmekeelset täistekstiotsingut ning pakub sisseehitatud C-laiendite ühilduvuskihti, mis võimaldab vajaduse korral laadida väliseid PostgreSQLi pistikprogramme.

#### Objektipõhisele salvestusele ehitatud võtm-väärtusmootor

- Objektipõhisele salvestusele mõeldud hajutatud mootor (vt [SlateDB](https://github.com/slatedb/slatedb)):

  Traditsioonilised andmebaasid kirjutavad tabelid ja indeksid otse hulga kohalike failidena, mistõttu piirab neid ühe masina salvestusmaht ja failikäsitluste arv.

  AnyDB järgib [SlateDB](https://github.com/slatedb/slatedb) lähenemist ning ehitab hajutatud LSM-mootori otse objektipõhisele salvestuskihile: kirjutised salvestatakse esmalt kirjutamiseelset logi ning pärast andmete kettale viimist moodustuvad muutumatud, järjestatud andmefailid ja versiooniloendid, mis paigutatakse tervikuna objektipõhisesse salvestusse.

  Võrreldes traditsiooniliste kolme koopiaga hajutatud andmebaasidega (andmed salvestatakse kolmes koopias, mis ühendatakse omavahel korduvult), pärib objektipõhisele salvestusele otse paigutatud lahendus loomulikult paranduskoodi ja läbipaistva tihendamise eelised: kõvakettaga hõivatud ruumi väheneb üle poole ning kaob ka mitme koopia korduvast ühendamisest tulenev lisakulu kirjutamisel ja arvutusvõimsuses.

  Taustal toimuvad andmefailide ühendamine ja prügikogumine tuleb teha ainult üks kord ning need saab jagada eraldi protsessile `anydb-compactd`, mis töötab odaval masinal ja teeb tööd asünkroonselt, ilma et see võtaks online-päringutelt CPU-d või kettalaiendit.

- Objektipõhise salvestuse ja andmebaasimootori ühendamine kõrvaldab kaugkõnede kulu:

  Turul levinud lahendustes „andmebaas pluss pilve objektipõhine salvestus" läbivad iga logikirjutuse või külma andmete tagasitoomise korral andmed HTTPS-i kaudu välise S3-teenuse: domeeni lahendamine, krüpteeritud ühenduse loomine, allkirjastatud autentimine ja vahepesa edasisuunamine võtavad ühe päringu korral tavaliselt 10–50 millisekundi, pikemaajaliste viivituste korral aga 50–150 millisekundi või rohkem. Sagedased kirjutised tekitavad lisaks märkimisväärseid liidesekõnede kulusid.

  AnyDB ühendab objektipõhise salvestuse ja andmebaasimootori üheks süsteemiks, kõrvaldades täielikult välise S3-vahepesa ahela:

  Ühel masinal või arvutus- ja salvestusressursse ühendavas sõlmes kutsub andmebaasimootor objektipõhist salvestuskihti otse ühes protsessis. Võrgu serialiseerimiskulu puudub ning andmed loetakse ja kirjutatakse otse kohaliku NVMe kettalt; ühe edasi-tagasi operatsiooni kestus on 0,1–0,5 millisekundi jagu.

  Mitmesõlmelises klastris kasutatakse isegi masinatevaheliseks lugemiseks ja kirjutamiseks kergendatud QUIC-i binäärset pikaajalist ühendust (sisesõlmede vahel edastatakse andmed vaikimisi krüpteerimata CRC32C-kontrolliga; avaliku võrgu kaudu aktiveeritakse vajadusel kahepoolne TLS-krüpteerimine ja -autentimine). Lokaalses võrgus kestab edasi-tagasi operatsioon tavaliselt 0,5–2 millisekundi jagu.

  Kokkuvõttes võib AnyDB võrreldes väliselt ühendatud pilve objektipõhise salvestuse arhitektuuriga vähendada transaktsioonilogi sünkroonse salvestamise ja külma päringu andmete tagasitoomise põhiteedel viivitust tavaliselt 10–50 korda (mitmest kümnest millisekundist millisekunditasemele või 1–2 millisekundini) ning kõrvaldab täielikult välise objektipõhise salvestuse päringupõhised kulud.

  8-tuumalise YCSB-benchmarki praktilises testis oli SQL-i punktotsingu lõpp-otsa mediaanviivitus ligikaudu 0,13 millisekundi ning lugemis- ja kirjutamiskoormuse segakoormuse mediaanviivitus ligikaudu 0,86 millisekundi; üldine vastusaeg vastab kohaliku andmebaasi tasemele.

#### Kaheastmeline hübriidvahemälu ja vajaduspõhine külmlugemine

- Mälu ja kohaliku ketta kaheastmeline hübriidvahemälu (vt [foyer](https://github.com/foyer-rs/foyer)):

  Et ühendada objektipõhise salvestuse madal hind ja piiramatu maht kohaliku andmebaasi madala viivitusega, rakendas mootor [foyer](https://github.com/foyer-rs/foyer) lähenemise järgi iga tuuma jaoks lukustamata kaheastmelise hübriidvahemälu.

  Esimese astmena kasutatakse mälus olevat `S3-FIFO` vahemälu ja teise astmena kohaliku NVMe piirkonnaketta vahemälu; sagedusfiltriga lastakse kettale ainult korduvalt ligipääsetavaid kuumaid andmeplokke, et üksikud suurte tabelite skannimised ei tühjendaks kuumat vahemälu.

  Sama andmeploki paralleelsed tagasitoomispäringud ühendatakse ja eemaldatakse automaatselt dubleerimise vältimiseks, et kuumade andmete aegumisel ei tekiks vahemälu läbimurret.

- Peeneteraline vajaduspõhine külmlugemine:

  Kui külm päring ei taba vahemälu, pole vaja alla laadida kogu andmefaili.

  Punktotsing laeb vaikimisi 16 KB suuruse andmeploki täpse vahemiku alusel (suurust saab reguleerida 4–64 KB vahel); külma faili lõpu esimesel lugemisel tõmmatakse 64 KB suuruse ühe operatsioonina tagasi nii indeks kui ka filter.

  Ala skaneerimine ühendab naaberblokid automaatselt järjestikuseks lugemiseks, mille suurus on maksimaalselt 1 MB, tasakaalutades külma käivituse viivitust ja järjestikku läbilaskevõimet.

#### Olelusetu arvutus ja püsivuse tagatis

- Arvutuskiht on olelusetu, seda saab igal ajal suurendada või vähendada ning selle väljalangemine ei tekita koormust:

  SQL värav, mis vastutab ühenduste ja päringute täitmise eest, on täielikult olelusetu, ei salvesta kohalikult püsivaid andmeid ning sõlmeid saab liiklusvõimsuse järgi igal ajal lisada või eemaldada.

  Ka shardide lugemist ja kirjutamist käsitsevad võtmepõhised arvutussõlmed ei toetu kohalikule kettale autoritatiivsete andmete salvestamisel: mälupõhine kirjebuffri ja kahekorruseline vahemälu on lihtsalt igal ajal eemaldatavad kiirenduskihid; sõlm haldab shardid ainult leasiga eripõhjal.

  Kui arvutussõlm jääb ootamatult ilma toidust, seda peatatakse või see võetakse otse kasutusest, ei ole vaja käsitellist päästmist ega kohaliku ketta koopia tegemist.

  Kui vana sõlme leas aegub (vaikimisi 15 sekundit, vajadusel seadustatav) või toimub aktiivne peatamine ja üleandmine, võtavad klastris teised sõlmed shardide automaatselt üle: esmalt toimub objektisalvestuses epooanumbri atomarne suurendamine, luues tammid, mis keelavad vana sõlme võimalikud hilinenud kirjed ja hoiavad ära split-braini; seejärel loetakse objektisalvestusest uusim manifest ning taiesitatakse püsivaks pole salvestatud logid, et teenust kiiresti taastada.

- Püsivuse tagatis (kinnitatud transaktsioonide nullandmekadu):

  Suhtbaasi kõigi transaktsioonide kinnitus – olgu see ühe shardi või shardidevaheline – suunatakse kohustuslikult sünkroonse grupikinnituse rajale: mitme samaaegse transaktsiooni WAL-lood ühendatakse partiina, peab ootama püsiva kirjutuse objektisalvestusse ja kinnituse saamist, enne kui kliendile tagastatakse kinnituse edukus.

  Mitmesõlmelises klastris kirjutatakse logid aluskihis mitme sõlme dünaamilise püsivusega; ni kaua kui klient on saanud edukat `COMMIT` tagastust, ei kao kinnitatud andmed (nullandmekadu) isegi siis, kui arvutussõlm järgmise millisekundi järel jääb ilma toidust; kinnitamata transaktsioonid tagasi veetakse automaatselt rikke taastumisel.

  Madalal tasemel võtmepõhine mootor toetab ka valikulise asünkroonse pariter püsiva kirjutamise režiimi, mis sobib peopesade juhtumitele, mis suudavad taluda väga lühikese ajavahemiku andmekao ja otsivad maksimaalset läbilaskevõimet; standardse SQL transaktsiooni puhul on vaikimisi rangelt tagatud sünkroonne püsiv kirjutamine.

#### Jaotatud transaktsioonide teostus

- Keskvaba ajastus ja mitmeversioonilised pildid:

  AnyDB ei toetu eraldiseisvale keskmisele ajateenusele, vältides keskmise üksikpunkti torki ja sõlmetevahelise ajatempli hankimisel tekkinud lisarattelööki.

  Iga sõlm kasutab segatud loogikatelli (HLC) globaalselt monotoonselt kasvavate versiooniajatemplide tootmiseks; kõik andmed salvestatakse mitmeversiooniliselt võtme ja ajatempli alusel, lugemisetaotlused loevad otse vastava pildi versiooni ning lugemine ja kirjutamine ei blokti teineteist.

- Kohalik kirjebuffri ja kerged salvestuspunktid:

  Transaktsiooni täitmise ajal toimuvad muudatused salvestatakse esmalt kohalikule kattesihtrile, enne kinnitamist ei segata aluskihi salvestust.

  Nested `SAVEPOINT` ja kohalik tagavistamine tühistavad ainult selle altransaktsiooni enda muudatused, koormus on võrdeline altransaktsiooni muudatuste suurusega ning sobib keerulise äri loogika ja erindluse käsitlemiseks.

- Ühe shardi koordineerimata kiire rada:

  Enamik ühe andmebaasi või ühe shardi transaktsioonide ei vaja keeruka kaheetapilise kinnituse käivitamist.

  Kinnitamisel, kui kõik muudatused asuvad sama shardi sees, kontrollib mootor otse shardis jada järgi kirje konfliktide ja eeltingimuste täitmist; üks sünkroonne grupikinnitus kirjutab logi ja muudatused astuvad atomaarset mõju, ilma lisand transaksiooni oleku salvestuseta ega sõlmetevahelise koordineerimise koormuseta.

- Shardidevaheline vajadusjuhtitud kaheetapiline kinnitus:

  Kui üks transaktsioon muudab korraga mitu shardi, upgradeeritakse see automaatselt kaheetapilisele kinnitusele, mille üheaineliseks atomaarsete kinnituspunktiks on peavõtme asukoht:

  Esimene etapp (valmistumine): kirjutatakse samaaegselt osalejate shardidele püsivat intentsioonilukku (mis registreerib peavõtme asukoha ja aegumisaega) ning ootel olevad kirjed, mis kirjutatakse sünkroonselt püsivale kettale; kui üks shard tuvastab konflikti, peatatakse protsess kohe ja puhastatakse intentsioonilukud.

  Teine etapp (peavõtme atomaarne kinnitus): kirjutatakse shardile, kus asub peavõtmel, kinnitatud olek ja kinnituse ajatemppel ning kirjutatakse see sünkroonselt püsivale kettale. Kui see samm õnnestub, peetakse kogu jaotatud transaksiooni atomaarset mõju saanud; isegi kui koordinaatorikuplik sel hetkel kukleb, kontrollivad hiljem jäetud intentsioonilukke päringud automaatselt peavõtme olekut ja edendavad kinnitust või puhastavad aegunud lukud.

  Kolmas etapp (shardide jõustumine): teiste osalejate shardide intentsioonilukud muudetakse samaaegselt formaalseteks andmeversioonideks ja lukurežiimide salvestused puhastatakse.

- Täielikud isoleerituse tasemed ja pessimistlikud ridade lukud:

  Algupärane tugi PostgreSQL standardile `READ COMMITTED` (vaikimisi, iga lause loeb uusima kinnitatud pildi), `REPEATABLE READ` (transaktsioonitasemel pildisisolatsioon) ja jaotatud `SERIALIZABLE` (kinnitamisel kontrollitakse lugemisühingu ja predikaadi epooa, et vältida kirje nihket).

  Toetab ka `SELECT ... FOR UPDATE` ja `FOR SHARE` pessimistlikke ridade lukke; kõrge konkurentsi soojade ridade uuendused pannakse otse lukkade järjekorda, vältides optimeeritud uuesti proovimise asjatut spinni.

#### Piiramatud andmebaasid ja piiramatud tabelid

Natiivses PostgreSQLis nõuab iga uue andmebaasi või tabeli loomine failisüsteemis uue kausta, mitme füüsikalise faili ja süsteemikausta kopeerimist ning hõivab mitu MB kettala, määrkimisväärset residentset mälukoormust ja failikäsitlusi; kui luua kümneid tuhandeid, võib sõlme koormada.

AnyDB sees on iga organisatsioon, andmebaas ja tabel lihtsalt kerge numbriline prefiks ühtses järjestatud võtmeruumis; kõik ridade andmed, indeksid ja süsteemikaustad on salvestatud ühtse võtme-andme kodeeringu abil.

Andmebaasi ja tabeli loomine ei looda füüsikalisi faile, ei eralda iseseisvaid protsesse ega fikseeritud mälupullesid: uue tühja organisatsiooni või tühja andmebaasi loomisel lisandub kettale vaid umbes 1 KB metaandmeid; uue tühja tabeli loomisel vaid mõned sadad tabelistruktuuri metaandmete baidi.

Tööajal laaditakse metaandmed ja andmeblikid vastavalt vajadusele ning aeglastele automaatselt välja. Isegi kui klastris on miljonite agentide loodud pikka aega inaktiivsed andmebaasid ja tabelid, on mälukoormus ilma päringuteta peaaegu null ja päringute korral reageeritakse kohe; ärikoormuse tipu korral skaaleerub sama aluskihi shardimemehanism automaatselt horisontaalselt.

#### Pikaajaline planeerimine

Järgmisena laiendatakse sama alusplataformile Valkey, MariaDB ja Oracle protokolide tuge.

See ei ole lihtsalt mitu andmebaasi ühte protsessi surumine, sino aluskihi lahutavat disaini.

- Protokolli ja salvestustäitmise lahutus:

  Objektisalvestus, jaotatud transaktsioonide võtmeandmed, indeksid, täistekstipäringud ning üldised SQL päringukava ja täitja on kõik konkreetse andmebaasi liinprotokolilt lahutatud.

  Uue andmebaasiprotokolli integreerimiseks tuleb realiseerida vastav võrguprotokolli ja süntaksidiakkti adaptori ning salvestus- ja täitmiskärje on otse taaskasutatav, kuna see on juba tõestatud.

- Ühtne mitmepüsi ja võtmeruumi eraldatus:

  Võrgu jälgimine, organisatsiooni eraldatus, õiguste kontroll ja reaalajalise kasutamise arvestus on lähtemomendist alates mootori tüübi järgi abstraktseeritud; erinevate liinprotokolide puhul salvestatakse andmed sõltumatutes võtmeruumi prefiksides ja need ei sega teineteist.

  Kui tulevikus lubatakse mitut andmebaasiprotokolli, tuleb siiski haldada ainult sama salvestusklastrit ja teostuskeskkonda; iga andmebaasi jaoks ei pea korraldama eraldi deploymenti ja varukoopia.

### Serverless funktsioonide ajamiskihtr

Integreeritud Cloudflare avatud allikas mootor [workerd](https://github.com/cloudflare/workerd) toimib serverless funktsioonide ajamina, toetades JavaScripti ja WebAssemblyi koodi otsetäitmist ning võimaldades agentidel ja arendajatel äri loogikat otse andmete kõrval käima panna.

- Ühes protsessis otse ühendus andmebaasi, objektisalvestuse ja e-posti:

  Funktsioonid töötavad AnyDB sama teenindussüsteemis ja suudavad sisseehitatud sidete kaudu otse pääseda selle organisatsiooni andmebaasile (lugemiseks või kirjutamiseks), objektisalvestuse anku ja e-posti saatmise võimekusele.

  Ärikood ei pea enam kokku panema väliseid ühendussitse ega kolmande osapoolte API võtmeid ning vältib välisvõrgu värava lisaviivitust.

  Pakub ka kriptograafilise võtme haldust, standardse `fetch` päringuid ning väljumise võrgupoliitika kontrolli.

- Atoomsed avaldamised ja transaktsioonide sündmuste käivitajad:

  Koodipaketid avaldatakse ja lülitatakse versiooniliste manifestide kaudu atomarsete; deploymenti ajal sünkroonitakse automaatselt seotud korduvate ülesannete konfiguratsioon.

  Sisseehitatud andmebaasi transaktsioonipõhine postkast käivitab sündmusi: äri kirjutades andmebaasi korraga registreeritakse sama transaktsioonis käivitasündmus, et andmete kinnitamine ja funktsiooni käivitamine oleksid rangevalt kooskõlas; saatmisvigade korral toimub automaatselt uuesti proovimine eksponentsiaalse tagasilangemisega.

- Mitmepüsi eraldatus ja ressursside piirid:

  Käib eraldatud V8 liivakastis, haldab iga tuuma kohta samaaegse instantside arvu ning seadustab ühe instantsi mälulimiidi (vaikimisi 64 MB) ja ühe täitmise ajaülempi (vaikimisi 30 s), et vältida vigaste skriptide põhjustatud sõlme kokkuvarisemist.

### Korduvate ülesannete kiht

Ühtne juhtimiskiht, ehitatud jaotatud võtme-väärtuse aluskihi peale; üks mootor katseb samaaegselt andmebaasi korduvaid ülesandeid ja serverlessi funktsioonide ajastatud ärkajad, mistõttu välise suunamissüsteemi eraldi paigaldamist ei ole vaja.

- Ühildub `pg_cron`-i ja teenusteülese suunamisega:

  Andmebaasis sisaldub sisemine ühilduvus `pg_cron` 1.6-ga; korduvate ja ühekordsete ajastatud ülesannete haldamiseks piisab standards SQL-st ning täitmise ajalugu on päringuga kättesaadav.

  Sama juhtimismootor suudab ajakava järgi otse käivitada serverlessi funktsioone või sündmusevooge, mis sobib perioodiliseks andmete puhastamiseks, ajastatud aruandluste kokkuvõtteks ja agete ajastatud ärkajateks.

- Jaotatud korduse täitmise ennetamine ja rikke automaatne taastumine:

  Juhtimise olek säilitatakse jaotatud võtme-väärtuse šardides, kombineerituna šardi epohhi aiaga ja ülesande rendiga (vaikimisi 30 s), et täitmist üle võtta.

  Iga tähtajale jõudnud ülesanne kinnitatakse samal hetkel ainult ühe paljude primaarsõlmega; kui täitmise sõlm ära langeb, järgneb rendi aegumise järel teiste sõlmte automaatne ülevõtt, mis tagab, et ükski täitmine ei jääks vahele ega korduks.

- Sündmuste käivitamine ja paralleelsuse juhtimine:

  Juhtimistsükkel magab ja ärkab täpselt varajaseima tähtaja järgi; uue ülesande kirjutamisel või šardi vahetusel reageeritakse kohe, vältides sagedast tühjapollimist, mis kulutaks CPU-d; samal ajal piiratakse ühe masina maksimaalset paralleelsust, et vältida massilise käivitamise allvoolu alla surumist.

### E-post, sertifikaadid ja domeeninimesi lahutamine

Stsenaariumi "ühe lausega täie veebilehe käivitamine" jaoks saab vajadusel lubatud lisanditega täiendada veebilehe tagakülje tavapärast võrgu- ja kommunikatsiooniarenit, jagades sama salvestus- ja paljusustava õigussüsteemi:

- E-posti teenus: vajadusel lubatav sissevõtu ja väljasaatmise võimekus ning toetus serverlessi funktsioonidega koostöös e-posti töötlemiseks.
- Sertifikaatide automaatne taotlus: keskealiselt valideerib, salvestab ja jagab domeeni TLS-sertifikaate, lihtsustades mitme domeeni HTTPS-arendust.
- Omanduslik domeeninimesi lahutamine: sisseehitatud UDP/TCP omanduslik domeeninimesi lahutamise teenus, mis koondab andmebaasi ja objektisalvestusega ühest kohast saidi hostimise.

### Paljusustava juhtimiskiht

Ühtne paljusustava mehhanism läbib kõik protokollid, võimaldades hulk organisatsioone turvaliselt jagada sama klastrit.

- Kerge eraldamine:

  Andmeruume ja õigused on eraldatud organisatsiooni ja andmebaasi järgi; tühjaoleku organisatsioonid ei kasuta praktiliselt jäävaid lõike ega mälu.

- Ajaülemärgid ja kvoodid:

  Toetab organisatsiooni, andmebaasi, rolli ja sessiooni neli tasandi ajaülemärgi piire, ühtlustades PostgreSQLi ja S3 ressursside kvoodid.

- Reaalaegne mõõtmine:

  Organisatsiooni järgi jälgitakse pidevalt arvutus-, lugemiskirjutus- ja salvestusmõõtu, mis võimaldab otse seada arvega ja kulude jaotusega kokku.

### Kuidas kihid integreeritakse

Kihtsus ei tähenda paljude mikroteenuste edasistöötlust. AnyDB integreerib kõik võimekused üheks tervikuks kahe mehhanismi kaudu.

- Sama protsessi otseühendus ja läbipaistev sõlmtevaheline lülitumine:

  Ühe masina paigaldusel kõnes kihid sama protsessi sees otse, ilma võrgu serialiseerimise kuluta.

  Mitme masinaks jagamisel lülitub sama liides automaatselt sõlmtevaheliseks QUIC-võrgukõneks (sisevõrk vaikimisi krüpteerimata + CRC32C kontrollsumma kulude vähendamiseks, üleriigilise võrgu puhul kahepoolne TLS krüpteerimine ja autentimine), ülemine lohist jääb samaks.

- Vajadusel lõikamine ja kaustapõhine rollide koordineerimine:

  Server toetab koostamise ajal vajadusel moodulite lõikamist; täitemise ajal piisab lihtsalt vastava `.nt` faili paigutamisest konfiguratsiooni kausta, et määrata selle masina rolli.

  Sama pilt suudab käivitada universaalse ühesõlme või jagada puhtaks salvestussõlmeks, konsensuse tunnistussõlmeks, tagakülje kokkupressimissõlmeks või olekuteta protokolliväravaks.

## Arhitektuuri eelised

### Kõrge tiheduse mikrosega andmebaasid ja minimaalne tühjaoleku kulu

- Ainus tuumal minimaalne põhimüra:

  Aluskiht põhineb sisemise iga tuuma ühe lõigu täitemil [hio](https://atomgit.com/anydb/hio); ühe tuuma jääv mälu on alla 64 KB, tuumas on lukuvaba suunamine.

  11 platvormiülese pärismasina ja 103 mõõdupunkti võrdluses saavutatakse peamiste Rust asünkroonsete täitmisega võrreldes keskmiselt ×1.4 kiirus.

- Suure hulk tühjaoleku ühendused kasutavad peaaegu nulli mälu:

  Linuxis mõõdeti, et 20,000 tühjaoleku TCP-ühendit kasutab vaid 311.2 KiB kogu mälu, mis on 15 baiti ühenduse kohta (vt [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Pikaks ajaks tühjale jäetud sessioonid kuivatakse automaatselt ja pannakse unele, vabastades tühjaoleku füüsilise mälu operatsioonisüsteemile.

- Tühjaoleku mikrosega andmebaasid null jääv protsessi:

  Organisatsioonid ja andmebaasid on ühtses võtmeruumis kergelt eraldatud; tühjaoleku andmebaaside jaoks ei jagata eraldi protsessi ega fikseeritud mälupooli, nii et üks masin suudab taluda suurt hulka unele minevaid andmebaase.

### Salvestuskulude oluline langus

- Paranduskoodidega liidetud läbipaistev kompressioon:

  Paranduskoodid säästavad esmalt traditsioonilise kolmekordse koopia võrreldes 50% kuni üle 58% kettiruumist, seejärel lisatakse `mzstd` ja LZ4 kihiline läbipaistev kompressioon, viies struktureeritud ja tekstiliste andmete tegeliku kettiruumi tarbetule kolmandikuks kuni kaheksandikuks traditsioonilisest kompressioonita kolmekordsest koopiast.

- Väliste objektisalvestusarvete kaotamine:

  Andmed paigutatakse otse oma kettale, säästes väliselt ostetud pilve objektisalvestuse päringukulud ja väljalisandus liiklusmakid.

### Ühe andmebaasi piiri ületamine ja sileda horisontaalse skaleerimise

- Alustamine väga kerge, liikluse järsu suurenemise puhul andmebaasi migratsioonieta:

  Erinevalt lahendustest, kus üks andmebaas on piiratud 10 GB-ga ja ühe punkti kirjutamisega, põhineb AnyDBi aluskiht loomupoolt jaotatud šarditatud salvestusel.

  Loodud mikrosega andmebaasid laienevad automaatselt šardide ja sõlmte vahel liikluse järsu suurenemise korral, ilma peatamata jagamata ega liikluseta muu mootori vahel.

- Tagakülje kokkupressimine ja online päringud lahutatud:

  Kettakülgne andmete ühendamise ja vabastamise saab eraldada eraldi madala kuluga masinale, tagamaks stabiilse päringu latentsuse kõrge paralleelsuse korral.

### Üks aluskiht katseb täie stacki, vähendades arenduskulusid

- Paljude väliste teenuste kokku panemise lõpp:

  Üks pilt ühtlaselt kannab andmebaasi (sh vektorite ja täistekstotsingu), S3 objektisalvestuse ning vajadusel lubatud domeeninimesi lahutamise, sertifikaatide automaatse taotluse, e-posti, korduvate ülesannete ja serverlessi funktsioonide täitmise.

  Ei ole enam vaja ühtegi kümnendat välist pilve teenust korduvalt konfigureerida; ühe organisatsiooni ümber on võimalik ühtlustada volitused, kvoodid ja ühe klõpsuga tagasivõtt.

- Sisemine kaitse ja kasutuskohase arveldamine:

  Neli tasandi ajaülemärgi juhtimine, ressursside kvoodid ja reaalaegne kasutuse mõõtmine katvad kogu protokolle, nii et unekontrollitud ülesandeid saab pidurdada ja otse tegelikku kasutuse järgi arveldada.

## Ühe masina arendusjuhend

Ametlik pilt on avaldatud [Docker Hubis](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), pakub Linux AMD64 ja ARM64 kahte arhitektuuri, ehitatud mitteprivileegitud `distroless` baasil.

Pilt sisaldab serverit `anydbd`, klienti `anydb` ja vaikimisi ühesõlme konfiguratsiooni; käivitamisel lubatakse objektisalvestus, PostgreSQL, S3 värav ja haldus- ja jälgimisliidesed.

### Käivitamine ühe käsklusega

Laadige pilt ja käivitage püsiva mahu ühesõlme instants, asendades parooli oma parooliga:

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

Vaikimisi avatud lokaalsed pordid on järgmised:

- `127.0.0.1:5432`: PostgreSQL protokollivärav, vaikimisi kasutaja- ja andmebaasinimi on mõlemad `anydb`.
- `127.0.0.1:9000`: S3 objektisalvestuse värav, vaikimisi on SigV4 allkirja valideerimine lubatud.
- `127.0.0.1:9187`: Arenduse ja juhtimise värav, pakub `/livez` elukontrolli, `/healthz` valmisuse kontrolli ja `/metrics` jälgimisnäitajaid.

Kui soovite andmeid otse peremehe kausta kinnitada, soovitame edastada `--user` sätet, mis vastab praegusele kasutajale, et vältida mitteprivileegitud konteineri (vaikimisi UID `65532`) kirjutamisõiguse puudumist:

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

### Sõlme terviseseisundi kontroll

Kinnitage, et sõlm on valmis, ja vaadake näitajate väljundit:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Samuti saate otse käitada pildis sisseehitatud diagnostikakäsku, et kontrollida PostgreSQLi protokollihülest:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Ühendage andmebaas ja kontrollige püsivust

Pilt sisaldab sisseehitatud klienti `anydb`, nii et isegi kui võõrustajamasinas pole `psql`-i installitud, saate otse tabelit luua ja päringuid teha:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Kui kohalikus masinas on `psql` või mis tahes keele PostgreSQLi draiver, ühendage standardmeetodil:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Taaskäivitage konteiner ja kinnitage, et andmed on püsivustatud almpakki objektisegmentide hoidlasse:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Proovige mitme organisatsiooni haldamist ja S3-väravat

Looge sisseehitatud kliendiga organisatsioon ja vaadake organisatsioonide loendit:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kontrollige sama sõlme S3-värava porti. Anonüümne juurteeke käitub S3-spetsifikatsiooni kohaselt ja tagastab `403 AccessDenied`, mis näitab, et autentimisahel töötab:

```sh
curl -i http://127.0.0.1:9000/
```

Pärast organisatsioonile juurdepääsuvõtme väljastamist saate suunata mis tahes S3-ga ühilduva SDK või käsureatööriista lõpppunkti aadressile `http://127.0.0.1:9000`, et samas instantsis objekte lugeda ja kirjutada.

### Kohaliku arenduskeskkonna korraldamine Compose'iga

Pikaajaliseks kohalikuks arenduseks soovitatakse kasutada faili `compose.yaml` paroolide, andmemahutite ja tervisekontrolli haldamiseks:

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

Käivitage ja oodake, kuni tervisekontroll läbib:

```sh
docker compose up -d --wait
docker compose ps
```

Kui vajate paroolivaba veebikonsooli (nt pgAdmin 4, DbGate) või originaalse PostgreSQLi võrdluskeskkonna korraldamist ühe kliigiga, võite kasutada eraldiseisvat [konteinerite juurutusrepositooriumi](https://github.com/anydb-run/docker) (Hiina peegel: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klasteri juurutamise juhend

Ühest sõlmest klasterisse üleminek ei nõua pildi vahetamist ega väliste koordineerimiskomponentide kasutuselevõttu.

Piisab, kui valmistate igale võõrustajale [NestedText](https://nestedtext.org/) konfiguratsioonikataloogi ja kinnitate selle asukoha `/etc/anydb`-le. Seejärel saate käivitada kolmesõlmelise kõrge saadavusega klasteri või jagada selle edasi arvutus- ja salvestusressurssidega eraldatud arhitektuuriks.

### Portide ja võrgu planeerimine

Lisaks välisportidele (`5432`, `9000`, `9187`) kasutavad sõlmedevaheline QUIC-side järjestikuseid kolme UDP-porti alates `peer_listen`-ist (vaikimisi `9200` kuni `9202`).

Enne juurutamist lubage klatri sisevõrgu tulemüüris need UDP-portid.

### Stsenaarium 1: sümmeetriline kolmesõlmeline kõrge saadavusega klaster

Oletame, et kolm sisevõrgu võõrustajat on vastavalt `10.0.0.1` (sõlm 1), `10.0.0.2` (sõlm 2) ja `10.0.0.3` (sõlm 3). Koos moodustavad need kolme koopiaga tunnistajate konsensuse ja `2+1` paranduskoodiga objektipuldi, mis talub ühe sõlme tõrget ilma andmekadudeta ja teenuse katkestuseta.

Looge sõlmes 1 konfiguratsioonikataloog `./conf` ja kirjutage sellesse järgmised neli faili:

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

Kasutage sõlmedes 2 ja 3 sama kataloogi, kuid muudake failis `node.nt` parameetrid `node_id` ja `peer_listen` vastavalt väärtusteks `2` / `10.0.0.2:9200` ja `3` / `10.0.0.3:9200`.

Kinnitage igal kolmel võõrustajal kohalik konfiguratsioonikataloog ja andmekataloog ning käivitage konteiner võõrustaja võrgurežiimis:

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

Pärast kõigi kolme sõlme käivitamist kontrollige sõlmede valmisolekut ja tunnistajate konsensuse liikmeid:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Sel hetkel kirjutades mis tahes sõlme porti `5432` või `9000` viiakse andmed automaatselt läbi fragmentide suunamise ja objekti kihi sõlmedevaheliselt püsivalt; teenuse külg võib ettepoole ühendada tavalise neljanda taseme koormusjaoturi, et pakkuda väliselt ühtset juurdepääsupunkti.

### Stsenaarium 2: rollide järgi jagatud arvutus- ja salvestusressurssidega eraldatud klaster

Kui töökoormuse läbilaskevõime kasvab, saab olekurikka salvestuse ja olekuta arvutusjuurdepääsu juurutada eraldi, et iga kihti saaks iseseisvalt laiendada ja ahendada.

- Iseseisev olekuta protokollivärav (nt sõlm 4 `10.0.0.4`):

  Keelake failis `node.nt` kohalik salvestus ja konsensus, jättes alles ainult loenditee tagumise klatri poole, ning paigutage konfiguratsioonikataloogi üksnes fail `pg.nt` või `s3.nt`.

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

- Iseseisev asünkroonse tihendamise sõlm:

  Konfigureerige taskukohases masinas fail `compact.nt` ja käivitage `anydbd --roles compact` või eraldiseisev taustaprotsess `anydb-compactd`.

  Viige LSM-ühendamine ja prügi kogumine veebipõhiste päringute sõlmedest välja.

- Kahepoolne TLS-i tugevdamine andmekeskuste vahel:

  Kui sõlmed suhtlevad avaliku interneti kaudu, tuleb faili `node.nt` jaotises `tls` konfigureerida täielikud `peer_ca_cert`, `peer_cert` ja `peer_key`, et lubada sõlmedevaheline QUIC-i kahepoolne autentimine ja krüpteerimine.

- Linuxi puhas NVMe-otsekirjutus:

  Tootmissalvestuse sõlmed võivad deklareerida puhta plokkseadme tee faili `obj.nt` jaotises `nvme_li`.

  Tühja puhta ketta esmakordse alustamise ajal tuleb seadme identiteet selgesõnaliselt kinnitada käiguga `--roles obj --init-raw-cluster <32-kohaline kuuekümnesüsteemi klasteritundja> --init-raw-device <peaseadme number:aluseseadme number:baitide arv>`, et vältida kogemata süsteemikettale kirjutamist.

### Konfiguratsioonielementide kiirviide

Faili `node.nt` levinud väljade kirjeldus:

- `node_id`: sõlme ainulaadne number klasteris.
- `worker_core_cnt`: töötuumade arv. Süsteem sidub iga töötuuma iseseisva sündmussilmaga ning jätab lisaks infrastruktuuri tuumad taustaprotsesside taaskasutamise ja muudatusvoogude töötlemiseks.
- `pin_cpu_li`: valikuline CPU-tuumade sidumise loend (nt `1,2,3,4`), mida kasutatakse tootmiskeskkonnas tuumadevaheliseks isoleerimiseks.
- `keyspace_prefix`: kõigi mootorite ühine võtmearuumi loogiline eesliide.
- `data_dir`: kohalike objektisegmentide ja kataloogimetadate kettale salvestamise asukoht.
- `admin_listen`: tervisekontrolli, jälgimisnäitajate ja haldusliidese kuulamisadress.
- `peer_listen`: sõlmedevahelise QUIC-i sisemise kanali kuulamisadress.
- `consensus`: klatri tunnus `cluster_id`, konsensuse liikmed `consensus_peer_li`, seemneadressid `seed_li`, tunnistajate loend `witness_li` ja algne fragmentide arv `shard_count`.
- `tls`: kliendi- ja sõlmedevahelise ülekande turvakonfiguratsioon, mis sisaldab režiimi `mode` (`disabled`, `allow`, `require`), `cert`-i, `key`-d ning sõlmedevahelise kahepoolse autentimise parameetreid `peer_ca_cert`, `peer_cert` ja `peer_key`.
- Valikulised rollifailid: samas kataloogis saab vajaduse järgi lisada või eemaldada failid `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` ja `mail.nt`.

## Allikakoodist ehitamine

Kui soovite binaarseid faile rollide järgi kärpida või kaasa aidata tuumaarendusele, alustage ja kompileerige pearepositooriumi juurkataloogis:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Näited sõltumatuteks ehitusteks rollide järgi:

```sh
# Ehitage ainult salvestuse alus (objektid, võtmearuum, konsensus ja tihendamine)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Ehitage ainult PostgreSQLi ja S3-värav
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Ühe repoo tööruumi kontrollimise, moodulipõhise testimise ja võrguühenduseta koostamise juhised on toodud dokumendis [Ühe repoo koostamine ja testimine](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Seotud hoidlad ja lisalugemine

- [Docker Hubi ametlikud kuvapildid](https://hub.docker.com/r/anydb/anydb): Linuxi AMD64 ja ARM64 kahe arhitektuuri eelkoostatud kuvapildid.
- [Konteinerite orkestreerimine ja üheklõpsuga arenduskeskkond](https://github.com/anydb-run/docker): ühe arvuti ja kahe hoidla arendusorkestreerimine, võrdluskeskkond loomuliku PostgreSQLiga ning veebipõhine konsool.
- [Ühilduvuse testkomplekt](https://atomgit.com/anydb/compat): lõpust lõpuni ühilduvuse kontrollimine reaalsete draiverite ja avatud lähtekoodiga rakenduste suhtes.
- [Jõudluse hindamise tööruum](https://atomgit.com/anydb/bench): YCSB, TPC-H ja objektsalvestuse hübriidkoormusega võrdlustestid.
