# Hluta-gagnageymslulag

Hluta-gagnageymslulagið er varanlegur grunnur alls kerfisins, hannaður á jafningjarnútum án þess að reynast á ytri þjónustu til að ná samstöðu. Gögnin eru geymd með erasure coding og fjölaga gjörumþjöppun, og stuðningur er við endurtekna vinnslu án þjónustuhlé.

## Samhæfing við S3-prótóll

- Staðlaðir gáttir eru strág klára:

  Út frá upprunnum er S3-prótóll samhæft, með stuðningi við undritarsamgrip, sneiðir á upplættingu, útgáfustjórnun, þjónustuaðila forritun, aðgangsstefnur, uppuraþjónustuaðgangsstillingar og sjálfvirkur lífsfársrennsli.

  Eiginlegir S3-vöktar og verkfæri í öllum tungumögum tengjast beint án umbóta.

- Samanlagðar aðlögunar fyrir stóra og smá hluti:

  Smáhlutir eru sjálfkrafa pakkaðir saman áður en þeir eru ritaðir, til að koma í veg fyrir að gríðarlegur fjöldi smáfila blási upp vísu; stórir hlutir nota streymandi les- og ritun án þess að heill skrár sé búinn í minni.

  Geymslushæfar og fræðileg gögn um hluti endurnýta dreifðan lykil-gagnastig, og raunveruleg gögnarefnisbrot renna beint í hluta-gagnageymslulagið.

## Geymsla með erasure coding

- Sveigjanlegur uppsetning eftir klusturstærð:

  Erasure coding skurðar gögn í `K` gagnasneiðir, reiknar síðan `M` staðfestarsneiðir, samtals `K+M` sneiðir, dreifðar á mismunandi hnúta eða harðskífur.

  Hvort sem sem skemmtur er gagnasneið eða staðfestarsneið, svo framarlega sem ekki skemmandast meira en `M` sneiðir samtímis, þá nægir hvaða `K` sneiðir sem er til að endurhenda frumgögnunum í heild.

  Til dæmis `2+1` er 3 sneiðir samanlagt; skemmandist hvaða 1 sneið sem er, þá næga 2 hinar til endurhendingar; `4+2` er 6 sneiðir; skemmandist hvaða 2 sneiðir samtímis, er heilkomið endurheimt mögulegt.

  Einingarhátta er sjálfgefin bein ritun (`1+0`), án aukafrumlegs.

  Fleiri hnútar í klusturi þýðir að staðfestarsneiðir dreifast yfir fleiri gagnasneiðir og kostur á áhugavert geymslu lækka.

  Lítið klustur með 3 hnúta má stilla `2+1`, sem krefst aðeins 1,5-folds rými, 50% minni harðskífa en þrífaldur afrit; 6 eða fleiri skífur: `4+2`, þar sem 1,5-falt rými þolir skemmung á tveimur skífum samtímis; stórt klustur með 10+ skífur: `8+2` eða `16+4`, aðeins 1,25-falt rými, 58%+ minni harðskífa en þrífaldur afrit.

- Skiljaðir seigskífur og samhverf lesun:

  Kerfið fylgir heilsu allrar harðskífa í rauntíma og sleppir sjálfkrafa seigskífum eða gallskífum.

  Vid lesun eru fleiri skífur lesnar samfellt; svo framarlega sem `K` sneiðir eru safnaðar, er frumgagnin samsettuð strax án þess að ein seigskífa haldi aftur heildartíma.

- Aðrar sjálfbærar endurhendingar og sjálfvirk skipting:

  Aðrar leiðir sjúkaskoðun og endurheimt skemmdra eða vantar gagnasneiða á ákveðnum áföngu.

  Þegar mikið lestritun er á staðnum, lækkar sjálfvirkri endurheimtareiti sjálfkrafa hraða og skilur staðinn til vinnslu, án þess að stjúpa vinnslubandabreidd.

## Fjölaga gjörumþjöppun

- Hita/kölda skipting þjöppun:

  Grunnlagið inniheldur hreint Rust-gerð `mzstd` (Zstandard) og LZ4.

  Hitt gögnum er hnigið hratt til að varðveita töf, mjúk og köld gögnum er hnigið háum hlutfalli með `mzstd` með sameiginlegri orðalistu; fyrir algengar gagnatypes sem gagnagrunnsgögn, JSON, vinnuskrár og texta er venjulega 50% til 75% af rými sparað í viðbót.

- Sjálfvirk skipting þjöppunarónýtanlegra gagna:

  Sjálfvirk skilgreining þjöppaðra sniða (JPEG, PNG, WebP, MP4, GZIP m.fl.) og forritaðra háentropíu gagna. Ef gögn eru óþjöppanleg eru þau skráð beint á skífuna án CPU-neyðslu; ef þjöppunartúlkun er lítil er upprunagagnin geymd sjálfkrafa.

- Yfirbyggt kostalækkun:

  Erasure coding í sameiningu við gjörumþjöppun: miðað við hefðbundna óþjappaða þrífaldan afrit er harðskífur notkun fyrir algendan texta og samsetta gögn venjulega lækkuð niður í fjórðu til áttundu hluta.

## Endurtekna vinnsla og fjárhæft niðurskurð

- Ný geymslushæfastig endurtekning í gangi (t.d. `2+1` → `8+2`):

  Núverandi geymslushæfar hafa `K+M` láskilað á skífum; endurtekning krefst ekki þess að gamlaskífur séu skertar og gögn endurrékn.

  Eftir að klustur hefur vaxið úr litlum stærð þarf aðeins að leggja nýjar vélar inn í nýjan háfa í víðari hlutfalli (t.d. `8+2`) fyrir sparnað í rými. Kerfið sannfærist um að allir nýju hnútar séu online, skífufjöldi passar og slóðir árekki ekki, og kemur strax í gildi án þjónustuhlé.

  Allir hnútar fylgja klustur topology breytingum í bakgrunni; þegar hnútar bæst við eða eru fjarlægðir eða slóðir breytast, endast tengingar sjálfkrafa án þess að þjónusta sé endurræst.

- Sjálfbær vinnsla af nýjum gögnum eftir þyngd:

  Hver geymslushæfur getur stillt ritþyngd sjálfstætt. Eftir að nýr háfur kemur í gildi, hækka þyngd og ný gögn renna sjálfkrafa til hins rými-sparandi hafsins; gömlu gögnin búa í sínum upprunalegum hæfum og eru lesin eins og áður.

- Hraðastillt tömmun og öruggt afsal gamla hafsins:

  Þegar gamall `2+1` háfur á að afsala eða eldum vélar, setja þyngd gamlar hafs á 0 til að fara í tömmunarham.

  Bakgrunnið flytur gömlu gögnin til nýs hafsins hraðastillt, með stuðningi við brotstreymingu og innihaldsstaðfestingu; eftir að vísun er skipt, eru gömlu gögnin eytt. Samhliðan ritun er sjálfkrafa forðuð; þegar allt er flutt, má afsala gamlan háfa örugg eða endurnýta eldum vélar.

## Samstöðupróttl og samræmd routing

- QuePaxa vitneskju-samstöða:

  Fjöl [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), hannað inni, stjórna klustur meðlima, sneiðasjórnun og aðal/afsalskiftun án þess að reynast á óháðan fræðisöfnun.

  Í venjulegum aðstæðum er ein netferðar ná til að staðfesta skráningu; við nettöf eða hnútabilla er sjálfvirk skipting samþætting, til að forðast hjáröðrun.

- MementoHash samræmd routing:

  Fjöl [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), eru sneiðir jafnt skilaðar yfir allir hnúta án þess að þunga virt hnútabraut.

  Þegar hnútar eru bætt við eða fjarlægðir er aðeins áhrifahlutinn fluttur, til að forðast stóraflutning allra gagna í klusturi.

## Staðbundið skráa og bein skrif á Linux rauðskífur

Muninn og létt uppsetningar geta lesið og ritað beint í staðbundið skráa, strág klára.

Linux framleiðsluklustur getur tekið við rauðskífum beint, umgæft skráakerfi til að lækka aukakostnað.

## Næsta skref

- [Sambandsgagnagrunnslag](./db.md): Fræði um dreifð lykil-gagnamótor, tveggja stiga búning og PostgreSQL samhæfa gerð byggð yfir hluta-gagnageymslu.
- [Hluta-gagnageymslu upphaf og uppsetning](../storage/provision.md): Stilltu geymslushæfa og aðgangslaflausa.
- [Les- og ritun og vöktatenging](../storage/usage.md): Notfær AWS CLI og SDK til að lesa og rita hluti.
- [Endurtekna vinnsla og rekstur](../storage/ops.md): Fyrirrað, tengi nýjan háfa, þyngdarstýring og tömmun gamla hafs.
- [Stillifíl geymsla](../deploy/config.md): Skoðaðu alveg stillingarsýn fyrir `obj.nt` og `s3.nt`.
