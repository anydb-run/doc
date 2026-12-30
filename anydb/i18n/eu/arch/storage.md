# Objektuen biltegiratze-geruza

Objektuen biltegiratze-geruza sistema osoaren oinarri iraunkorra da, nodo-bereizidun diseinua erabiltzen du, kanpoko zerbitzuetan oinarri gabe kontsentsua ezartzeko, eta datuak kode galduen eta adar anizteko konpresio transparantearen bidez gordetzen ditu; geldialdirik gabe online hedapen beroak egin daitezke.

## S3 protokoloarekin bateragarria

- Interfaze estandarrak kanpoko konfiguraziorik gabe erabilgarriak dira:

  Kanpoan S3 protokoloarekin jatorrizko bateragarritasuna du, sinadura autifikazioa, zatika karga, bertsio-kudeaketa, zerbitzariazko zifratzea, sarbide-politika, muga zeharkako konfigurazioa eta bizi-aldian automatikoki iragandako garbiketa onartzen ditu.

  Orain dauden hizkuntza guztietako S3 bezeroak eta tresnak aldaketarik gabe zuzenean lotu daitezke.

- Objektu txikien eta handien optimizazio bateratua:

  Objektu txikiak idaztean lehenago automatikoki paketatzen eta batzen dira, hainbat fitxategi txikitxik indizea pitzeko arriskua saihesten delako; objektu handek fluxuan irakurketa eta idazketa erabiltzen dute, eta ez dute fitxategi osoa memorian cacheatzen.

  Biltegiak eta objektuen metadatuak banatutako giltza-balio geruza berdinak erabiltzen dituzte, eta datu blokek zuzenean objektuen biltegiratze-geruzan kokatzen dira.

## Kode galduen bidezko biltegiratzea

- Klusteraren tamainaren arabera malguki konfiguratu:

  Kode galduak datu-zati bat `K` datu-blokeetan zatitzen du, gero `M` baliozko bloke kalkulatzen ditu, guztira `K+M` zatiketa, eta nodo edo disko desberdinetan banatzen ditu.

  Datu-blokea edo baliozko blokea kaltea bada ere, `M` bat baino gehiago aldi berean kaltea ez den bitartean, geratzen diren zatiketen edozein `K` tarterik erabiliz hasierako datuak osasuntsu berreskuratu daitezke.

  Adibidez, `2+1`-en kasuan 3 zatiketa daude, edozein 1 kaltea eta gero geratzen diren 2ek lehenbiziko datuak osasuntsu berreskuratzen dituzte; `4+2`-en kasuan 6 zatiketa daude, aldi berean edozein 2 kaltea eta gero lehenbiziko datuak osasuntsu berreskuratu ahal dira.

  Nodo bakarrak zuzenean idaztea da lehenetsia (`1+0`), gehenezko gehiketa zerrendik.

  Klustertan nodo gehiago egongo direnean, baliozko blokeak datu-bloke gehiagoren artean banatzen dira, eta biltegiratze eraginkorraren unitate-kostua txikiagoa da.

  3 nodoko kluster txiki batek `2+1` konfiguratu dezake, 1,5 aldizko espazioa bakarrik behar du, eta hiru kopiak baino %50 disko aurreztzen du; 6 diskoz gora `4+2` konfiguratu daiteke, 1,5 aldizko espazio berdinarekin bi disko aldi berean kaltea onartzen du; 10 diskoz gorako kluster handiek `8+2` edo `16+4` konfiguratu ditzakete, 1,25 aldizko espazioa bakarrik behar du, eta hiru kopiak baino %58 baino gehiago disko aurreztzen du.

- Disko motelak saltzaketa eta irakurketa paraleloa:

  Sistematik erreal-tzat disko bakoitzaren osasuna jarraitzen du, disko motela edo hutsa aurkitzen bada automatikoki saltzen du.

  Irakurtzean, disko anitzek paraleloan datuak jartzen dituzte, `K` zatiketa lortu direnean berehala osatzen dira datuak, disko motel batek erantzun orokorra moteldu ez dadin.

- Atzealdeko auto-osasuna eta automatikoki bidea uztea:

  Atzealdean maiztasun baten datu-zatiketak egiaztatzen eta konpontzen dira kalteak edo galduak badaude.

  Online irakurketa/idazketa bizikorra detektatzen denean, auto-osasun-lanak automatikoki mendera egiten du eta bidea uzten du, eta ez du negozio-zerbitzuen banda-zabalera harsten.

## Adarkatutako konpresio transparentea

- Datu hotz eta beroen konpresio mailakatua:

  Heinean Rust hutsa oinarritutako `mzstd` (Zstandard) eta LZ4 integratuta daude.

  Datu beroentzako konpresio bizkorra eusteko latentezia mantentzen da, datu hotz/berunentzat `mzstd` konpresio handiagoarekin eta hiztegi partekatuarekin; datu-baseko erregistroak, JSON, logak eta testuak bezalako ohiko datuei dagokionez, normalean %50 eta %75 arteko espazio aurreztu ahal da.

- Ez-konprimagarriak automatikoki saltzatzea:

  JPEG, PNG, WebP, MP4, GZIP bezalako formatu jada konprimatuak eta zifratutako datu entropia handiak automatikoki identifikatzen ditu; ezin badira konprimatu, ordezkan diskoan gordetzen dira, CPU erabili gabe; konpresio-irabazi oso txikia bada, jatorrizkoa gordetzen da automatikoki.

- Kostu murrizketan elkartzea:

  Kode galduak konpresio transparenteara bateratuta, tradizionalki ez-konprimatutako hiru kopiako planen baino, testu ohikoak eta datu egituratuen disko-erabilera normalean hasierako laurdenetik zortzenera jaitsi dezake.

## Online hedapen beroa eta kanpo-aldaketa leuna

- Biltegi berriak online berriztatea (adib. `2+1`-tik `8+2`-ra):

  Biltegi iraunkorren `K+M` diskoan blokeatuta daude, hedapenak ez du disko zaharretatik hasita datuak berriro kalkulatu behar.

  Kluster txiki bat handitu ondoren, makin berriak espazioa aurreztuzko ratio zabalagoekin (adib. `8+2`) biltegi berri gisa konektatu behar da; sistemak nodo berri guztiak online, disko kopurua bat egiten duen eta helbiderik gatazkarik ez duen egiaztatu ondoren, atomoan online jarri daitezke, geldialdirik gabe.

  Nodo bakoitzak atzealdean jarraian jarraitzen du klusteraren topologia-aldaketak, nodoak gehi eta kendu edo helbidea aldatzean konektioak bero-berriztatu egiten ditu automatikoki, zerbitua berrabiarazi gabe.

- Pisuaren arabera datu berriak bideratzea:

  Biltegi bakoitzak idazteko pisua bereziki alda dezake. Biltegi berria online dagoenean pisua igo, datu berriak automatikoki espazio gehiago aurrezten duen biltegi berriera bideratzen dira, eta datu zaharrak biltegi orduan geratzen dira irakurtzen.

- Muga-abiadun hutsaztea eta biltegi zaharretak seguru kanporatzea:

  Zakina `2+1` biltegia edo makin zaharrak kanporatu behar badira, biltegi zaharraren pisua 0an jarri hutsazteko egoerara sartzen da.

  Atzealdeak muga-abiadun datu zaharrak biltegi berriera eraman egiten ditu, eten jarraitzeko aukera eta edukien egiaztapena euskaraz; indizea aldatu ondoren datu zaharrak ezabatzen dira; idazketa konparaleoei automatikoki bide ematen die, hutsaztean biltegi zaharra seguru kanporatu edo makin zaharrak berreskuratu daitezke.

## Kontsentsu protokoloa eta erabaki-bat-batekoa

- QuePaxa testigun kontsentsua:

  Garatu gabekoa [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) oinarrian, klusterraren kideak, zatiketak edonon kokatuta dauden eta nagusia eta ordea aldketak kudeatzen ditu, metadatu-cluster independenterik gabe.

  Egoera normalak sare bideren inguruko bira batekin bidalketa baieztatzen du; sare-aldaketa edo nodo-faulteari aurre eginez, automatikoki konbergitza egiten du, zerebelu-marzina saihesteko.

- MementoHash bide-bat-batekoa:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) oinarrian zatiketak nodo guztietan uniformeki mapatzen ditu, nodo birtualen eraztun zabortik gabe.

  Nodo berriak gehi edo kendu direnean, kaltetutako datu zatiketa txikiak bakarrik migratzen dira, hedapenak sare osoan datuen mugikortasun handia saihesteko.

## Lokaleko direktorioak eta Linuxeko disko hutsen zuzeneko idazketa

Garapena eta deploye argiak lokaleko direktorioetan zuzenean irakurtzen eta idazten dute, kanpoko konfiguraziorik gabe.

Linuxeko ekoizpen-klusterek disko hutsean zuzenean kudea dezakete, fitxategi-sistema gaindituz eta gainkostuak gutxituz.

## Hurrengo urratsak

- [Datu-base erlazionalko geruza](./db.md): objektuen biltegiratzean eraikitako datu-giltza motako motor banatua, bi mailako cachea eta PostgreSQL bateragarritasunarekin inplementatua ezagutu.
- [Objektuen biltegiratzea aktibatzea eta deploytea](../storage/provision.md): biltegiratze-poolak eta sarbide-giltzak konfiguratu.
- [Irakurketa/idazketa eta bezero-konektzioak](../storage/usage.md): AWS CLI eta SDK erabiliz objektuak irakur eta idatzi.
- [Online hedapenak eta mantentzea](../storage/ops.md): aintzatza, biltegi berriak montatu, pisuaren bidez bideratu eta zaharrek hutsaztu.
- [Konfigurazio-fitxategiaren erreferentzia](../deploy/config.md): `obj.nt` eta `s3.nt`-ko konfigurazio-elementu guztiak ikusi.
