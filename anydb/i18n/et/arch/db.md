# Suhtandebaasi tase

Objektisalduskihi kohale ehitatud hajutatud suhtandebaas, mis toetab PostgreSQLi natüürikompatibilisust ning ühendab ühekohalise kerguse ja horisontaalse skaleeritavuse.

## PostgreSQLi kompatibilsus

- Natüürne protokoll ja ökosüsteemi kompatibilsus:

  Toetab otse PostgreSQLi joonprotokolli, võimaldades ühendada `psql`i ja igakeelse olemasolevate draiveritega ilma ärikode ümberkirjutamata.

  Toetab täielikke tehinguid, päringute optimeerimist, tabelite online muutmist ja loogilist replikatsiooni; peale selle, et töötab iseseisva peamisena, saab tellida olemasolevaid PostgreSQLi loogilise replikatsiooni voo varundamiseks, ainult-loetava jaotuseks või sujuva migreerimiseks.

- Valmis kasutamiseks sisseehitatud plug-inid:

  Oleme Rustiga ümber kirjutatud järgmised tavalised PostgreSQLi plug-inid, mis on otse sisestatud mootorisse – ilma väliste dünaamiliste raamatukogude installita, kasutuseks võtmiseks piisab käivitatud `CREATE EXTENSION`-lähendusest:

  - [pgvector](https://github.com/pgvector/pgvector): vektori salvestamine ja sarnasuse otsing, kasutatakse agente mälus ja semantilises otsingus.
  - [pg_cron](https://github.com/citusdata/pg_cron): andmebaasi sisseehitatud ajatavad ülesanded, SQLi korrapärane täitmine standardse Cron süntaksiga.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigrammidele toetuv teksti ligikaudne vastavuse määramine ja sarnasuse otsing.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): tavalised krüpteerimise ja krüptidekoodimise funktsioonid, nagu hash-funktsioonid, krüpteerimine ja parooli digitaalsed allkirjad.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genereerib mitmesuguses standardvormis globaalselt unikaalseid identifikaatoreid (UUID).
  - [citext](https://www.postgresql.org/docs/current/citext.html): tähemärgi tüüp, mis eirab suuri ja väikeseid tähti, sageli kasutatakse e-posti aadresside ja kasutajanimede jaoks.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): eemaldab mitmekeelsetest tähtedest diakriitilised märgid, hõlbustades ühtse otsingu.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): arvutab stringi redigeerimiskauguse ja häälikulist sarnasust.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): salvestab ühes veerus kergeid võtme-väärtuse paare.

  Lisaks toetab mootor natüürselt hiina keele ja mitmekeelset tervesekst otsingut ning pakub natüürse C laienduse kompatibilskihki, mille kaudu saab vajadusel laadida väliseid PostgreSQLi plugine.

## Objektisaldusel ehitatud võtme-väärtuse mootor

- Objektisaldusele suunatud hajutatud mootor (vt [SlateDB](https://github.com/slatedb/slatedb)):

  Traditsioonilised andmebaasid kirjutavad tabelid ja indeksid otse lokaalsete failide kujul, mis on piiratud ühe masina mahutavusega ja failikäsitiste arvuga.

  AnyDB järgneb [SlateDB](https://github.com/slatedb/slatedb) lähenemisele ja ehitab hajutatud LSM mootori otse objektisalduskihi kohale: kirjutamine läheb esmalt eelkirjutuslogi, andmete salvestamisel tekivad muutmata järjestatud andmefailid ja versioonide loetelu, kõik säilitatakse objektisalduskihis.

  Võrreldes traditsioonilise kolme koopia hajutatu andmebaasiga (andmed salvestatakse kolm korda ja iga koopia teeb oma ühildamist), objektisalduskihi otsene kasutamine pärandab loomupäraselt paranduskoodi ja läbipaistva kompressiooni eelised, vähendades ketta kasutust rohkem kui poole võrra ning kõrvaldades mitme koopia topeltühildamisel tekkivat lisakirjutamist ja arvutusvõime raiskamist.

  Tahaandmete andmefailide ühendamist ja jämete koristamist tuleb teha ainult üks kord ning seda saab jagada eraldi protsessile `anydb-compactd`, mis on paigutatud odavatele masinatele ja töötab asünkroonis, ilma võtmas esimesta lugemiste CPU ja kettaid.

- Objektisalduse ja andmebaasimootori sulandumine, mis välistab kaugkõnede kulu:

  Turu levinud „andmebaas + pilveobjektisaldus" lahenduses peab iga logi salvestamine või külm andmete hõive läbima HTTPS kaudu välise S3 teenuse, läbides domeeninime lahenduse, krüptokiivari, signatuuri autenthitsuse ja värava edasi suunamise; üksik taotlused võtavad tavaliselt 10–50 ms, pika saba väärtused ulatuvad sageli 50–150+ ms ning sagedane kirjutamine tekitab märkimisväärse API kutsusarv.

  AnyDB ühendab objektisalduse ja andmebaasimootori ühte süsteemi, vältides täielikult välist S3 värava ahelat:

  Ühes masinas või salvestus-ja-arvutus segatud sõlmes kutsub andmebaasimootor objektisalduskihi otse samas protsessis, ilma võrgu seerimiseta, kasutades otse lokaalset NVMe lugemist ja kirjutamist; üksik ring 0,1–0,5 ms.

  Mitmesõlme klastris, isegi üle masina lugemise ja kirjutamise puhul, sõlmed kasutavad kergeid QUIC binaarseid pikaühendeid otse (sisesel võrgul vaikimisi ilma krüptita otse saatmine koos CRC32C kontrolliga, avalikul võrgul vajadusel mõlema pooluse TLS krüpti autenthitsus); sisesel võrgul ring tavaliselt 0,5–2 ms.

  Üldisel hinnangul alandab AnyDB, võrreldes väliste pilveobjektisalduse arhitektuuriga, tehingu logi sünkroonsalduse ja külm lugemise hõive põhiteedel latentsust tavaliselt 10–50 korda (kümneid ms alla ms või 1–2 ms), välistades samas täielikult väliste objektisalduse iga taotluse eest maksmist.

  8-tuumal YCSB baaselamisel on ots-otsani SQL punktotsingu mediaanne latentsus umbes 0,13 ms ja lugemise-kirjutamise segatud koormuse mediaanne latentsus umbes 0,86 ms – üldine vastus linnulähe lähedal.

## Kaksastmeline hübriidvahemälu ja vajadusel külm lugemine

- Mäluga ja lokaalkettaga kaksastmeline hübriidvahemälu (vt [foyer](https://github.com/foyer-rs/foyer)):

  Selleks, et ühendada objektilsaluduse madalat maksa ja lõpmatut mahutavust lokaalse andmebaasi madala latentsusega, on mootor järgnud [foyer](https://github.com/foyer-rs/foyer) lähenemist ja teinud igale tuumale lukuvaba kaksastmeline hübriidvahemälu.

  Esimene aste kasutab mälus olevat `S3-FIFO` vahemälu, teine aste kasutab lokaalset NVMe piirkonna ketta vahemälu ning sageduse filtriga lastakse kettale ainult korduvalt külastatud kuumad andmeplokkid, vältides juhuslike suuri tabelite skaneerimise kuum vahemälu tühjaks loputamist.

  Sama andmeplokki puudutavad samanaegased hõivetaotlused liidetakse automaatselt kokku ja duplikaadid eemaldatakse, vältides kuumade andmete puudumisel põhjustatud vahemälu läbilõiget.

- Peenestruktuuriline vajadusel külm lugemine:

  Külm lugemine, mis vahemälu ei osuta, ei nõua kogu andmefaili allalaadimist.

  Punktotsingud tõmbavad täpse vahemiku vaikimisi 16 KB andmeplokkides (seadestatav 4–64 KB), esimesel korral külm faili lõpu lugemisel tõmmatakse 64 KB korraga kokku indeksi ja filtrid.

  Vahemiku skaneerimine liidab naaberplomid automaatselt maksimaalselt 1 MB pidevaks lugemiseks, ühendades külm käivitamise latentsuse ja järjestatud läbitulemuse.

## Olekuta arvutus ja püsivuse garantiid

- Arvutuskiht on olemetu – igal ajal skaaleeritav, sõlme väljalangemisel koormuseta:

  Seose ja päringute täitmise eest vastutav SQL värav on täielikult olemetu, ei salvesta kohalikus keskkonnas püsivaid andmeid ning võimaldab sõlmi liikluse järgi igal ajal lisada või eemaldada.

  Shardide lugemise ja kirjutamise käitvad võtme-väärtuse arvutussõlmud ei toetu kohalikule kettale autoritatiivsete andmete salvestamiseks: mälus kirjutuspuhver ja kaksastme puhver on ainult igal ajal kõrgetavad kiiruse kiht; sõlm teenindab shardi ainult litsentiga ainuvõimuga.

  Iga arvutussõlme ootamatu voolu katkemine, protsessi peatamine või otse väljalülitamine ei vaja käsitselise taastamist ega kohaliku ketta kopeerimist.

  Kui vanal sõlmul litsent aegub (vaikimisi 15 sekundi, seadustatav vajadusel) või toimub teadlik seiskamine üleandmiseks, võtavad klastris teised sõlmud shardid automaatselt üle: esmalt suurendatakse objektide salvestuse kihis aegumuse numbrit atomaralt ja tõstetakse tõke, et otse keelata vana sõlme võimalikud viivitatud kirjutised, vältides split-brain'i; seejärel loetakse objektide salvestuselt uusim manifest ja taastetakse kirjutamata logi, et kiiresti taastada teenus.

- Püsivuse garanti (esitatud tehingute nuluanded):

  Suhteandmebaasi kõik tehingute esitused – olgu ühe shardi või mitme shardi – kasutavad sunnitud sünkroonse gruupidestmise teekonda: mitme paralleelse tehingu WAL liidetakse partiiks, mis peab ootama objektide salvestuse kihil püsivat kirjutamist ja kinnitust, enne kui klientile tagastatakse esitamise kinnitus.

  Mitme sõlme klastris liiguvad logid aluse mitmesõlmelise ülejäävuse kettelekirjutuse kaudu; kui klient on saanud `COMMIT`i kinnituse, siis isegi kui arvutussõlmes järgmise millisekundina voolu katkeb, ei kao esitatud andmed kunagi (nuluanded kaotamine); esitamata tehingud taastuvad automaatselt pärast rikke parandamist.

  Alumine võtme-väärtuse mootor hoiab ka valikulise asünkroonse partiise kettelekirjutamise režiimi, et lühikesi aegade jooksu andmete kaotusega nõustuvad, äärmusliku läbitulekuga püsimälu skenaariumid saaksid vajadusel selle kasutada; standardne SQL tehing tagab vaikimisi rangelt sünkroonse kettelekirjutamise.

## Jaotatud tehingute realiseerimine

- Keskuseta ajastamine ja mitmeversioonilised snapshotid:

  AnyDB ei toetu eraldi keskusel ajastamise serverile, vältides keskusel punkti bottlenecki ja sõlmevahelise timestampi küsimise lisarände.

  Iga sõlm kasutab segavat loogilist kella (HLC), et genereerida globaalselt monotoonselt kasvavaid versioonitimestampi; kõik andmed salvestatakse võtme + timestampi mitmeversiooniliselt, lugemispäringud loevad otse vastava snapshoti versiooni, lugemine ja kirjutamine ei blokeeri teineteist.

- Kohaliku kirjutuspuhveri ja kerged salvestuspunkid:

  Tehingu käigu jooksul tehtud muudatused kogutakse esmalt kohaliku kattekihi; enne esitamist alusalu ei puuduta.

  Neisutatud `SAVEPOINT` ja lokaalne taastamine tühistab ainult selle alutehingu ise muudetud võtmed; kulud võrduvad alutehingu muutuste mahuga, mis sobib keeruka ärijoogiga ja erindlitega.

- Ühe shardi nulukoormuse kiirtee:

  Enamus ühe andmebaasi või ühe shardi tehinguid ei vaja keerukat kahe faasi esitamist.

  Esitamisel, kui kõik muudatused langevad ühte shardi, kontrollib mootor shardi sees seerialiste kirjutuste konfliktide ja eelduste kordi; ühe sünkroonse gruupidestmise logikirjuga tõmbub atomina – ei ole lisatehingu oleme kirjeid ega sõlmevahelisi koordineerimise kulud.

- Mitme shardi vajalikus kahe faasi esitamine:

  Kui ühe tehingu ühtel ajal muudab mitut shardi, eskaleeritakse automaatselt kahe faasi esitamine, kus peavõti on ainuke atomarne esitamispunkt:

  Esimene faas (valmistumine): paralleelselt kirjutatakse kõigis osalejaid shardes püsivat taotluslukud (peavõtme asukoht ja aegumisaeg) ja ootelolevad kirjed sünkroonselt kettele; kui üks shard leiab konflikti, peatatakse kohe ja puhastatakse taotluslukud.

  Teine faas (peavõtme atomarne esitamine): peavõtme asukoha shardile kirjutatakse esitatud olek ja esitamise timestamp sünkroonselt kettele. Kui see samm on edu, kuulutatakse kogu jaotatud tehing atomina kehtivaks; isegi kui koordineerimissõlm sel hetkel kukub, siis hiljem jääk-taotluslukke lugenud päringud küsivad automaatselt peavõtme olekut, tõukavad esitamist edasi või puhastavad aegunud lukud.

  Kolmas faas (sekundaarse shardi kehtestamine): paralleelselt muudetakse teiste osalejaid shardide taotluslukud ametlikult andmeversiooniks ja puhastatakse lukukirjed.

- Täielikud isoleerituse tasemed ja pessimistlik ridalukud:

  Natiivne toetus PostgreSQLi standardile `READ COMMITTED` (vaikimisi, iga lause loob uusimad esitatud snapshoti), `REPEATABLE READ` (tehingu taseme snapshoti isoleeritus) ja jaotatud `SERIALIZABLE` (esitamisel kontrollitakse lugemisühisust ja predikaatide aegumist, et vältida kirjutuse kaldu).

  Toetab samuti `SELECT ... FOR UPDATE` ja `FOR SHARE` pessimistlikke ridalukke; kõrge konkurentsiga kuuma ridade kirjutamine ootab otse järjekorda lukule, vältides optimistlike taasesituste tühja käiku.

## Piiramatud andmebaasid ja piiramatud tabelid

Natiivses PostgreSQLis iga andmebaasi või tabeli loomine nõuab failisüsteemis uue kausta, mitme füüsilise faili loomist ja süsteemkataloogi kopeerimist, kasutades mitme MB ketta ja märkimisväärseid residentide mälusid ja faili käsitlusi; üle 10 000 objekti loomine koormab sõlme üle võimkuse.

AnyDB-s on iga organisatsioon, andmebaas ja tabel ainult kerge numbriline prefiks ühtses järjestatud võtmeruumis; kõik ridade andmed, indeksid ja süsteemikataloog salvestatakse ühtses võtme-väärtuse kodeeringus.

Andmebaasi ja tabeli loomine ei loo füüsilisi faile ega eralda eraldi protsesse või fikseeritud mälupooli: uue tühja organisatsiooni või tühja andmebaasi loomine lisab kettale vaid umbes 1 KB metaandmeid; uue tühja tabeli loomine lisab vaid mõnesaja baidi tabeli struktuuri metaandmeid.

Käitumiseaegne metaandmed ja andmeblokid laaditakse vajadusel ja eemaldatakse automaatselt, kui olekse vaba. Isegi kui klastris on miljonid agendike loodud ja pikka aega puhkavat andmebaase ja tabeleid, on mälukulud ligi nulle, kui päringuid pole; päringute korral reageeritakse kohe, ja ärikoormuse tipus laieneb sama alumine shardimismeetod automaatselt horisontaalselt.

## Kaugplaan

Järgmisena laiendatakse sama alusplataformi peal Valkey, MariaDB ja Oracle protokoli toetus.

See ei ole lihtsalt mitme andmebaasi mahutamist ühte protsessi, vaid tuleneb alusest kaugutatud arhitektuurist:

- Protokoli ja salvestustäitmise kaugutus:

  Objektide salvestus, jaotatud tehingute võtme-väärtused, indeksid, täistekstitsioon ja universaalne SQL päringu planeerija ning täitja on kõik konkreetse andmebaasi lineaarse protokollist kaugutatud.

  Uue andmebaasi protokoli ühendamisel piisab vastava võrguprotokolli ja süntaksidialekti kohandamise implementatsioonist; kasutada saab otse testitud salvestuse ja täitmise tuuma.

- Ühtne mitmeorganisatsiooni ja võtmeruumi isoleeritus:

  Võrgu jälgimine, organisatsiooni isoleeritus, volituste kontroll ja reaalajas kasutuse mõõtmine on juba disaini alguses abstrakteeritud mootori tüübi järgi; erinevad protokollid salvestavad andmeid sõltumatute võtmeruumide prefiksidel, ei sega teineteist.

  Tulevikus, kui luuakse mitu andmebaasi protokelli, piisab ühest salvestusklastrist ja operatiivsüsteemist; iga andmebaasi eraldi paigaldamine ja varundamine ei ole vajalik.

## Järgmine samm

- [Funktsioonide runtime ja laiendusteened](./runtime.md): tutvuge sama protsessi serverita funktsioonide, korrusete ülesannete ja saidi taustalopmega infrastruktuuriga.
- [PostgreSQLi aktiveerimine ja volitused](../pg/provision.md): looge organisatsiooni, andmebaasi, rolli ja aktiveerige sisseehitatud laiendused.
- [Seose ja igapäevane kasutus](../pg/usage.md): kasutage `psql`-i, keelte draivereid, vektoriotsingut, korrusete ülesandeid ja arve päringuid.
- [Produtsentide klastrit](../deploy/cluster.md): paigaldage kolme sõlme kõrged kättesaadavuse või salvestuse ja arvutuse eraldi klastrit.
