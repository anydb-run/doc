# Datu-base erlazionalaren geruza

Objektu-biltegiratzearen geruzaren gainean, PostgreSQL-rekin jatorriz bateragarria den datu-base erlazional banatu bat eraikitzen da, makina bakarreko arintasuna eta eskala horizontaleko hedapen-ahalmena bateratuz.

## PostgreSQL-rekin bateragarritasuna

- Protokoloaren eta ekosistemaren jatorrizko bateragarritasuna:

  PostgreSQL-ren lerro-protokoloarekin zuzenean bateragarria da; `psql` eta hainbat hizkuntzetako dagoeneko gidariak erabil daitezke inolako arazo gabe konektatzeko, negozio-kodea berridatzi beharrik gabe.

  Trantsakzio osoak, kontsulten optimizazioa, taulen lineako aldaketa eta erreplikazio logikoa onartzen ditu; datu-base nagusi independente gisa ez ezik, dagoeneko PostgreSQL-ren erreplikazio logikoko fluxuak harpidetzat hartu ditzake, babeslanetarako, irakurketa-soiltzeko edo migrazio leunetarako.

- Berehala erabilgarri dauden barneko pluginak:

  PostgreSQL-ren ohiko plugin hauek Rusten berridatzi ditugu, motorraren barruan zuzenean integratuta; kanpoko libreria dinamikorik instalatu beharrik gabe, `CREATE EXTENSION` exekutatu besterik ez da behar aktibatzeko:

  - [pgvector](https://github.com/pgvector/pgvector): bektoreen biltegiratzea eta antzekotasun-bilaketa, agente adimendunen oroimenerako eta bilaketa semantikotarako.
  - [pg_cron](https://github.com/citusdata/pg_cron): datu-basearen barneko zeregin programatuekin `cron` moduan bateragarria, Cron sintaxi estandarra erabiliz SQL denboran exekutatuz.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): hiru elementuzko multzoetan oinarritutako testuaren antzekotasun-bilaketa eta -konparazioa.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): hashak, enkriptazioa, pasahitzen laburpenak eta enkriptazio-desenkriptazioko ohiko beste funtzio batzuk.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): hainbat formatu estandarretako mundu mailako identifikatzaile bakarreko UUIDak sortzen ditu.
  - [citext](https://www.postgresql.org/docs/current/citext.html): maiuskulak eta minuskulak bereizten ez dituen kate mota, posta elektronikoko helbide eta erabiltzaile-izenetan maiz erabiltzen dena.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): hainbat hizkuntzako karaktereen azentu-markak kentzen ditu, bilaketa bateratuak errazteko.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): kateen editatze-distantzia eta ahoskera-antzekotasuna kalkulatzen ditu.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): zutabe bakarrean giltza-balio bik multzo arinak biltegiratzen ditu.

  Horrez gain, motorrak jatorriz onartzen ditu txinerako eta hizkuntza anitzetako testu osoaren bilaketak, eta C hedapen jatorrizko bateragarritasun-geruza ere eskaintzen du, kanpoko PostgreSQL pluginak beharren arabera kargatzeko.

## Objektu-biltegiratzean eraikitako giltza-balio motorra

- Objektu-biltegiratzean oinarritutako motor banatua ([SlateDB](https://github.com/slatedb/slatedb) erreferentzia):

  Datu-base tradizionalak taulak eta indeksak tokiko fitxategi multzo gisa idazten ditu zuzenean, eta makina bakarreko edukieraren eta fitxategi-atzerr kopuruaren mugak jasaten ditu.

  AnyDB-k [SlateDB](https://github.com/slatedb/slatedb) ikuspegiari jarraituz, LSM motor banatua zuzenean eraikitzen du objektu-biltegiratzearen geruzaren gainean: idazketak aurretiazko idazketa-logera joaten dira lehenik; datuak diskoan finkatu ondoren, aldaezinak eta ordenatutako datu-fitxategiak eta bertsioen zerrendak sortzen dira, eta guztiak objektu-biltegiratzearen geruzan gordetzen dira.

  Hiru kopia dituen datu-base banatu tradizionalarekin alderatuta (datuak hiru kopian gordetzen dira, eta hiruak berriz eta berriz konbinatu behar dira), objektu-biltegiratzearen geruzan zuzenean kokatzeak berez dakartza ezabatze-kodearen eta konpresio gardenaren abantailak; diskoaren erabilera erdira baino gehiago murrizten da, eta kopia anitzetako konbinazio berrizkatek eragindako idazketa- eta konputazio-gastu gehigarriak ere desagertzen dira.

  Datu-fitxategien atzeko konbinazioa eta zabor-bilketa behin bakarrik exekutatzen dira, eta prozesu independente batean banatu daitezke: `anydb-compactd`, makina merkeetan instalatuta, prozesu asinkrono gisa amaitzeko; horrela, lineako kontsulten CPUa eta disko-zabalera ez dira hartzen.

- Objektu-biltegiratzea eta datu-basearen motorra sistema bakarrean integratuta, urruneko deien gastuak ezabatzen dira:

  Merkatuan ohikoak diren «datu-basea + hodeiko objektu-biltegiratzea» irtenbideetan, loga diskoan idazteko edo datu hotzak itzultzeko bakoitzean, kanpoko S3 zerbitzura HTTPS bidezko deia egin behar da: domeinuaren izen-ebazpena, esku-hartze enkriptatua, sinadura bidezko autentifikazioa eta atebideko birbidalketa igarota, eskaera bakoitzak normalean 10 eta 50 milisegundo bitarteko denbora behar du; muturreko kasuetan, 50 eta 150 milisegundo edo gehiago irits daiteke. Idazketa maiztasun handiko kasuetan, interfaze-deien fakturak ere nabarmen handitzen dira.

  AnyDB-k objektu-biltegiratzea eta datu-basearen motorra sistema bakarrean integratzen ditu, kanpoko S3 atebideko katea erabat saihestuz:

  Makina bakarreko edo biltegiratze eta konputazio nahasiko noduetan, datu-basearen motorrak objektu-biltegiratzearen geruza zuzenean deitzen du prozesu bere barruan; sareko serializaziorik gabeko gasturik gabe, tokiko NVMe irakurketa-idazketak erabiltzen ditu, eta joan-etorri bakoitzak 0,1 eta 0,5 milisegundo bitarteko denbora hartzen du.

  Nodo anitzeko klusterretan, makina desberdinen arteko irakurketa-idazketetan ere, nodoek QUIC protokoloaren bidezko konexio binario luze eta arinak erabiltzen dituzte zuzenean komunikatzeko (sare barruan, lehenetsita enkriptatu gabe zuzenean transmititzen da, CRC32C egiaztapenarekin; sare publikoan, behar denean bi noranzko TLS enkriptazioa eta autentifikazioa aktibatzen dira). Leku-sare barruan, joan-etorriak 0,5 eta 2 milisegundo bitartekoak izan ohi dira.

  Kalkulu orokorren arabera, kanpoko hodeiko objektu-biltegiratzearekin lotutako arkitekturekin alderatuta, AnyDB-k bi bide nagusietan, trantsakzio-logaren sinkronizazioa eta diskoan gordetzea eta datu hotzen kontsultetan itzultzea, atzerapena 10 eta 50 aldiz murriztu dezake (hamarnaka milisegundotik milisegundo azpiko edo 1 eta 2 milisegundora), eta, aldi berean, kanpoko objektu-biltegiratzearen eskaera bakoitzeko kostuak erabat ezabatzen ditu.

  8 nukleoko YCSB estandar-proban, muturreko SQL puntu-kontsulten mediana 0,13 milisegundokoa da; irakurketa-idazketa nahasiko kargan, mediana 0,86 milisegundokoa. Erantzun orokorra tokiko datu-base baten mailara hurbiltzen da.

## Bi mailako nahasitako txanpona eta behar adina hotz-irakurketa

- Memoria eta tokiko diskoaren bi mailako nahasitako txanpona ([foyer](https://github.com/foyer-rs/foyer) erreferentzia):

  Objektu-biltegiratzearen kostu baxua eta edukiera mugagabea, eta tokiko datu-basearen atzerapen txikia bateratzeko, motorrak [foyer](https://github.com/foyer-rs/foyer) erreferentzia hartuta, nukleo bakoitzeko blokeorik gabeko bi mailako nahasitako txanpona inplementatu du.

  Lehen mailan, memoria barruko `S3-FIFO` txanpona erabiltzen da; bigarren mailan, tokiko NVMe disko-eremuko txanpona. Maiztasun-filtrotze baten bidez, behin eta berriz sarritan erabilitako datu-bloke beroak soilik sartzen dira diskoan, taula handien behin-behineko eskaneamenduek txanpon beroa hutsik uztea saihesteko.

  Datu-bloke bera berriz eskatzeko etengabeko eskaerak automatikoki bateratu eta biderikatzen dira, bloke beroak desaktibatzeak txanpona haustea eragitea saihesteko.

- Behar adina hotz-irakurketa, xehetasun mailan:

  Kontsulta hotzek cachean huts egiten dutenean, ez dago datu-fitxategi osoa deskargatu beharrik.

  Puntu-kontsultak, lehenetsitako 16 KB-ko datu-blokeetan (4 KB eta 64 KB artean doitu daitezkeenak), tarte zehatzak ekartzen ditu; fitxategi hotzaren amaiera lehen aldiz irakurtzean, 64 KB-ko bloke bakarrean batuta ekartzen ditu indizea eta iragazkiak.

  Eskualde-eskanak, berriz, ondoko blokeak automatikoki batzen ditu gehienez 1 MB-ko irakurketa jarraituak osatzeko, hotz abiarazteko atzerapena eta sekuentzialko emaria orekatuz.

## Kalkulu estatugabea eta iraunkortasunaren bermeak

- Kalkulu geruza estatugabea da; edozein unetan hedatu edo ukitu daiteke, eta eragiketa geldialdirik gabe:

  Konexioak eta kexak exekutatzen dituen SQL ateak ez du estatu batere; ez du daturik gordetzen lokalean, eta nodoak trafikoaren arabera aretoa edo murriztu daitezke edozein unetan.

  Zatiak irakurtzeko eta idazteko ardura duten gako-balio kalkulu nodoek ez dute mahaigain lokal batean datu gisa gordetzen: memoriako idazketa bufferra eta bi mailako cacheak edozein unetan baztertu daitezkeen azelerazio geruzak besterik ez dira, eta nodoek zatiak arretadun eskubide bakartzat bidez zerbitzatzen dute.

  Kalkulu nodo edozein aurrea irabaziz edo kendu daiteke, edo direktuki desaktibatu; ez da eskuzko berrabiarazketarik edo mahaigain lokal kopiatzerik behar.

  Nodo zaharraren arreta iragaten denean (lehenetsita 15 segundu, behar duzunean konfigura daitekeena) edo eskanezko itzaltze eta transferentzia gero, klisterrako beste nodoak automatikoki zatiak hartuko dituzte: lehenik, objektu biltegiratze geruzan eraera atomikoan gaineratu aitzina zenbakia eta hesia ezarriko dute, zuzenean baztertuz nodo zaharrak utzi ditzakeen geratzean idazketak, bi-kafa efektua saihesteko; gero, objektu biltegiratzean azken zerrenda irakurri eta diskoa gabe geratu diren logak berrabiaraz, eta azkar berreskuratuko dute zerbitzua.

- Iraunkortasunaren bermak (bidalitaiko transakzioen galtzerik ez):

  Datu-base erlazional guztietako transakzioak bidalitzea — zati bakarrekos edo zati artekoa izan ere — beti jarraitzen du sinkronizatutako talde-bidaltze ibilbidea: hainbat parallel transakzioen aurre-idazketa logak talde bateratuta, betiko idazketaren itxaropena objektu biltegiratze geruzan eta egiaztapena jaso arte, bezeroari bidalketa arrakastatsua itzul da.

  Nodo anitzeko klisteran, logak oinarrizko makinarietako gehiegiztasun bidez diskora gordetzen dira; bezeroak `COMMIT` arrakasta jasotzen badu, kalkulu nodoa hurrengo milisegundoan itzaltzen bada ere, bidalitaiko datuak ez dira ezin izan galtzea (datu galtezerik ez), eta bidali gabe dauden transakzioak automatikoki itzuliko dira akats berrabiaraztean.

  Gako-balio oinarrizko motorrek aukerako asinkrono taldeko diskorako idazketa modu ere gordetzen dute, datu galtearen lehenetsiko muturriak onartzen dituen eta zehaztasun handiaren pasapen-bidea bilatzen duten cache-mota eszenatokientzat behar duzunean aukeratzeko, eta estandar SQL transakzioek lehenetsita sinkronizatutako diskorako idazketa zorrotz ziurtatzen dute.

## Transakzio banatuen exekuzioa

- Erdiko ordu-ematea ez eta bertsio anitzeko zortziketak:

  AnyDBk ez du erdiko ordu-emate zerbitzari bakartzat batere, erdiko puntu-eragiketa botiloa eta nodo arteko timestamp jaso beharreko extra joan-etorria saihestu dute.

  Nodo bakoitzak ordu logiko hibridoa (HLC) erabiltzen du bertsio timestamp global eta monotono gaineratzaileak sortzeko; datu guztiak gako + timestamp bidez, bertsio anitzetan gordetzen dira, irakurketa eskaerak zuzenean irakurten du dagokion zortziketa bertsioa, eta irakurtzea eta idaztea elkarren artean ez blokeatzen dute.

- Idazketa bufferr lokalak eta gorde-puntu arinak:

  Transakzioa exekutatzen den bitarteko aldaketak lehenik lokal ordezka-geruzan buffertzen dira, bidalketa aurretik oinarrizko biltegiratzea ez kutsatzeko.

  Txertatutako `SAVEPOINT`ak eta lokalki itzultzea bakarrik desegiten du hedabide transakzioaren beraren aldatutako gakoak, kostua hedabide transakzioaren aldaketa kopuruarekin proportionala da, eta konplexu logika komerzialarekin eta akats kudeaketarekin egokia da.

- Zati bakarrekos zero koordenazio ibilbide azkarra:

  Datu-base edo zati bakarrekoko transakzio gehienak ez dute behar koordenazio konplexu bi-fasen bidalketa abiarazteko.

  Bidalketan, aldaketa guztiak zati berean badaude, motorak zuzenean zati barruan serial egiaztatzen du idazketa gatazkak eta aurre-baldintzak, talde sinkroniko bidalketa batez loga idazteak atomikoki eragiten du, ez dago transakzio egoera erregistro gehigunak, ezta nodo arteko koordenazio kosturik ere.

- Zati arteko behar duzunean bi-fasen bidalketa:

  Transakzio batek zati anitz aldatzen baditu aldi berean, automatikoki igo daiteke gako bakarlako puntu atomiko bidalketaz bi-fasen bidalketara:

  Lehen fasea (preparazioa): paraleloki idatzi den gako bloke iraunkorra (gakoaren kokapena eta iraupen epea) eta zain dauden erregistroak zati parte-hartzaile guztietan, eta sinkronizatutako diskorako idazketak; zati batek gatazka detektatzen badu, berehala gelditu eta gako blokeak garbitu.

  Bigarren fasea (gako bakarlako atomiko bidalketa): gakoaren kokatutako zatian idatzi bidalitaiko egoera eta bidalketa timestampa, eta sinkronizatutako diskorako idazketak. Epaletxe hau arrakastatsua bada, banatutako transakzio guztia atomikoki eragiten da; koordenazio nodoa une hartan kolpatzen bada ere, geroago geratutako gako blokea irakurtzen duten eskaerek automatikoki gakoaren egoera kontsultatuko dute, bidalketa aurrera eramateko edo iraungitako blokeak garbitzeko.

  Hirugarren fasea (gako zatikoa eragitea): paraleloki beste zati parte-hartzaileen gako blokeak datu bertsio formal bihurtu, eta bloke erregistroak garbitu.

- Auzipide maila osoak eta gogo-bide lineako blokeak:

  Jatorrizko euskaratuta PostgreSQL estandarra `READ COMMITTED` (lehenetsita, ezarpen bakoitza azken bidalitaiko zortziketa irakurtzen du), `REPEATABLE READ` (transakzio mailako zortziketa banaketa) eta banatutako `SERIALIZABLE` (bidalketan irakurketa multzoa eta adierazgarri garaia egiaztatzen, idazketa aldaratzea saihesteko).

  `SELECT ... FOR UPDATE` eta `FOR SHARE` gogo-bide lineako blokeak ere euskaratuta daude; lehiakortasun handiko linea beroen aldaketak zuzenean ilara blokean sartzen dira, optimistak berrizterik saihestuz.

## Datu-base mugagabeak eta taula mugabeak

PostgreSQL jatorrizkoak datu-base edo taula bakoitza sortzean fitxategi sistemako zuzen berriak, fitxategi fisiko anitz eta sistema katalogoen kopia sortu behar ditu, zenbat MB diskoko erabilera eta ezin ez da gogoratu memorian eta fitxategi esleitzen geratu; hamar milakoak sortu badira, nodoak erori egiten dituzte.

AnyDB-n, antolakuntza bakoitza, datu-baseak eta taulak bakarlako gako espazio ordenatuan aurrera-zenbaketa arinak dira, eta lerro datuak, indexak eta sistema katalogoa gako-balio kodeketa bakartzat gordetzen dira.

Datu-baseak edo taulak sortzeko ez dute fitxategi fisiko sortzen, prozesu bakartzatik edo memoria finko poolik esleitzen: antolakuntza edo datu-base hutsa sortzean, diskoko metadatu bakarlako 1 KB inguru gaineratzen da; taula hutsa sortzean, taula egitura metadatu batzuk gaineratzen dira.

Funtzionamendu aldirako metadatuak eta datu blokeak behar duzunean kargatzen dira, inaktiboak automatikoki baztertuta. Cluster batean milioika agente sortu eta luze denboraldian hutsik dauden datu-baseak eta taulak dauden kasuan, eskaerarik ez denean memoria kostua ia zerua da, eskaera denean berehala erantzuten da, eta negozioan jada handitu denean, oinarrizko zati mekanismoa automatikoki horizontalean hedatzen da.

## Nola partekatzen dute PostgreSQL eta Valkey oinarrizko gaiak

PostgreSQL eta Valkey bezero protokolo desberdinak erabiltzen dituzte, baina enplegadu katalogoak, transakzio biltegiratzea eta erabilera laburdurak mekanismo partekatua dute. Biak gako aurreziz banaturik daude, eta aplikazioak ez du behar enplegadu bakoitzera Valkey instantzia banaka ezartzeko.

Administratzailek PostgreSQL-en `anydb.valkey_enable()` deituz baliabideak aktibatzen ditu, irakurketa bakarreko sistema taulen bidez baimenak eta kopia ezarpenak kontsultatzen. Aplikazioek Valkey portutik gako-balioak irakurtzen eta idazten dituzte, eta script-ko komandoek transakzio bera erabiltzen dute.

MariaDB eta Oracle protokoloak oraindik planeatuta daude.

## Hurrengo urratsa

- [Funtzio exekuzio-ingurunea eta hedapen zerbitzuak](./runtime.md): prozesu bereko bezero-laguntzarik gabeko funtziak, denbora-tasak eta web zerbitzari hondo-infraegiturak ezagutzeko.
- [PostgreSQL aktibazioa eta baimenak](../pg/provision.md): antolakuntzak, datu-baseak, papeiak sortzea eta barrukoa hedapenak gaitzea.
- [Konexioak eta eguneroko erabilera](../pg/usage.md): `psql`, hizkuntza-gidariak, bektore bilaketak, denbora-tasak eta aurrezketa kontsulta erabiltzea.
- [Valkey aktibazioa eta baimenak](../valkey/provision.md)
- [Lurreko cluster](../deploy/cluster.md): hiru nodo erabilgarritasun altuak edo biltegiratze-kalkulua banatutako clustera ezartzea.
