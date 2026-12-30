<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Smelltu til að prófa AnyDB dreifðan gagnagrunn" />
    </picture>
  </a>
</p>

# AnyDB

Á tímum gervigreindar eru aðalnotendur gagnagrunna að breytast úr mönnum yfir í snjallverur.

Með einni spjallviðræðu, einni verkefnisbeiðni eða einni forritagerð er gagnagrunnur búið til hvar sem er og hvenær sem er og vöxs stöðugt.

Þessi nýja gerð endalausra gagnagrunna brýst beint í gegnum hefðbundna arkitektúr gagnagrunna:

- Óviðráðanlegt magn af smágagnagrunnum:

  Hefðbundnir gagnagrunnar úthluta ferlum, sameiginlegu minni og tengingarsafni eftir tilviki og taka upp mikið af minni jafnvel þegar ekkert er keyrt.

  Við endalausar smágagnagrunnar sem búa til hvenær sem er og liggja lengi í dvína verður hvorki búnaður né reikningar við það.

- Hátt rekstrar- og viðhaldsálag:

  Eftir því sem þróunarkostnaður heldur áfram að lækka verður „að búa til vefsíðu með einni setningu“ algengt.

  Uppsetning umgjörðar og lykilaðstaða fyrir snjallverur eru að verða ný rekstrar- og viðhaldskostnaður.

  Gagnagrunnar, hlutgeymslur, lén, vottorð, tölvupóstur og tímasettar verkefnisbeiðnir, og svo framvegis.

  Mörg þjónustukerfi starfa hver fyrir sig og viðhaldskostnaðurinn er hár.

- Takmarkaður stækkunarmöguleiki:

  Lausnir á borð við [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) byggjast á SQLite og hlutgeymslu. Þótt þær séu léttar í upphafi er hámarksstærð eins gagnagrunns aðeins 10 GB og skrift er takmörkuð af einpunkts röðun.

  Um leið og umferð eða gagnamagn einhverra lauslega búinna forrita eykst verulega rekst það fljótt á arkitektúrmarki geymslu og umferðar.

Nýr tími krefst nýrrar arkitektúrar.

AnyDB varð til til þessara tilganganna og er byggt frá grunni með Rust.

## Tæknileg arkitektúr

AnyDB = hlutgeymsla + gagnagrunnur + reiktimil fyrir þjónulaus föll + tímasettar verkefnisbeiðnir + tölvupóstþjónn + sjálfvirk vottorðsöflun + lénaleit + …

### Hlutgeymslulagið

Hlutgeymslulagið er varanlegur grunnur alls kerfisins. Það notar hönnun með jafnrættishnútum sem geta náð samkomulagi án þess að treysta á ytri þjónustu, geymir gögn með eyðslukóða og lagskiptu gegnsæju þjöppun og styður stækkun án þess að slökkva á þjónustu.

#### Samkvæmni við S3-protóköll

- Staðlað viðmót tilbúið til notkunar:

  Það styður innbyggða samkvæmni við S3-protóköll fyrir utan, þar á meðal undirskriftarvottun, skiptingu í hluta við upphleðslu, útgáfustýringu, dulkóðun á þjónarsíðu, aðgangsstefnur, CORS-stillingar og sjálfvirka útrun líftíma.

  Verkefnisviðmót og verkfæri fyrir ýms tungumál sem nú þegar styðja S3 geta tengst beint án breytinga.

- Sameiginleg úrbætur fyrir stóra og smá hluti:

  Smáir hlutir eru sjálfkrafa pakkaðir og sameinaðir áður en þeir eru skrifaðir til að koma í veg fyrir að ótal smáskrár sprungi vísitöluna; stórir hlutir eru lesnir og skrifaðir sem streymi án þess að heila skráin sé geymd í minninu.

  Metagögn geymsluhóla og hluta eru endurnýjuð með dreifðu lykil-gildi-lagi, en raunverulegu gagnablokkunum er beint komið fyrir í hlutgeymslulaginu.

#### Geymsla með eyðslukóða

- Stilling aðlögunar að stærð klusters:

  Eyðslukóði skiptir eitt gagnasett í `K` gagnablokkir, reiknar síðan út `M` athugunablokkir, alls `K+M` skipti, sem eru dreifð á mismunandi hnúta eða harða diska.

  Hvort sem gagnablokkir eða athugunablokkir skemmast, svo lengi sem ekki skemmast meira en `M` skipti samtímis, má endurreina upprunalegu gögnin að fullu með hvaða `K` skiptum sem eru eftir.

  Til dæmis, við `2+1` eru alls 3 skipti; ef eitt þeirra skemmist má endurreina gögnin með hinum 2 skiptunum. Við `4+2` eru alls 6 skipti; jafnvel ef 2 skipti skemmast samtímis má endurreina gögnin að fullu.

  Sjálfgefið er að skrifa beint á einn vél (`1+0`), án aukalegrar endurtekningar.

  Eftir því sem fleiri hnútar eru í klusterinu geta athugunablokkirnar verið dreifðar yfir fleiri gagnablokkir og kostnaðurinn fyrir hverja einingu gagns af geymslu lækkar.

  Í litlu 3-hnúta klusteri má stilla `2+1`, sem krefst aðeins 1,5-falda rúmmál og sparar 50% af harðdiskaplássi miðað við þrjár eintök. Við 6 eða fleiri diska má stilla `4+2`; með sama 1,5-falda rúmmáli má þola bilun á tveimur diskum samtímis. Í stórum klöstrum með 10 eða fleiri diskum má stilla `8+2` eða `16+4`, sem krefst aðeins 1,25-falda rúmmál og sparar meira en 58% af harðdiskaplássi miðað við þrjár eintök.

- Hoppa yfir hægja diska og samhverfur lestur:

  Kerfið fylgist með heilsufari hvers harðdiska í rauntíma og hoppar sjálfkrafa yfir hægja eða bilaða diska.

  Við lestur eru gögn sótt samtímis af mörgum diskum. Um leið og `K` skipti hafa safnast saman eru gögnin samsett aftur, svo einn hægur diskur getur ekki hægð á heildarsvörun.

- Sjálfvirk endurheimt í bakgrunni og sjálfkrafa aðlögun:

  Bakgrunnurinn skoðar reglulega kerfið og endurheimtar skemmd eða vantar skipti.

  Þegar greint er að lestur og skrift eru mikil í netinu hægir sjálfvirk endurheimt sjálfkrafa á sér og tekur ekki bandbreidd frá rekstri.

#### Lagskipt gegnsæ þjöppun

- Lagskipt þjöppun fyrir heit og köld gögn:

  Neðri lagið sameinar `mzstd` (Zstandard) og LZ4, sem eru bæði útfærð í hreinu Rust.

  Heit gögn fara í gegnum hraða þjöppun til að halda seinkingu lágri, en hlé- og köld gögn nota `mzstd` með mikilli þjöppun og styðja sameiginlega orðabók. Fyrir algeng gögn eins og gagnagrunnsupptökur, JSON, dagbækur og texta sparast yfirleitt enn 50% til 75% af plássi.

- Sjálfkrafa hoppun yfir óþjappaanleg gögn:

  Kerfið greinir sjálfkrafa þegar um er að ræða þegar þjappaðar snið eins og JPEG, PNG, WebP, MP4, GZIP eða dulkóðuð gögn með mikilli óreiðu. Ef þjöppun tekst ekki eru gögnin skrifuð óbreytt til að eyðsla ekki vinnslugetu; þegar ávinningurinn af þjöppun er lítil er upprunalega efniviðnum einnig vistað óbreytt.

- Samþætt kostnaðarlækkun:

  Með samspili eyðslukóða og gegnsærrar þjöppunar getur harðdiskanotkun algengra texta og skipulagðra gagna lækkað niður í fjórða til áttunda hlut af upprunalegu magni miðað við hefðbundna lausn með þremur óþjöppuðum eintökum.

#### Stækkun án þjónustustöðvunar og fagleg úrelsing

- Stækkun núverandi geymsluhóls án þjónustustöðvunar (til dæmis frá `2+1` upp í `8+2`):

  `K+M` skipti núverandi geymsluhóls eru læst á diski, svo við stækkun þarf ekki að rífa gamla diska niður og reikna gögnin aftur.

  Eftir að klusterið hefur verið stækkað þarf aðeins að setja nýju vélar saman í nýtt hóll með rúmmálsbættri breiddarhlutfalli (til dæmis `8+2`). Kerfið athugar fyrst að allir nýju hnútarnir séu á netinu, að fjöldi diska samsvari stillingunni og að engar netfangamótsegðir séu til staðar. Að því loknu getur hóllinn tekið á netið samstundis án þess að slökkva á þjónustu, allt í einu.

  Hnútarnir fylgjast stöðugt með breytingum á klusteruppbyggingu í bakgrunni. Þegar hnútar eru bætt við eða fjarlægðir eða netfangi þeirra breytt er tengingin endurnýjuð sjálfkrafa án þess að þjónustan þurfi að endurræsa.

- Stýring nýrra gagna eftir vægi:

  Hvert hóll getur stillt sjálfstætt skriftarvægi sitt. Þegar nýr hóll er tekin á netið er skriftarvægi hans hækkað og ný gögn flæða sjálfkrafa yfir í rúmmálsbætta nýja hóllinn, en gömul gögn verða eftir í upprunalega hóllinum og lesast eins og áður.

- Hömlun og örugg úrelting gamalla hólla:

  Þegar þarf að úrelta gamla `2+1`-hóll eða fjarlægja gamla vél er skriftarvægi gamla hóllsins stillt á 0 svo hann fari í úrrunarástand.

  Bakgrunnurinn flytur gömul gögn yfir í nýja hóllinn með takmörkuðum hraða og styður endurupphaf úr bilunum og efnisvottun. Eftir að vísitölunni hefur verið skipt er gömlu gögnunum eytt; þá má örugglega úrelta gamla hóllinn eða endurheimta gamla vélina. Þegar samstíma skrift kemur fyrir hoppar kerfið sjálfkrafa úr vegi, og þegar allt er flutt út má örugglega úrelta gamla hóllinn eða endurheimta gamlar vélar.

#### Samkomulagsprotóköll og samhverf ráðun

- QuePaxa-vottunarsamkomulag:

  Kerfið notar eigið [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) til að stjórna meðlimum klusters, ábyrgð skipta og skiptingu milli aðal- og varastöðu, án þess að treysta á aðskilið metagagnakluster.

  Við venjulegar aðstæður þarf aðeins eina ferð fram og aftur yfir netið til að staðfesta innlendingu; við netóstöð eða hnútabilun skiptir kerfið sjálfkrafa um stefnu og jafnar sig, án þess að valda heilabilun.

- MementoHash-samhverf ráðun:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) er notað til að mynda skiptin jafnt yfir hnúta, án þess að viðhalda þungri hringrás sýndarhnúta.

  Þegar hnútar eru bætt við eða fjarlægðir eru aðeins þau skipti sem það hefur áhrif á flutt, sem kemur í veg fyrir að stór stækkun valdi því að öll gögn netins þurfi að flytjast.

#### Staðbundnar möppur og bein skrift á Linux-harðdiska

Í þróun og léttum uppsetningum er beint lesið og skrifað í staðbundnar möppur, tilbúið til notkunar án uppsetningar.

Linux framleiðsluhöfn getur tekið beint um rándiska, sleppti filakerfi og lágmarkaði aukaauðkostnað.

### Tengt gagnagrunnhluti

Ofan á hlutavörsluhluta er reist dreifilegt tengt gagnagrunn sem er upphaflega samhæft við PostgreSQL, sem jafnframt veitir létt einra hnita stöðu og láréttan vöxt.

#### Samhæft við PostgreSQL

- Upphaflegur töluröngur og samfélags samhæfni:

  Bein samhæfing við PostgreSQL töluröng, þar sem `psql` og til að liggja studdir hleðslar í mismunum tungumökum tengjast án truflunar, án þess að endurrita viðskiptakóða.

  Stuðnir við alvarlega viðskipti, skýrsluoptímisering, netvinnu þau og lögunfræðilega afritun; annaðhvort sem sjálfstæður aðalgagnagrunn eða gert til að skrá sig á núverandi PostgreSQL lögunfræðilegan afritstraum fyrir varnargögn, aðeins-lasa álag og sléttan færing.

- Innbyggðar viðbótir tilbúnar í kassan:

  Við höfum skrifað eftirfarandi algengur PostgreSQL viðbótir upp á nýju í Rust, innbyggðar beint í hrekkjann, án þess að setja inn ytri hreyfanlegar safn, og virkjaðar með því að keyra `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Vismatun og svipaða leit, notuð til þjóna og merkingaleit.
  - [pg_cron](https://github.com/citusdata/pg_cron): Innbyggðir tímatakar í gagnagrunni, keyra SQL á ákveðnum bilum með staðlaðri Cron talsmátt.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Vægi og svipaða leit byggð á þríhluta.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Algengir kóðunar- og uppkóðunarfallar fyrir háshausa, dulkóðun og orkaupplýsingu.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Mynda fjölmörga staðlaða gerðir heildar eins konungarmerktar UUID.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Strengurgerð sem horfir frá stærð stafa, algeng fyrir netföng og notandanefnir.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjarlægja hljóðbreytingar úr fjölmörgum tungumökum til sameinnunarleitar.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Reikna breytingafjarlægð strengja og hljóðsvipa.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Geyma léttar lykil-gildi par safn innan einnar dálkur.

  Þar að auki styður hrekkjinn upphaflega kínverska og fjölmörg tungumál heildartextaleit, og veitir upphaflegan C viðbót samhæfis hluta, þar sem ytri PostgreSQL viðbótir geta hlaðið eftir þörfum.

#### Lykil-gildi hrekkur byggt á hlutavörslu

- Dreifilegur hrekkur miðaður við hlutavörslu (sjá [SlateDB](https://github.com/slatedb/slatedb)):

  Hefðbundnir gagnagrunnar skrifa töflur og vísar beint í hóp staðbundna skrára, takmarkað af einra hnitarstöðu vörslu- og skráahöndunarmagn.

  AnyDB tekur tillit til hugmynda [SlateDB](https://github.com/slatedb/slatedb) og reistar dreifilegan LSM hrekk beint ofan á hlutavörsluhluta: ritskrift keyra fyrst í undirritunarfræðir, gögn myndar óbreytanlegan raðaðum skrár og útgáfuskrá eftir að vera ferkil á disk, allt setur í hlutavörsluhluta.

  Miðað við hefðbundna þrí-afrit dreifilegan gagnagrunn (gögn geymdar í þremur afritum, hvor í sér eigin endurtekning), er beint ofan á hlutavörsluhluta með fæðisfræðilegum forréttungum við útilkóðun og gagnsæu þjöppun, minnkar disknotkun um helming eða meira og eyðir auka skrifum og vinnuauðum sem kóma með mörg afrit.

  Bakgrunns skrá sameining og sorpuppþrif þurfa aðeins að keyra einu sinni, geta fært í sjálfstæðan ferli `anydb-compactd` sett á ódýran vélinni til að klára í samræmi, án þess að stela frá netinu skýrslum CPU eða diskbandabréf.

- Hlutavörslu og gagnagrunn hrekkur sameina, spara fjarðæmi kallauð:

  Algeng \"gagnagrunn plús skýja hlutavörslu\" lausn á markaðnum, hvert skrár ferðir á disk eða kaldar gögn finna upprunalega gögn þurfa að ganga í gegnum HTTPS kall á ytri S3 þjónustu, í gegnum heitisnafjarlægging, dulkóðunar höndahöfð, undirritunarauðkenningu og gátuvörslun, einu kall krefst venjulega 10 til 50 millisekúndna, lengi stíll oft nær 50 til 150 millisekúndum eða yfir, háþéttni ritskrift mynda einnig verulegan kallauð.

  AnyDB setur hlutavörslu og gagnagrunn hrekkur í eina kerfi, og sleppur alveg ytri S3 gatavegal:

  Á einum hnita eða vörslu-röknun blanda hnita, gagnagrunn hrekkur kallar hlutavörsluhluta beint innan sama ferlis, nítur network röðun aukakostnað, bein um staðbundinn NVMe lesrit, einu farð á 0,1 til 0,5 millisekúnda stig.

  Í fjölhnita höfn, jafnvel yfir vélnir lesrit, hnitar á milli ganga í gegnum léttan QUIC tölunarlangan tengingar bein samskipti (innra netið sjálfgefið án dulkóðunar beint flutningur með CRC32C staðfestingu, yfir alnet sem þarf að ganga tveggja vegga TLS dulkóðunar auðkenningu), staðbundnu neti farð venjulega 0,5 til 2 millisekúndum.

  Almanna áætlan, miðað við ytri skýja hlutavörslu uppbyggingu, getur AnyDB lágkað seigju um 10 til 50 sinnum (úr túsundum millisekúndna í undir-millisekúndur eða 1 til 2 millisekúndur) á þessum tveimur kjarna vegum af viðskiptafræðirar samræmi og kaldu skýrslu uppruna, og á sama tíma fjarlægir alveg ytri hlutavörslu per-kall verð.

  Í 8 kjarna YCSB staðlaðu prófun, end-to-end SQL punktaleit miðgildis seigja er um 0,13 millisekúndur, lesrit blanda álags miðgildis seigja er um 0,86 millisekúndur, allt svarnærð nær staðbundnu gagnagrunn stig.

#### Tveggja stiga blandaður búsi og eftir þörfum kalda lesun

- Minni plús staðbundin diskur tveggja stiga blandaður búsi (sjá [foyer](https://github.com/foyer-rs/foyer)):

  Til að eiga bæði lágt verð og ótakmarkaðar vörslu hlutavörslu og lága seigju staðbundins gagnagrunns, hrekkur tók til athuga [foyer](https://github.com/foyer-rs/foyer) og innleiðið spjaldlaus tveggja stiga blandaðan búsi fyrir hvern kjarna.

  Fyrsta stigið notar `S3-FIFO` búsið í minni, annað stigið notar staðbundinn NVMe svæði disk búsið, og með tíðnihlutunaraðgæti senda einungis endurtekið ferðum heitt gagnablokka á disk, til að koma í veg fyrir að óvænt stórtafla skoðun eyðir heita búsi.

  Samhjálpandi upprunalegar beiðnir um sama gagnablokk blandað sjálfkrafa og fjarlægir tvíræðing, til að koma í veg fyrir að heita keyra veldur búsi skrun.

- Fínlitinn eftir þörfum kalda lesun:

  Þegar kaldu skýrslur missa búsið, er ekki til að hlaða niður allri gagnaskrá.

  Punktaleit dragur nákvæmur bil með sjálfgefnu 16 KB gagnablokki (stillanlegt 4 KB til 64 KB), við fyrstu lesun kaldrar skrá enda er vísar og hlutari tekin á sama tíma í 64 KB einu.

  Við umfangssköpun eru aðliggjandi blokkir sjálfkrafa sameinaðar í samfelldan lestra að hámarki 1 MB, sem jafnvægist tafir við kuldastart og röðunarbúingu.

#### Ástandslausr útreikningur og tryggingar um varanleika

- Útreikningslagið er ástandslaust; hægt er að stækka eða fækka hnútum hvenær sem er, og skiptibrot kostar ekkert:

  SQL-gáttin, sem sér um tengingar og framkvæmd fyrirspurna, er algerlega ástandslaus og geymir engin varanleg gögn á staðnum; hnúta má bæta við eða fækka hvenær sem er eftir umferð.

  Lyklagagna-hnútar sem annast lestri og skrift í skiptingur treysta heldur ekki á staðbundinn disk fyrir úrslitagögn: minnisskriftabúffert og tvístig skyndiminni eru aðeins hraðvæðingarlag sem hægt er að farga hvenær sem er; hnútur þjónustar skiptingu eingöngu með leiguauðveldan einrættisrétt.

  Ef einhver útreikningshnútur missir rafmagn óvænt, er drepinn eða tekinn úr klóstri beint, þarf hvorki mannvirkilega björgun né afrit af staðbundnum diski.

  Eftir að leiguáritun gamals hnúts rennur út (sjálfgefið 15 s, stillanlegt eftir þörfum) eða hann er stekktur af og handfærð skilur, taka aðrir hnútar í klóstrinu sjálfkrafa við skiptingunni: fyrst er tímabilanúmerið aðlauplega aukið á hlutgeymslulagi til að reisa hindrun og hafna beint óvæstum skriftum sem gamli hnúturinn gæti skilið eftir, svo forðað sé heilaskilnaði; síðan er nýjasta yfirlitið sótt úr hlutgeymslunni og óskrefaðar skráritar endurspilaðar, sem endurheimtar þjónustuna fljótt.

- Trygging um varanleika (núll missir af samþekktum viðskiptum):

  Allar samþykktir viðskipta í tengigrunni — hvort sem þau ná yfir eina skiptingu eða fleiri — eru skyltuð á samstillta hópsamþykkt: forskriftarskrár fleiri samtímis viðskipta eru sameinaðar í hópa, og viðskiptavinum er aðeins svarað samþykking eftir að varanleg skrift á hlutgeymsluna hafi tekist og staðfesting borist.

  Í hnútmörgu klöstrum eru skráritar varanlega skrifaðar með margvélbyggðri yfirbyggingu; svo framarlega sem viðskiptavinurinn hefur fengið gilda `COMMIT`, munu samþykkt gögn aldrei glatast, jafnvel þótt útreikningshnúturinn missi rafmagn næstu millisekúndu (núll gagnamissir); ósamþykkt viðskipti eru afturkölluð sjálfkrafa eftir endurheimt.

  Undirliggjandi lyklagagnavél hýst einnig valfrjálsa ósamstillta hópskriftaleið fyrir skyndiminnisvinnslur sem þola mjög skamman glötunarskeið en stefna á hámarksbúingu; staðlaðar SQL-viðskipti tryggja hins vegar strangt samstillta skrift sjálfgefið.

#### Dreifð viðskiptaframkvæmd

- Leiðsla laus tímasending og fleiri útgáfusvipmyndir:

  AnyDB treystir ekki á sjálfstæða miðstýrða tímaskrifatjónustu, sem forðar einpunktatreglu og viðbótarferðum um tímasmerðir milli hnúta.

  Hver hnútur notar blandaðan rökfræðitíma (HLC) til að búa til almennt vaxandi útgáfutímastimpla; öll gögn eru varðveitt í mörgum útgáfum eftir lykli og tímastimpli, lestrarbeiðnir lesa beint viðeigandi svipmyndarútgáfu, og lestur hindrar ekki skrift og öfugt.

- Staðbundið skriftabúffert og léttir varðveislupunktar:

  Breytingar meðan viðskipti eru fram kváðar eru fyrst geymdar í staðbundnu yfirlagsskikki, svo undirliggjandi geymsla verði ekki menguð áður en samþykkt er.

  Fléttaðir `SAVEPOINT`-punktar og staðbundin afturköllun fella aðeins til baka lykla sem undirviðskiptin sjálf breyttu; kostnaðurinn er í beinu hlutfalli við breytingumfang undirviðskiptanna og hentar vel fyrir flókið atvinnurökfræði og villumeðferð.

- Hraðleið án samstillingar fyrir eina skiptingu:

  Flestar viðskipti sem ná yfir eina gagnagrunn eða eina skiptingu þurfa aldrei að hefja flókið tvístigs samþykki.

  Við samþykkt, ef allar breytingar falla innan sömu skiptingar, sannar vélin röðskriftarmótstæður og framkvæmdarskilyrði innan skiptingarinnar; ein samstillt hópsamþykktarskrif gerir breytingar aðlauplega gildar — engin viðbótarupplýsing um viðskiptastöðu og enginn samstillt kostnaður milli hnúta.

- Skiptingarmilli tvístigs samþykki að þörfum:

  Ef viðskipti breyta fleiri skiptingum samtímis, er sjálfkraft farið yfir í tvístigs samþykki þar sem aðallykillinn virkar sem eitt aðlauplegt samþykktarpunkt:

  Fyrsta stig (undirbúningur): samtímis skrifaðar varanlegar ásetningalásar (sem skráa staðsetningu aðallykils og útrunartíma) og bíðandi upptökur á öllum þáttakandi skiptingum með samstilltri skrift á disk; ef einhver skipting greinir mótstæðu er viðskiptunum strax stöðvað og ásetningalásarnir hreinsaðir.

  Annað stig (aðlauplegt samþykkt með aðallykli): skrifað er samþekktur staða og samþykktartímastimpill í skiptinguna sem aðallykillinn tilheyrir, með samstilltri skrift á disk. Um leið og þetta skref tekst teljast öll dreifðu viðskiptin hafa orðið aðlauplega gild; jafnvel þótt samstillingarnhnútur hrynji á þessum tíma munu síðari beiðnir sem mæta eftirstandandi ásetningalás sjálfkraft kanna stöðu aðallykilsins, halda samþykktinni áfram eða hreinsa útrunna lás.

  Þriðja stig (gildistaka í aðra skiptingar): samtímis umbreytt ásetningalásunum í aðra þáttakandi skiptingar í formlegar gagnsútgáfur og hreinsaðar lassaupptökur.

- Fullt einangrunarstig og varfærnislegar röðarlásar:

  Upphaflegur stuðningur við staðlaða PostgreSQL: `READ COMMITTED` (sjálfgefið; hver setning les nýjustu samþykktu svipmyndina), `REPEATABLE READ` (svipmyndaeinangrun á viðskiptastigi) og dreift `SERIALIZABLE` (sannar lestrarsetningu og spákvæðatímabil við samþykkt til að koma í veg fyrir skriftarskeifnu).

  Einnig styður `SELECT ... FOR UPDATE` og `FOR SHARE` varfærnislegar raðlásar; uppfærslur á heittum röðum við mikla samkeppni raðast beint eftir lás og forðast því ónyttu endurtilraunir á bjartsýnni leið.

#### Ótakmarkaðir gagnagrunnar og taflur

Í hlutgreindri PostgreSQL þarf að búa til möppur, nokkrar efnislegar skrár og afrita kerfisfórskrár á skrárkerfi fyrir hvern nýjan gagnagrunn eða taflu, sem notar nokkur MB disklag og talsverða fastri minni og skrárhjálp; tugþúsundir geta grafið undan hnút.

Í AnyDB er hver samtök, gagnagrunnur og tafla aðeins léttur númeraður forskeyti innan sameiginlegs skipaðs lykla-rúms; öll raðgögn, vísar og kerfismöppur eru geymdar með sameiginlegri lyklagagna kóðun.

Við búnað gagnagrunns eða töflu eru engar efnislegar skrár búið til og engin sjálfstæð ferli eða föst minnisbúðar úthlutað: ný töm samtök eða gagnagrunnur bætir aðeins við u.þ.b. 1 KB lýsigögnum á diski; ný töm tafla bætir aðeins við nokkrum hundruðum bæta af taflulýsigögnum.

Keyrslutíma lýsigögn og gagnablokkir eru hlaðnir að þörfum og sjálfkraft fjarlægðir þegar ónotuð. Jafnvel þótt milljónir gagnagrunna og tafla, sem snjallþjónar hafa búið til en hafa lengi legið hvílandi, séu til staðar í klöstrinu, er minniskostnaðurinn nánast núll þegar engar beiðnir eru frammi; þegar beiðnir berast bregst kerfið tafarlaust, og við umferðarhella stækkar sama undirliggjandi skiptingarkerfi sjálfkraft lárétt.

#### Langvarandi áætlun

Stuðningur við Valkey, MariaDB og Oracle-protókol verður útvíklaður á sömu undirstöðunni í framtíðinni.

Þetta er ekki einfaldlega að troða mörgum gagnagrunnum í eitt ferli, heldur ræðst það af sundurgreiningu á undirlaginu:

- Sundurgreining protókolla frá geymslu og framkvæmd:

  Hlutgeymsla, lyklagagna lager fyrir dreifð viðskipti, vísar, alltextaleit og almennir SQL-fyrirspurnaráætla og framkvæmdari eru allir sundurgreindir frá sérstökum gagnagrunnslínuprotókölum.

  Til að tengja nýtt gagnagrunnsprotókoll þarf aðeins að útfæra viðeigandi netprotókoll og málshætti; sannuð geymslu- og framkvæmdarkjarni má beint endurnýta.

- Sameiginleg margleigjendaeinangrun og lyklaráfs einangrun:

  Netnæmi, samtaka einangrun, réttindakönnun og rauntíma notkunarmæling eru frá upphafi hugtakerfið eftir vélgagna tegund; mismunandi protókoll geyma gögn undir sjálfstæðum lyklaráfs forskeytum og trufla ekki hvort annað.

  Þegar fleiri gagnagrunnsprotókoll eru virkjuð í framtíðinni þarf aðeins að viðhalda einum geymsluklóstri og einum rekstrarkerfi; ekki þarf að setja upp eða búa upp afrit fyrir hvern gagnagrunn fyrir sig.

### Þjónulaust rekstrslag fyrir föll

Opinn kóða vélin [workerd](https://github.com/cloudflare/workerd) frá Cloudflare er samþætt sem þjónulaust reynslulag fyrir föll og styður beina keyrslu á JavaScript- og WebAssembly-kóða, svo snjallþjónar og forritarar geta sett atvinnulögik beint við hlið gagnanna.

- Bein tengi inni sama ferli við gagnagrunn, hlutgeymslu og tölvupóst:

  Föll keyra innan sömu þjónustuskipulags AnyDB; með innbyggðum tengingum er beint aðgengi að gagnagrunni samtakanna (aðeins lestur eða lestur og skrift), hlutgeymsluþunnum og tölvupóstsendi.

  Atvinnukóði þarf ekki lengur að setja saman ytri tengistanir og hald af þriðja aðila lyklum, og sýnir einnig af viðbótar tafir vegna ytri netgáttir.

  Einnig boðin dulkóðunarlyklavöndun, staðlaðar `fetch`-beiðnir og stjórnun á stefnu útgangandi netsamskipta.

- Aðlaupleg útgáfa og viðskiptavaldin atburðavakning:

  Fornspakkir eru útgefnir og skiptir aðlauplega með útgáfuafli; tengdar stillingar fyrir tímasettar uppgjör eru samstilltar sjálfkraft við uppsetningu.

  Innbyggt atburðavakningarkerfi byggt á sendikassa viðskipta í gagnagrunninum: viðskipta- og gagnaskrift skráa atburð til virkjunar í sömu viðskiptum, sem tryggir að gögnin og föllin verði virk með nákvæmri samsvörun; ef sending mistekst eru endurtilraunir gerðar sjálfkrafa með vaxandi tafir.

- Margleigjendaeinangrun og úrræðamörkun:

  Keyrir í einangruðu V8-sandkassa, stýrir fjölda samkeima dæma í kjaranum og setur mörk á minni hvers dæmis (sjálfgefið 64 MB) og tímaáfalli fyrir einstaka keyrslu (sjálfgefið 30 sekúndur), til að koma í veg fyrir að óvænt forrit valdi falli hnúts.

### Hluti tímasettra verkefna

Samþætt stjórnunarslag byggt á dreiftri lykil-gildi grunntækni, eitt aflakerfi ræður bæði skráðum verkefnum gagnagrunns og tímasettum vakningum án-servara falla, án þess að þurfa að setja upp auka stjórnunarstöð.

- Samhæft við `pg_cron` og stjórnun milli kerfa:

  Gagnagrunnurinn styður `pg_cron` 1.6 af naturelli, stýrið skráðum verkefnum og einu skipti verkefnum með staðlaðri SQL og farið í gegnum keyrslusögu.

  Sama aflakerfi getur einnig beint hvatt án-servara fall eða atburðastrauma samkvæmt áætlun, hentugt fyrir reglulega skriðvarp, tímasettar greiningar og tímasetta vakningu vetturfæri.

- Dreifð hindrun endurkeyrslna og sjálfgerð viðgerð galla:

  Stjórnunarstaða er varðveitt í dreifðum lykil-gildi skurðum, í samtengingu við skurð-aldursvarnar og verkefnaleigu (sjálfgefið 30 sekúndur) til að taka verkefni.

  Hvert verkefni sem líkur er sótt aðeins einu sinni á sama augnabliki af löglegum ystuhnút; ef keyrsluhnútur fellur á miðgunum, tekur annar hnútur sjálfkrafa við eftir leigu útrýmingu, hvorki glatað né tvítekt keyrsla.

- Atburðadrifinn vaki og samkeima stjórnun:

  Stjórnunarhringurinn sofur og vaknar nákvæmlega samkvæmt fyrsta útrýmingartíma, svarar strax við nýjum verkefnum eða skurðskiptum, forðast ofhauðninn tóma spurning sem eyðir vinnuborðum; samtíma takmarkar hámarksamkeima á hverjum hnút til að koma í veg fyrir að samfæra hvöfn skreiði niðurstraumi.

### Póstur, vottorð og netnafjarlægging

Tengt við „setja upp fulla vefsíðu með einu setningu" umhverfi, virkjaðu eftir þörf til að fylla í algenga nettækni- og sambandgrunnvörðu fyrir vefsíðubakhöndun, sameigð sömu geymslu og fjölleigu leyfiakerfi:

- Póstsími: Virkja innsendingar og útsendingar eftir þörf, með stuðningi við samtengingu án-servara falla við póstvinnslu.
- Sjálfvirk vottorðagagna: Miðstaðarstaðar skjalast, geymsla og dreifing TLS vottorða fyrir netnafir, einföldar fjöl-netnafn HTTPS rekstur.
- Yfirvöld netnafjarlægging: Innbyggð UDP/TCP yfirvöld DNS-þjónusta, samtengd gagnagrunni og hlutageymslu til einra stöðva vefsíðugrafs.

### Fjölleigu stjórnunarslag

Samið fjölleigu kerfi geymir í gegnum öll samskiptamál og leyfir fjölda stétta að deila sömu hópnum öryggilega.

- Létt einangrun:

  Aðskilja gognasvæði og leyfi eftir stétla og gagnagrunni; hvílandir stétlar nýta næstum engin stöðug þráður eða minni.

- Tímaáfall og kvætur:

  Styður fjögurra stiga tímaáfallsmörk fyrir stétla, gagnagrunn, hlutverk og tengingar, og setur samþætta takmarkun á PostgreSQL- og S3-orðu.

- Rauntímamæling:

  Tölur áreinanlegt reikni-, les/skrifa- og geymslunotkun eftir stétla, auðveldar beina tengingu við uppbót og kostaskiptingu.

### Hvernig slögin tengjast

Lagfelling merkir ekki fleiri lítilja þjónusta sem framsenda á milli sér. AnyDB sameinar allar getur í eitt heild með tveimur kerfum.

- Bein tengsl í sama ferli og gjörsamfelld skipti milli hnúta:

  Við einra hnúts uppsetningar, boðar hvert lag beint í sama ferli, án netvinnuskráarlegar kostnaðar.

  Eftir að skipta í fleiri vélar, skipta sömu gögn beint í QUIC netkall milli hnúta (innri net sjálfgefið án dulkóða + CRC32C staðfesting til að lækka kostnað, alnet virkar tvíhliðar TLS dulkóða og auðkenning), efra lög óbreytt.

- Korting eftir þörf og skráargrunnu hlutverkagerð:

  Þjónustuhliðin styður samanskrán-tíma kortun málmi eftir þörf; við keyrslutíma þarf aðeins að setja viðeigandi `.nt` skrá í stillingaskrá til að ákvarða hlutverk hnúts.

  Sama mynd, hvort sem er til að ráða öll-eina hnút, eða skipta í hreint geymslushnúta, samningsvotta-hnúta, bakgrunnsamanskránarhnút eða stóðlausan samskiptamála geisla.

## Framhliðar hönnunar

### Háþéttu smágagnagrunnar með mjög lítillan hvílkostnað

- Mjög lágur grundhnútur í einum kjarna:

  Neðsta hlutur byggir á eiginþróuðum einra-þráðs keyrslustöð [hio](https://atomgit.com/anydb/hio) fyrir hvern kjarra, stöðugur minni í einum kjarna undir 64 KB, lausnalaus stjórnun innan kjarans.

  Í samanburði á 11 raunvéllum yfir plátta og 103 spjótstökusvið, meðalhraði ×1.4 gegn helstu Rust samverkandi keyrslustöðum.

- Fjöldi hvíla tenginga nýtist næstum engin minni:

  Mælt á Linux, 20.000 hvílir TCP-tengingar nýta aðeins 311,2 KiB af hólminni, samsvarar 15 bútum á hverja tengingu (sjá [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Lengi hvílandar tengingar deyr sjálfkrafa og framselja hvíla raunverulega minni til stýrakkerfis.

- Hvílandi smágagnagrunnar með núll stöðuga ferli:

  Stétlar og gagnagrunnar eru létt einangraðir í samstilltri lykilgeymslu, engin einstök ferli eða föst minnipöll eru úthönduð fyrir hvílandi gagnagrunna, einn hnútur getur borið fjölda sovnandi gagnagrunna.

### Mikil lækkun geymslukostnaðar

- Skemmdaskrun með gegnsýri þjöppun:

  Skemmdaskrun sparar fyrst 50% til 58% eða meira af staðgagnagrunnstæmi samanborið við hefðbundin þrjú afrit, svo leggur `mzstd` og LZ4 lagbundin gegnsýr þjöppun að, raunverulegt staðgagnarpláss fyrir skipulögð og textagögn minnkar niður í einn fjórðung til eitt átta hluta af hefðbundnum óþjöppuðum þremur afritum.

- Fjarlægja ytri hlutageymslu uppbót:

  Gögn landa beint á eigin harðdrif, sparar ytri skýshlutageymslu beiðnasögn og út-netssniðskostnað.

### Brjóta einra gagnagrunns takmörk, slétt lárétt stærking

- Mjög léttur upphaf, engin flutningur gagnagrunns við umferðarþót:

  Ólíkt einra gagnagrunns lausnum takmörkuðum við 10 GB og einnar-punktskriftir, er undirliggjandi hluti AnyDB af naturelli byggður á dreifðum skurðgeymslu.

  Á sama tíma lögðir smágagnagrunnar stækka sjálfkrafa yfir skurða og hnuta við umferðarþót, án niðurslemba skiptingu eða millikerfa flutnings.

- Bakgrunnssamanskrá áskilin frá vettvangslesum:

  Þung diskvinnsla samanskrána og endurhæfingar getur verið flutt á stöðuga lágkostnaðar vél, tryggir stöðugan leitarfyrirspurnartíma undir háum samkeima.

### Eitt grunnfundament umfjallar alla lög, lækkar rekstrarkostnað

- Hætta að sameina mörg ytri þjónustum:

  Einn mynd ber í einu gagnagrunn (með vektor og fullteknum leit), S3 hlutageymslu, og eftir þörf virkjaða netnafjarlægging, sjálfvirk vottorðagagna, póst, tímasett verkefni og án-servara fall keyrslustöð.

  Engin þörf á endurtekinni stillingu lykla yfir tólf ytri skýþjónustum; kringum einn stétla, samþætt leyfi, takmarkanir og einum-klikk aðdráttur.

- Innbyggt vernd og notkunartímalægð:

  Fjögurra stiga tímaáfallsstjórnun, orðutakmarkanir og rauntíma notkunarmæling umfjalla öll samskiptamál, bæði halda stjórnlausum verkefnum og auðveldar beina uppbót samkvæmt raunverulegri notkun.

## Einn hnútur þróunarleiðbeining

Almenn mynd gefin út á [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), veitir Linux AMD64 og ARM64 tvíbylta, byggð á `distroless` án sérvaldaréttinda.

Myndin inniheldur innbygða þjónustuhlut `anydbd`, forrit `anydb` og sjálfgefnan einra hnúts stillingu; við uppræsingu virkjast hlutageymsla, PostgreSQL, S3 geisla og stjórna/vöktunar gögn.

### Ráða með einni skipun

Sæktu myndina og ræðu einn hnút með endanlegri skrárgeymslu, skiptu um lykilorð fyrir þitt:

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

Sjálfgefnir staðbundnir hliðar sem opna eru eftirfarandi:

- `127.0.0.1:5432`: PostgreSQL samskiptamála inngangur, sjálfgefið notendanafn og gagnanafn eru báð `anydb`.
- `127.0.0.1:9000`: S3 hlutageymslu inngangur, SigV4 undirritun staðfesting virkjuð sjálfgefið.
- `127.0.0.1:9187`: Rekstrarstjórnunar inngangur, veitir `/livez` lífstungl, `/healthz` tæfiseðlun og `/metrics` vöktunarvísir.

Ef þú vilt færa gögn beint í vélstiku skrá, mælum við við að senda `--user` samræmt núverandi notanda til að forðast skrifréttindamannskor óvaldra ígrunn (sjálfgefinn UID `65532`):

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

### Athuga heilsu hnúts

Staðfestu að hnúturinn sé tilbúinn og athugaðu úttak mælikvarða:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Þú getur líka keyrt beint innbyggða greiningarskipun myndarinnar til að kanna PostgreSQL-protokolllagann:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Tengdu þig við gagnagrunninn og staðfestu varanleika

Myndin kemur með innbyggða viðskiptavininn `anydb`, sem gerir þér kleift að búa til töflur og framkvæma fyrirspurnir beint, jafnvel þótt `psql` sé ekki uppsett á gesttölvunni:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ef `psql` eða PostgreSQL-drifforrit fyrir hvaða tungumál sem er er uppsett á tölvunni, tengdu þig beint með hefðbundnum hætti:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Endurræstu ílátið og staðfestu að gögnin hafi verið varðveitt í hlutgeymslu neðri lagsins:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Prófaðu stjórnun fleiri samtaka og S3-gátt

Búðu til samtök með innbyggða viðskiptavininum og skoðaðu listann yfir samtök:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kannaðu S3-gáttarhöfnina á sama hnút. Óauðkenndur aðgangur að rótarslóðinni skilar `403 AccessDenied` samkvæmt S3-stöðlum, sem sýnir að auðkenningarkerfið er virkjað:

```sh
curl -i http://127.0.0.1:9000/
```

Eftir að hafa gefið út aðgangarlykla fyrir samtökin geturðu beint öll S3-samhæfð SDK eða skipanalínutæki að `http://127.0.0.1:9000` til að lesa og skrifa hluti innan sama tilfells.

### Notaðu Compose til að skipuleggja staðbundna þróunarumhverfi

Fyrir langvarandi staðbundna þróun er mælt með því að nota `compose.yaml` til að stjórna lykilorðum, gagnatengingum og heilsubragmælingum:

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

Ræstu umhverfið og bíddu þar til heilsubragmælingin gengur í gegn:

```sh
docker compose up -d --wait
docker compose ps
```

Ef þú þarft einfalda uppsetningu með lykilorðalausu vefstýriborði (eins og pgAdmin 4, DbGate o.s.frv.) eða upprunalegu PostgreSQL-samanburðarumhverfi, geturðu beint notað sjálfstæða [ílátuppsetningargrunninn](https://github.com/anydb-run/docker) (staðbundið spegjimynd: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Leiðbeiningar um klústeruppsetningu

Þegar farið er úr einum hnút yfir í klúster þarf hvorki að skipta um mynd né innleiða ytri samstillingarþætti.

Það nægir að útbúa [NestedText](https://nestedtext.org/)-stillingarmöppu fyrir hverja gesttölvu og tengja hana við `/etc/anydb` til að ræsa þriggja hnúta háan fáanleika-klúster eða skipta honum síðan frekar í aðskildan geymslu- og reiknislóðauppbyggingu.

### Skipulag höfða og netsamgöngna

Auk ytri höfða (`5432`, `9000`, `9187`) mun QUIC-samskipti milli hnúta nota þrjú samfelld UDP-höfð frá og með `peer_listen` (sjálfgefið `9200` til `9202`).

Opnaðu þessi UDP-höfð í eldvegg innra netsins áður en klústerið er sett upp.

### Tilvik eitt: Samhverfur þriggja hnúta klúster með háum fáanleika

Gerum ráð fyrir að innarnetsgesttölvurnar þrjár séu `10.0.0.1` (hnútur 1), `10.0.0.2` (hnútur 2) og `10.0.0.3` (hnútur 3). Þær mynda saman þriggja eintaka vitnisburðarsamþykki og `2+1` burtbeitingarkóða hlutagrunn sem þolir bilun eins hnúts án gagnataps eða þjónustuaðgangs.

Búðu til stillingarmöppuna `./conf` á hnút 1 og skrifaðu eftirfarandi fjórar skrár:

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

Notaðu sömu möppu á hnútum 2 og 3, en breyttu aðeins `node_id` og `peer_listen` í `node.nt` í `2` / `10.0.0.2:9200` og `3` / `10.0.0.3:9200` í sömu röð.

Tengdu staðbundnar stilling- og gagnamöppur á hverri tölvu og ræstu ílátin í netham gesttölvunnar:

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

Eftir að allir þrír hnútar hafa verið ræstir, skaltu staðfetta að þeir séu tilbúinnir og skoða meðlimi vitnisburðarsamþykkisins:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Við skrifun á gögn í gegnum höfn `5432` eða `9000` á hvaða hnút sem er verða gögnin sjálfkrafa varðveitt milli hnúta með skiptingu eftir skífum og hlutalaginu; viðskiptalagið getur síðan tengt venjulegan fjögurra laga álagsjafningja að framan til að bjóða upp á sameiginlegt aðgangspunkt.

### Tilvik tvö: Aðskilnaður geymslu og reikniþjónustu eftir hlutverkum

Þegar umferð viðskiptanna eykst frekar má aðskilja ríkisgeymda geymslu frá ríkisleysandi reikniþjónustu og stækka eða minnka hvert lag sjálfstætt.

- Sjálfstæð ríkisleysandi protokolsgátt (til dæmis hnútur 4 `10.0.0.4`):

  Slökktu á staðbundinni geymslu og samþykki í `node.nt`, haltu aðeins eftir leiðslulistanum að bakendanum og settu aðeins `pg.nt` eða `s3.nt` í stillingarmöppuna.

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

- Sjálfstæður hnútur fyrir ósamhliða þjöppun:

  Stilltu `compact.nt` á ódýrari vél og keyrðu `anydbd --roles compact` eða sjálfstætt bakgrunnsferlið `anydb-compactd`.

  Færðu LSM-samruna og ruslþrif frá hnútum sem vinna netfyrirspurnir.

- Tvíhliða TLS-öryggisviðbót milli gagnastofnana:

  Þegar hnútar eiga samskipti yfir almennt netið verður að stilla fulla `peer_ca_cert`, `peer_cert` og `peer_key` í `tls`-hluta `node.nt` til að virkja tvíhliða auðkenningu og dulkóðun með QUIC milli hnúta.

- Beinritun á Linux-búnaðarlausum NVMe:

  Geymsluhnútar í framleiðslu geta tilgreint slóð að búnaðarlausu blokktæki í `nvme_li` í `obj.nt`.

  Við fyrstu upphleðslu tómra búnaðarlausu diska verður að staðfesta auðkenni tækisins með `--roles obj --init-raw-cluster <32-stafa sextíundarauðkenni> --init-raw-device <höfuðtæki:undirtæki:stærð í bytes>`, til að koma í veg fyrir óvart ritun á kerfisdiska.

### Flýtileið yfir stillingareiginleika

Skýringar á algengum sviðum í `node.nt`:

- `node_id`: Einstakt hnútarnúmer innan klústersins.
- `worker_core_cnt`: Fjöldi vinnukjarna. Kerfið bindur sjálfstæðan atburðarhring við hvern vinnukjarna og heldur aukalega eftir grunnkjörnum til að vinna bakgrunnsendurheimt og breytingastreymi.
- `pin_cpu_li`: Valfrjáls listi yfir CPU-kjarna til kjarnabindingar (til dæmis `1,2,3,4`), notaður til að aðskilja kjarna í framleiðsluumhverfi.
- `keyspace_prefix`: Rökfræðilegt forskeyti sem allar hreyflar deila í lyklarúminu.
- `data_dir`: Slóð þar sem staðbundnir hlutir og yfirskriftargögn eru vistaðir á disk.
- `admin_listen`: Aðgangspunktur fyrir heilsubragmælingar, eftirlitsmælikvarða og stjórnunargreinar.
- `peer_listen`: Aðgangspunktur fyrir innra QUIC-samskiptaráfall milli hnúta.
- `consensus`: Klústerauðkenni `cluster_id`, meðlimir samþykkisins `consensus_peer_li`, frumheimi `seed_li`, listi yfir vitni `witness_li` og upphaflegur fjöldi skífa `shard_count`.
- `tls`: Öryggisstillingar fyrir samskipti viðskiptavina og milli hnúta, þar á meðal `mode` (`disabled`, `allow`, `require`), `cert`, `key` og tvíhliða auðkenningu milli hnúta með `peer_ca_cert`, `peer_cert` og `peer_key`.
- Valfrjálsar hlutverkaskrár: Bættu við eða fjarlægðu `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` og `mail.nt` í sömu möppu eftir þörfum.

## Smíði frá frumkóða

Ef þú þarft að fækka eiginleikum í útgáfunni eftir hlutverkum eða taka þátt í þróun kjarnans, geturðu frumkvætt og safnað kóðanum í rót aðalgrunnarins:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Dæmi um sjálfstæða smíði samkvæmt hlutverkum:

```sh
# Smíðaðu aðeins geymslugrunninn (hlutir, lykil-verð, samþykki og þjöppun)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Smíðaðu aðeins PostgreSQL- og S3-gáttirnar
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Staðfesting á einra geymslu vinnusviði, keyrsla prófa eftir hluta og skýringar um samsetningu án nets, sjá [Samseting og prófun í einni geymslu](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Tengdar geymslur og viðbótarlesning

- [Opinbert mynstraskjál á Docker Hub](https://hub.docker.com/r/anydb/anydb): Fyrirfram samsett mynstraskjál fyrir Linux AMD64 og ARM64.
- [Ífatsráðstöfun og þróumhverf með einum takka](https://github.com/anydb-run/docker): Þróunarstjórnun á einni vélinni og tveimur geymslum, samanburðarhverf með frumstæðum PostgreSQL og vefmatri.
- [Samhæfni prufusetur](https://atomgit.com/anydb/compat): Frá enda til enda samhæfnisstaðfesting fyrir raunverulega stýri og opinská forrit.
- [Aflamætingarvinnusvið](https://atomgit.com/anydb/bench): Viðmiðprófunir YCSB, TPC-H og blönduðra álags með hlutageymslu.
