<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Egin klik AnyDB datu-base banatua probatzeko" />
    </picture>
  </a>
</p>

# AnyDB

Adimen artifizialaren aroan, datu-baseen erabiltzaile nagusiak gizakietatik agente adimendunetara pasatzen ari dira.

Elkarrizketa bat, zeregin bat, aplikazio bat sortzea: datu-baseak edonon eta edonoiz sortzen dira, etengabe hazten.

Datu-base infinituen eredu berri honek zuzenean hautsi egiten ditu datu-base tradizionalen arkitektura:

- Kargu izugarriko mikrodatu-baseak eutsin ezin:

  Datu-base tradizionalek instantzia bakoitzari prozesuak, memoria partekatua eta konexio-poolak esleitzen dizkiete; inaktibo dauden ere, memoria handia erabiltzen dute.

  Edonoz sortu eta luzaro lo egiten duten mikrodatu-base infinituen aurrean, hardwarea eta fakturak ezin dute kontuak bat etorri.

- Operazio-lanen konplexutasun handia:

  Garapen-kostuak etengabe jaitsi ahala, «webgune bat esaldi batez sortzea» ohitura bihurtu da.

  Agente adimendunei inguruneak prestatzea eta giltzak konfiguratzeari lotutako lanak operazio-kostu berriak bihurtzen ari dira.

  Datu-baseak, objektu-biltegiratzea, domeinu-izenak, ziurtagiriak, posta elektronikoa, zeregin programatuak eta abar, eta abar.

  Zerbitzu-multzo asko bakoitza bere buruaren kabuz jarduten du, mantentze-kostu handiarekin.

- Hedagarritasun mugatua:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) bezalako soluzioak SQLite-n eta objektu-biltegiratzean oinarrituta daude; hasiera arina izan arren, datu-base baten edukiera-muga 10 GB besterik ez da, eta idazketak puntu bakarreko kateamenduari jarraitzen dio.

  Edozein unetan sortutako aplikazio baten trafikoak edo datu-kopuruak bat-batean gora egiten badu, berehala talka egingo du edukieraren eta zama-ahalmenaren arkitektura-murriarekin.

Aro berriak arkitektura berria behar du.

AnyDB horretarako sortu da, Rust-en oinarrituta, zerotik eraikita.

## Arkitektura teknikoa

AnyDB = objektu-biltegiratzea + datu-basea + zerbitzari gabe funtzioen exekuzio-ingurunea + zeregin programatuak + posta-zerbitzaria + ziurtagirien eskaera automatikoa + domeinuen izen-ebazpena + …

### Objektu-biltegiratze-geruza

Objektu-biltegiratze-geruza da sistemaren iraunkortasun-oinarrizkoa; nodo parekideen diseinua erabiltzen du, kanpoko zerbitzurik gabe adostasuna lortzeko; datuak ezabaketa-kodetzean eta geruzakatutako konpresio gardenan oinarrituta gordetzen ditu, eta zerbitzua etenerik gabe hedatzeko aukera eskaintzen du.

#### S3 protokoloarekin bateragarria

- Interfaze estandarra berehala erabilgarri:

  Kanpoko interfazeak jatorrizko S3 protokoloarekin bateragarria da; sinadura bidezko autentifikazioa, zatikatutako igotzea, bertsio-kontrolla, zerbitzari-aldeko enkriptatzea, sarbide-politikak, zeharkako domeinuen konfigurazioa eta bizi-zikloaren amaierako automatikoak ezabatzea onartzen ditu.

  Uneko hizkuntza guztietako S3 bezeroek eta tresnek, aldaketarik egin gabe, zuzenean konektatu ahal dute.

- Objektu handi eta txikiak batera optimizatuak:

  Objektu txikiak idazten aurretik automatikoki paketatzen eta bateratzen dira, fitxategi txiki kopuru izugarriek indizea gainditzea saihesteko; objektu handiek, berriz, irakurketa eta idazketa estrimatuak erabiltzen dituzte, fitxategi osoa memorian aldi baterako gordetzen ez dutela.

  Biltegi-ontzien eta objektuen metadatuak balio-ketako geruza banatua berrerabiltzen dute; datu-blokeek, berriz, objektu-biltegiratze-geruzara zuzenean joaten dute.

#### Ezabaketa-kodetuzko biltegiratzea

- Klusteraren tamainaren arabera malgu konfiguragarria:

  Ezabaketa-kodetzeak datu sorta bat `K` datu-bloketan banatzen du, eta gero `M` egiaztapen-bloke kalkulatzen ditu; guztira, `K+M` zatiki sortzen dira, nodo edo disko desberdinetan banatuta.

  Datu-blokeak nahiz egiaztapen-blokeak hondatuta dauden ere, aldi berean hondatutako kopurua `M`-tik ez bada handiagoa, geratzen diren edozein `K` zatikietatik jatorrizko datuak osorik berreraiki daitezke.

  Adibidez, `2+1`-eko 3 zatikiren kasuan, edozein 1 hondatuta gero, geratzen diren 2 zatikiek berreskuratu ahal izango dute; `4+2`-eko 6 zatikiren kasuan, aldi berean edozein 2 hondatuta ere osorik berreskuratu ahal izango da.

  Makina bakarraz, lehenetsita zuzeneko idazketa (`1+0`), gehikuntza-generikorik gabe.

  Klusterak nodo gehiago izanikoan, egiaztapen-blokeak datu-bloke gehiagotara banatu ahal dira, eta unitate bakoitzeko eraginkorra den biltegiratze-kostua jaitsi egiten da.

  3 nodoen kluster txikian `2+1` konfiguratu daiteke, 1,5 aldiko espazioarekin soilik, hiru kopia tradizionalen aldean disko-espazioaren 50% aurreztuz; 6 disko edo gehiagok `4+2` onartzen dute, 1,5 aldiko espazio berean bi disko hutsegiteari aldi berean eusten eta; 10 disko edo gehiagoko kluster handiak `8+2` edo `16+4` erabil ditzakete, 1,25 aldiko espazioarekin soilik, hiru kopien aldean disko-espazioaren 58% baino gehiago aurreztuz.

- Disko motelak saltatzea eta irakurketa paraleloa:

  Sistemak disko bakoitzaren osasun-egoera denbora errealean jarraitzen du, eta disko motel edo okertu bat aurkituz gero, automatikoki saltzen du.

  Irakurtzean, disko askotatik aldi berean eskuratzen dira datuak; `K` zatiki lortu bezain laster datu osoa berreraikitzen da, eta disko motel bakar batek ez du erantzun orokorra moteltzen.

- Atzeko berreskuratzea eta bide-aldaketa automatikoa:

  Atzealdean, aldizkako ikuskapenak egiten dira, eta hondatutako edo falta diren datu-zatikiak konpontzen dira.

  Sarean irakurketa eta idazketa aktiboak detektatzean, berreskuratze-zereginak berez moteltzen dira, bideak uzteko eta ez lehiatzeko zerbitzuaren bandazabalarekin.

#### Geruzakatutako konpresio garden

- Hotz-berro mailakako konpresioa:

  Geruza behekoak Rust hutsean garatutako `mzstd` (Zstandard) eta LZ4 integratzen ditu.

  Datu beroek konpresio azkarra erabiltzen dute atzerapena mantentzeko; datu epel eta hotzek, berriz, konpresio-tasa handiko `mzstd` erabiltzen dute, hiztegi partekatua onartuz. Datu-baseko erregistroek, JSONek, egunkariek eta testu ohiek, oro har, %50etik %75era arteko espazio-aurrezpena gehiago lor dezakete.

- Konprimaezinak automatikoki saltatzea:

  Formatu konprimatuak dagoeneko daudenak (JPEG, PNG, WebP, MP4, GZIP...) baita entropia handiko datu enkriptatuak ere automatikoki identifikatzen dira; konprimatu ezin bada, jatorrizko formakoan diskoan gordetzen da, CPU alferrik galdu gabe. Konpresioaren etekina oso txikia denean ere, jatorrizko datuak gordeko dira.

- Aurrezpenak pilatuta:

  Ezabaketa-kodetzea konpresio gardenarekin konbinatuta, datu ohiko testu eta egituratuen disko-erabilera, konprimatu gabeko hiru kopia tradizionalen aldean, jatorrizkoaren laurdenera edo zortzidenera jaits daiteke.

#### Hedapen beroa linean eta itxitura dotorea

- Pool berriak linean eguneratzea (adibidez, `2+1`-tik `8+2`-ra):

  Biltegi-pool zaharraren `K+M` datuak diskoan blokeatuta geratzen dira; hedapenak ez du disko zaharrak bota eta datuak berriz kalkulatzea behar.

  Klusterra eskala txikiagotik handiago batera handitzean, makina berriak espazio-erabilera txikiagoko proportzio zabal batera (adibidez, `8+2`) pool berri gisa antolatzea besterik ez da behar. Sistemak makina berri guztiak linean daudela, disko-kopurua bat datorrela eta helbideek gatazkarik ez dutela egiaztatu ondoren, poola atomikoki linean jar daiteke, zerbitzua etenerik gabe.

  Nodo bakoitzaren atzealdeak klusteraren topologiaren aldaketak etengabe zaintzen ditu; nodoak gehitu, kendu edo helbidea aldatzean, konexioak berotik freskatzen dira automatikoki, zerbitzua berrabiarazi gabe.

- Datu berriak pisuaren arabera bideratzea:

  Pool bakoitzak idazteko pisua bereizki doitu dezake. Pool berria linean jarri ondoren pisua handitzean, datu berriak automatikoki pool espazio-erabilera txikiagoko berriara joango dira; datu zaharrak pool zaharrean geratuko dira, ohiko moduan irakurtzeko.

- Abiadura mugatuta hustea eta pool zaharrak segurtasunez erretiratzea:

  `2+1` pool zaharra erretiratu edo makina zaharrak kentzea behar denean, pool zaharraren pisua 0-ra murrizten da, hustu-egoeran sartzeko.

  Atzealdeak abiadura mugatuta datu zaharrak pool berriera eramango ditu; eten-puntutik berreskuratzea eta edukia egiaztatzea onartzen ditu. Indizea aldatu ondoren, datu zaharrak ezabatzen dira; idazketa paraleloa agertuz gero, automatikoki saihesten dira, eta poola guztiz hustu ondoren, pool zaharra segurtasunez erretiratu edo makina zaharrak berrerabil daitezke.

#### Adostasun-protokoloa eta bideratze koherentea

- QuePaxa lekuko adostasuna:

  Propietateko [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) erabiltzen du klusterko kideak, zatikien jabetza eta nagusi-ordezkariaren trukeak kudeatzeko, metadatu-kluster independenteen menderik gabe.

  Egoera normalean, sareko joan-etorri bakar batekin konfirmatu daiteke bidalketa; sareko gorabeherak edo nodo-hutsegiteak gertatuz gero, automatikoki aldatu eta konbergitzen da, bifurkazio-egoerak saihesteko.

- MementoHash bideratze koherentea:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) erabiltzen du zatikiak nodo guztietan modu orekatuan mapatzeko, nodo birtualen eraztun astunak mantendu beharrik gabe.

  Nodo bat gehitu edo lineatik kentzean, eragindako datu-tarte txiki bat baino ez da migratzen, eta horrela hedapenak ez du sare osoaren datuak berrabiaraztea eragiten.

#### Tokiko direktorioa eta Linux-eko disko biluzira zuzeneko idazketa

Garapenerako eta instalazio arinetarako, tokiko direktorioetan zuzenean irakurri eta idatzi daiteke, berehala erabilgarri.

Linux ekoizpen-klusterrak zubi-diskoak zuzenean har ditzakete, fitategia gaindituz gainkostu gehigarriak murriztuz.

### Datuabide erlazionalaren geruza

Objektu-biltegiratze geruzaren gainean, PostgreSQL-ekin jatorrizki bateragarria den datuabide erlazional banatua eraikitzen da, nodo bakarreko arintasuna eta hedaketa horizontala alderatuz.

#### PostgreSQL-rekin bateragarria

- Protokolo jatorrikoak eta ekosistema bateragarritasuna:

  PostgreSQL-en kable-protokoleari zuzenean bateragarria; `psql` eta hizkuntza bakoitzeko gidatzaile existenteek zuzenean konektatu ahal izango dute, negozio-koda berridaztu gabe.

  Transakzio osokoak, kexio-optimizazioa, online taula-aldaketak eta errepikapen logikoak babestuta; oinarrizko datuabide independente gisa funtzionatzaz gainera, PostgreSQL-en errepikapen logikoaren oraingo flujuari ere harpidetu daiteke babeskopia, irakurketa-soileko banaketa edo migrazio lasaia egiteko.

- Barneko plugginak, esnatu eta erabiltzeko:

  Rust-en berri idatzi ditugu PostgreSQL-en pluggin ohiko hauek, motorra barruan zuzenean sartuta, kanpoko liburutegi dinamikorik ezarri gabe; `CREATE EXTENSION` exekutatzearekin gaitu:

  - [pgvector](https://github.com/pgvector/pgvector): bektore-biltegiratzea eta antzekotasun-bilaketa, agente memoriari eta semantika bilaketaei begira.
  - [pg_cron](https://github.com/citusdata/pg_cron): datuabide barneko zeregina-taula, Cron sintaxia estandarrarekin SQL periodikoki exekutatzeko.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): hirukoitza oinarritutako testu dohako pareketa eta antzekotasun-bilaketa.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): hash, zifratze eta pasahitz-laburpenak bezalako zifratu/desifratu funtzio arruntak.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): forma estandar anitzetako UUID identifikatzaile global bakarrak sortzeko.
  - [citext](https://www.postgresql.org/docs/current/citext.html): letra handi/txikiak aldean dituen kate mota, posta elektronikorako eta erabiltzaile-izenetarako ohikoa.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): hizkuntza anitzeko karaktereen akzio-markak kentzen ditu, bilaketa uniformea erraztuz.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): kateen editatze-distantzia eta ahoskera-antzekotasuna kalkulatzen du.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): zutabe bakarrean giltza-balio multzo arinak gordetzen ditu.

  Gainera, motorra jatorrizki babesten du txinatar eta hizkuntza anitzeko testu osoko bilaketa, eta C hedapen bateragarritasun-geruza jatorria eskaintzen du, kanpoko PostgreSQL plugginak beharretarako kargatzeko.

#### Objektu-biltegiratzean oinarritutako giltza-balio motorra

- Objektu-biltegiratze aldera zuzendutako banatutako motorra (erreferentzia [SlateDB](https://github.com/slatedb/slatedb)):

  Datuabide tradizionalak zuzenean idazten dituzte taulak eta erakustailuak lokal fitategi pilak gisa, nodo bakarreko kapasitatearen eta fitategi-ehune kopuruaren mugan.

  AnyDB-k [SlateDB](https://github.com/slatedb/slatedb) idearen erreferentzia darabil, LSM banatutako motorra objektu-biltegiratze geruzaren gainean zuzenean eraikitzeko: idazketek lehen aurre-eskratu erregistroa jasotzen dute, datuak diskora isurtu ondoren ez-aldaezin ordenatutako datu-fitxategiak eta bertsio-zerrendak sortzen dira, dena objektu-biltegiratze geruzan ezarrita.

  Hiru erreplikatako datuabide banatu tradizionalen alderatuz (datuak hiru erreplikatan gordeta, hiruak bakoitzak gainjartze-hartzean), zuzenean objektu-biltegiratze geruzan ezarrak ezabatze-kodearen eta konpresio trantspazioaren abantailak jatorrizki jasotzen ditu, disko-okupazioa erdira baino gehiagora murrizten du, eta hurrengo-erreplika gainjartze-hartzeak ekarriko lukeen idazketa gehigarriak eta kalkulua errastera ere ezabatzen ditu.

  Atzealdeko datu-fitxategi hartzeta eta zabor-bilketa behin soilik exekutatzen dira, merke makinetan `anydb-compactd` prozesu independenteari bereizita asinkronoki osatzeko delega daiteke, online kexioen CPU eta disko-zabalera okupatu gabe.

- Objektu-biltegiratzea eta datuabide motorra fusionatuta, urruneko deiaren gainkostua kentzen da:

  Merkatuan ohikoak diren "datuabide + hodei-objektu biltegiratzea" proposamenetan, erregistro bakoitzaren diskora idazketak edo datu hotsek iturburura itzulera HTTPS bidez kanpoko S3 zerbitzura deitzen du, domeinu-izen konponketa, zifratutako eskuz-egina, sinadura autentifikazioa eta ate-irradi bideagerra zeharkatuz; dei bakoitzak 10 eta 50 milisegundo behar izaten ditu normalean, belaun luzeak 50 eta 150 milisegundotik gorakoak izaten dira maiz, eta idazketa maiztasun altokoak API deien faktura nabarmena eragin dezakete.

  AnyDB-k objektu-biltegiratzea eta datuabide motorra sistema bakar batean bateratu ditu, kanpoko S3 ate-irradi bidea guztiz gaindituz:

  Nodo bakarrean edo biltegiratze-kalkulua nahastutako nodotan, datuabide motorrak prozesu berean zuzenean deitzen du objektu-biltegiratze geruzari, sare serializazio gainkostu zerrekin, lokal NVMe irakurketa-idazketan zuzenean joz, itzulera bakarra 0.1 eta 0.5 milisegundo mailan.

  Nodo anitzeko klusterran, makina arteko irakurketa-idazketak diren ere, nodoek QUIC binario lotura luze arin zuzeneko konpartitzea erabiltzen dute (sare barnean zifratze gabe zuzeneko bidalketa CRC32C egiaztapenarekin, sare publikoaren artean bitar TLS zifratutako autentifikazioa beharretarako piztuta), sare lokal bidez itzulera normalean 0.5 eta 2 milisegundo ingurua.

  Orokorreko aurreikuspena bezala, kanpoko hodei-objektu biltegiratzea arkitekturaren alderatuz, AnyDB-k transakzio-erregistro sinkrono diskora idazketan eta kexio hotsek iturburura itzulera bi bide nagusietan atzerapena 10 eta 50 aldiz txikiagoa izan ohi du (hamaika milisegundotik sub-milisegundora edo 1 eta 2 milisegundora), eta aldi berean kanpoko objektu-biltegiratzearen eskaera-koakoa guztiz ekiditen du.

  8 nukleoko YCSB benchmark erreal neurtzean, mutur-muturreko SQL puntu-bilaketa erdiko atzerapena 0.13 milisegundo ingurua da, irakurketa-idazketa nahasketa kargaren erdiko atzerapena 0.86 milisegundo ingurua, eta orokorreko erantzun datuabide lokal maila hurbila da.

#### Bi-mailako nahasketa-behaketa eta beharreko irakurketa hotza

- Memoria eta lokal diskoko bi-mailako nahasketa-behaketa (erreferentzia [foyer](https://github.com/foyer-rs/foyer)):

  Objektu-biltegiratzearen kostu baxua eta kapacitate mugagabea lortzeko, eta datuabide lokal baten atzerapen baxua ere, motorrak [foyer](https://github.com/foyer-rs/foyer) erreferentzia erabiliz nukleoko blokeo gabeko bi-mailako nahasketa-behaketa gauzatzen du.

  Lehen mailak memorian `S3-FIFO` behaketa erabiltzen du, bigarren mailak lokal NVMe eremu-disko behaketa, eta maiztasun iragazki bidez maiz bisitatutako datu bloke beroak soilik diskora bidaltzen ditu, taula handiaren akatsen irakurketak behaketa beroa huts egitea ekiditeko.

  Datu bloke bereko konkurrentziazko iturburua itzulera deiek automatikoki konbinatu eta deskribtzen dira, puntu beroaren behaketa suntsitzea ekiditeko.

- Zehaztasun finoko beharreko irakurketa hotza:

  Kexio hotz batek behaketa huts egiten duenean, datu-fitxategi osoa deskargatu beharrik ez da.

  Puntu-bilaketei lehenetsita 16 KB datu-blokeetan (4 KB eta 64 KB arte doitzeko) zehaztasun-eremua behar da, fitxategi hotzaren bukaeran lehen irakurketa egiterakoan 64 KB tando batzera konbinatuta ekarri egiten dira erakustailuak eta iragazkiak.

  Eskaneatze-eremuek berriz elkarren ondoko blokeak automatikoki konbinatzen dituzte gehienez 1 MB-ko irakurketa jarraitu gisa, abiarazte hotzeko atzerapenaren eta sekuentzialaren bidezko emankortasunaren arteko oreka mantenduz.

#### Egoerarik gabeko konputazioa eta iraunkortasun-bermea

- Konputazio-geruza egoerarik gabekoa da; edozein unetan handitu edo txikitu daiteke, nodoak erortzeak ez du zamarik sortzen:

  Konexioak eta kontsultak exekutatzeaz arduratzen den SQL atebidea erabat egoerarik gabekoa da; ez du bertan datu iraunkorrik gordetzen, eta trafikoaren arabera edozein unetan nodoak gehitu edo kendu daitezke.

  Shardetako irakurketa- eta idazketa-eragiketak kudeatzen dituzten giltza-balio konputazio-nodoek ere ez dute bertako diskoan datu baimenak gordetzeko beharrik: memoriako idazte-buferrak eta bi mailako cacheak edozein unetan bota daitezkeen azelerazio-geruzak baino ez dira; nodoek alokairuarekin dituzten esklusio-eskubideen bidez baino ez dute shardak zerbitzatzen.

  Konputazio-nodo batek ustekabean korrontea galtzen badu, hiltzen bada edo zuzenean saretik kendzen bada, ez da beharrezkoa eskuiz interbentzionatzea edo bertako diskoaren edukia kopiatzea.

  Nodo zaharraren alokairua amaitzean (lehenetsita 15 segundokoa, baina beharren arabera konfiguratzekoa) edo bere kabuz itzali eta ardura beste bati ematean, klusterrako gainerako nodoek sharda automatikoki bereganatzen dute: lehenik, objektu-biltegiratze-geruzan garaiko zenbakia atomikoki handitzen dute hesi bat ezartzeko, nodo zaharrak balitekeen atzeratutako idazketak zuzenean baztertu eta zatiketa-arrakala saihesteko; ondoren, objektu-biltegiratzetik azken zerrenda irakurri eta diskoan oraindik idatzi gabeko logak berriz erreproduzitzen dituzte, zerbitzua azkar berreskuratzeko.

- Iraunkortasun-bermea (bidalitako transakzioak galdu gabe):

  Base datu erlazional bateko transakzio guztien konfirmazioak —shard bakarrekoak nahiz shard anitzekoenak— konfirmazio talde sinkronoko bidearen bidez egin behar dira: aldi berean exekutatutako transakzio batzuen aurretiazko idazteko logak multzoka bateratzen dira, eta objektu-biltegiratze-geruzan iraunkorki idatzi eta berrespena jaso arte itxaron ondoren bakarrik itzultzen zaie bezeroei transakzioa arrakastaz konfirmatu zela.

  Nodo anitzeko kluster batean, logak azpiko geruzan hainbat makinetan redundante moduan gordetzen dira; bezeroak `COMMIT` arrakastatsua jaso duen unetik aurrera, konputazio-nodoak hurrengo milisegundoan korrontea galdu arren, bidalitako datuak ez dira inoiz galduko (datu-galera zero), eta konfirmatu gabeko transakzioak automatikoki atzera egingo dira akatsa berreskuratu ondoren.

  Azpiko giltza-balio motorrak, halaber, aukeran du idazketa asinkrono eta multzokatuaren modua; datu-tarte oso laburreko galerek onartu eta emankortasun muturrekoa bilatzen duten cache-eszenatokiak beharren arabera erabil dezakete. SQL transakzio estandarrak, berriz, lehenetsita bermatzen du idazketa sinkrono eta iraunkorra.

#### Transakzio banatuen inplementazioa

- Denbora-emate zentralizatu gabea eta bertsio anitzeko snapshot-ak:

  AnyDBk ez dio denbora-emate zentralizatuaren zerbitzari independente baten mende jarraitzen; horrela, eragozten ditu erdiguneko bakartze-puntuaren estropeak eta nodoen arteko ordua eskatzeko etorkin-joan gehigarriak.

  Nodo bakoitzak logika-erloju mistoa (HLC) erabiltzen du mundu-mailako eta gero eta handiagoak diren bertsio-timestampak sortzeko. Datu guztiak giltzaren eta timestamparen arabera bertsio anitzetan gordetzen dira, eta irakurketa-eskaerek dagokien snapshot-bertsioa zuzenean irakurtzen dute; irakurketa eta idazketa ez dira elkarri oztopo egiten.

- Bertako idazte-buferra eta gordeleku arinak:

  Transakzio baten exekuzioan egindako aldaketak lehenik bertako gainjartze-geruzan bufertatzen dira; konfirmatu aurretik ez dute azpiko biltegiratzean inolako ondoriorik sortzen.

  `SAVEPOINT` sarrituak eta atzeraegite partzialak azpi-transakzioak berak aldatutako giltzak soilik desegiten dituzte; kostua azpi-transakzioaren aldaketen neurriaren proportzionala da, eta logika neguzkor konplexuetarako eta akatsen kudeaketarako egokia da.

- Shard bakarreko koordinaziorik gabeko bide azkarra:

  Transakzio gehienek, base datu edo shard bakarrekoak izanik, ez dute bi faseko konfirmazio konplexua abiarazi behar.

  Konfirmazioan aldaketa guztiak shard berekoak badira, motorrak shard barruan modu serialean egiaztatzen ditu idazketa-gatazkak eta aurretiazko baldintzak; konfirmazio talde sinkronoko idazketa bakarraren bidez logara idatzi eta atomikoki indarrean jartzen dira. Ez da transakzio-egoerari buruzko erregistro gehigarririk sortzen, eta ez dago nodoen arteko koordinazio-kosturik.

- Shard anitzetako bi faseko konfirmazioa beharren arabera:

  Transakzio batek shard anitz aldatzen dituenean, automatikoki bi faseko konfirmaziora igotzen da, giltza nagusia konfirmazio atomiko bakarraren puntutzat hartuta:

  Lehen fasea (prestatzea): aldi berean idazten dira parte hartzen duten shard guztietan asmo-izpiritu iraunkorrak (giltza nagusiaren kokalekua eta iraungitze-denbora erregistratuz) eta zintzilik dauden erregistroak, eta guztiak diskoan sinkronizatzen dira. Shard batek gatazka aurkituz gero, transakzioa berehala bertan behera utzi eta asmo-izpirituak garbitzen dira.

  Bigarren fasea (giltza nagusiaren konfirmazio atomikoa): giltza nagusia dagoen shardera bidaltzen dira konfirmatutako egoera eta konfirmazio-timestampa, eta diskoan sinkronizatzen dira. Urrats hau arrakastaz amaituz gero, transakzio banatu osoa atomikoki indarrean jartzen da; koordinatzaile-nodoa une horretan erortzen bada ere, gerora asmo-izpiritu hondarrak irakurtzen dituzten eskaerek giltza nagusiaren egoera automatikoki kontsultatuko dute, konfirmazioa aurrera eramateko edo izpiritu iraungiak garbitzeko.

  Hirugarren fasea (shard sekundarioetan indarrean jartzea): gainerako shard parte-hartzaileetako asmo-izpirituak datu-bertsio ofizial bihurtzen dira aldi berean, eta izpiritu-erregistroak garbitzen dira.

- Isolamendu-maila osoa eta errenkada-izpiritu pentsatzaileak:

  Jatorrizko moduan onartzen ditu PostgreSQLren `READ COMMITTED` (lehenetsia: esaldi bakoitzak azken konfirmatutako snapshot-a irakurtzen du), `REPEATABLE READ` (transakzio-mailako snapshot-isolamendua) eta `SERIALIZABLE` banatua (konfirmazioan irakurketa-multzoa eta predikatuaren garaia egiaztatzen ditu, idazketa-bihozurrak saihesteko).

  Halaber, onartzen ditu `SELECT ... FOR UPDATE` eta `FOR SHARE` errenkada-izpiritu pentsatzaileak; lehiakortasun handiko errenkada beroen eguneraketek ziztada-eskaerak ilaran exekutatzen dituzte, berriro saiatzeko ziklo hutsak saihesteko.

#### Amaigabeko base datuak eta amaigabeko taulak

PostgreSQL jatorrian, base datu edo taula bat sortzean sistema-fitxategian direktorio berri bat eta hainbat fitxategi fisiko sortu behar dira, baita sistema-direktorioa kopiatu ere; horrek diskoan MB batzuk eta memoria iraunkor nahiko bat hartzen dute, eta milaka sortzean nodoa gainkargatzen du.

AnyDBn, erakunde, base datu eta taula bakoitza giltza-espazio ordenatu eta bateratu bateko prefijo zenbakidun arin bat besterik ez da; errenkada-datu guztiak, indizeak eta sistema-direktorioak giltza-balio kodeaketa bateratuan gordetzen dira.

Base datuak eta taulak sortzean ez dira fitxategi fisikorik sortzen, ezta prozesu independenteak edo memoria-pool finkoak esleitzen ere: erakunde edo base datu huts bat sortzean, diskoan 1 KB inguruko metadatuak baino ez dira gehitzen; taula huts bat sortzean, berriz, taularen egiturari buruzko ehunka byteko metadatuak baino ez dira gehitzen.

Exekuzioan, metadatuak eta datu-blokeak beharren arabera kargatzen dira, eta erabiltzen ez direnak automatikoki kanporatzen dira. Klusterrean milioika agente-k sortutako eta luzaroan lo egiten duten base datu eta taula egon arren, eskaerarik ez dagoenean memoriaren kostua ia zero da; eskaera bat iristean, berehala erantzuten dute, eta neguzko hazkunde handia gertatuz gero, azpiko shard-geruzaren mekanismo berak automatikoki eskalatzen du horizontalki.

#### Etorkizuneko plangintza

Jarraian, oinarri beraren gainean Valkey, MariaDB eta Oracle protokoloetarako euskarria gehituko da.

Ez da hainbat base datu prozesu berean sartze hutsa, baizik eta azpiko desakoplamendu-diseinuaren ondorioa:

- Protokoloaren eta biltegiratzearen exekuzioaren desakoplamendua:

  Objektu-biltegiratzea, transakzio banatuetako giltza-balioa, indizeak, testu osoaren bilaketa, baita SQL kontsultetarako planifikatzaile eta exekutzaile orokorrak ere, guztiak desakoplatuta daude base datu bakoitzaren protokolo espezifikoetatik.

  Base datu-protokolo berri bat integratzeko, beharrezkoa da sareko protokoloa eta sintaxi-dialektoaren egokitzapena bakarrik inplementatzea; biltegiratze- eta exekuzio-mutur egiaztatuenak zuzenean berrerabil daitezke.

- Multi-erabiltzaileetarako isolamendu bateratua eta giltza-espazioaren bereizketa:

  Sareko entzutea, erakundeen isolamendua, baimenen egiaztapena eta erabilera-denborako neurketa dinamikoa motor motaren arabera abstraktu egin ziren hasieratik. Protokolo desberdinek giltza-espazioko prefijo bereizietan gordetzen dituzte datuak, elkarri eragiten gabe.

  Etorkizunean hainbat base datu-protokolo aktibatzean ere, biltegiratze-kluster eta mantentze-sistema bakarra mantendu beharko da; ez da beharrezkoa base datu bakoitza bereizita desplegatzea eta babes-kopiatzea.

### Zerbitzurik gabeko funtzioen exekuzio-geruza

Cloudflaren kode irekiko [workerd](https://github.com/cloudflare/workerd) motorra integratzen da zerbitzurik gabeko funtzioen exekuzio-geruzatzat; JavaScript eta WebAssembly kodea zuzenean exekutatzea ahalbidetzen du, agenteek eta garatzaileek neguzko logika datuen ondoan bertan desplega dezaten.

- Prozesu berean zuzenean konektatzea base datuetara, objektu-biltegiratzerako eta posta elektronikora:

  Funtzioak AnyDBren zerbitzu-sistema berean exekutatzen dira, eta barneko loturen bidez zuzenean sar daitezke beren erakundeko base datuetara (irakurketa soilik edo irakurketa-idazketa), objektu-biltegiratze-biltegietara eta posta elektronikoa bidaltzeko gaitasunera.

  Neguzko kodeak ez du kanpoko konexio-kateak edo hirugarrenen interfazeetarako giltza sorta bat osatu behar, eta kanpoko sareko atebideen atzerapen gehigarria ere ez du izan behar.

  Halaber, enkriptatutako giltzen kudeaketa, `fetch` eskaera estandarrak eta kanpora begirako sare-politiken kontrola eskaintzen ditu.

- Argitalpen atomikoa eta transakzioen bidezko gertaera-pizgarriak:

  Kode-paketeak bertsioen zerrendaren bidez argitaratu eta aldatzen dira atomikoki; despliegatzean, lotutako denbora-taulatutako zereginen konfigurazioak automatikoki sinkronizatzen dira.

  Base datuetako transakzioen bidalketa-kutxan oinarritutako gertaera-pizgarri integratua dago: neguzko kodeak datuak base datuetan idaztearekin batera, transakzio berean erregistratzen ditu pizgarri-gertaerak. Horrela, datuak konfirmatzea eta funtzioa piztea zorrotz koherentziatuta geratzen dira; bidalketak huts eginez gero, atzerapen esponentzialaren arabera automatikoki berrsaiatzen da.

- Multi-erabiltzaileen isolamendua eta baliabideen babesa:

  V8 babesgune isolatuan abiatzen da, nukleo bakoitzeko zeregina-paralleluen kopurua kontrolatuz, eta instantzia bakoitzeko memoria (lehenetsita 64 MB) eta exekuzio bakoitzeko muga-denbora (lehenetsita 30 s) mugaratuz; script aketsuenek nodoa kolapsatu ez dadien.

### Zeregina planifikatuen geruza

Banatutako gakoa-balioa oinarriko banaketa-geruza bateratua da; motor batek datu-baseen ziklo-zereginak eta serverless funtzioen pizkunda planifikatuak aldi berean estaltzen ditu, kanpoko banaketa-sistema bereizirik ezarri beharrik gabe.

- `pg_cron`-rekin eta zerbitzu arteko planifikazioarekin konpatibila:

  Datu-basearen barruan `pg_cron` 1.6-rekin jatorrizki konpatibila da; SQL estandarrarekin ziklo-zereginak eta behin-betiko zeregina planifikatuak kudea daitezke, eta exekuzio-istoria kontsulta daiteke.

  Banaketa-motor berak, planifikatutako ordutegian zuzenean serverless funtzioak edo gertaera-fluxuak abiaraz ditzake; datu garbiketa periodikorako, txosten batzea planifikatutakoerako eta agenteen pizkunda planifikatutakoerako egokia da.

- Banatutako bikoizketa-prebentzioa eta autonomiako berriztatea:

  Banaketa-egoera banatutako gakoa-balioa zatietan gordetzen da, zati-epocha hesiak eta zeregina-mailegoak (lehenetsita 30 s) konbinatuta, exekuzioa eskuratzeko.

  Epemuga iritsitako zeregina bakoitza unean unera nodo nagusi legitimoak behin bakarrik hartzen du; exekutatzen ari den nodoa erdira huts egiten bada, mailekoa iragandokoan beste nodo batek automatikoki hartzen du, ez erratzerik ezta bikoiztuz.

- Gertaera-julosteko pizkundea eta paralelismo-kontrola:

  Banaketa-zikloak lehenengo epemugarriko unearen arabera hutsune-txokoak eta pizte zehatzak egiten ditu; zeregina berriak idaztean edo zatia aldatzekoan berehala erantzuten du, CPUa xahutzen duen frekuentzia handiko huts-politzena saiatzeko; aldi berean nodo bakarreko muga-paralelismoa mugatzen du, beherako zerbitzuak kolapsatu ez dadin.

### Postak, zertifikatuak eta domeinu-izenen ebazketa

«Esaldi batez webgune osoa linean jartzea» eskaintzarako, beharrean gaitzean webgunearen atzekaldean erabiltzen diren sare-hizkiaketa eta konpartiketa-infra egitura betetzen dira, gordetzeko eta aniz-erabiltzaile baimen-sistema bera partekatuz:

- Posta-zerbitzua: Beharrean sarrera-posta jaso eta irteera-posta bidali; serverless funtzioekin lotuta posta kudeatzeko eusten dio.
- Zertifikatuen automatizazioa: Domeinuen TLS zertifikatuak zentralizaturik balioztatzen, gordetzen eta banatzen ditu, domeinu anitzeko HTTPS kudeaketa errazten.
- DNS autoritatiboa: Barrualdeko UDP/TCP DNS autoritatiboko zerbitzua; datu-basearekin eta objektu-gordetzekoa batera, webguneen ostatze osoa lortzen da.

### Aniz-erabiltzaile gobernantza-geruza

Aniz-erabiltzaile mekanismo batua protokolo guztietan zehar hedatzen da, antolaketa masiboak segurtasunez cluster bera partekatzeko.

- Bereizketa arina:

  Datu-espazioa eta baimenak antolamendu eta datu-basearen arabera bereizten dira; inaktibo dauden antolakuntzak ia ez dute thread edo memoria bizi inongo.

- Muga-denbora eta kuotak:

  Lau mailako muga-denbora-ezartzak (antolamendua, datu-basea, rola eta saioa) onartzen dira, PostgreSQL eta S3-ren baliabide-kuotak modu bateratuan mugatuz.

- Denbora errealeko neurgintza:

  Antolamenduen arabera kalkuluak, irakurketa/idazketa eta gordetzeko erabilerak etengabe zenbatzen dira, facturacionarekin eta kostu-repartoarekin zuzenean konektatzeko.

### Nola integratzen diren geruza guztiak

Geruakatzea ez da mikro-zerbitzu anitz biderkatzea esan nahi. AnyDB bi mekanismo bidez ahalmen guztiak osatu bat bihurtzen ditu.

- Prozesu biko zuzeneko konexioa eta nodo arteko trantsizio distiratsua:

  Nodo bakarreko ezarpenean, geruza bakoitza prozesu berean zuzenean deitzen da, sare-serializaziorik gabe.

  Makina anitzetan zatituta, interfaze berak automatikoki nodo arteko QUIC sare-deiak bihurtzen ditu (barne sarean lehenetsita enkapsaziorik + CRC32C egiaztapena kosturik murrizteko, sare publikuan TLS bikoizko enkapsazioa eta autentikazioa gaituta); goiko mailako logika aldatu gabe.

- Beharrean moztea eta katalogu-oinarrizko roloko orkestrazioa:

  Zerbitzaileak konpilazio-unean beharrean moduluen moztea onartzen du; exekuzio-unean konfigurazio-katalogoan `.nt` fitxategi dagokina jartzean baliozti daiteke lokal rola.

  Imaje berdinak nodo bakarreko ahalmen osoa abiaraz dezake, edo banandu: gordetzeko nodo garbia, adiskidetasun-testigantza nodoa, atzekalderako batuera nodoa edo estatu-orriko protokolo-atebidea.

## Arkitekturaren abantaiak

### Dentsitate handiko mikro-datubaseak eta inaktibo kostu oso baxua

- Nukle bakarreko oinarrizko zarata oso baxua:

  Oinarrizko maila inoizko nukle bakoitzeko hileta bakarreko runtime [hio](https://atomgit.com/anydb/hio) oinarrituta dago; nukle bakoitzeko memoria biziak 64 KB baino gutxiago okupatzen du, nukleo barnean blokeorik gabeko banaketa.

  11 plataforma arteko gailu errealeetan eta 103 benchmark-eszenatoki konparazioetan, Rust async runtime nagusiekin alderatuta batez besteko abiztasun-igoera ×1.4.

- Konexio inaktibo masiboek ia ez dute memoria inongo:

  Linux-en neurtasunez 20.000 TCP konexio inaktiboek 311,2 KiB gainmemoria baino ez dute okupatzen, konexio bakoitzeko 15 byte (ik. [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Luzaroan inaktibo dauden saioek automatikoki deshidratatu eta hibernatzen dute, inaktibo dagoen memoria fisikoa eragile-sistemari itzuliz.

- Mikro-datubase inaktiboek prozesu bizi orrik:

  Antolamenduak eta datu-baseak gako-espazio bateratuan arin bereizten dira; datu-base inaktiborako prozesu edo memoria-pool finkorik ez da esleitzen, nodo bakarrak datu-base loak asko har dezakeela.

### Gordetzeko kostuak asko murrizten dira

- Zuzpen-kodea gainazal kompresioarekin:

  Zuzpen-kodeak lehenengo 50% eta 58% baino gehiagoko diskoko espazioa aurreztzen du tradizionalko hirugarren kopiatuarekin alderatuta, gero `mzstd` eta LZ4 gainazal kompresio-geruzek datu egituratuen eta testuen benetako diskoko erabilera tradizionalko kompresiorik gabeko hirugarren kopiatuaren laurdenetik zortzirentzera murrizten du.

- Kanpoko objektu-gordetzaileen fakturak ezabatzen dira:

  Datuak zure diskuetan zuzenean gordetzen dira, kanpoko hodei-objektu-gordetzaileak eskatzen dituen eskakizun-tasak eta sare-kanpora trafiko-tasak saiatzeko.

### Datu-base bakarreko muga gainditzea, horizontalko hedaketa leuna

- Hasiera oso arina, datu-basea ez da mugatzen gainkarian:

  10 GB eta idazketa puntu bakarreko muga dituzten datu-base bakarreko soluzioetatik desberdina, AnyDB-ren oinarrizko maila jatorrizki banatutako zati-gordetzeari oinarrituta dago.

  Ezkontzeko mikro-datubasea trafikoa igotzean automatikoki zati eta nodo artean hedatzen da, geldialdirik gabeko zatiketa edo motor arteko mugimendurik gabe.

- Atzekalderako batuera lineako kontsultetatik bereizita:

  Disku-intentsiboa den datu-batuera eta berreskuraketa makina merke eta independenteetara banatu daiteke, paralelismo handiko egoeran kontsulta-gerren egonkortasuna bermatzeko.

### Oinarri bakarrak stack osoa estaltzen du, kudeaketa-kostua murriztuz

- Kanpoko zerbitzu anitzak batzeko utz:

  Imaje bakarrak datu-basea (beKTore eta testu osoen bilaketa barne), S3 objektu-gordetzeko, eta beharrean gaitutako domeinu-izenen ebazketa, zertifikatu automatikoa, posta, errate planifikatuak eta serverless funtzioen runtime estaltzen ditu.

  Ez dagoela behar kanpoko hodei-zerbitzu askotan giltzak berriro konfiguratzeko; antolamendu bakarrarekin baimenak, mugak eta berdute bateko baliogabetea bateratu ahal dira.

- Babes jatorrizkoa eta erabileraren araberako neurgintza:

  Lau mailako muga-denbora kontrolak, baliabide-kuotak eta denbora errealeko erabilera-neurgintzak protokolo guztiak estaltzen dituzte, kontrol galduak saihesten eta kontsumu errealean oinarritutako facturacion zuzena erraztuz.

## Nodo bakarreko garapen tutoriala

Imaje ofiziala [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`) argitaratzen da, Linux AMD64 eta ARM64 arkitektura bikoitza eskaintzen, pribilegio-gabe `distroless` oinarri duela.

Imajean zerbitzaria `anydbd`, bezeroa `anydb` eta lehenetsitako nodo bakarreko konfigurazioa barne; abiaraztean objektu-gordetzeko, PostgreSQL, S3 atebidea eta kudeaketa-igltasun interfazeak automatikoki gaitzen dira.

### Komando batekin abiaraztea

Imajea lortu eta balio iraunkorra duen nodo bakarreko instantzia abiarazi; pasahitza zuretsu ordezta:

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

Lehenetsita eskeinatutako portu lokalak hauek dira:

- `127.0.0.1:5432`: PostgreSQL protokoilo sarrera, lehenetsitako erabiltzaile-izena eta datu-base-izena `anydb`.
- `127.0.0.1:9000`: S3 objektu-gordetzeko sarrera, lehenetsita SigV4 sinadura-bazterketa gaituta.
- `127.0.0.1:9187`: Kudeaketa sarrera, `/livez` bizi-probaketa, `/healthz` prest-probaketa eta `/metrics` igltasun-indizeak eskaintzen dituena.

Datuak zuzenean arlo-ostairako katalogoetan jarri nahi badira, `--user` unibertsal erabiltzailearekin pasatzea gomendatzen da, pribilegio-gabe kontenaileak (lehenetsitako UID `65532`) idazteko baimen falta saihesteko:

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

### Nodoren osasun-egoera egiaztatzea

Berretsi nodoa prest dagoela eta begiratu metrika-irteera：

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Bestalde, zuzenean exekutatu daiteke irudian barnean dagoen diagnostika-komandoa PostgreSQL protokolo-stacka egiaztatzeko：

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Datu-basen konexioa eta iraunkortasuna egiaztatzea

Irudiak `anydb` bezeroa darama; ostalariak `psql` ez badu instalatuta ere, zuzenean erabil daiteke taulak sortzeko eta kontsultak egiteko：

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Makina lokalean `psql` edo edozein hizkuntzako PostgreSQL eragilea badago, zuzenean konexio estandarra egiteko：

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Edukiontzia berrabiarazi, eta berretsi datuak beheko objektu-segmentuen biltegiratzean iraunkortu direla：

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Anit-erakunde kudeaketa eta S3 atea esperientziatu

Barneko bezeroarekin erakundea sortu eta erakunden zerrenda ikusi：

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Nodoko S3 atearen portua egiaztatu. Sarbide anonimoa erro-bideokoan S3 espezifikazioaren arabera `403 AccessDenied` itzuliko da, autentifikazio-katea indarrean dagoela erakusten duena：

```sh
curl -i http://127.0.0.1:9000/
```

Erakunde baten sarbide-gakoa emititu ondoren, edozein S3-kompatibleko SDK edo komando-lerroko tresnaren helburua `http://127.0.0.1:9000` helbidera zuztu daiteke, eta edozeran barru objektuak irakurri eta idatzi。

### Compose erabiliz tokiko garapen-ingurunea orkestratu

Tokiko garapen luze aldirako, `compose.yaml` erabiltzea gomendatzen da pasahitzak, datu-bolumenak eta osasun-egiaztapenak kudeatzeko：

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

Abiarazi eta itxaron osasun-egiaztapenak pasatuz：

```sh
docker compose up -d --wait
docker compose ps
```

Pasahitzik gabeko web-kontsola (pgAdmin 4, DbGate etab.) edo PostgreSQL jatorrizko ingurune konparagarriaren orkestrazioa klik bakarrarekin nahi baduzu, zuzenean erabil dezakezu [edukiontzien hedapen-biltegi independentea](https://github.com/anydb-run/docker) (Txinak ispilua: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klusterren hedapen-tutoriala

Makina bakarratik kluster batera igarotzeko, ez da irudia aldatu beharrik ezta kanpoko koordenantza-osagaiak sartu beharrik。

Ostalari bakoitzerako [NestedText](https://nestedtext.org/) konfigurazio-direktorio bat prestatu eta `/etc/anydb`-an muntatu besterik ez da behar, hiru nodozko erabilgarritasun handiko kluster bat abiarazteko edo, aurrerago, biltegiratze-konputazio bereizitako arkitektura batera banatzeko。

### Portuak eta sarearen planifikazioa

Kanpoko portuek (`5432`, `9000` eta `9187`) gainera, nodoen arteko QUIC komunikazioak `peer_listen`-etik hasitako hiru jarraian dauden UDP portuak hartuko ditu (lehenetsita `9200`-tik `9202`-ra)。

Hedapenaren aurretik, klusterren barruko sare-kenduan UDP portu talde hori askatu。

### 1. eszena: hiru nodozko simetriko erabilgarritasun handiko klusterra

Demagun barruko sareko hiru ostalariak `10.0.0.1` (1. nodoa), `10.0.0.2` (2. nodoa) eta `10.0.0.3` (3. nodoa) direla, hiru kopia dituzten testigantza-kontsentsu bat eta `2+1` eskuragai-kodetako objektu-pool bat osatzen dutenak, nodo baten hutsegitea jasan dezakete datuak galdu gabe edo zerbitzua eten gabe。

1. nodoan `./conf` konfigurazio-direktorioa sortu eta honako lau fitxategi hauek idatzi：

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

2. eta 3. nodoetan direktorio bera erabili, baina `node.nt`-n `node_id` eta `peer_listen` balioak hurrenez hurren `2` / `10.0.0.2:9200` eta `3` / `10.0.0.3:9200`-ra aldatu besterik ez。

Hiru ostalariek hurrenez hurren tokiko konfigurazio- eta datu-direktorioak muntatu, eta edukiontzia ostalariaren sare-moduan abiarazi：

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

Hiru nodoak guztiz abiarazi ondoren, nodoen prest-egoera eta testigantza-kontsentsu kideak egiaztatu：

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Une horretan, edozein nodoren `5432` edo `9000` portuara datuak idatzi ahala, zatiketa-bideatzeak eta objektu-geruzak automatikoki osatuko du nodoen arteko iraunkortzea; negozio-geruzak aurrealdean lau geruzako orekatzaile arrunt bat konektatuz, kanpo sarrera bakarra eskainiko du。

### 2. eszena: rolen arabera biltegiratze-konputazio bereizitako kluster batera banatzea

Negozio-igorpenak handitzen jarraitzen badu, egoera gordetzen duen biltegiratzea eta egoerarik gabeko konputazio-sarbidea bereizita hedatu daitezke, geruza bakoitza independenteki eskalatzeko。

- Egoerarik gabeko protokolo-ateburu independentea (adibidez, 4. nodoa `10.0.0.4`):

  `node.nt`-n tokiko biltegiratzea eta kontsentsua desaktibatu, atzeko klustererako bideatze-zerrenda mantendu besterik ez, eta konfigurazio-direktorioan `pg.nt` edo `s3.nt` jarri besterik ez。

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

- Asinkronoko konpaktaziorako nodo independentea：

  Kostu txikiko makina batean `compact.nt` konfiguratu, eta `anydbd --roles compact` edo `anydb-compactd` atzerari independentea exekutatu。

  LSM batzeak eta zabor-bilketa online kontsulta-nodotik kanporatu。

- Datu-zentroen arteko TLS bitarteko indarraztea：

  Nodoek kanpoko sare bidez komunikatzen direnean, `node.nt`-ko `tls` atalean `peer_ca_cert`, `peer_cert` eta `peer_key` osoak konfiguratu behar dira, nodoen arteko QUIC autentifikazio eta enkriptazio bitartekoa gaitzeko。

- Linux-en NVMe hutseko zuzeneko idazketa：

  Ekoizpeneko biltegiratze-nodoek `obj.nt`-ko `nvme_li`-n bloke-gailu hutseko bidea adieraz dezakete。

  Disko huts bat lehen aldiz hasiberrianez gero, `--roles obj --init-raw-cluster <32-bit hamarreka kluster-identifikadorea> --init-raw-device <gailu nagusia:bigarren mailako gailua:byte kopurua>` aukeraren bidez gailuaren identitatea adieraztu behar da, sistema-diskoetan akatsaz idaztea saihesteko。

### Konfigurazio-elementuen erreferentzia azkarra

`node.nt` erabilera-ohiko zatiak：

- `node_id`: klusterreko nodo-zenbaki bakarra。
- `worker_core_cnt`: lan-nukleo kopurua. Sistemak nukleo bakoitza gertaera-zirkulu independente bati lotuko dio, eta gainera infraestruktura-nukleoak gordetzen ditu atzeko berreskuratzea eta aldaketa-fluxuak kudeatzeko。
- `pin_cpu_li`: aukeran, CPU nukleoen lotze-zerrenda (adibidez `1,2,3,4`), ekoizpenerako nukleoen arteko bereizketa。
- `keyspace_prefix`: motor guztiek partekatutako giltza-espazioko aurrizki logikoa。
- `data_dir`: tokiko objektu-segmentuen eta direktorio metadatuak diskera gordetzeko bidea。
- `admin_listen`: osasun-egiaztapenaren, metrika-monitorizazioaren eta kudeaketa-interfazearen entzun-helbidea。
- `peer_listen`: nodoen arteko QUIC barruko kanalaren entzun-helbidea。
- `consensus`: kluster identifikadorea `cluster_id`, kontsentsu kideak `consensus_peer_li`, hazi-helbideak `seed_li`, testigantza-zerrenda `witness_li` eta hasierako zatiki kopurua `shard_count`。
- `tls`: bezeroen eta nodoen arteko transmisio-segurtasunaren konfigurazioa, `mode` (`disabled`, `allow`, `require`), `cert`, `key` eta nodoen arteko bitarteko autentifikaziorako `peer_ca_cert`, `peer_cert`, `peer_key` barne。
- Aukerako rola-fitxategiak: direktorio berean, beharrekuan, `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` eta `mail.nt` gehitu edo kendu daitezke。

## Iturri-kodetik eraikitzea

Binarioaren tamaina rolen arabera murriztu edo nukleoaren garapenean parte hartu nahi baduzu, biltegi nagusiko erro-direktorioan hasiberri eta konpila：

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Rolen konbinazioen eraikuntza independenteen adibideak：

```sh
# Biltegiratze oinarra bakarrik eraiki (objektuak, giltza-balioak, kontsentsua eta konpaktazioa)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# PostgreSQL eta S3 ateak bakarrik eraiki
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Monorepo lan-espazioko baliozkotzea, moduluz modula probak exekutatzea eta offline eraikitze-instrukzioak: ikus [Monorepo eraikitzea eta probak](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Erlazionatutako errepisatorioak eta irakurketa gehigarria

- [Docker Hub-en irudi ofiziala](https://hub.docker.com/r/anydb/anydb): Linux AMD64 eta ARM64 bi arkitekturarako aurrez eraikitako irudiak.
- [Ontzi orkestrazioa eta klik bakarreko garapen-ingurunea](https://github.com/anydb-run/docker): makina bakarreko eta bi datu-baseko garapen-orkestrazioa, PostgreSQL natiboaren ingurune-erreferentzia eta web kontsola.
- [Konpatibiltasuneko proba-multzoa](https://atomgit.com/anydb/compat): driver errealei eta kode irekiko aplikazioei zuzendutako amaiera-amarako konpatibiltasun-egiaztapena.
- [Errendimendu-ebaluazio lan-espazioa](https://atomgit.com/anydb/bench): YCSB, TPC-H eta objektu-biltegiko karga mistoen erreferentzia-probak.
