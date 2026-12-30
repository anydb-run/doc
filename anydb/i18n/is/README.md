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

  Þegar óendanlegir gagnagrunnsgrímur eru stofnaðar hvenær sem er og liggja lengi í dvíld, skortir vélbúnaðurinn alveg og ekkert er hægt að gera.

- Hátt rekstrar- og viðhaldsálag:

  Eftir því sem þróunarkostnaður heldur áfram að lækka verður „að búa til vefsíðu með einni setningu“ algengt.

  Uppsetning umgjörðar og lykilaðstaða fyrir snjallverur eru að verða ný rekstrar- og viðhaldskostnaður.

  Gagnagrunnar, hlutgeymslur, lén, vottorð, tölvupóstur og tímasettar verkefnisbeiðnir, og svo framvegis.

  Mörg þjónustukerfi starfa hver fyrir sig og viðhaldskostnaðurinn er hár.

- Takmarkaður stækkunarmöguleiki:

  Lausnir á borð við [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) byggjast á SQLite og hlutgeymslu. Þótt þær séu léttar í upphafi er hámarksstærð eins gagnagrunns aðeins 10 GB og skrift er takmörkuð af einpunkts röðun.

  Um leið og umferð eða gagnamagn einhverra lauslega búinna forrita eykst verulega rekst það fljótt á arkitektúrmarki geymslu og umferðar.

Nýr tími krefst nýrrar arkitektúrar.

AnyDB varð til einmitt til þess að leysa þetta. Það er byggt frá grunni í Rust og er heildarlausn sem stuðlar við óendanlega gagnagrunna og er sérstaklega hönnuð fyrir tímabil gervigreindar.

AnyDB = hlutgeymsla + gagnagrunnur + reiktimil fyrir þjónulaus föll + tímasettar verkefnisbeiðnir + tölvupóstþjónn + sjálfvirk vottorðsöflun + lénaleit + …

## Framhliðar hönnunar

### Stuðningur við óendanlega gagnagrunna og óendanlegar töflur

Hverju sinni sem hefðbundinn gagnagrunnur býr til nýjan gagnagrunn eða töflu þarf hann að búa til nýja möppu og fjölda efnislegra skráa í skráakerfinu, afrita kerfismöppur og taka upp nokkra MB af diskplási auk umtalsverðs minnis og skráarhandfesta. Þegar búið er að stofna tugþúsundir slíkra staða getur það falið hnútinn.

Í AnyDB eru hver samtök, gagnagrunnur og tala aðeins léttvægt númerað forskeyti í sameiginlegu lyklarúmi. Ekkert efnislegt skrár er búið til og hvorki sérstakt ferli né fastur minnisbásur er úthlutað.

Við stofnun tóms samtaks eða tóms gagnagrunns aukast gögn á disk aðeins um 1 KB; við stofnun tómrar töflu aukast gögnin aðeins um nokkur hundruð bait.

Gögn og lýsigögn eru hlaðin að þörfum og fjarlægð sjálfkrafa þegar minnið er ónotað: jafnvel þótt milljónir gagnagrunna og talna sem gervigreindarverur hafa stofnað og liggja lengi í dvíld séu í klöstrinu, er minnisnotkunin nánast engin þegar engar fyrirspurnir berast en svörunin samstundis þegar þær koma.

### Eitt grunnfundament umfjallar alla lög, lækkar rekstrarkostnað

Einn og sá sami spegilmyndin berr alla þá getu sem þarf fyrir bakendan á heilli vefsíðu og virkjað aðeins það sem þarf:

- Útbreiddur samskiptagagnagrunnur (samkvæmur PostgreSQL, með innbyggðum vektor- og fulltextaleit)
- Valkey lestrar- og skriftaraðgangur að lyklum og gildum, Lua-skript og aðeins-lestrasafrit (virkjað að þörfum)
- Gagnageymsla samkvæm S3
- Þjónulaus reiktilur
- Útbreiddar tímasettar uppgáfur
- Netpóstsþjónn
- Sjálfvirk umsókn um vottorð
- Yfirvaldsupplausn nafna

Engin þörf á endurtekinni stillingu lykla yfir tólf ytri skýþjónustum; kringum einn stétla, samþætt leyfi, takmarkanir og einum-klikk aðdráttur.

Þegar þjónulausa reiktilunum, gagnagrunnsvélinni og gagnageymslunni er sameinað í eitt ferli fjarlægist samskiptakostnaður milli þjóna án nokkurra milliliða og næst veruleg árangurbót:

- Frá falli net- og gáttarkostnaðar milli fleiri stiga:

  Í hefðbundinni skýjaarkitektúr þegar reiktila leitar í gagnagrunn fer hún um netið, TLS-höndun og tengingarbás (vanalega 1 til 5 millisekúndur innan sama gagnamiðstöðvar, en oft 10 til 30 millisekúndur milli svæða eða um HTTP-gátt); þegar reiktila eða gagnagrunnur les eða skrifar í gagnageymslu í skýjunum fer það jafnframt um HTTPS, undirskriftarvottun og endurbeiningu gáttar (10 til 50 millisekúndur fyrir hverja aðgerð, en langar útskot geta náð 50 til 150 millisekúndum).

  Ef ein viðskiptafyrirspurn inniheldur aðeins nokkrar leitingar í gagnagrunni og eina eða tvær skráarlestur- eða -skriftaraðgerðir geta netferðirnar milli þjóna einar og sér tekið tugir til hundraða millisekúndna.

- Beint samband innan sama ferlis eykur heildhraða verulega:

  AnyDB sameinar innbyggða `workerd`-reiktiluna, gagnagrunnsvélina og gagnageymsluna í sama ferli og þau deila sama `hio`-viðburðarhringi. Þegar reiktila nær til gagnagrunns, gagnageymslunnar eða viðburðavakara á sama hnút fer samskiptið beint innan ferlisins, án HTTP, aukinnar dulkóðunarhöndunar eða endurbeiningar ytri gáttar.

  Leiting í gagnagrunni eða lestur- og skriftaraðgerðir á gagnageymslu innan sama hnúts lækka niður í 0,1 til 0,5 millisekúndur (jafnvel þegar klöstrinu er farið milli hnúta með beinu QUIC-sambandi yfir innernetið tekur það aðeins 0,5 til 2 millisekúndur).

  Í samanburði við hefðbundna samsetningu af mörgum þjónum getur tafa við hverja gagnageymslu- og gagnagrunnsfyrirspurn minnkað um 10 til 50 sinnum. Fyrir dæmigerð viðmót og verkefni gervigreindarvera sem innihalda samfellda leitingu í gagnagrunni, lestur og skrift skráa og vöktun afturkallinga getur heildarsvörunin orðið 5 til 20 sinnum hraðari og löng tafa við mikla samþrjónun minnkar einnig verulega.

### Mikil lækkun geymslukostnaðar

- Gagnageymsla: eyðslukóða ásamt gagnsærri lagaskiptingu á þjöppun

  Í stað þess að nota þreföld afrit sem krefjast þrefalds diskplássar krefst eyðslukóða aðeins 1,5-falds plássar (í litlum klöstrum `2+1`, `4+2`) eða jafnvel 1,25-falds plássar (í stórum klöstrum `8+2`, `16+4`). Aðeins með afritunargagrun er því sparað 50% til 58% eða meira af plássinu.

  Þegar þessu er svo bætt við gagnsæra lagaskiptingu á þjöppun með `mzstd` og LZ4, sem eru bæði lúðuð í Rust, má yfirleitt spara enn 50% til 75% fyrir dagbækur, JSON-gögn og textagögn (þegar þjappað hljóð- og myndgögn eru sleppt sjálfkrafa svo reikniafli sé ekki sóað).

- Samskiptagagnagrunnur: veruleg kostnaðarlækkun miðað við hefðbundinn PostgreSQL með þreföldum afritum

  Hefðbundinn PostgreSQL með mikilli aðgengileikakerfi er yfirleitt settur upp með einum aðalhnút og tveimur fylgihnútum (þreföld afrit). Gögn talna, vísitölur og dagbækur þurfa allar að vera geymdar í þremur eintökum.

  PostgreSQL þjappar aðeins einstökum gildum stærri en 2 KB sjálfgefið (TOAST, með `pglz` eða `lz4`). Í venjulegum viðskiptatöflum eru margir smáar raðir, stuttir textar og vísitölusíður sem þjappast yfirleitt ekki.

  AnyDB þjappar töflum og vísitölum í heildum gagnablokkum með lagaskiptingu (hitastigið notar LZ4, hlébatarnotkun og köld geymsla nota `mzstd` með betri þjöppun og styðja sameiginleg orðasöfn). Síðan eru gögnin vistað með eyðslukóða (1,5-falt eða 1,25-falt pláss) og aðeins ein sameining þarf að fara fram í bakgrunni.

  Með samanlögðum kostum þjöppunar og eyðslukóða er heildardisknotkunin yfirleitt aðeins einn þriðjungur til einn fimmtungur af því sem hefðbundin þreföld afrit krefjast, jafnvel þegar viðskiptin byggist aðallega á langum texta (þegar PostgreSQL hefur þegar virkjað TOAST-þjöppun). Ef gögnin eru aðallega smáar raðir og margar vísitölur getur disknotkunin lækkað niður í einn fimmtung til einn tíundung.

### Brjóta einra gagnagrunns takmörk, slétt lárétt stærking

- Mjög léttur upphaf, engin flutningur gagnagrunns við umferðarþót:

  AnyDB byggist frá grunni á útbreiddri skiptingu gagnageymslu.

  Á sama tíma lögðir smágagnagrunnar stækka sjálfkrafa yfir skurða og hnuta við umferðarþót, án niðurslemba skiptingu eða millikerfa flutnings.

- Ástandslaus reiknilag:

  Öll varanleg gögn eru geymd í gagnageymslulaginu, en reiknihnútur halda aðeins á skilvirkum goðsögnum sem hægt er að farga hvenær sem er.

  Hægt er að bæta við reiknihnútum eða fjarlægja þá hvenær sem er eftir umferð. Jafnvel þótt hnútur bresti þarf ekki að bjarga staðbundnum diski; þegar leigutíminn rennur út (sjálfgefið 15 sekúndur, en hægt er að stilla eftir þörfum) taka aðrir hnútar sjálfkrafa við og engin innsend viðskipti glatast.

- Stuðningur við heita útvíkkun:

  Gagnageymsluhnútar og gagnageymslubásar styðja alla tíð viðbætur án þess að þjóninn þurfi að fara niður, án þess að þurfa að stöðva rekstur til að flytja gagnagrunna eða endurgerða gömul gögn.

  Til dæmis má á upphafsstigi búa til `2+1`-gagnageymslubás með 3 vélum. Þegar gögnin vaxa og nýjar vélar eru bættar við má einfaldlega tengja nýjan bás með plásssparandi `8+2`-hlutfalli og hækka vægi hans til að ný gögn flæði sjálfkrafa yfir í hann.

  Þegar gamlar vélar þurfa að fara úr notkun er vægi gamla básarins lækkað niður í 0. Bakgrunnurinn hægtir síðan sjálfkrafa á flutningi gamalla gagna yfir í nýja básinn og lætir netlesur og -skriftir halda áfram. Þegar gögnin hafa verið flutt er gamli básinn hægt að taka úr notkun á öruggan hátt.

- Bakgrunnssamanskrá áskilin frá vettvangslesum:

  Samþjöppun og ruslþrif á diskþungum gögnum má færa yfir á ódýrar, sérstakar vélar og keyra ósamstundis. Þannig er reikniafli og diskbandbreidd netfyrirspurna ekki misnotað og tafastöðugleikinn við mikla samþrjónun helst góður.

### Eigin undirstöðureiktila og svefn á tengingum

- Eigin ósamstundis reiktila og netbókara:

  Undirstöðurnar byggjast á eigin [hio](https://atomgit.com/anydb/hio), sem nær yfir ósamstundis skipulagningu, skráainn- og -úttak og netstakka fyrir TCP, UDP, TLS, HTTP og QUIC. Á Linux er `io_uring` virkjað sjálfgefið og `epoll` er samhæft sjálfkrafa.

  Notuð er einsþræða arkitektúr fyrir hverja kjarnaeiningu, þar sem vinnuþræðir eru bundnir einum CPU-kjarna hver. Hver kjarni hefur sinn eigin viðburðarhring og minnisbás, sem eyðir keppni um lásir milli kjarna og skiptum á samhengi á helstu leiðum.

  Í samanburði á 11 raunvéllum yfir plátta og 103 spjótstökusvið, meðalhraði ×1.4 gegn helstu Rust samverkandi keyrslustöðum.

- Fjöldi hvíla tenginga nýtist næstum engin minni:

  Á Linux taka 20.000 óvirkar TCP-tengingar aðeins 311,2 KiB af hlaðminni, sem jafngildir 15 baitum fyrir hverja tengingu.

  Sama hvenær tenging verður óvirk losnar kerfið af lestur- og skriftarminni hennar og útfærslusamhengi og heldur aðeins litlu merki sem fylgist með tengihliðinni, án þess að eyða minni til einskis.

  Ef tenging er óvirk lengi er sessastaðan hennar síðan tekin saman og geymd á samræmdan hátt. Fysíska minnið sem losnar er reglulega tekið saman og skilað til stýrikerfisins.

  Sama hvenær viðskiptavinur sendir nýja fyrirspurn vaknar kerfið samstundis og endurreisar ástandið án þess að viðskiptin fái að finna fyrir því.

## Fljótleg prófun

Notaðu eina Docker-línu til að ræsa einfaldan hnút með varanlegu rúmi (skiptu út lykilorðinu fyrir þitt eigið):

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

Fyrir frekari upplýsingar um staðbundna þróun, heilsufarsskoðanir og Compose-stýringu, sjá [þróunarumhverfi](./deploy/dev.md); fyrir uppsetningu á beinum vélum í framleiðslu og aðgengilegt klöstr, sjá [netklöstr](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` er aðeins notað til að stilla sjálfgefið lykilorð fyrir PostgreSQL; ef þú þarft jafnframt að upphafsstilla S3-gagnageymslu aðgangarlykla skaltu skoða [Upphafstilling og stjórnun aðgangsupplýsinga](./deploy/init.md).

## Skjölaleiðsögn

- [Yfirlit yfir arkitektúr](./arch/overview.md): staðsetning laga í fullri tæknilagamynd, stjórnun margra leigjenda og samþætting lags hverfs innan sama ferlis.
- [Gagnageymslulagið](./arch/storage.md): samhæfni við S3-protókoll, eyðslukóðar, lagskipað þjöppun, hitastækkun, samningsrútun og beinritun á lausa disk.
- [Gagnagrunnslagið](./arch/db.md): samhæfni við PostgreSQL, lykil-gildi-vél fyrir hlutbundna geymslu, tvístigs skyndiminni, ástandslaus útreikningur og dreifð viðskipti.
- [Keyrsluumhverfi falla og viðbótarþjónusta](./arch/runtime.md): innbyggð `workerd`-keyrsluþjónusta, dreifðir tímasettir verkefni, tölvupóstur, vottorð og nafnlausn.
- [Þróunarumhverfi](./deploy/dev.md): hraður upphafur á einum hnút með Docker, staðfesting varanlegrar geymslu, stjórnun margra stofnana og Compose-samstilling.
- [Línuhópur](./deploy/cluster.md): Linux-frumkóðauppsetningarpakki og systemd-útfærsla, þriggja hnúta háaðgengni og hópur með aðskildri reikni- og geymsluþjónustu.
- [Upphafstilling og stjórnun aðgangsupplýsinga](./deploy/init.md): lykilorð fyrir eina vél, upphafstilling allra vélbúnaða (PostgreSQL og S3-lyklar) og endurheimt rótaraðgangsaðila.
- [Hlutaskipting stýrihluta og auðkenni](./deploy/control.md): hlutaskipting gagnagrunns og HTTP-viðmóts, innbyggð hlutverkaleyfi og samræmt auðkenningarlíkan.
- [Opnun og aðgangsheimildir PostgreSQL](./pg/provision.md): stjórnun margra stofnana og gagnagrunna, veiting hlutverksheimilda og innbyggðar viðbætur.
- [Virkjun og leyfisveiting Valkey](./valkey/provision.md), þar á meðal [tenging og lestrar-/skriftaraðgangur](./valkey/usage.md), [keyrsla Lua-skrita](./valkey/lua.md), [aðeins-lestrasafrit](./valkey/replica.md) og [spurning um notkunarmagn](./valkey/metering.md).
- [Opnun og útfærsla gagnageymslu](./storage/provision.md): geymslupóll, aðgangarlyklar, skráning viðskiptavina og stækkun án niðrunnar.
- [Opnun og útfærsla keyrsluþjónustu falla](./fn/provision.md): útgáfa falla, kveikjuauðlun og tengd innan ferlis.
- [Tilvísun í stillingarskrár](./deploy/config.md): fullfárin lýsing á `node.nt`, `.nt`-skráum fyrir valfrjáls hlutverk og umhverfisbreytum.
- [Nafnlausn](./dns/provision.md): valdhefð svæði og skrár, dýnamískar tölvupóstskrár.
- [Sjálfvirkni vottorða](./cert/provision.md): sjálfvirk útgáfa og endurnýjun ACME, hitaheilingur og sending til margra enda.
- [Tölvupóstþjónusta](./mail/provision.md): opnun tölvupóstsheitis, DKIM, áframsending og sendingaraðgangur.

## Smíði frá frumkóða

Ef þú þarft að fækka frumkóðastærð eftir hlutverki eða taka þátt í kjarnaþróun geturðu afritað opna birgðirnar `anydb` og smíðað beint (settu fyrst upp Rust-verkfærakeðjuna og [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Sækja lokaða útgáfu af sjálfstæðum workerd (þarf til að leysa úr háðum vinnslusvæðis forritsins)
./sync.js

# Smíða þjónustuhlið (anydbd) og skipalínutæki (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Sjálfgefin smíð inniheldur PostgreSQL, S3, gagnageymslu, dreift lykil-gildi, samning, tímasett verkefni, nafnlausn og tölvupóstþjónustu; engin þörf er á að setja upp Bazel. Ef þú vilt einnig innbyggja keyrsluþjónustu lausa falla (`workerd`), setjðu upp Bazel og virkjaðu síðan eiginleikann `worker_workerd`.

Dæmi um sjálfstæða smíði samkvæmt hlutverkum:

```sh
# Smíðaðu aðeins geymslugrunninn (hlutir, lykil-verð, samþykki og þjöppun)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Smíðaðu aðeins PostgreSQL- og S3-gáttirnar
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ef þú vilt taka þátt í þróun og keyra prófunarsafn skaltu keyra `./init.sh` til að setja upp sameiginleg þróunarskrá og síðan `./test.sh`; fyrir smíð geturðu einnig notað `./sync.js --dry-run` til að athuga vinnslusvæðið fyrirfram. Fyrir frekari upplýsingar um vinnslusvæðisathugun, prófun eftir einingum og smíð án nettengingar, sjá [Smíð og prófun í einni birgðasögu](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Tengdar geymslur og viðbótarlesning

- [Opinbert mynstraskjál á Docker Hub](https://hub.docker.com/r/anydb/anydb): Fyrirfram samsett mynstraskjál fyrir Linux AMD64 og ARM64.
- [Ífatsráðstöfun og þróumhverf með einum takka](https://github.com/anydb-run/docker): Þróunarstjórnun á einni vélinni og tveimur geymslum, samanburðarhverf með frumstæðum PostgreSQL og vefmatri.
- [Samhæfni prufusetur](https://atomgit.com/anydb/compat): Frá enda til enda samhæfnisstaðfesting fyrir raunverulega stýri og opinská forrit.
- [Aflamætingarvinnusvið](https://atomgit.com/anydb/bench): Viðmiðprófunir YCSB, TPC-H og blönduðra álags með hlutageymslu.
