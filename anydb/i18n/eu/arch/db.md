# Datu-base erlazionalaren geruza

Objektu-biltegiratzearen geruzaren gainean, PostgreSQL-rekin jatorriz bateragarria den datu-base erlazional banatua eraikitzen da, makina bakarreko arintasuna eta eskalazio horizontala uztartuz.

## PostgreSQL-rekin bateragarritasuna

- Protokoloaren eta ekosistemaren jatorrizko bateragarritasuna:

  PostgreSQLren lineako protokoloarekin zuzenean bateragarria da; `psql` eta hainbat hizkuntzako dagoeneko gidariak erabil daitezke arazorik gabe konektatzeko, negozio-kodea berridatzi beharrik gabe.

  Transekzio osoak, kontsulten optimizazioa, taulen lineako aldaketak eta erreplikazio logikoa onartzen ditu; datu-base nagusi independente gisa ez ezik, dagoeneko PostgreSQLren erreplikazio logikoko fluxuak harpidetu daitezke babeslanetarako, irakurketa-soiltzeko edo leuntasunezko migrazioetarako.

- Kutxatik atera eta erabilgarri dauden integratutako pluginak:

  PostgreSQLren ohiko plugin hauek Rusten berridatzi ditugu, motorraren barruan zuzenean integratuta; kanpoko libreria dinamikorik instalatu beharrik gabe, `CREATE EXTENSION` exekutatzearekin aktibatu daitezke:

  - [pgvector](https://github.com/pgvector/pgvector): bektoreen biltegiratzea eta antzekotasun-bilaketa, agente adimendunen memoria eta bilaketa semantikorako.
  - [pg_cron](https://github.com/citusdata/pg_cron)：datu-basearen barruko programatutako taskeak, SQLa Cron estandarreko sintaxiarekin aldizka exekutatuz。
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigrametan oinarritutako testuaren antzekotasun-bilaketa eta -konparazioa.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): hashak, enkriptazioa, pasahitzen laburpenak eta bestelako enkriptazio-desenkriptazioko funtzio ohikoak.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html)：hainbat formatu estandarretako identifikatzaile global bakarreko UUIDak sortzeko。
  - [citext](https://www.postgresql.org/docs/current/citext.html): maiuskulak eta minuskulak baztertzen dituen kate mota, posta elektronikoko helbide eta erabiltzaile-izenetan maiz erabiltzen dena.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): hainbat hizkuntzako karaktereen azentu-markak kentzeko, bilaketa bateratua errazteko.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): kateen editatze-distantzia eta ahoskera-antzekotasuna kalkulatzeko.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): zutabe bakarrean giltza-baliko bik multzo arinak biltegiratzeko.

  Horrez gain, motorrak jatorriz onartzen ditu txinerako eta hizkuntza anitzetako testu osoaren bilaketak, eta C hizkuntzako hedapen-bateragarritasun-geruza bat ere eskaintzen du, kanpoko PostgreSQL pluginak beharren arabera kargatzeko.

## Objektu-biltegiratzean eraikitako giltza-balio motorra

- Objektu-biltegiratzerako motor banatua ([SlateDB](https://github.com/slatedb/slatedb) erreferentziaz):

  Datu-base tradizionalak taulak eta indexak tokiko fitxategi multzo gisa idazten ditu zuzenean, makina bakarreko edukieraren eta fitxategi-atzitzaileen kopuruaren murrizketak jasanez.

  AnyDBk [SlateDB](https://github.com/slatedb/slatedb)ren ikuspegia hartzen du erreferentzia gisa, eta LSM motor banatua objektu-biltegiratzearen geruzaren gainean eraikitzen du zuzenean: idazketak aurretiazko idazketa-logera joaten dira lehenik; datuak diskoan finkatu ondoren, aldaezinak eta ordenatutako datu-fitxategiak eta bertsioen zerrendak sortzen dira, eta denak objektu-biltegiratzearen geruzan gordetzen dira.

  Hiru kopia dituen datu-base banatu tradizionalarekin alderatuta (datuak hiru kopian gordetzen dira, eta kopia bakoitzak berriz konbinatu behar du), objektu-biltegiratzearen geruzan zuzenean kokatzeak berez dakartza ezabatze-kodearen eta konpresio gardenaren abantailak: diskoaren erabilera erdira baino gehiago murrizten da, eta kopia anitzetako konbinazio berririek eragindako idazketa- eta konputazio-gastu gehigarriak ere desagertzen dira.

  Datu-fitxategien atzealdeko konbinazioa eta zabor-bilketa behin bakarrik exekutatzen dira, eta prozesu independente batean bana daitezke: `anydb-compactd` prozesua makina merkeetan instalatuta, asinkronoki amaitzen da, lineako kontsulten CPUa eta disko-banda-zabalera bereganatu gabe.

- Objektu-biltegiratzea eta datu-basearen motorra sistema bakarrean integratuta, urruneko deien gastuak ezabatzen dira:

  Merkatuan ohikoak diren «datu-basea + hodeiko objektu-biltegiratzea» irtenbideetan, loga diskoan idazteko edo datu hotzak itzultzeko bakoitzean, kanpoko S3 zerbitzura HTTPS bidezko deia egin behar da: domeinuaren bilaketa, esku-hartze enkriptatua, sinadurazko autentifikazioa eta atebideko birbidalketa igarota; eskaera bakoitzak normalean 10 eta 50 milisegundo bitarteko denbora behar du, muturreko kasuetan 50 eta 150 milisegundo edo gehiago irits dadin; idazketa maiztasun handiko kasuetan, interfaze-deien faktura nabarmena ere sortzen da.

  AnyDBk objektu-biltegiratzea eta datu-basearen motorra sistema bakarrean biltzen ditu, kanpoko S3 atebideko katea erabat saihestuz:

  Makina bakarreko edo biltegiratze-konputazioa nahasiko noduetan, datu-basearen motorrak objektu-biltegiratzearen geruza bere prozesu barruan deitzen du zuzenean, sareko serializaziorik gabeko gastuarekin; tokiko NVMe irakurketa-idazketak erabiltzen ditu, eta joan-etorri bakoitzak 0,1 eta 0,5 milisegundo bitarteko denbora hartzen du.

  Nodo anitzeko klusterretan, makina desberdinen arteko irakurketa-idazketetan ere, nodoek QUIC protokoloaren bidezko konexio binario iraunkor arin bat erabiltzen dute zuzeneko komunikaziorako (sare barruan, lehenetsita enkriptatu gabe eta CRC32C egiaztapenarekin transmititzen dira; sare publikoan, behar den bitartean, bi noranzkoetako TLS enkriptazioa eta autentifikazioa aktibatzen dira). Leku-sare barruan, joan-etorriak 0,5 eta 2 milisegundo bitartekoak izan ohi dira.

  Kalkulu orokor batean, kanpoko hodeiko objektu-biltegiratzearekin lotutako arkitekturekin alderatuta, AnyDBk transakzio-logaren sinkronizazio-diskoan idazteko eta datu hotzen kontsulten itzulera bide bi horietan atzerapena 10 eta 50 aldiz murriztu dezake (hamarnaka milisegundotik milisegundo azpiko edo 1 eta 2 milisegundora), eta, aldi berean, kanpoko objektu-biltegiratzearen eskaera bakoitzeko kostuak erabat ezabatzen ditu。

  8 nukleoko YCSB estandar-proban, muturreko SQL puntu-kontsulten atzerapen medianoa 0,13 milisegundokoa izan zen; irakurketa-idazketa nahasiko kargan, atzerapen medianoa 0,86 milisegundokoa izan zen, eta erantzun orokorra tokiko datu-baseen mailara hurbildu zen.

## Bi mailako cache nahasia eta beharren arabera egindako irakurketa hotza

- Memoria eta tokiko diskoaren bi mailako cache nahasia ([foyer](https://github.com/foyer-rs/foyer) erreferentziaz):

  Objektu-biltegiratzearen kostu baxua eta edukiera mugagabea, eta tokiko datu-basearen atzerapen txikia uztartzeko, motorrak [foyer](https://github.com/foyer-rs/foyer) erreferentzia hartuta, nukleo bakoitzeko blokeorik gabeko bi mailako cache nahasia inplementatu du.

  Lehen mailan, memoria barruko `S3-FIFO` cachea erabiltzen da; bigarren mailan, tokiko NVMe disko-eremuko cachea. Maiztasun-iragazki batek, behin eta berriz sarritan erabilitako datu-bloke hotak soilik sartzen ditu diskoan, taula handien behin-behineko eskaneamenduek cache beroa huts ez dezan.

  Datu-bloke bera hainbat tokitatik eskatzen denean, itzulera-eskaerak automatikoki bateratu eta biderik gabe kentzen dira, hotspot baten hutsegiteak cachearen kolapsoa eragitea saihesteko.

- Xehetasun-mailako irakurketa hotza, beharren arabera:

  Kontsulta hotzak cachean ez badu zehaztapenik, ez da datu-fitxategi osoa deskargatu behar.

  Puntu-kontsultak 16 KB-ko datu-bloke estandarraren arabera (4 KB-tik 64 KB-ra egokitu daiteke) zehaztasunez eskatzen du datuak; fitxategi hotzaren amaiera lehen aldiz irakurtzean, 64 KB-ko bloke batean indexa eta iragazkia batera itzultzen dira.

  Eremu-eskaneamenduek, berriz, elkarren ondoko blokeak automatikoki bateratzen dituzte gehienez 1 MB-ko irakurketa jarraituak osatzeko, abiarazte hotzeko atzerapena eta sekuentzialaren bolumena orekatuz。

## Egoerarik gabeko konputazioa eta iraunkortasun-bermea

- Kalkulu-geruza egoeragabea da; edozein unetan eskalatu edo murriztu daiteke, eta nodoak erortzeak ez du zama sortzen:

  Konexioak eta kontsultak exekutatzeaz arduratzen den SQL atebidea erabat egoeragabea da; ez du bertan datu iraunkorrik gordetzen, eta trafikoaren arabera nodoak edozein unetan gehitu edo kendu daitezke.

  Fragmentuen irakurketa- eta idazketa-eragiketak egiten dituzten gako-balio kalkulu-nodoek ere ez dute bertako diskoan datu autoritatiborik gordetzen: memoria-buferrak eta bi mailako cacheak edozein unetan bota daitezkeen azelerazio-geruzak baino ez dira; nodoek alokairu-baldintzapeko esklusibotasun-zerbitzuen bidez soilik kudeatzen dituzte fragmentuak.

  Kalkulu-nodo batek ustekabean korrontea galtzen badu, behartzera ixten bada edo zuzenean saretik kendzen bada, ez da beharrezkoa eskuiz berreraikitzea edo bertako diskoaren edukiak kopiatzea.

  Nodo zaharraren alokairua iraungitzean (lehenetsita 15 segundokoa, baina beharren arabera konfiguragarria) edo nodoak bere kabuz itzali eta lana beste bati entregatu ondoren, klusterrako gainerako nodoek fragmentua automatikoki bereganatzen dute: lehenik, objektu-biltegiratze-geruzan garaia atomikoki handitzen dute hesi bat ezartzeko, eta nodo zaharrak balizko geratutako idazketa atzeratuak zuzenean baztertzen dituzte, garun-banaketa saihesteko; ondoren, objektu-biltegiratzean azken zerrenda irakurri eta diskoan oraindik ez idatzitako logak berriz erreproduzitzen dituzte, zerbitzua azkar berreskuratzeko.

- Iraunkortasun-bermea (bidalitako transakzioak ez dira batere galtzen):

  Datu-base erlazional bateko transakzio guztien konmitamendua —fragmentu bakarrekoa edo fragmentu anitzekoa— konmitamendu-talde sinkronoaren bidez egiten da derrigorrez: aldi berean exekutatutako transakzio batzuen aurretik idatzitako logak multzoka bateratzen dira, eta objektu-biltegiratze-geruzan iraunkorki idatzi eta berrespena jaso arte itxaron ondoren bakarrik itzultzen zaie bezeroei konmitamendu arrakastatsua dela.

  Nodo anitzeko kluster batean, logak azpiko sisteman hainbat makinetan redundante gordetzen dira; bezeroak `COMMIT` arrakastatsua jasotzen duen unetik aurrera, kalkulu-nodoa hurrengo milisegundian korrontea galdu arren, bidalitako datuak ez dira inoiz galduko (datu-galera zero), eta konmitatu gabeko transakzioak automatikoki atzera egingo dira akatsa berreskuratzean.

  Azpiko gako-balio motorrak aukeran diskoan asinkronoki eta multzoka gordetzeko modua ere mantentzen du; datu-galera-leiho oso laburra onartu eta bideragarritasun muturra bilatzen duten cache-eszenatokiak beharrazoenez erabil dezakete, eta SQL transakzio estandarrek lehenetsita diskoan sinkronoki gordetzea zorrotz bermatzen dute.

## Transakzio banatuen inplementazioa

- Erdigaberik gabeko denbora-ematea eta bertsio anitzeko instantzia-argazkiak:

  AnyDB-k ez du denbora-zerbitzari zentral independente baten mende jartzen; horrela, erdiguneko bakartze-puntuko estaldura saihesten da, eta nodoen artean denbora-txartela eskuratzeko joan-etorri gehigarriak ere ez dira behar.

  Nodo bakoitzak logika-erloju mistoa (HLC) erabiltzen du mundu-mailako, gero eta handiagoak diren bertsio-txartelak sortzeko; datu guztiak gakoaren eta txartelaren arabera bertsio anitzetan gordetzen dira, eta irakurketa-eskaerek zuzenean irakurtzen dute dagokien instantzia-argazkiaren bertsioa, irakurketa eta idazketa elkarri oztopo egin gabe.

- Bertako idazketa-buferra eta gordetzeko puntu arinak:

  Transakzioa exekutatzean egindako aldaketak lehenik bertako gainjartze-geruzan bufertatzen dira; konmitatu aurretik ez dute azpiko biltegiratzea kutsatzen.

  `SAVEPOINT` sarritan erabil daiteke, eta atzeraegite partzialak azpi-transakzioak berak aldatutako gakoak soilik desegiten ditu; kostua azpi-transakzioaren aldaketen proportzionala da, eta logika neguzkor konplexuetarako eta akatsak kudeatzeko egokia da.

- Fragmentu bakarreko bide azkarra, koordinaziorik gabe:

  Datu-base edo fragmentu bakarreko transakzio gehienek ez dute bi faseko konmitamendu konplexurik abiarazi behar.

  Konmitatzean aldaketa guztiak fragmentu berean badaude, motorrak fragmentu barruan bereizita egiaztatzen ditu idazketa-gatazkak eta aurretiazko baldintzak; konmitamendu-talde sinkrono bakar baten bidez logara idatzi eta berehala bihurtzen dira indarrean, transakzio-egoerari buruzko erregistro gehigarririk gabe eta nodoen arteko koordinazio-kosturik gabe.

- Fragmentu anitzeko bi faseko konmitamendua, beharren arabera:

  Transakzio batek fragmentu anitz aldi berean aldatzen dituenean, automatikoki bi faseko konmitamendura igotzen da, gako primarioa konmitamendu atomiko bakarreko puntu gisa erabiliz:

  Lehen fasea (prestatzea): aldi berean idazten dira parte hartzen duten fragmentu guztietan asmo-izpirilu iraunkorrak (gako primarioaren kokalekua eta iraungitze-denbora erregistratuz) eta zintzilik dauden erregistroak, eta guztiak diskoan sinkronizatzen dira; fragmentu batek gatazka aurkituz gero, berehala bertan behera uzten du prozesua eta asmo-izpiriluak garbitzen ditu.

  Bigarren fasea (gako primarioaren konmitamendu atomikoa): gako primarioa dagoen fragmentuan idazten dira konmitatutako egoera eta konmitamendu-txartela, eta diskoan sinkronizatzen dira. Urrats hau arrakastaz amaituz gero, transakzio banatu osoa atomikoki indarrean jartzen da; koordinatzaile-nodoa une horretan erortzen bada ere, gero asmo-izpirilu geratuekin etorritako eskaerek automatikoki egiaztatuko dute gako primarioaren egoera, konmitamendua aurrera eramateko edo izpirilu iraungituak garbitzeko.

  Hirugarren fasea (fragmentu sekundarioetan indarrean jartzea): gainerako fragmentu parte-hartzaileetako asmo-izpiriluak aldi berean datu-bertsio ofizial bihurtzen dira, eta izpirilu-erregistroak garbitzen dira.

- Isolamendu-maila osoa eta lerroko izpiril pentsatzaileak:

  Jatorrizko moduan onartzen ditu PostgreSQL estandarraren `READ COMMITTED` (lehenetsia: esaldi bakoitzak azken konmitatutako instantzia-argazkia irakurtzen du), `REPEATABLE READ` (transakzio-mailako instantzia-argazkiaren isolamendua) eta `SERIALIZABLE` banatua (konmitatzean irakurketa-multzoa eta predikatuaren garaia egiaztatzen ditu, idazketa-desbideratzea saihesteko).

  Halaber, onartzen ditu `SELECT ... FOR UPDATE` eta `FOR SHARE` lerroko izpiril pentsatzaileak

## Datu-base infinituak eta taula infinituak

PostgreSQL jatorrizkoan, datu-base edo taula bakoitza sortzean, sistema-fitxategietan direktorio berriak, fitxategi fisiko asko eta sistema-direktorioen kopiak sortu behar dira; diskoan megabatekin, memoria egonkor nabarmenekin eta fitxategi-ekuilibrioekin gastatzen da, eta hamar milaka baino gehiago sortzean nodoa kolpatzen du.

AnyDBn, erakunde, datu-base eta taula bakoitza gako-espazio ordenatu bateratuan dagoen prefijo zenbakidun arin bat besterik ez da; ilara-datu guztiak, indizeak eta sistema-direktorioak gako-balio kodeaketa bateratuan gordetzen dira.

Datu-baseak eta taulak sortzean ez dira fitxategi fisikorik sortzen, ezta prozesu independenteak edo memoria-pool finkorik esleitzen ere: erakunde huts edo datu-base huts bat sortzean, diskoan 1 KB inguruko metadatuak baino ez dira gehitzen; taula huts bat sortzean, ehunka byteko taula-egitura metadatuak baino ez dira gehitzen.

Exekuzio-unean metadatuak eta datu-blokeak beharren arabera kargatzen dira, eta erabiltzen ez direnak automatikoki kendzen dira. Klusterrean milioika agente-k sortutako eta luzaroan lo dauden datu-base eta taulak egon arren, eskaerarik ez dagoenean memoriaren gastua ia zero da; eskaera dagoenean berehala erantzuten du, eta negozio-bolumena izugarri handitzean, azpiko zatiketa-mekanismo berak automatikoki eskalatzen du horizontalki.

## Etorrera plangintza

Etorkizunean, oinarri beraren gainean Valkey, MariaDB eta Oracle protokoloetarako euskarria zabalduko da.

Hau ez da hainbat datu-base prozesu berean sartzea soilik; azpiko deskonexio-diseinatik dator:

- Protokoloa eta biltegiratze-exekuzioa deskonektatuta:

  Objektu-biltegiratzea, transakzio banatuetarako gako-balioak, indizeak, testu osoaren bilaketa, baita SQL eskaeren plangintza eta exekuzio-eragile orokorrak ere, guztiak datu-base jakin baten lerro-protokoloetatik deskonektatuta daude.

  Datu-base-protokolo berri bat integratzeko, sare-protokoloa eta sintaxi-dialektoko egokitzapena bakarrik inplementatu behar dira; ondoren, biltegiratze- eta exekuzio-nukleo egiaztatua zuzenean berrerabil daiteke.

- Anitza-erabiltzaile eta gako-espazioko bakartze bateratua:

  Sarbidea, erakundeen bakartzea, baimenen egiaztapena eta erabilera-erregistro denboran errealean hasieratik motorraren motaren arabera abstraktu dira; protokolo desberdinek gako-espazioko prefijo independenteetan gordetzen dituzte datuak, elkarri eragin gabe.

  Etorkizunean hainbat datu-base-protokolo aktibatzean, biltegiratze-kluster eta mantentze-lanetako sistema bera mantendu besterik ez da beharko; ez da datu-base bakoitzerako banaka kokatu eta babes-kopia egin beharko.

## Hurrengo urratsa

- [Funtzioen exekuzio-unea eta hedapen-zerbitzuak](./runtime.md): prozesu bereko zerbitzurik gabeko funtzioak, egindako zereginak eta webguneen atzeko oinarrizko azpiegitzak ezagutu.
- [PostgreSQL aktibazioa eta baimenak](../pg/provision.md): erakundeak, datu-baseak, erolak sortu eta barneko hedapenak gaitu.
- [Konexioa eta eguneroko erabilera](../pg/usage.md): `psql`, hizkuntza-driberak, bektore-bilaketa, programatutako zereginak eta faktura-bilaketa erabiltzea.
- [Lineako klusterra](../deploy/cluster.md): hiru nodozko erabilgarritasun handiko klusterra edo biltegiratze-kalkulazio bereiztutako klusterra desplegatzea.
