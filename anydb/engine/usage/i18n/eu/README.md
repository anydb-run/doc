# anydb_usage

Erantzakineen CPU denbora eta biltegiratze aldaketak parteka idazten dira TiKV-n. Aurrealdeko eskakeraek gehikeria lokal zerrian bakarrik entregatzen dute. PostgreSQL eta Valkey zerbitzuak `UsageReceiver::into_metered` erabiltzen dute, kargu xehetasunak eta committ aurrerapena bakarrik idazteko. Saio-hasierako rolak, sare-lurrina, irakurketa-idozketa zenbakiak eta antzeko diagnostika-metroak kudeaketa panelaren memoria-bistan mantentzen dira.

## Erabiltzailezko CPU bildua

Erantzakinean, motorran, datu-base instantzian, UTC orduan eta datu-base erabiltzaile zenbakian akumulate egiten dira benetako thread CPU nanosegundoak. Hasi, rol eta nodo asko erabiltzaile zenbaki bera erabiltzen dutenean, batzen dira. Zenbaki bereko erantze, motor edo datu-base instantzia desberdinak independenteak dira. Erabiltzaile zenbikirik ez duen eskakera bakantxe kokatzen da. Sistema eskakerrak eta kudeaketa datu-base zehatzak ez dira kargatzen.

`TiKvUsageStore::cpu_usage` `UsagePeriod` erabiltzen du datu-base baten ordu tarte osoa irakurtzeko, hasiera barne eta amaiera kanpo. Idazki tarteko paginazio batez erabiltzaile guztien akumulate nanosegundoak irakurtzen dira; balio itzulera `None` denean ez-erabilera gaitasuna adierazten du. Datu-base osoaren batura xehetasun guztien batura da, ez da osoko kopurorik gehiago gordetzen edo kargatzen. Unitate bihurketa ateratzean bakarrik egiten da: bi esaldi 500 nanosegundoko 1 mikrossegundo biderkatu dira.

`cpu_usage`, `storage_usage` eta `database_usage` oinarrizko egiaztapeta interfazeak dira, deitzaileak emandako tartea erabiltzen dute. Aurrezko fakturak `confirmed_usage` erabiltzen du, gordeta aurrerapena berretsi eginez aldi berean.

## Datu-base osoaren egiaztapena

`TiKvUsageStore::database_usage` TiKV snapshot berbera erabiltzen du CPU eta kapazitatea irakurtzeko. CPU-k esleitutako tartea bakarrik irakurten du. Kapazitatea jabearen eta orduaren arabera paginatua da datu-basearen aldaketa historia irakurtzeko, hasierako aurreko neto aldaketak saldo berreskuratzeko. Orri artean jabe uneko kalkulu egoera eta bildutako erabiltzaile irakurketak bakarrik mantentzen dira.

Adibidez, aurreko hilabetean 24 byte idatzi ziren, hilabete berriko lehen egunean ez zegoen eragikeriarik, egun osoan 24 byte·eguneko erabilera oraindik egon daiteke. Atzealdeko irakurketan denbora horri gehituko da, datu-base statikoei ordutik-ordu erregistroak idazteko ez dena beharrezkoa. Aldaketa historikoak hasierako saldoa berreskuratzeko ere erabiltzen dira; transferentzia erregistroak sartu aurretik osorik mantendu behar dira.

Itzulitako balioak erabiltzaile zenbakiaren arabera `Share` bereizten dira. CPU exekutorea, kapazitatea jabea. Ez-erabilera gaitasunak bakantxe kokatzen dira. Erabileraren irakurketak ez dira TiKV-n idazten; aldaketa historikoak gehiago izan, berrakatsirako irakurketak gehiago behar dira.

## Eguneratzea

- `UsageCollector::flush_in` hurrengo committen denbora itzultzen du. Erregistroan sartutako idazketak huts daudenean, UTC ordutarte hurrengoa bakarrik itxaroten da, erantze bakoitzaren timer berezia abiarazteke. Bilketzaile bereko erantzak guztiek deadline berdinak partekatzen dute.
- PostgreSQL-en xehetasunak eta idazketako aurrerapena `<prefix>_pg` kokatzen dira, Valkey-ena `<prefix>_valkey`. Helburu gako espazio bakoitzaren aldaketak gako ordenatuta daude, blokeka committatuta. Committatutako blokeen berrsaioan egin-blokeak saltzatzen dira. Berrsaio tartea konfiguratutako zikloa eta 5 segundoko txikiena izango da, eskakera berriak itxaron gabe.
- Pintxo hedapenean, PostgreSQL eta Valkey bere aldetik bilketzaile guztien erabilerak bildu egiten dituzte. Biak kudeaketa panelaren bista partekatzen dute, committ aurrerapena bereizki erregistratzen dute. Kudeaketa panelaren bista behar-beharra bakarrik da; ezin da berriro kargatzen.

Zerria betea badu, PostgreSQL hurrengo metroan berriz saiatzen da. Berrsaioan oraindik betea badu, esaldi berriak ukatzen dira, murgildutako deitzaileak lan berean zerria libre izatera itxaron ez dezan. Valkey identitatea edo datu-basea aldatzen duenean jatorrizko erabilera erabiltzen du, zerriak leku librea arte itxaroten du entregatzeko. Itxaron denbora ez da CPU-n kontatzen. Gordaketa hutsa eta idazteko zain dagoen CPU xehetasunak atalasea lortzen duenean, bilketzaileak zerriko datu berriak hartzeari gelditzen dio, jatorrizko blokearekin berriro committatzen du. PostgreSQL gelditzen denean, `finish_input` bidez zerriko datu geroratua guztiz hartzen du, azken blokea committatzen du. Blokearen berrsaioak berreskuragarri dauden erregistroak soilik kudea ditzake; prozesu anormal kirolatuta committ egin ez ziren memoria datuak ez dira berreskuratzen.

## Aldaketa duten biltegiratze erabilerak bakarrik idatzi

Prozesu bakoitzak lokal kapazitate aldaketak akumulate egiten ditu. CPU defaulteka minutu parteka committatzen dira. Biltegiratze neto handitzeak edo murrizteak 128 MB lortzen duenean, minutu mugartean committatzen da. Beste aldaketa guztiak UTC ordutarte hurrengoa itxaroten dute. Aldaketarik ez duen datu-baseak ez du erregistrorik sortzen. Kirola normala, eragiko eguneratzea edo kapazitate presioa committ aurrekotia ahalbidetzen du.

## Nodo anitzetako gezegitasuna ezabatzea

Bloke bereko berrsaioen gezegitasuna soilik ezabatzen da. Nodo bakoitzak 5 milisegundo kontsumitzen dituenek, balioak berdinak izan arren, guztira 10 milisegundo batuko dira. Nodo bakoitzak 80 MB gehituz gero, bere makinan ordutarte arte geratuko dira, 128 MB gainditzen duen egiaztatzeko nodo arteko kexarik egin behar da.

Nodo bakoitzak 128 MB gehituz gero, guztira 256 MB gehitu behar da. TiKV transakzio berean aurrerapena eta aldaketa lerroak partekaz irakurten ditu, batuta atomikoki idazten du. Timeout berrsaioan jatorrizko bloke zenbakia berroten da. Committatutako blokeak saltzatzen dira, talka duten blokeak berriro irakurtzen dira. Idazket bakoitzak nodo zenbaki independentea izan behar du; aldaketa operatibo berdinak idazket berera bakarrik ematen zaio.

- Lokal estimazioak sesioak emandako neto aldaketa jarraitzen du, bilketeko unean ordua bereizten. PostgreSQL aurreneko datu lerroak; index ezabatzeak balio jatorrizko osoko tamaina ez du. Valkey kate ordeztea idazketan irakurritako tamaina aurrekoarekin konparatuz kalkulatzen da; izen bereko gakoak parteka ezarri gero azken balioa soilik kontatzen da. Erabilera gaitasunik ez duten kapazitateak bakantxe kokatzen dira. Sesioak emendura aurrekoa deuseztatuta dagoen aldaketa ez da berreskuratzen.
- Aldaketa bakoitza lortzen bada, `StorageBatch::record` erabil dezake: jabea, committ denbora, aldaketako eta ondoko byteak. Minutua iturri konfirmatuekin `advance` deitu, gero bilketzailearen `flush` deitu. Aldaketa berdinak iturri bat bakarrik aukeratu.
- `TiKvUsageStore::storage_usage` hasierako kapazitatea eta onartutako ordu tarte osotik amaiera kapazitatea eta akumulate byte-milisegundoa itzultzen du. Bilketa statiko denbora-tarteak saltzatzen dira, zuzenean saldoa eta tartea kalkulatzen dira. 100 MB gehituta ordu bat igarotuta huts egiten bada, bi aldaketa emendurik badira, 50 MB·ordua kontatzen da.

## Denak emenduta dauden egiaztatzeko

Motor bakoitzeko nodo bakoitzak committ aurrerapen erregistro bakarra erabiltzen du. Zerbitua abiaraztean `register_writer` deitu, prozesu uneko timestamp-a TiKV-n erregistratzen da. Bilketzaileek erregistroa amaitu arte ez dute operatibo eskakera jasotzen. Bloke zenbakia helburu gako espazio bakoitzaren arabera handitzen da; berrsaioan motor besteak prozesamenduko ordena ez da menpea. Rolatze aldaketan, aldi berean abian dauden idazket bakoitzak nodo zenbaki independentea behar du.

Ordu bakoitzean, `flush_metered` zerriko datuak lehen prozesatzen ditu, bloke guztiak committatuta aurrerapena eguneratzen du. Nodoak erabilera ez badu ere, lerro hori bakarrik eguneratzen du. Bilketzaileak entregatutako gehikeriekin berretsi egiten du. Kontua itxita gero entregatutako CPU-ak ordu aurrera geratzen dira, kapazitate estimazioak bilketeko unean sartzen da. Emendutik ez dena edo deuseztatutako aldaketa ez da berreskuratzen.

`source_progress` nodo zenbakia eta egoera itzultzen du. Ordua onartutako tartean ez dagoen muga balioa da.

- `Starting` nodo zenbakia erregistratuta dagoela adierazten du; motor bakoitzeko nodoen onartze denbora egiaztatzen ari da. Une horretan ezin da erabilera idazten. Egiaztapen hutsak nodo zenbaki berez berriz saiatu daiteke; hutsuneak ez dira sortzen.
- `Active` idazketak baimenduta daudela adierazten du. Nodoak deskonektatzean aurrerapena azken onartze unean geratzen da.
- `Closed`ek itxiera-bidalketa osatuta dagoela adierazten du. Idazketa-iturriak oraindik existitzen badira, ez da ixten ari diren noduen itxonerik behar. Guztia ixtea denean, gehienez azken konfirmatutako ordu-markeko irakurketa egin daiteke.
- `Gap`-ek kudeaketa anormala, itxierak hutsa ez utzi duena edo gaitasun-erregistroa galdua adierazten du. Bilatzen jarraitu ahal da gero, baina berrabiarazteak ez du automatikoki hutsuneak ezabatzen.
- `Unknown`-ek erregistratu gabea dauden idazketak existitzen direla adierazten du. Erregistro-erik ez egotea edo iturri ezezaguna egotea denean, konfirmazioa ukitzen da.

`confirmed_usage`-k TiKV irudi biko berean motor horretako nodo guztien eta datu-base baten erabilerak irakurten ditu. Konfirmazio-denbora aktiboak eta jakinarazpen galduak dituzten noduen balio minimoa da. Erregistratutako noduak denbora hori mugatu dezakete soilik, ezin dute bakarrik erabilera zero dena frogatu. Nodo baten hutsuneak motor bereko erakunde guztien ondoko tarteen argitaratzea eragozten du. Araketan, lehenengo nodu-zenbakia, denbora eta xehetasun jatorriak egiaztatu; bidalketa-aurrerapena mantendu, eta eragin duen tarteko kalkuluak geldiarazi. Hutsuneko zuzenketa eta berriro konfirmatzea oraindik ez da konektatuta.

Bidalketa-aurrerapenaren bit-zenbaki-formata doitu dugu. Prototipoen lanketa elkarrekin huts test-leihau erabiltzen du. Formatu zaharraz irakurketa-erroreak sortzen ditu; ezin da aurrerapen-lerroak zuzenean ezabatuta ta berriro bidalketa-zenbaketa jokatu.

Bidali gabeko memoria-datuak, nodo anitzek gertaera bera bikoizki bildua, berrabiaraztea ondoren zenbaketa-zenbakia aldatuta ta berriro bidalketa-zenbaketa jokatua, denak goiko-iragarkitzailek doitu behar dituzte. Estimazio-datuak ez dira zuzenean kalkulatzen.

## Irakurketa-adibidea

`examples/read_cpu.rs`-k atzealdeko irakurketa fidagarria tartea konfirmatutako bat erakusten du. Adibidea leihau-berriak soilik irakurzen ditu, ez du baliabide sortzen. Beherako erabiltzaileek baimendutako irakurketa-ordainketa-interfazea bidez kontsulta egin behar dute, TiKV-ren kredentzialak banatu gabe.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Irteerak lehenengo `source`-z hasten den noduen aurrerapena zerrendatzen du, gero lerro bakoitzean datu-basearen erabiltzaile-zenbakia eta CPU nano-segundoak. Erabiltzaile-zenbakia zeroak ez-repartitua dela adierazten du. Ordu-zenbakia Unix aroa hasieratik hasi da; adibideko konfirmazio-denbora iturriak benetan osatuta duen muga-ordezkoa ordezkatu behar da.
