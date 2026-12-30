# anydb_usage

Skrifa CPU-tíma og geymslubreytingar frá mismunandi stofnunum í TiKV í hópum. Forgangsóskir senda aðeins aukann í staðbundna biðráð. Þjónusturnar PostgreSQL og Valkey nota `UsageReceiver::into_metered` og skrifa aðeins gjaldtölur og skráningarframvindu. Greiningartölur eins og innskráningshlutverk, nettengingu og les- og ritferðir eru geymdar í minnisýn stjórnunarliðs.

## Samtals CPU eftir notanda

Safna raunverulegum þráð-CPU-nánósekúndum eftir stofnun, hnykkju, gagnagrunnarhætti, UTC-klukkustund og gagnagrunnaraðganga. Þegar fleiri tengingar, hlutverk eða hnútar nota sama aðgangsnúmer er samansafnað. Ólíkar stofnan, hnykkjur eða gagnagrunnarhættir með sama númeri eru sjálfstæðar. Sóskir án tengds aðgangsnúmers eru sérstaklega taldar. Kerfisóskir og sérstakir stjórnunargagnagrunnar eru ekki gjaldsettir.

`TiKvUsageStore::cpu_usage` les heilklokustundarbil gagnagrunns samkvæmt `UsagePeriod`, innihaldandi upphafspunkt en ekki lokapunkt. Eitt blaðskrun yfir lykilrými les safnaðar nánósekúndur allra notenda; `None` í skilvirðinu táknar ótildaða notkun. Heildarfjöldi gagnagrunns er summa allra tilsafna, án viðbæingar fyrir heildarlag. Einingar eru aðeins útreiknaðar við úttak; tvennt yfirlit á 500 nánósekúndur hvert skila samtals 1 míkrósekúndu.

`cpu_usage`, `storage_usage` og `database_usage` eru undirlagsathugunarviðmót og nota bilin sem kalli tilgreiðir. Útgáfa reikninga notar `confirmed_usage` og samstundar staðfestingu á varanlegri framvindu.

## Samræming heildar gagnagrunns

`TiKvUsageStore::database_usage` les CPU og rými af sömu hvílvmynd TiKV. CPU les aðeins tiltekið bil. Rými les breytingasögu gagnagrunns eftir eiganda og klukkustund með blaðskrun og endurgerir staðstöðu með hreinni breytingu fyrir upphafstíma. Yfir blöð varðveitast aðeins útreikningsástand núverandi eiganda og samansafnaðar mælingar notenda.

T.d. voru 24 bítar skrifanir í síðasta mánúði; fyrsti dagur þessa mánaðar án nokkurra aðgerða, en allan daginn góð 24 bíta·daga notkun. Við bakgrunnsskráningu er þessi tími endurútreiknaður, án þess að skrá klukkustundarskrá fyrir gagnagrunn í hvíld. Breytingasögu er einnig beitt til að endurgera upphafsstaðstöðu og verður fullkomlega varðveitt áður en framfærsluskrá verður til í boði.

Skilvirði greinir `Share` eftir notandanúmeri. CPU tilhefur framkvæmdanum, rými eigandanum. Ótildir liðir eru sérstaklega taldir. Lestrar notkunar eru ekki skrifaðir í TiKV; fleiri sögu breytingar krefjast fleiri lestra við endurútreikning.

## Frágreiðsla

- `UsageCollector::flush_in` skilar tíma fram að næstu skráning. Skráð skrifandi í hvíld bíðar aðeins næstu UTC-klukkustundar og ræsir ekki tímaramma fyrir hverja stofnun fyrir sig. Allar stofnan hjá sama safnara deila einu fresti.
- Greiðslutölur og skráningarframvindur PostgreSQL eru í `<prefix>_pg`, Valkey í `<prefix>_valkey`. Breytingar í hverjum markaðri lykilrými eru raðaðar eftir lykli og skilaðar í blokkum. Endurprófun skráðra hópa sleppir lokaðum blokkum. Bilið milli endurprófunar er minni stillta tímabil og 5 sekúndur, án þess að bíða eftir nýrri sóskum.
- Í samsettri setningu samantekja PostgreSQL og Valkey hver um sig notkun allra vinnukjarna. Þær deila stjórnunarmylli en skrá skráningarframvindu sjálfstæðar. Stjórnunarmylli er eingörum til athugunar og ekki til endurupptöku í reikning.

Þegar biðráð er fullur endurprófi PostgreSQL áður en næsta mæling. Ef biðráð er enn fullur við endurprófun er nýju yfirliti hafnað til að forðast að innbyggður kalli bíði eftir sér sjálfum um fríkóplun biðráðar í sömu vinnu. Valkey varðveitir gamlda eiginleika þegar auðkennt eða gagnagrunnur breytist og bíður eftir fríkóplun í biðráð áður en afhent. Bíðtími er ekki talinn í CPU. Þegar varanleg skráning mistekst og óskráðar CPU-greinir ná þröskli stoppar safnari að taka ný gögn úr biðráð og endursendur eftir upprunalega hópnum. Við niðurskeytingu PostgreSQL tekur `finish_input` eftir öll eftirstandandi gögn í biðráð og skilar síðasta hópnum í lok. Endurprófun hóps getur aðeins unnið með endurheimileg gögn og getur ekki sótt óskráð minnisgögn frá óvenjulegri niðurskeytingu ferlis.

## Aðeins skrá geymslunotkun sem breytti

Hvert ferli safnar sjálfstæð staðbundnum rýmisbreytingum. CPU er skráð í hópum um mínútu sem sjálfgefin. Þegar hrein rýmiubreyting nær 128 MB er skráð á mínúturösk. Aðrar breytingar bíða eftir næstu UTC-klukkustund. Gagnagrunnir án breytinga mynda enga skrá. Venjuleg afleiðsla, skýr frágreiðsla og rýmisþrýting geta skilað framundan.

## Tvítekt á fleiri hnútum

Tvítekt er aðeins á endurprófun sömu hóps. Tveir hnútar neyta 5 millisekúndur hver, samtals 10 millisekúndur jafnvel þótt gildin séu eins. Tveir hnútar bæta 80 MB við hvort um sig og geyma á stað sínum til skráningar á klukkustund, án hnútarskýrslu til að meta hvort 128 MB þröskull sé numinn.

Tveir hnútar bæta 128 MB við hvort um sig, samtals ætti 256 MB að aukast. TiKV les skráningarframvindu og breyttar raðir í hópum í sömu ferli, sameinar og skrifar atómískt. Endurprófun við tímaþröskul endurnýtir upprunalega hópnúmer. Lokaðar blokkir eru sleppt, blokkir með árekstri eru endurlaugðar. Hver skrifandi verður að hafa sérstakt hnútanúmer; sú sama vinnubreyting er einungis sendu að einum skrifuðandi.

- Staðbundin meting notar hreinar breytingar sem samtal skilaði og útskýrir í klukkustund samkvæmt safntíma. PostgreSQL tímabærur raðgögn; vismunaeðingar ganga án fullkominnar stærðar upprunalegra gilda. Valkey metur hreinan mun strengjuþrenginga eftir eldri lengd sem skrifteril sá, og hópsetning sömu lykla telur aðeins síðasta gildið. Ókunnar rýmisbreytingar eru sérstaklega taldar. Breytingar sem voru ógildaðar áður en samtal skilaði eru ekki endurheimilegar.
- Þegar mögulegt er að fá upplýsingar um hverja breytingu notar `StorageBatch::record` eiganda, skráningartíma og bítatölur fyrir og eftir breytingu. Kallar `advance` eftir uppruna-staðfærðri mínútu, síðan `flush` safnarans. Sömu breytingarskrópur velja aðeins eina uppruna.
- `TiKvUsageStore::storage_usage` skilar lokaráðun rýmis og safnaðum bítamillisekúndum út frá upphafsrými og staðfærðum heilklokustundabilum. Leitur sleppur hvíldartíma og reiknar beint úr staðstöðu og bili. Aukabreyting á 100 MB sem eytt er eftir hálfklokustund skilar 50 MB·klst ef báðar breytingar skilaðar.

## Staðfesta hvort allt skilað sé

Hver hnútur hverrar hnykkju endurnýtir línu í skráningarframvindu. Þegar þjónusta ræsist kallar `register_writer` til að skrá ferlisstimplun í TiKV. Vinnukjarnar taka við vinnusókum eftir að skráning er lokið. Hópuröð heldur í að skilgreindum markaðum lykilrýmum og er óháð höndunarröð annarra hnykkja við endurspila. Í skrunandi útgáfu verður hver samkvæmt virkur skrifendi að hafa sérstakt hnútanúmer.

Hverja UTC-klukkustund vinur `flush_metered` fyrst í biðráð lög gögn og uppfærir framvindu eftir að allar blokkir eru skráðar. Jafnvel þegar sá hnútur hefur enga notkun er aðeins þessi lína uppfærð. Safnari staðfestir eftir afhentum auka. CPU sem skilað er eftir að tími lokaður í reikningi er skráð í enn opinn tíma, rýmismat skráð samkvæmt safntíma. Breytingar sem enn eru óskráðar eða ógildaðar eru ekki endurheimilegar.

`source_progress` skilar hnútanúmeri og ástandi. Klukkustundin er frestur sem er ekki inni í staðfærðum bili.

- `Starting` táknar að hnútanúmeri sé skráð og staðfestingartími hnúta hnykkjunnar sé að samræma. Þá er ekki hægt að skrifa notkun. Ef samræming mistekst má endurprófa með sama hnútanúmeri; gap er ekki sköpun.
- `Active` táknar að skrift sé leyft. Eftir að hnútur skaut stendur framvindan við stað síðustu staðfestingar.
- `Closed` táknar að stöðvunarsending er lokið. Ef ritendur eru til staðar skal ekki biðja eftir lokuðum hnútum. Þegar allt er lokað skal mest lesa á seinasta staðfestu klukkustundarmerki.
- `Gap` táknar óeðlilega yfirtöku, stöðvun án tòmunnar eða tapaðar getufærslugögn. Safnun er möguleg áfram; endurræsing eyðir ekki gæpunum sjálfkrafa.
- `Unknown` táknar óskráðar ritendur. Þegar engar skráningar eða óþekkt upprunalegt er til staðar skal henti staðfestingu.

`confirmed_usage` les notkun allra hnuta og einstakra gagnagrunna í sömu TiKV-sprengingu. Staðfestingartími er lágmarkstími virkra og skortgreinda hnuta. Skráðir hnutar geta aðeins takmarkað þennan tíma en geta ekki einir að sýnt fram á að notkun sé núll. Gæpur í einum hnúti kemur í veg fyrir að allar stofnanir í sama kerfi gefi út seinni tímabil. Við rannsókn skal fyrst staðfesta hnutanúmer, tíma og upprunalegar upplýsingar, varðveita sendingarframgang og stöðva afsamsun fyrir áhrifamiðin tímabil. Gæpgerð og endurstaðfesting eru enn ekki tengdar.

Í þessari breytingu var tvöfalt snið innsendingarframvindu breytt. Við samþættingu frumgerðar er notað tómt prófunarlykilrými. Að lesa gamla sniðið skilar villu; ekki er hægt að eyða framvindulínunni og endurspila gamla lotu beint.

Ólokuð gögn í minni, endurtekin upptaka sömu atburðar af mörgum hnITum og endurlökun með breyttu setunúmeri eftir endurræsingu krefjast uppstremsmótsleitunnar. Metingargögn eru ekki beint skráð.

## Dæmi um lesið

`examples/read_cpu.rs` sýnir tryggt bakgrunnsles af staðfestu bili. Dæmið les einungis til liggjandi lykilrými og skapar engar auðlindir. Notendur í niðurstreymi eiga að forspyrja um leið sem heimilt, einungis lesbart reikningaítrif, og ekki dreifa TiKV-auðkenni.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Úttak birtir fyrst framgang hnúta sem hefjast á `source`, síðan ber hver lín í röð gagnagrunnsnotendanúmer og CPU-nanósekúndur. Notendanúmer núll táknar óskilgreint. Klukkunúmering byrjar á Unix-fríðkennum, og staðfesti tíminn í dæminu þarf að skipta út fyrir raunveruleg skilamörk sem heimildin hefur boðað í heild.
