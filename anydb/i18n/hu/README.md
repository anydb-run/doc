<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kattints, és próbáld ki az AnyDB elosztott adatbázist" />
    </picture>
  </a>
</p>

# AnyDB

A mesterségesintelligencia korában az adatbázisok elsődleges felhasználói az emberektől az intelligens ügynökökre váltanak.

Egy beszélgetés, egy feladat, egy alkalmazásgenerálás – az adatbázisok bármikor, bárhol létrejöhetnek, és folyamatosan növekednek.

Ez az új, korlátlan adatbázisok mintája egyenesen áttör a hagyományos adatbázis-architektúrán:

- Az elszállt mikroadatbázis-tömegek:

  A hagyományos adatbázisok példányonként osztanak ki folyamatokat, megosztott memóriát és kapcsolatkezelő poolokat; üresjáratban is jelentős memóriát foglalnak le.

  A bármikor létrehozható, hosszan inaktív, korlátlan mikroadatbázisok ellenére se a hardver, se a számlák nem állják meg a helyüket.

- Nagy üzemeltetési komplexitás:

  A fejlesztési költségek folyamatos csökkenésével a »mondj meg egyet, és kész is a weboldalam« válik normává.

  Az ügynökök környezetének felépítése és titkokának beállítása új üzemeltetési költséget jelent.

  Adatbázisok, objektumtárolás, domainek, tanúsítványok, e-mailek és ütemezett feladatok – és így tovább.

  A szolgáltatások mindegyike saját zongorán játszva működik, ami magas karbantartási költséget von magával.

- Korlátozott skálázhatóság:

  A [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) mintájú megoldás a SQLite-re és az objektumtárolásra épül: könnyű az indulás, de az adatbázis maximális mérete mindössze 10 GB, az írások pedig egyedi ponton keresztül, sorban futnak.

  Amint egy tetszés szerint létrehozott alkalmazás hirtelen megugró forgalmat és adatnövekedést tapasztal, hamar összeütközik a kapacitás és a tranzakciósebesség architekturális plafonjával.

Az új kornak új architektúra kell.

Az AnyDB erre a célra született, Rust nyelven, nulláról építve.

## Technikai architektúra

AnyDB = objektumtárolás + adatbázis + serverless függvényfutási környezet + ütemezett feladatok + e-mail-szerver + automatikus tanúsítványkérés + doménfeloldás + …

### Objektumtárolási réteg

Az objektumtárolási réteg a teljes rendszer persistens alapja; többszereplős (peer-to-peer) elrendezést követ, külső szolgáltatástól függetlenül alakít ki konszenzuszt, adatait elvált kódoláson és rétegzett átlátszó tömörítésen tárolja, és szünetmentes online meleg skálázást tesz lehetővé.

#### S3 protokolltámogatás

- Standard interfész, azonnal használható:

  Natívan S3 protokoltámogatást nyújt; aláírási hitelesítést, darabolásos feltöltést, verziókezelést, szerveroldali titkosítást, hozzáférési szabályokat, cross-domain beállításokat és élettartam-alapú automatikus törlést támogat.

  A meglévő, különböző nyelveken írt S3-kliensek és eszközök módosítás nélkül csatlakoztathatók.

- Egységes optimalizálás kicsi és nagy objektumokra:

  A kis objektumok írás előtt automatikusan csomagolva és összevonva tárolódnak, így elkerülhető, hogy a tömeges kisfájlok megrakják az indexet; a nagy objektumok áramlós (streaming) írást–olvasást alkalmaznak, a teljes fájlt nem cache-lik a memória.

  A tároló (bucket) és az objektumok metaadatai a disztribúlt kulcs–érték réteget használják fel; a tényleges adattömbök közvetlenül az objektumtárolási rétegre kerülnek.

#### Elvált kódolású tárolás

- Rugalmasan konfigurálható a klaszter mérete szerint:

  Az elvált kódolás egy adatrészletet `K` darab adattömbre bont, majd `M` darab ellenőrzőtömböt számol ki; összesen `K+M` darab töredék keletkezik, amelyeket különböző csomópontokra vagy merevlemezekre szétosztva tárol el.

  Akár adattömb, akár ellenőrzőtömb sérül meg, ameddig egyszerre legfeljebb `M` darab hibásodik, a maradék bármely `K` töredékből teljes egészében rekonstruálható az eredeti adat.

  Például a `2+1` esetén 3 darab töredék van: ha bármelyik 1 elromlik, a maradék 2-ből helyreállítható. A `4+2` esetén 6 darab töredék van: ha egyszerre bármely 2 elromlik, az is teljes egészében helyreállítható.

  Egycsomópontú telepítésnél az alapértelmezett a közvetlen írás (`1+0`), nulla többlet-redundanciával.

  Minél több csomópont alkotja a klasztert, annál több adattömbre oszthatók szét az ellenőrzőtömbök, és annál alacsonyabb lesz egységnyi effektív tárolási költség.

  3 csomópontos kis klaszternél `2+1` konfiguráció állítható be, mindössze 1.5-szeres tárhelyet igényel, így 50%-kal kevesebb lemezt használ, mint a háromszoros redundancia. 6 vagy több lemeznél `4+2` beállítható: ugyanannyi, 1.5-szeres tárhely mellett egyidejűleg két lemez hibáját is tűri. 10 vagy több lemezes nagy klaszternél `8+2` vagy `16+4` konfiguráció állítható be, mindössze 1.25-szeres tárhely mellett, így több mint 58%-kal kevesebb lemezt igényel, mint a háromszoros redundancia.

- Lassú lemez kihagyása és párhuzamos olvasás:

  A rendszer valós időben követi minden lemez egészségügyi állapotát; a lassú vagy hibás lemezeket automatikusan kihagyja.

  Olvashatóskor több lemezen párhuzamosan hívja le az adatot: amint összegyűlik `K` darab töredék, azonnal összerakja a teljes adatot, egyetlen lassú lemez nem lassítja le az általános válaszidőt.

- Háttérben futó önjavítás és automatikus háttérbeengedés:

  A háttérrendszer rendszeresen átvizsgálja és javítja a sérült vagy hiányzó adattöredékeket.

  Ha a rendszer észleli, hogy az élő olvasás–írás terhelése magas, az önjavító feladat automatikusan lelassul és háttérbe szorul, így nem von el sávszélességet az üzleti munkafolyamattól.

#### Rétegzett, átlátszó tömörítés

- Meleg–hideg tier-alapú tömörítés:

  Az alsó réteg tisztán Rust nyelven megvalósított `mzstd` (Zstandard) és LZ4 tömörítőt használ.

  A meleg adatok ultra-gyors tömörítéssel futnak a kis késleltetés érdekében; a langyos és hideg adatok magas tömörítési arányú `mzstd`-t használnak megosztott szótárrel. Az adatbázis-nyilvántartások, JSON, naplók és szöveges adatok stb. esetében jellemlegesen további 50–75% tárhelyet takarít meg.

- Nyomhatatlan adatok automatikus kihagyása:

  Automatikusan azonosítja a már tömörített formátumokat (JPEG, PNG, WebP, MP4, GZIP) és a titkosított, magas entrópiájú adatokat: ha nem tömöríthető, eredeti állapotában írja lemezre, CPU-erőt nem pazarol; ha a tömörítés hozama elhanyagolható, szintén automatikusan az eredeti fájlt tárolja el.

- Rétegzett költségcsökkentés:

  Az elvált kódolás és az átlátszó tömörítés együttesen, a hagyományos, tömörítetlen háromszoros redundanciához képest, a gyakori szöveges és strukturált adatok lemezigénye jellemlegesen az eredeti negyedére vagy nyolcadára csökken.

#### Online meleg skálázás és elegáns kivonás

- Új pool online felépítése (pl. `2+1`-ről `8+2`-re):

  A meglévő tároló pool `K+M` aránya lemezen rögzítve marad; a skálázás nem igényli a régi lemezek leforgatását és az adatok újraszámolását.

  Amikor a klaszter nagyobb létszámra bővül, az új gépeket egyszerűen térkímélőbb, szélesebb arányba (pl. `8+2`) szervezett új poolként kell bekapcsolni. A rendszer előre ellenőrzi, hogy minden új csomópont online van-e, a lemezek száma egyezik-e, és nincs-e címütközés, majd atomi módon kapcsolja be – a folyamat végig szünetmentes.

  Minden csomópont a háttérben folyamatosan figyeli a klaszter topológiájának változásait; amikor csomópontot adnak hozzá, eltávolítanak, vagy cím cserél, a kapcsolatok automatikusan, szerverújraindítás nélkül frissülnek.

- Súly alapján új adat irányítása:

  Minden pool írási súlya függetlenül állítható. Az új pool élébe kapcsolása után a súly növelésével az új adatok automatikusan a térkímélőbb poolba áramlanak; a régebbi adatok az eredeti poolban maradnak, és a leolvasásuk továbbra is rendben fut.

- Sebességkorlátos kiürítés és a régi pool biztonságos kivonása:

  Ha a régi `2+1` poolt vagy a régebbi gépeket szeretné kivonni, a pool súlyát 0-ra állítsa a kiürítési módhoz.

  A háttérrendszer sebességkorlátozással viszi át a régi adatokat az új poolba; támogatja a szakaszos folytatást és a tartalomellenőrzést. Miután az indexet átkapcsolta, a régi adatok törlésre kerülnek. Ha párhuzamos írás éri a rendszert, a migráció automatikusan háttérbe szorul; a kiürítés befejezése után a régi pool biztonságosan kivonható, a régebbi gépek pedig újrahasznosíthatók.

#### Konzenzusz-protokoll és konzisztens útválasztás

- QuePaxa tanúkonszenzus:

  A saját fejlesztésű [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) alapján kezeli a klaszter tagokat, a töredékek tulajdonjogát és a fő–tartalék átkapcsolást, külön metaadat-klasztertól függetlenül.

  Normál esetben egy hálózati oda-vissza utazás elegendő a commit megerősítéséhez; hálózati ingadozás vagy csomóponthiba esetén automatikus konvergencia indul, elkerülve a szétválást (split-brain).

- MementoHash konzisztens útválasztás:

  A [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) alapján egyenletesen töri rá a töredékeket a csomópontokra, súlyos virtuális-csomópont gyűrű fenntartása nélkül.

  Új csomópont bevezetése vagy kivonása esetén csak a érintett, viszonylag kicsi adatrészeket kell áthelyezni, így a skálázás nem okoz teljes hálózat-szintű adatomlást.

#### Helyi könyvtár és Linux nyerslemez-közvetlen írás

Fejlesztési és könnyűsúlyú telepítési forgatókönyvekben közvetlenül a helyi könyvtárral dolgozik – azonnal használható.

A Linux termelési klaszterek közvetlenül átvehetik a puszta merevlemezek kezelését, megkerülve a fájlrendszert, és csökkentve a többletterhelést.

### Relációs adatbázis-réteg

Az objektumtárolási réteg fölött natívan a PostgreSQL-gyel kompatibilis, elosztott relációs adatbázist építünk fel, amely egyszerre biztosít könnyű működést egyetlen gépen és horizontális skálázhatóságot.

#### PostgreSQL-kompatibilitás

- Natív protokoll- és ökoszisztéma-kompatibilitás:

  Közvetlenül kompatibilis a PostgreSQL vonali protokolljával, így a `psql` és a különböző nyelvek meglévő illesztőprogramjai zökkenőmentesen csatlakozhatnak hozzá, az alkalmazási kód módosítása nélkül.

  Támogatja a teljes tranzakciókezelést, a lekérdezésoptimalizálást, az online sémamódosítást és a logikai replikációt; önálló elsődleges adatbázisként való futtatás mellett a meglévő PostgreSQL logikai replikációs folyamataira is előfizethet biztonsági mentéshez, kizárólag olvasási forgalom elosztásához vagy zökkenőmentes migrációhoz.

- Készre csomagolt, beépített bővítmények:

  Az alábbi gyakran használt PostgreSQL-bővítményeket Rust nyelven újraírtuk, és közvetlenül a motorba építettük, így nincs szükség külső dinamikus könyvtárak telepítésére; a `CREATE EXTENSION` parancs végrehajtásával azonnal engedélyezhetők:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorok tárolása és hasonlósági keresés, az intelligens ügynökök memóriájához és szemantikai kereséséhez.
  - [pg_cron](https://github.com/citusdata/pg_cron): Beépített adatbázis-időzített feladatok, amelyek szabványos Cron-szintaxissal hajtanak végre rendszeresen SQL-lekérdezéseket.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigrámák alapú szöveges közelítés-illesztés és hasonlósági keresés.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gyakran használt titkosítási és visszafejtési műveletek, például hashelés, titkosítás és jelszó-összegzés.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Több szabványos formátumú, globálisan egyedi UUID-ek generálása.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Kis- és nagybetűket figyelmen kívül hagyó karakterlánc-típus, amelyet gyakran e-mail-címekhez és felhasználónevekhez használnak.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Többnyelvű karakterek ékezetjeinek eltávolítása az egységes keresés elősegítésére.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Karakterláncok editálási távolságának és kiejtésbeli hasonlóságának kiszámítása.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Könnyű kulcs-érték-párok gyűjteményének tárolása egyetlen oszlopon belül.

  Emellett a motor natívan támogatja a kínai és többnyelvű teljes szöveges keresést, valamint natív C-bővítmény-kompatibilitási réteget is biztosít, amellyel szükség szerint külső PostgreSQL-bővítmények tölthetők be.

#### Objektumtárolásra épített kulcs-érték motor

- Objektumtárolásra épített elosztott motor (lásd [SlateDB](https://github.com/slatedb/slatedb)):

  A hagyományos adatbázisok a táblákat és indexeket helyi fájlok egész soraként írják le, így korlátozottak az egyetlen gép kapacitása és a fájlkezelők száma.

  Az AnyDB a [SlateDB](https://github.com/slatedb/slatedb) megközelítését követve közvetlenül az objektumtárolási réteg fölé építi az elosztott LSM-motort: az írt adatok először az előzetes írási naplóba kerülnek, majd a lemezre írás után változatlan, rendezett adagfájlokká és verziólistákká alakulnak, amelyek végül mind az objektumtárolási rétegben kerülnek tárolásra.

  A hagyományos, három példányos elosztott adatbázisokkal szemben – amelyek három példányt tárolnak, majd mindegyiket külön-külön újra egyesítik – az objektumtárolásra közvetlenül épülő rendszer természetesen örökli az eltávolításkódolás és az átlátszó tömörítés előnyeit: a lemezhasználat több mint a felével csökken, és megszűnik a több példány ismételt egyesítéséből eredő többletírási és számítási veszteség is.

  A háttérben futó adagfájl-egyesítést és hulladékgyűjtést csak egyszer kell végrehajtani; emellett ez a folyamat külön `anydb-compactd` folyamatba helyezhető olcsó gépeken, és aszinkronosan hajtható végre, így nem foglalja el az online lekérdezések CPU- és lemez-sávszélességét.

- Az objektumtároló és az adatbázismotor egyesítése megszünteti a távoli hívások terhelését:

  A piacon elérhető „adatbázis plusz felhőalapú objektumtároló" megoldásoknál minden naplóbejegyzés lemezre írásakor vagy hideg adatok visszaolvasásakor HTTPS-hívást kell indítani a külső S3-szolgáltatás felé. A domain-felbontás, a titkosított kapcsolatteremtés, az aláíráson alapuló hitelesítés és az átjáró továbbítása miatt egyetlen kérés általában 10–50 millimásodpercet vesz igénybe, a hosszabb végű esetek pedig gyakran elérhetik az 50–150 millimásodpercet vagy annál is többet; nagy frekvenciájú írás esetén jelentős API-hívási költségek is felmerülhetnek.

  Az AnyDB egyetlen rendszerbe olvasztja az objektumtárolót és az adatbázismotort, így teljesen megkerüli a külső S3-átjáró útvonalát:

  Egyetlen gépen vagy számítási és tárolási feladatokat vegyesen végző csomóponton az adatbázismotor ugyanazon a folyamaton belül közvetlenül hívja meg az objektumtárolási réteget. Nincs hálózati sorozatba rendezési költség, a műveletek közvetlenül a helyi NVMe-lemez olvasási és írási sebességét használják, így egy teljes oda-vissza művelet 0,1–0,5 millimásodpercet vesz igénybe.

  Többcsomópontú klaszterben, akár gépeken átívelő olvasás- és írásműveletek esetén is a csomópontok könnyű QUIC bináris, hosszú életű kapcsolaton keresztül közvetlenül kommunikálnak egymással (a belső hálózaton alapértelmezés szerint titkosítás nélküli közvetlen továbbítás történik CRC32C-ellenőrzéssel, a nyilvános hálózaton pedig igény szerint aktiválható a kétirányú TLS-titkosítás és -hitelesítés); helyi hálózaton az oda-vissza késleltetés általában 0,5–2 millimásodperc.

  Összességében a külső felhőalapú objektumtárolóra épülő architektúrához képest az AnyDB a tranzakciós naplók szinkronizált lemezre írásának és a hideg lekérdezések adat-visszaolvasásának két kulcsfontosságú útvonalán általában 10–50-szer csökkenti a késleltetést (több tíz millimásodpercről szubmillimásodperces vagy 1–2 millimásodperces értékekre), miközben teljesen megszünteti a külső objektumtároló használatonkénti díjait.

  Egy 8-magos YCSB-benchmark gyakorlati mérésében az end-to-end SQL-pontlekérdezések medián késleltetése körülbelül 0,13 millimásodperc, a vegyes olvasási-írási terhelés esetén pedig körülbelül 0,86 millimásodperc; a teljes válaszidő közelíti a helyi adatbázisok szintjét.

#### Kétszintű hibrid gyorsítótár és igény szerinti hideg betöltés

- Memórián és helyi lemezen alapuló kétszintű hibrid gyorsítótár (lásd [foyer](https://github.com/foyer-rs/foyer)):

  Az objektumtároló alacsony költsége és korlátlan kapacitása mellett a helyi adatbázisokhoz hasonló alacsony késleltetés eléréséhez a motor a [foyer](https://github.com/foyer-rs/foyer) megközelítését követve minden mag számára zárolásmentes, kétszintű hibrid gyorsítótárat valósít meg.

  Az első szint memóriában futó `S3-FIFO`-gyorsítótár, a második szint pedig helyi NVMe-körzeti lemezgyorsítótár; egy frekvenciaszűrő csak az ismételten hozzáférkedő, forró adageket írja lemezre, így az alkalmi, nagy táblákra kiterjedő szkennelések nem ürítik ki a forró gyorsítótárat.

  Ugyanazon adagegyüttes egyidejű visszaolvasási kérései automatikusan összevonhatók és deduplikálhatók, megelőzve, hogy a forró adatok kifutása gyorsítótár-összeomlást okozzon.

- Részletes, igény szerinti hideg betöltés:

  Ha egy hideg lekérdezés nem talál adatot a gyorsítótárban, nem szükséges a teljes adagfájl letöltése.

  A pontlekérdezések alapértelmezés szerint 16 KB-os adagegyüttesek alapján, pontos tartományhatárok mentén töltik be az adatokat (a méret 4 KB és 64 KB között állítható); amikor először töltik be egy hideg fájl végét, az indexet és a szűrőket egyszerre, 64 KB-os adagokban olvasják vissza.

  A tartományi szkennelésnél a szomszédos blokkokat automatikusan legfeljebb 1 MB-os folytonos olvasási műveletté egyesítjük, egyensúlyt teremtve a hidegindítási késleltetés és a szekvenciális adatátvitel között.

#### Állapotmentes számítás és tartósítási garancia

- A számítási réteg állapotmentes, bármikor skálázható, leálláskor nincs teher:

  A kapcsolatok és lekérdezések végrehajtásáért felelős SQL-átjáró teljesen állapotmentes; lokálisan nem tárol tartós adatot, a forgalom függvényében bármikor növelhető vagy csökkenthető a csomópontok száma.

  A részek olvasás-írását ellátó kulcs-érték számítási csomópontok sem támaszkodnak helyi lemezre az irányadó adatok tárolásában: a memóriás íráspuffer és a kétszintű gyorsítótár csupán bármikor eldobható gyorsítási réteg; a csomópontok kizárólag bérlethez kötött kizárólagos jogosultságon keresztül szolgálják a részeket.

  Bármely számítási csomópont váratlan áramkimaradása, erőszakos leállítása vagy közvetlen kivezetése esetén sem szükséges kézi helyreállítás vagy helyi lemezről másolás.

  Az előző csomópont bérletének lejártával (alapértelmezetten 15 másodperc, igény szerint konfigurálható) vagy az aktív leállítás miatti átadás után a kluster többi csomópontja automatikusan átveszi a részeket: az objektumtárolási rétegen atomikusan növeli az időszakszámot, így akadályozza az előző csomópont esetleges, késedelmes írásait és megakadályozza az agyhasadást; ezután az objektumtárolóból betölti a legfrissebb listát, és újra lejátsza a lemezre még nem írt naplóbejegyzéseket, így gyorsan helyreállítható a szolgáltatás.

- Tartósítási garancia (a véglegesített tranzakciók elvesztésének kizárása):

  A relációs adatbázis összes tranzakcióvéglegesítése – legyen szó egyetlen résznél vagy több részen átívelőnél – kötelezően a szinkronizált csoportos véglegesítési útvonalon fut: a párhuzamos tranzakciók előzetes naplóbejegyzéseit csoportosítják, és csak az objektumtárolási rétegbe írt tartós adat megerősítésének megérkezése után küldenek vissza sikeres véglegesítést a kliensnek.

  Többcsomópontos klusterben a naplóbejegyzéseket az alsóbb rétegben több gépen redundánsan írják lemezre; amint a kliens sikeres `COMMIT`-választ kap, még ha a számítási csomópont a következő millimásodpercben le is áll, a véglegesített adatok egyike sem vész el (nulla adatvesztés); a be nem fejezett tranzakciók a meghibászás helyreállítása után automatikusan visszavonásra kerülnek.

  A kulcs-érték alrendszer emellett opcionális aszinkron, tömeges lemezírási módot is kínál, amelyet a rövid időablakban elfogadható adatvesztést megengedő, rendkívüli adatátviteli sebességet célzó gyorsítótár-alapú alkalmazások választhatnak ki igény szerint; a szabványos SQL-tranzakciók pedig alapértelmezetten szigorúan garantálják a szinkronizált lemezírást.

#### Elosztott tranzakciók megvalósítása

- Központi időszinkronizáció és többverziós snapshot nélkül:

  Az AnyDB nem függ különálló központi időszinkronizációs szerverről, így elkerüli a központi egyedi hibapontot és a csomópontok közti időbélyeg-lekérdezés extra oda-vissza útját.

  Minden csomópont hibrid logikai órát (HLC) használ globálisan monoton növekvő verzióidőbélyegek létrehozására; az összes adatot kulcs és időbélyeg alapján több verzióban tároljuk, az olvasási kérések közvetlenül a megfelelő pillanatképi verziót olvassák be, így az olvasás és az írás nem akadályozza egymást.

- Helyi írópufferek és könnyű súlyú mentőpontok:

  A tranzakció végrehajtása során bekövetkező módosítások először a helyi overlay-rétegben pufferre kerülnek, és a commit előtt nem szennyezik az alfejlégit tárolót.

  A beágyazott `SAVEPOINT` és a lokális visszavonás kizárólag az adott szubtranzakció által módosított kulcsokat vonja vissza; a költsége a szubtranzakció módosításainak nagyságával arányos, így ideális összetett üzleti logikákhoz és kivételekezeléshez.

- Egyetlen shardra korlátozódó, koordinációmentes gyorsút:

  A szűk, egyetlen adatbázisra vagy shardra korlátozódó tranzakciók túlnyomó töbge nem igényel összetett kétlépéses commit elindítását.

  Commitnél, ha minden módosítás ugyanarra a shardra esik, a motor a shardon belül szinkronban ellenőrzi az írási ütközéseket és az előfeltételeket; egyetlen szinkron csoportos commit-írást a logba elegendő az atomáris érvényesítéshez – nincs extra tranzakciós állapotnyilvántartás, és nincs csomópontok közti koordinációs költség sem.

- Shardok közti, igény szerinti kétlépéses commit:

  Ha egy tranzakció egyszerre több shardon módosít, automatikusan kétlépéses committá fokozódik, ahol a főkulcs a egyetlen atomáris commit-pont:

  Első fázis (prepare): párhuzamosan minden résztvevő shardon tartós szándékzárakat (a főkulcs helyét és lejárati időjét rögzítve) és függő feljegyzéseket ír, szinkronban lemezre; ha bármely shard ütközést észlel, azonnal leállít és takarítja a szándékzárakat.

  Második fázis (főkulcs atomáris commit): a főkulcs shardjára írja a committed állapotot és a commit időbélyeget, szinkronban lemezre. Amint ez a lépés sikeres, a teljes elosztott tranzakció atomárisan érvényes; még ha a koordináló csomópont éppen összeesik is, a későbbi, hátralevő szándékzárakat olvasó kérések automatikusan lekérdezik a főkulcs állapotát, és előre léptetik a commitot vagy takarítják a lejárható zárokat.

  Harmadik fázis (másodlagos shardok érvényesítése): párhuzamosan a többi résztvevő shardon a szándékzárak hivatalos adateverziókká alakulnak, és a zárlétrögzítések letörlik.

- Teljes izolációs szintek és pesztimista sorzárak:

  Nativ módon támogatja a PostgreSQL szabványos `READ COMMITTED` (alapérték: minden utasítás a legfrissebb committed snapshotot olvassa), `REPEATABLE READ` (tranzakció-szintű snapshot izoláció) és az elosztott `SERIALIZABLE` (commitnél a read-set és a predikátum-epoch ellenőrzése, az írási skew megakadályozásához) izolációs szinteket.

  Ugyancsak támogatja a `SELECT ... FOR UPDATE` és a `FOR SHARE` pesztimista sorzárasokat; a magas versengésű forró sorok frissítései közvetlenül sorba állítva kapnak zárat, elkerülve az optimista újrapróbálkozás üres futását.

#### Végtelen adatbázisok és táblák

Az eredeti PostgreSQLnél minden adatbázis vagy tábla létrehozása új könyvtárak, több fizikai fájl és a rendszerkatalógusok másolása létrehozását jelenti a fájlrendszerben, több MB lemezterület, jelentős tartós memória és fájlkezelő-nyílások áldozásával – tízezer db felett a csomópontok meggyűrűsödnek.

Az AnyDB-ben minden szervezet, adatbázis és tábla csupán egy könnyű súlyú számozott prefix az egységes rendezett kulcstérben; az összes soradat, index és rendszerkatalógus egységes kulcs-érték kódolással tárol.

Adatbázis és tábla létrehozása nem hoz létre fizikai fájlokat, nem rendel le külön processzust vagy fix memória-puskát: egy üres szervezet vagy üres adatbázis létrehozása mindössze ~1 KB metaadatot ad lemezre; egy üres tábla létrehozása pedig néhány száz bájt táblaséma-metaadatot.

Futás közben a metaadatok és adatblokkok igény szerinti betöltésűek, üresjáratban automatikusan kiszűrik. Akár több millió, AI-agentek által létrehozott, hosszú ideig alvó adatbázis és tábla is fekszik a clusterben, kérés nélkül a memória-költség gyakorlatilag nulla; kérés érkezéskor azonnali a válasz, üzleti csúcsterhelésnél pedig ugyanaz az alap-shard mechanizmus automatikusan vízszintesen skáláz.

#### Hosszú távú tervek

Később ugyanarra az alaprendszerre terjeszti ki a Valkey-, MariaDB- és Oracle-protokoll-támogatást.

Ez nem pusztán több adatbázis zsákba szorítása egyetlen processzbe, hanem az alaprétegbeni szétválasztott (decoupled) tervezésből fakad:

- Protokoll és tárolási végrehajtás szétválasztása:

  Az objektumtárolás, az elosztott tranzakciós kulcs-érték, az indexek, a teljes szöveges keresés, valamint az általános SQL lekérdezési terv és végrehajtó mind teljesen szétválasztottak a konkrét adatbázis-protokolloktól.

  Egy új adatbázis-protokoll csatolásához elegendő a hozzá tartozó hálózatprotokoll és szintaksis-variáns adaptációt megvalósítani, és közvetlenül újra lehet használni a bizonyított tárolási és végrehajtási magot.

- Egységes többbérlős és kulcstér-izoláció:

  A hálózati figyelés, szervezeti izoláció, jogosultság-ellenőrzés és valós idejű használati mérés a tervezés elejétől motor-típus szerint absztraktálva van; a különböző protokollok önálló kulcstér-prefixek alatt tárolják az adatokat, egymástól elválasztva.

  A jövőben, ha több adatbázis-protokollt is aktiválnak, továbbra is egyetlen tárolási cluster és üzemeltetési rendszer karbantartása elegendő; nincs szükség adatbázisonkénti külön telepítésre és biztonsági másolatra.

### Szerver nélküli függvényfuttató réteg

A Cloudflare nyílt forráskódú [workerd](https://github.com/cloudflare/workerd) engine-je beépül serverless függvény-futtatóként; támogatja a JavaScript és WebAssembly kód közvetlen futtatását, hogy az AI-agentek és fejlesztők az üzleti logikát közvetlenül az adatok mellé deployolhassák.

- Ugyanabban a processzben közvetlen adatbázis-, objektumtároló- és e-mail-kapcsolat:

  A függvények az AnyDB ugyanabbi szolgáltatási rendszerén belül futnak; a beépített bindingokon keresztül közvetlenül elérhető a szervezethez tartozó adatbázis (olvasási vagy olvasás-írási), az objektumtároló-bucket és az e-mail küldési funkció.

  Az üzleti kód nem kell többé külső kapcsolat-mereteleket és harmadik féltől származó API-kulcsokat szerkesztenie, és elkerüli a külső hálózat gateway-n át haladó extra késést is.

  Ugyanakkor titkosítási kulcskezelést, szabványos `fetch` kérést és kimenő hálózati szabályzati kontrollt is biztosít.

- Atomáris kiadás és tranzakció-alapú esemény-trigger:

  A kódcsomagok verzió-lista alapján atomárisan adódnak ki és váltódnak; a deployment során automatikusan szinkronizálják az időzített feladatok kapcsolódó beállításait.

  Beépített, adatbázis-tranzakció outbound postfálya alapján működő esemény-trigger mechanizmus: az üzleti írás közben ugyanabban a tranzakcióban rögzíti a trigger eseményt, garantálva az adat-commit és a függvény-trigger szigorú konzisztenciáját; delivery hiba esetén exponenciális backoff-al automatikusan újrapróbál.

- Többbérlős izoláció és erőforrás-gátlók:

  V8 izolált sandbox-ban fut, magonként korlátozza a párhuzamos példányok számát; példányonkénti memóriaszükséglet (alapérték: 64 MB) és egyszeri futási időkorlát (alapérték: 30 másodperc) beállítása véd a hibás szkriptektől, hogy ne rombolhassák meg a csomópontot.

### Időzített feladatréteg

A disztribúlt kulcs-érték alaprajzra épülő egységes ütemezési réteg; egyetlen motor egyszerre lefedi az adatbázis-ciklikus feladatokat és a serverless függvények időzített ébresztését, így nem kell külön külső ütemezési rendszert telepíteni.

- Kompatibilis a `pg_cron`-nal és szolgáltatások közti ütemezéssel:

  Az adatbázisban natívan kompatibilis a `pg_cron` 1.6-tal; a ciklikus és az egyszeri időzített feladatok szabványos SQL-lel kezelhetők, a lefutástörténet is lekérdezhető.

  Az azonos ütemezési motor időterv szerint közvetlenül indíthat serverless függvényeket vagy eseményfolyamot; alkalmas az adatok rendszeres tisztítására, időzített riport-összesítésre és agentek időzített ébresztésére.

- Disztribúlt duplajárást gátlás és hibaöngyógyulás:

  Az ütemezési állapot a disztribúlt kulcs-érték szelvényekben tárolódik; a szelvény-éra-korlát és a feladatbérlet (alapérték: 30 másodperc) kombinációjával történik a végrehajtás átvétele.

  Minden lejáratott feladatot adott időpontban csak a jogosult master-csomópont vesz át egyszer; ha a végrehajtó csomópont közben leáll, a bérlet lejáratát követően másik csomópont automatikusan átveszi – sem lemaradt, sem ismétlődő futás nem fordul elő.

- Eseményvezérelt ébresztés és párhuzamosság-kezelés:

  Az ütemezési ciklus a legkorábbi lejárat pillanatához igazodva pontosan alszik és ébred; új feladat írása vagy szelvényváltás esetén azonnal reagál, elkerülve a magas frekvenciájú üres polling CPU-fogyasztását; emellett korlátozza az adott csomóponton maximális párhuzamosság számát, hogy a tömeges indítás ne törje le az alrendszereket.

### E-mail, tanúsítvány és doménnév-feloldás

A »egy mondattal teljes weboldalt élesíteni« szcenárióra: igény szerint aktiválva kiegészíthető a webes háttérrendszer általános hálózati és kommunikációs infrastruktúrája, közös tárhely és többbérlői jogosultság-rendszerrel:

- E-mail-szolgáltatás: igény szerint bekapcsolható a bejövő és kimenő e-mail-kezelés, valamint serverless függvényekkel való együttműködéses e-mail feldolgozás.
- Tanúsítványok automatikus kiadása: központi validálás, tárolás és terjesztés a domének TLS-tanúsítványaira, egyszerűsítve a több domén HTTPS-üzemeltetését.
- Hivatalos doménnév-feloldás: beépített UDP/TCP autoritativ DNS-szolgáltatás, amely az adatbázissal és objektumtárhellyel együtt egy helyen biztosítja a weboldalak teljes kiszolgálását.

### Többbérlői irányítási réteg

Az egységes többbérlői mechanizmus minden protokollon átível, így nagy számú szervezet biztonsággal megoszthatja ugyanazon klasztert.

- Könnyűsúlyú izoláció:

  Szervezet- és adatbázisonként izolált adattér és jogosultságok; az inaktív szervezetek alig foglalnak állandó szálakat és memóriát.

- Időkörhatárok és kvóták:

  Szervezet, adatbázis, szerepkör és munkamenet szintű négyfokozatú időkorlát-támogatás, egységes korlát a PostgreSQL és S3 erőforrás-kvótákra.

- Valós ideű mérés:

  Szervezetenként folyamatos statisztika a feldolgozási, olvasási-írási és tárhely-használatról, közvetlen csatlakoztathatóság a számlázáshoz és költségmegosztáshoz.

### Rétegek integrálása

A rétegezés nem jelent több mikroszolgáltatás közötti állandó továbbítást. Az AnyDB két mechanizmus segítségével egyetlen egységgé integrálja az összes képességet.

- Folyamatbeli közvetlen hívás és csomópontok közötti átlátszó váltás:

  Egyes csomópontos telepítésnél a rétegek ugyanabban a folyamatban közvetlenül hívják egymást, hálózati sorosítási költség nélkül.

  Több gépre szétszedve ugyanazok az interfészek automatikusan csomópontok közti QUIC hálózati hívásokká alakulnak (belső hálózaton alapértelmezetten titkosítás nélkül + CRC32C ellenőrzéssel csökkentett költség, nyilvános hálózaton kétirányú TLS titkosított hitelesítés), a felsőrétegi logika változatlan marad.

- Igény szerinti kivágás és könyvtáralapú szerepkör-összeállítás:

  A szerveroldal a fordítási időben modulok kivágását támogatja; futási időben elég a konfigurációs könyvtárba a megfelelő `.nt` fájlt elhelyezni a helyi gép szerepének meghatározásához.

  Ugyanaz az image indítható mindent tudó egyetlen csomópontként, vagy szétválasztható tiszta tároló csomópontokra, konzenzus-tanú csomópontokra, háttér-egyesítő csomópontokra vagy állapot nélküli protokoll-kapura.

## Architektúra előnyei

### Sűrű mikro-adatbázisok és alacsony inaktív költség

- Egyes mag rendkívül alacsony alapfogyasztás:

  Az alapréteg az önfejlészt, magonként egy szálú futtatókornál [hio](https://atomgit.com/anydb/hio) alapján működik; a magonkénti állandó memóriaszükséglet 64 KB-nál alacsonyabb, zárolásmentes ütemezéssel.

  11 platformfüggetlen valós gépen, 103 referenciaszcénás összehasonlításban a legelterjedtebb Rust aszinkron futtatókornál átlagosan ×1,4-szer gyorsabb.

- Hatalmas számú inaktív kapcsolat alig foglal memóriát:

  Linuxon mérés szerint 20 000 inaktív TCP-kapcsolat mindössze 311,2 KiB halommemóriát foglal, azaz kapcsolatanként 15 bájt (ld. [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  A hosszú ideig inaktív munkamenetek automatikusan alvó módba lépnek, és az inaktív fizikai memóriát visszaadják az operációs rendszernek.

- Inaktív mikro-adatbázisok nulla állandó folyamattal:

  A szervezetek és adatbázisok egységes kulcsterületen belül könnyűsúlyúan izolálódnak; az inaktív adatbázisokhoz nem külön folyamat vagy rögzített memóriapool kerül ki, így egyetlen gépen is hatalmas számú alvó adatbázis üzemeltethető.

### Tárhelyi költség drasztikus csökkenése

- Ellenőrző kód (erasure coding) átlátszó tömörítéssel:

  Az ellenőrző kód a hagyományos háromszoros másolathoz képest 50–58% vagy több lemezterületet spórol; az ezt követő `mzstd` és LZ4 réteges átlátszó tömörítéssel a strukturált és szöveges adatok tényleges lemezhasználat a hagyományos tömörítetlen háromszoros másolat egy negyedére vagy nyolcadára csökkenhet.

- Külső objektumtárhely-számlák elkerülése:

  Az adatok saját lemezen tárolódnak, így nem kell fizetni külső felhő-objektumtárhely kérésdíját és kimenő forgalmi díját.

### Adatbázisonkénti felső korlát túllépése, zökkenőmentes vízszintes skálázás

- Könnyű indulás, nincs adatbázis-vándorlás a hirtelen adatnövekedésnél:

  Míg egyes megoldásokban az adatbázis 10 GB-ot nem léphet túl és csak egy íráspontot enged, az AnyDB alapja eleve disztribúlt szelvényes tárhelyre épül.

  A könnyen létrehozott mikro-adatbázisok a forgalom hirtelen megnövekedésekor automatikusan szelvényeken és csomópontokon át skálázódnak, leállás, szétválasztás vagy motorváltás nélkül.

- Háttér-egyesítés és online lekérdezések szétválasztása:

  A lemezigényes adategyesítés és -visszaterjesztés külön, alacsony költségű gépeken futtatható, így magas párhuzamosság mellett is stabil marad a lekérdezési késleltetés.

### Egy alaprendszer a teljes technológiai szakra, csökkenti az üzemeltetési költséget

- Végső búcsú a több külső szolgáltatás darabolásához:

  Egyetlen image egyaránt futtat adatbázist (vektor- és teljes szöveges kereséssel), S3 objektumtárhelyet, valamint igény szerint aktiválható doménnév-feloldást, automatikus tanúsítványkiadást, e-mailt, időzített feladatokat és serverless függvény-futtatót.

  Nem kell több külső felhőszolgáltatás között kulcsokat beállítgatni; egyetlen szervezethez köthető egységes jogosultsággal, korláttal és egy kattintásos visszavonással.

- Beépített védelem és fogyasztásalapú mérés:

  Négyfokozatú időkorlát-kezelés, erőforrás-kvóták és valós ideű használatmérés minden protokollt lefed, így féken tartható az elszökött feladat, és közvetlenül a tényleges fogyasztás alapján számlázható.

## Egygépes fejlesztői útmutató

A hivatalos image a [Docker Hub](https://hub.docker.com/r/anydb/anydb)on (`anydb/anydb`) érhető el, Linux AMD64 és ARM64 architektúrákban, nem privilégiumos `distroless` alapú.

Az image tartalmazza a szerveroldali `anydbd`-t, a kliens `anydb`-t és az alapértelmezett egy-csomópontos konfigurációt; indításkor azonnal elérhető az objektumtárhely, a PostgreSQL, az S3-kapu és a kezelő-figyelő interfész.

### Egy paranccsal elindítás

Az image letöltése és a tartós lemezes (persistent volume) egy-csomópontos példány indítása; a jelszót cserélje ki a sajátjára:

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

Alapértelmezetten kihagyott helyi portok:

- `127.0.0.1:5432`: PostgreSQL protokoll-bejárat, alapértelmezett felhasználó és adatbázis neve: `anydb`.
- `127.0.0.1:9000`: S3 objektumtárhely-bejárat, alapértelmezetten SigV4 aláírási ellenőrzéssel.
- `127.0.0.1:9187`: üzemeltetői kezelési bejárat, `/livez` élőkijelzés, `/healthz` készességi kijelzés és `/metrics` figyelt mutatók.

Ha az adatokat közvetlenül a gazdagép mappáira szeretné kötni, a `--user` paramétert azonosítson a jelenlegi felhasználóval, hogy elkerülje a nem privilégiumos konténer (alapértelmezett UID: `65532`) írási jogosultság-keresztét:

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

### Csomópont-egészségállapot ellenőrzése

Ellenőrizze, hogy a csomópont készen áll-e, és tekintse meg a mérőszámok kimenetét:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Közvetlenül is futtatható a képbe beépített diagnosztikai parancs a PostgreSQL-protokollhalom ellenőrzésére:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Csatlakozás az adatbázishoz és a tartósítás ellenőrzése

A kép saját `anydb` kliensével akkor is létrehozhat táblákat és lekérdezéseket futtathat, ha a gazdagépen nincs telepítve a `psql`:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ha a helyi gépen `psql` vagy valamely nyelv PostgreSQL-illesztőprogramja telepítve van, csatlakozzon a szokásos módon:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Indítsa újra a konténert, majd ellenőrizze, hogy az adatok a mögöttes objektumszegmens-tárolóba kerültek-e:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Többszervezeti kezelés és S3-átjáró kipróbálása

Hozzon létre szervezetet a beépített klienssel, majd tekintse meg a szervezetek listáját:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Ellenőrizze az adott csomóponton futó S3-átjáró portját. A gyökérútvonal névtelen elérése az S3-szabvány szerint `403 AccessDenied` hibát ad vissza, ami azt jelzi, hogy a hitelesítési lánc már működik:

```sh
curl -i http://127.0.0.1:9000/
```

Miután kiállított egy hozzáférési kulcsot a szervezethez, bármely S3-kompatibilis SDK vagy parancssori eszköz végpontját a `http://127.0.0.1:9000` címre irányíthatja, így ugyanabban a példányban olvashat és írhat objektumokat.

### Helyi fejlesztői környezet összerendezése Compose-szal

Hosszú távú helyi fejlesztéshez ajánlott a `compose.yaml` használata jelszavak, adathangok és egészségügyi ellenőrzések kezelésére:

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

Indítsa el, majd várja meg, amíg az egészségügyi ellenőrzés sikeres lesz:

```sh
docker compose up -d --wait
docker compose ps
```

Ha jelszó nélküli webbázisú kezelőfelületet (pl. pgAdmin 4, DbGate) vagy natív PostgreSQL-összehasonlító környezetet szeretne egyetlen művelettel létrehozni, használhatja közvetlenül a különálló [konténer-telepítési tárhelyet](https://github.com/anydb-run/docker) (belföldi tükör: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klasztertelepítési útmutató

Az egycsomópontos megoldásról klaszterre váltáshoz nem kell képet cserélni vagy külső koordinációs komponenst bevezetni.

Elég minden gazdagépre elkészíteni egy [NestedText](https://nestedtext.org/) konfigurációs könyvtárat, majd azt a `/etc/anydb`-hez csatolni; így háromcsomópontú, magas rendelkezésre állású klaszter indítható el, vagy tovább szétválasztható tároló- és számítási rétegekre.

### Port- és hálózattervezés

A külső portok (`5432`, `9000`, `9187`) mellett a csomópontok közötti QUIC-kommunikáció a `peer_listen` értéktől számított, egymást követő három UDP-portot foglal el (alapértelmezettként `9200`–`9202`).

Telepítés előtt engedélyezze ezt az UDP-port-csoportot a klaszter belső hálózati tűzfalában.

### Első forgatókönyv: háromcsomópontú, szimmetrikus, magas rendelkezésre állású klaszter

Tegyük fel, hogy a három belső hálózati gép címe `10.0.0.1` (1. csomópont), `10.0.0.2` (2. csomópont) és `10.0.0.3` (3. csomópont), amelyek együtt három példányos tanúsítási konszenzust és `2+1` törléskódos objektumtárat alkotnak, így egyetlen csomópont kiesése sem okoz adatvesztést vagy szolgáltatáskimaradást.

Az 1. csomóponton hozza létre a `./conf` konfigurációs könyvtárat, majd írja bele az alábbi négy fájlt:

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

A 2. és 3. csomóponton használja ugyanazt a könyvtárat, de a `node.nt` fájl `node_id` és `peer_listen` értékét rendre `2` / `10.0.0.2:9200` és `3` / `10.0.0.3:9200`-ra módosítsa.

A három gép mindegyikén csatolja a helyi konfigurációs és adatkönyvtárat, majd a gazdagép hálózati módjában indítsa el a konténereket:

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

Miután mindhárom csomópont elindult, ellenőrizze a csomópontok készenléti állapotát és a tanúsítási konszenzus tagjait:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Ekkor bármely csomópont `5432` vagy `9000` portjára írt adatokat a fragmentálás alatti útválasztás és az objektumréteg automatikusan tartósítja a csomópontok között; az alkalmazásrétegben egy hagyományos negyedik rétegű terheléselosztó csatlakoztatható a frontendhez, így egységes külső elérhetőséget biztosítva.

### Második forgatókönyv: szerepkörök szerinti szétválasztás tároló- és számítási rétegre

A szolgáltatás adatforgalmának tovább növekedésével az állapotmegőrző tárolás és az állapotmentes számítási hozzáférési pont külön is telepíthető, így az egyes rétegek függetlenül méretezhetők.

- Különálló, állapotmentes protokollátjáró (pl. 4. csomópont, `10.0.0.4`):

  A `node.nt` fájlban tiltsa le a helyi tárolást és a konszenzust, csak a háttér-klaszterre mutató útvonallistát tartsa meg, és a konfigurációs könyvtárban kizárólag a `pg.nt` vagy `s3.nt` fájlt helyezze el.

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

- Különálló, aszinkron tömörítőcsomópont:

  Alacsony költségű gépen konfigurálja a `compact.nt` fájlt, majd futtassa az `anydbd --roles compact` parancsot vagy az `anydb-compactd` háttérfolyamatot.

  Az LSM-illesztést és a hulladékgyűjtést az online lekérdezéseket kiszolgáló csomópontokról szüntesse meg.

- Adatközpontok közötti, kétirányú TLS-megerősítés:

  Csomópontok közötti internetes kommunikáció esetén a `node.nt` `tls` szakaszában kötelező az `peer_ca_cert`, `peer_cert` és `peer_key` teljes konfigurációja, hogy engedélyezhető legyen a csomópontok közötti QUIC-kommunikáció kétirányú hitelesítése és titkosítása.

- Linux nyers NVMe közvetlen írás:

  A termelési tárolócsomópontok a `obj.nt` `nvme_li` szakaszában megadhatják a nyers blokkeszközök elérési útját.

  Egy üres nyers lemez első inicializálásakor az `--roles obj --init-raw-cluster <32 bites hexadecimális klaszterazonosító> --init-raw-device <főeszközszám:mellékeszközszám:bájtszám>` paranccsal kell kifejezetten jóváhagyni az eszköz azonosítását, hogy elkerülhető legyen a rendszerlemez véletlen felírása.

### Konfigurációs elemek gyorsreferenciája

A `node.nt` gyakran használt mezőinek ismertetője:

- `node_id`: a klaszteren belüli, egyedi csomópontazonosító.
- `worker_core_cnt`: a munkamagok száma; a rendszer minden munkamaghoz külön eseményciklust rendeli, és további infrastruktúramagokat tartalékolt a háttérben futó visszanyerési és változási folyamathoz.
- `pin_cpu_li`: opcionális CPU-mag kötési lista (pl. `1,2,3,4`), amely a termelési környezetben a magok közötti elkülönítésre szolgál.
- `keyspace_prefix`: az összes motor által megosztott kulcstér logikai előtagja.
- `data_dir`: a helyi objektumszegmensek és könyvtármetadatok lemezre mentésének elérési útja.
- `admin_listen`: az egészségügyi ellenőrzés, a figyelési mérőszámok és a kezelési felület figyelési címe.
- `peer_listen`: a csomópontok közötti QUIC-belsőcsatorna figyelési címe.
- `consensus`: a klaszterazonosító `cluster_id`, a konszenzus tagjainak listája `consensus_peer_li`, a seed-címek listája `seed_li`, a tanúk listája `witness_li` és a kezdeti fragmentumszám `shard_count`.
- `tls`: az ügyfél és a csomópontok közötti kommunikáció biztonsági konfigurációja, amely tartalmazza a `mode` értéket (`disabled`, `allow`, `require`), a `cert` és `key` fájlokat, valamint a csomópontok közötti kétirányú hitelesítéshez szükséges `peer_ca_cert`, `peer_cert` és `peer_key` fájlokat.
- Opcionális szerepkörfájlok: ugyanabban a könyvtárban szükség szerint hozzáadhatók vagy eltávolíthatók az `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` és `mail.nt` fájlok.

## Forráskódból történő összeállítás

Ha a bináris méretét szerepkörönként szeretné csökkenteni, vagy részt venne a magfejlesztésben, a fő tárhely gyökérkönyvtárában inicializálhatja és összeállíthatja a projektet:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Példa szerepkörök szerinti különálló összeállításra:

```sh
# Csak a tárolási alapot állítsuk össze (objektumok, kulcs-érték tároló, konszenzus és tömörítés)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Csak a PostgreSQL- és S3-átjárót állítsuk össze
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Monorepo munkaterület-validálás, modulonkénti tesztelés és offline build útmutatás, lásd [Monorepo build és tesztelés](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Kapcsolódó tárolók és további olvasnivalók

- [Docker Hub hivatalos képei](https://hub.docker.com/r/anydb/anydb): Linux AMD64 és ARM64 architektúrákra előre készített képek.
- [Konténer-orchestráció és egygombos fejlesztői környezet](https://github.com/anydb-run/docker): egygépes és kettős adatbázisú fejlesztői orchestráció, natív PostgreSQL referenciakörnyezet és webes konzol.
- [Kompatibilitási tesztkészlet](https://atomgit.com/anydb/compat): valódi driverekre és nyílt forráskódú alkalmazásokra szóló végponttól végpontig terjedő kompatibilitásellenőrzés.
- [Teljesítménymértéki munkaterület](https://atomgit.com/anydb/bench): YCSB, TPC-H és objektumtárhely kevert terhelésű referenciamérések.
