# Lagað gagnagrunnsstig

Ofan á hlutgeymslustiginu er byggður dreifður lagaður gagnagrunnur sem er innbyggilega samhæfður PostgreSQL og sameinar léttvægni eins vélar með getu til láréttar útvíkkunar.

## Samhæfni við PostgreSQL

- Samhæfni við innbyggt prótókoll og vistkerfi:

  Beint samhæft við PostgreSQL-línuprótókol; hægt að tengjast `psql` og núverandi drifum fyrir ýms forritunarmál án þess að endurskrifa viðskiptakóða.

  Styður fullar viðskiptir, fyrirspurnarbestun, breytingar á töflum á flugi og rökfræðilega afritun; auk þess að keyra sem sjálfstæðan aðalgagnagrunn má líka gerast áskrifandi að rökfræðilegu afritunarstreymi frá núverandi PostgreSQL til afritunar, aðeins-lestrardeilingar eða sléttar flutningsaðgerðar.

- Innbyggðar viðbætur sem eru tilbúnar til notkunar:

  Við endurskrifuðum eftirfarandi algengar PostgreSQL-viðbætur í Rust og innbyggðum þeim beint í vélina, svo engar ytri dynamískar bókasöfnur þurfa að vera settar upp; keyrið einfaldlega `CREATE EXTENSION` til að virkja þær:

  - [pgvector](https://github.com/pgvector/pgvector): Geymsla vigra og leit að líkindum, notuð til minnis gervigreindarumboðsmanna og merkingarleitar.
  - [pg_cron](https://github.com/citusdata/pg_cron): Innbyggðir tímasettar verkefnastýringar í gagnagrunninum sem keyra SQL reglulega með staðlaðri Cron-sögnun.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Óbein textasamsögn og leit að líkindum byggð á þriggja stafa mynstrum.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Algengar dulkóðunar- og afkóðunarfall, svo sem hlykkjun, dulkóðun og lykilorðasamantektir.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Mynda alþjóðlega einstök auðkenni (UUID) í mörgum staðlaðum sniðum.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Strengjasnið sem hunsa há- og lágstafi, oft notað fyrir tölvupóstföng og notendanafn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjarlægir áherslumerki frá stöfum á mörgum tungumálum til að auðvelda samræmda leit.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Reiknar ritfjarlægð og hljóðlíkindi strengja.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Geymir léttvægt safn lykil-gildi-parra innan eins dálks.

  Auk þess styður vélin innbyggilega heiltextaleit á kínversku og fleiri tungumálum og býður einnig upp á samhæfnislög fyrir C-útvíkkanir, svo hægt er að hlaða ytri PostgreSQL-viðbótum að þörfum.

## Lykil-gildi-vél byggð á hlutgeymslu

- Dreifð vél fyrir hlutgeymslu (sjá [SlateDB](https://github.com/slatedb/slatedb)):

  Heimildir hefðbundinna gagnagrunna skrifa töflur og vísanir beint í safn af staðbundnum skrám og takmarkast því af getu eins vélar og fjölda skráarhandfesta.

  AnyDB byggist á hugmyndinni í [SlateDB](https://github.com/slatedb/slatedb) og reisir dreifða LSM-vél beint ofan á hlutgeymslustiginu: skráningar fara fyrst í fyrirframritunarlóg, en eftir að gögnin eru skrifuð á disk myndast óbreytanlegar raðaðar gagnaskrár og útgáfuskrár sem allar eru varðveittar á hlutgeymslustiginu.

  Í samanburði við hefðbundna dreifaða gagnagrunna með þremur eintökum (þar sem gögn eru geymd í þremur eintökum sem eru síðan sameinuð hver fyrir sig) arfar vélin sem keyrir beint á hlutgeymslu kosti af eyðslukóða og gegnumgegndri þjöppun; diskpláss sem þarf er minna en helmingur og auk þess hverfur óþarfi skrif- og reikniaukning sem fylgir endurtekinni sameiningu fleiri eintaka.

  Sameining gagnaskráa og ruslþrif í bakgrunni þurfa aðeins að fara fram einu sinni og má jafnvel fela sjálfstæðu ferlinu `anydb-compactd` að vinna þau ósamstundis á ódýrum vélum, án þess að taka af örgjörva- eða diskbandbreidd netspurninga.

- Samruni hlutgeymslu og gagnagrunnsvélar fjarlægir kostnað við fjarviðskipti:

  Í algengum lausnum sem sameina gagnagrunn og skýjaþjónustu fyrir hlutgeymslu þarf í hvert skipti sem lóg er skrifuð á disk eða köld gögn eru sótt aftur að nota HTTPS-samtal við ytri S3-þjónustu; ferlið felur í sér leitingu á netföngum, dulkóðunarhandshöf, undirskriftarvottun og umferð um gátt. Ein fyrirspurn tekur yfirleitt 10 til 50 millisekúndur, en langar útgreinar geta náð 50 til 150 millisekúndum eða meira. Tíð skrif leiða einnig til verulegs reiknings fyrir API-fyrirspurnir.

  AnyDB sameinar hlutgeymslu og gagnagrunnsvél í eitt kerfi og forðast þannig ytri S3-gáttarleiðina að fullu:

  Á einni vél eða hnút með blönduðum örgjörva- og geymsluauðlindum kallar gagnagrunnsvélin beint á hlutgeymslustigið innan sama ferlis; þar með hverfur allur netraðunarkostnaður og NVMe-lestur og -skrift staðbundins disks eru notaðir beint. Ein ferð fram og aftur er í forminu 0,1 til 0,5 millisekúndur.

  Í fjölnótakerfum nota nótarnir, jafnvel þegar lesið eða skrifað er milli véla, léttar stöðugar QUIC-tvíhliða tengingar til beinna samskipta (á innernetinu er bein sending án dulkóðunar sjálfgefin ásamt CRC32C-staðfestingu, en tvíhliða TLS-dulkóðun og -vottun er virkjuð að þörfum yfir almennt net). Ferð fram og aftur á staðneti er yfirleitt um 0,5 til 2 millisekúndur.

  Samkvæmt heildarmati getur AnyDB, miðað við uppbyggingu með ytri skýjaþjónustu fyrir hlutgeymslu, lækkað tafir á tveimur meginleiðum — samstilltri skráningu viðskiptalóga og sótt köldra fyrirspurna — um 10 til 50 sinnum (frá tugum millisekúndna niður í undirmeðstíma eða 1 til 2 millisekúndur), jafnframt því sem öll gjöld fyrir einstakar fyrirspurnir til ytri hlutgeymslu hverfa.

  Í raunverulegum YCSB-mælingum á 8 kjörnum var miðtími end-to-end SQL-punktleitar um 0,13 millisekúndur, en miðtími við blandaða lestrar- og skriftarbyrðu var um 0,86 millisekúndur; heildarsvörunin nálgast því stig staðbundins gagnagrunns.

## Tvístiga blönduð skyndiminni og kaldur lestur að þörfum

- Tvístiga blönduð skyndiminni úr minni og staðbundnum diski (sjá [foyer](https://github.com/foyer-rs/foyer)):

  Til að sameina lága kostnað og óendanlega getu hlutgeymslu við lága töf staðbundins gagnagrunns, byggði vélin, með hliðsjón af [foyer](https://github.com/foyer-rs/foyer), á ólæsta tvístiga blönduðu skyndiminni fyrir hvern kjarna.

  Fyrsta stigið er `S3-FIFO`-skyndiminni í minni og annað stigið er staðbundið NVMe-svæðisdiskur. Tíðnisía tryggir að aðeins vinsæl gagnablokkar sem eru endurtekinar komist á diskinn, svo stórar lestrar yfir töflur sem eiga sér einu sinni stað tæmi ekki heita skyndiminnið.

  Samhliða fyrirspurnir um að sækja sömu gagnablokk eru sjálfkrafa sameinaðar og fjarlægðar tvítekjur, sem kemur í veg fyrir að missi vinsælla gagna valdi skyndiminnishruni.

- Smágróftur kaldur lestur að þörfum:

  Þegar köld fyrirsprun finnst ekki gögn í skyndiminni þarf ekki að hlaða allri gagnaskránni niður.

  Punktleit sækir nákvæmlega þau gagnablokkar sem þarf, að sjálfgefinni stærð 16 KB (stillanlegt frá 4 KB til 64 KB). Þegar hálið kaldrar skrár er lesin í fyrsta sinn eru vísanir og sía sameinaðar og sóttar í einum 64 KB-blokk.

  Bilalestur sameinar aðliggjandi blokkir sjálfkrafa í samfellda lestur að hámarki 1 MB, sem jafnvægir töf við kuldastart og röðunarbendli.

## Ástandslaust reiknivinnsla og trygging varanleika

- Reiknunarhlutfallið er óástandshaldið, stækkar og minnkir hvenær sem er, felliburðir krefjast engins erfalls:

  SQL-gáttin, sem ber ábyrgð á tengingum og fyrirspurnaviðviti, er algerlega óástandshöldin, geymir engin varanleg gögn í staðbundnu og getur bætt við eða fjarlægð hnúta eftir vöktun.

  Lykilgildisreiknahnútarnir, sem berja les- og skrifaviðgerðir flutningsstaka, reiða sér ekki heldur á staðbundnu rúmstæði til að geyma aldar gögn: skrifumindabúnaður í minni og tveggja stiga búnaður eru báðir hrein skynjunarlag sem má eyða hvenær sem er; hnútar veita flutningsstaka þjónustu eingönum með leigubundnum einfeldisréttum.

  Hvort sem reiknahnútur losnar óvænt, er killað eða sett af, þurfa engin mannleg björgun né staðbundin rúmstæðisafrit.

  Þegar leiga hnútans rennur út (sjálfgefinn tími: 15 sekúndur, stillanlegt eftir þörfum) eða hnúturinn er virkilega stilltur niður til yfirtakan, taka aðrir hnútar í hópnum sjálfkrafa við flutningsstökun: fyrst er epoch-tala áttkvödd í hlutgagnageymslu og hindun sett upp, þannig að möguleg seinkuð skrif frá gömlum hnút verða neitað beint til að koma í veg fyrir skilið; svo er nýjasti listinn lesinn úr hlutgagnageymslu og dagbækur sem ekki voru fengdar á drif endurfrumreiknaðar, og þjónustan endurheimt fljótt.

- Varanlegar ábyrgðir (núll tap á samþykktum viðgerðum):

  Allar samþykktir viðgerða í samskiptagögnagrunni — hvort sem er um einn flutningsstak eða stök í gegnum marga — eru skyltuðar á samstilltri hópsamþykktarsbrauð: framskrifaðir dagbækir fleiri samhliðahlutastækla viðgerða eru hnoskuðir saman í hóp, og þarf að bíða eftir því að varanleg skrift í hlutgagnageymslu sé staðfest fyrir þessu að skilviti fá samþykkt.

  Í hnútafloki fara dagbækir í gegrunn fjölagnir á fleiri vélar; ef skilviti fær `COMMIT`-samþykkt, tapast engin samþykkt gögn jafnvel þótt reiknahnútur losni millisekúndu síðar (núll tap á gögnum), en ósamþykktar viðgerðir fara sjálfkrafa í gegnum afturúthvarf eftir endurheimt.

  Grunnlykilgildamótvirkið hefur einnig valfrjálst ósamstillt hópskriftamód, fyrir myndsafnskynjun sem getur teyrist á mjög stuttu tímaframmi og leitað hágmarks þróttunar; venjulegar SQL-viðgerðir tryggja sjálfgefinlega stranga samstillta skrift.

## Framkvæmd dreifðra viðgerða

- Engin miðju tímagreiðsla og fjölútgáfuspreiðingar:

  AnyDB reiðir sér ekki á sjálfstæða miðju tímagreiðsluvél, sem forðar miðju einapunktshleðslu og auka farferðir milli hnúta til að fá tímapost.

  Hver hnútur notar blandaðan rökfræðilegan tíma (HLC) til að mynda heildar aukandi útgáfutímapost; öll gögn eru geymd í mörgum útgáfum með lykli og tímapost, lesfyrirspurnir lesa beint samsvarandi spreiðingu, og les- og skrifaviðgerðir hindar ekki hvor annað.

- Staðbundinn skrifumindabúnaður og léttir vistapunktar:

  Breytingar í gegnum viðgerðin eru fyrst skynjuðar í staðbundnu ofurlag og óhreinar ekki grunngeymsluna áður en samþykkt.

  Fellni `SAVEPOINT` og staðbundið afturúthvarf taka aðeins aftur lykla sem undirviðgerðin sjálf breytti; kostnaður er í beinu hlutfalli við breytingar undirviðgerðarinnar, hentar flóknum atvinnulögum og villuhandhöfðun.

- Hraðbraut fyrir einn flutningsstak án samstíllingar:

  Hæflegr hlutfalls marga eina gagna eða eina flutningsstaka viðgerðir krefjast ekki flókrar tveggja stiga samþykktar.

  Við samþykkt, ef allar breytingar falla í sama flutningsstak, sannprófar mótvirkið skrifbati og undirstöður sjálfkrafa í staknum, og ein samstillt hópsamþykkt í dagbókinni gerir hana atóma — án viðbótarviðgerðarstöðugreiningar né kostnaðar af samskiptum milli hnúta.

- Tveggja stiga samþykkt eftir þörfum í gegnum flutningsstök:

  Þegar viðgerð breytir mörgum flutningsstökum samtímis, hunkist hún sjálfkrafa upp í tveggja stiga samþykkt með aðallykil sem einn atóman samþykktarstað:

  Fyrsta stig (undirbúningur): Samtímis í alla þátttakendur flutningsstaka skrif varanlegur áskilnaður (skráir staðsetningu aðallykils og gildistíma) og ólúgaðar færslur með samstilltíma drifun; ef einn flutningsstak finnur bati, stöðvar hann strax og hreinsar áskilnað.

  Seiðsta stig (atómasamþykkt aðallykils): Skrifja samþykktu stöðu og samþykktu tímapost í flutningsstakinn sem inniheldur aðallykil, með samstilltíma drifun. Þegar þetta stig er staðist, er allin dreifð viðgerð kynnt atómi; jafnvel ef samstillingarhnútur fallur, finna seinni fyrirspurnir sem lesa eftirsteðjandi áskilnaði sjálfkrafa stöðu aðallykils, hingað samþykkt eða hreinsa uppi fallið.

  Þriðja stig (hliðarflutningsstök gildu): Samtímis snúa áskilnaði í aðra þátttakendur flutningsstök í formlegar gögn útgöfur og hreinsa lagskránir.

- Fullar einangrunarmerkur og óvörðunar línulok:

  Upprunalegur stuðningur við PostgreSQL staðla: `READ COMMITTED` (sjálfgefinn, hver setning les nýjasta samþykkt spreiðingu), `REPEATABLE READ` (viðgerðarspreiðing einangrun) og dreifð `SERIALIZABLE` (við samþykkt sannprófar les mengi og spádómi epoch, kemur í veg fyrir skrifa skekkju).

  Samstímis stuðningur við `SELECT ... FOR UPDATE` og `FOR SHARE` óvörðunar línulok; uppfærslur á mikið keppni hitapunktalínur beint í röð lok, forðir optimistic endurprófun lestar.

## Óendanleg gagna og óendanlegir töflur

Venjulegur PostgreSQL: hver gagna eða töfla gerð krefst nýrar mapps, fleiri líkamlegra skrám og afriti kerfiskatla í vistkerfinu, tekur nokkrum M af rúmstæði og ámerkilegum fastum minni og skráarhöndunum; þegar byggt upp áttuntþúsund, fellir hnútur.

Í AnyDB er hver stofnan, gagna og töfla léttur reikniforsvarð í samræmðri röðinni lykilsvæði; öll línugögn, vísar og kerfiskatlar eru geymdir með samræmðri lykilgildakóðun.

Gagna- og töflugerð skapa engar líkamlegar skrár, úthluta enga sérstaka ferla né fastan minnispool: nýjar tóm stofnan eða tóm gagna, eykur rúmstæði aðeins um 1 K af upplýsingum; ný töfla eykur aðeins um nokkur hundruð bytes af töfluplanupplýsingum.

Key data og gögnablotir eru laðaðir á þörfum, frjálst sjálfkrafa fallið. Jafnvel þegar fleiri milljónir af aðilum í flokkinum hafa búið til og hvíla lengi, er minniskostnaður nær núlli án fyrirspurna; með fyrirspurn er varðun hress, og þegar viðskiptin eksplóða, stækkar sama undirliggjandi flutningsstaka vélar sjálfkrafa lárétta.

## Langfjær skipan

Fram undir á sama undirstöðu mun Valkey, MariaDB og Oracle samskipti stuðningur verða framlengdur.

Þetta er ekki einfalt að ýta mörgum gögnunum í sama feril, heldur kemur úr undirliggjandi lausafestingu:

- Samskipti og geymslu framkvæmd lausfesting:

  Hlutgagnageymsla, dreifð viðgerð lykilgildi, vísar, heildartextaleit og almennur SQL fyrirspurnaræða og framkvæmdari, allir lausfestir frá sérstökum gagna samskipti línunni.

  Til að tengja ný gagna samskipti, þurfa aðeins að framkvæma samsvarandi netsamskipti og málfræðidegilsaðlaga, beint endurnýta sannprófaðar geymslu- og framkvæmdarkjarnar.

- Samræmð margur leiguholdi og lykilsvæði aðskili:

  Nethlustun, stofnanaðskili, réttamiðlun og rauntímanotkunarmæling eru frá upphafi hönnunarar mótuðar eftir hreyflikerfistöðum; ólík samskipti geyma gögn í sjálfstæðum lykilsvæðiforsvarðum og trufla ekki hvor annað.

  Þegar mörg gagna samskipti eru virkjuð framtíðar, þarf aðeins að styðja sama gagna flokkin og rekstar kerfið, ekki þarf að setja upp og varðaeftir fyrir hver gagna sérskipti.

## Næsta skref

- [Ferlar framkvæmd og útwæðingarþjónusta](./runtime.md): Lærja um sama feril sérvarslaushluta ferlar, tímaupphæfðir og vefsíðubakhverfur undirstöður.
- [PostgreSQL opnun og réttindi](../pg/provision.md): Stofna stofnan, gagna, rolla og virkja innbyggðar útwæðingar.
- [Tengingar og dagleg notkun](../pg/usage.md): Nota `psql`, tungumáladriva, gagnagreiningu, tímaupphæfðir og reikningaleit.
- [Línuflokkur](../deploy/cluster.md): Setja upp þrjá-hnuta hægd eða geymslu-reikning aðskildan flokk.
