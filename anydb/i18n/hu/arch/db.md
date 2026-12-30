# Relációs adatbázisréteg

Az objektumtárolási réteg fölé egy, a PostgreSQL-gel natívan kompatibilis, elosztott relációs adatbázist építünk, amely egyszerre kínál könnyű, egygépes működést és horizontális skálázhatóságot.

## PostgreSQL-kompatibilitás

- Natív protokoll- és ökoszisztéma-kompatibilitás:

  Közvetlenül kompatibilis a PostgreSQL vonali protokolljával, így a `psql` és a különböző nyelvek meglévő illesztőprogramjai problémamentesen csatlakozhatnak hozzá, az alkalmazási kód módosítása nélkül.

  Támogatja a teljes tranzakciókezelést, a lekérdezésoptimalizálást, az online sémamódosítást és a logikai replikációt; önálló elsődleges adatbázisként való futtatás mellett előfizethető egy meglévő PostgreSQL logikai replikációs streamjére is, például biztonsági mentéshez, csak-olvasós forgalomelosztáshoz vagy zökkenőmentes migrációhoz.

- Készre csomagolt, beépített bővítmények:

  A következő, gyakran használt PostgreSQL-bővítményeket Rust nyelven újraírtuk, és közvetlenül az adatbázismotorba építettük, így nincs szükség külső dinamikus könyvtárak telepítésére; a `CREATE EXTENSION` parancs végrehajtásával azonnal aktiválhatók:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorok tárolása és hasonlósági keresés, az intelligens ügynökök memóriájához és szemantikai kereséséhez.
  - [pg_cron](https://github.com/citusdata/pg_cron): Adatbázisba épített ütemezett feladatok `cron`-módban történő támogatása; szabványos Cron-szintaxissal végrehajtható SQL-időzítés.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigrammal alapozott, közelítő szöveg- és hasonlósági keresés.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gyakran használt titkosítási és visszafejtési műveletek, például hashelés, titkosítás és jelszó-összegzés.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Több szabványos formátumban globálisan egyedi azonosítók (UUID-k) generálása.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Kis- és nagybetűket figyelmen kívül hagyó karakterlánc-típus, amelyet gyakran e-mail-címekhez és felhasználónevekhez használnak.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Többnyelvű karakterek ékezetjeinek eltávolítása az egységes keresés elősegítésére.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Karakterláncok editálási távolságának és kiejtésbeli hasonlóságának kiszámítása.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Könnyű kulcs-érték-párok tárolása egyetlen oszlopon belül.

  Ezenkívül az adatbázismotor natívan támogatja a kínai és többnyelvű teljes szöveges keresést, valamint natív C-bővítmény-kompatibilitási réteget is biztosít, amellyel szükség szerint külső PostgreSQL-bővítmények tölthetők be.

## Objektumtárolásra épülő kulcs-érték motor

- Objektumtárolásra épülő elosztott motor (lásd: [SlateDB](https://github.com/slatedb/slatedb)):

  A hagyományos adatbázisok a táblákat és indexeket közvetlenül helyi fájlok sorozataként írják le, így korlátozottak az egy gép tárolókapacitása és a fájlkezelők száma.

  Az AnyDB a [SlateDB](https://github.com/slatedb/slatedb) megközelítését követve közvetlenül az objektumtárolási rétegre építi elosztott LSM-motorját: az írt adatok először az előzetes naplóba kerülnek, majd a lemezre írás után változatlan, rendezett adagfájlokká és verziólistákká alakulnak, amelyek végül mind az objektumtárolási rétegben maradnak.

  A hagyományos, három példányos elosztott adatbázisokkal szemben – amelyek három, egymást másoló példányt tárolnak, majd mindegyiket külön-külön egyesítik – az objektumtárolásra közvetlenül épülő megoldás természetesen örökli az erasure kódolás és az átlátszó tömörítés előnyeit. A lemezhasználat több mint felével csökken, és megszűnik a több példány szükségtelen egyesítéséből eredő további írási és számítási pazarlás is.

  A háttérben futó adagfájl-egyesítést és hulladékgyűjtést csak egyszer kell végrehajtani; emellett ezek a műveletek külön, `anydb-compactd` elnevezésű folyamatra bonthatók, amely olcsó gépeken futva aszinkronosan végezheti el a feladatokat, anélkül, hogy elvenné az online lekérdezések CPU- és lemez-sávszélességét.

- Az objektumtároló és az adatbázismotor egyesítése megszünteti a távoli hívások terheit:

  A piacon elérhető „adatbázis plusz felhőbeli objektumtároló" megoldásoknál minden naplóbejegyzés lemezre írása vagy hideg adatok visszaolvasása során HTTPS-hívást kell indítani a külső S3-szolgáltatás felé. A domain-felbontás, a titkosított kapcsolatteremtés, az aláíráson alapuló hitelesítés és az átjáró általi továbbítás miatt egyetlen kérés általában 10–50 millimásodpercet vesz igénybe, a hosszabb végértékek pedig gyakran elérhetik az 50–150 millimásodpercet vagy annál is többet; a nagy frekvenciájú írások emellett jelentős API-hívási költségeket is generálnak.

  Az AnyDB az objektumtárolót és az adatbázismotort egyetlen rendszerbe integrálta, így teljesen megkerüli a külső S3-átjáró útvonalát:

  Egyetlen gépen vagy számítási és tárolási feladatokat vegyesen végző csomóponton az adatbázismotor ugyanazon a folyamaton belül közvetlenül hívja meg az objektumtárolási réteget. Nincs hálózati sorozatba rendezési költség, a műveletek közvetlenül a helyi NVMe-meghajtón futnak, így egy teljes oda-vissza művelet 0,1–0,5 millimásodpercet vesz igénybe.

  Többcsomópontú klaszterben, gépeken átívelő olvasás és írás esetén is könnyű QUIC bináris, hosszú életű kapcsolaton keresztül közvetlenül kommunikálnak a csomópontok. A belső hálózaton alapértelmezés szerint titkosítás nélkül, CRC32C-ellenőrzéssel történik a közvetlen továbbítás, míg a nyilvános interneten igény szerint kétirányú TLS-titkosítás és -hitelesítés kapcsolható be; helyi hálózaton egy oda-vissza művelet általában 0,5–2 millimásodpercet vesz igénybe.

  Összességében a külső felhőbeli objektumtárolóra épülő architektúrához képest az AnyDB a tranzakciós naplók szinkronizált lemezre írásának és a hideg lekérdezések adatvisszaolvasásának két kulcsfontosságú útvonalán általában 10–50-szer csökkenti a késleltetést – több tíz millimásodpercről szubmillimásodperces vagy 1–2 millimásodperces értékekre –, miközben teljesen megszünteti a külső objektumtároló használatonkénti díjait.

  Egy 8-magos YCSB-benchmarkon végzett tényleges mérés során az end-to-end SQL-pontlekérdezések medián késleltetése körülbelül 0,13 millimásodperc, a vegyes olvasási-írási terhelés esetén pedig körülbelül 0,86 millimásodperc; a teljes válaszidő közelíti a helyi adatbázisok szintjét.

## Kétszintű hibrid gyorsítótár és igény szerinti hideg betöltés

- Memória és helyi lemez kétszintű hibrid gyorsítótára (lásd: [foyer](https://github.com/foyer-rs/foyer)):

  Az objektumtároló alacsony költségének és végtelen kapacitásának, valamint a helyi adatbázisok alacsony késleltetésének együttes kihasználása érdekében az adatbázismotor a [foyer](https://github.com/foyer-rs/foyer) megközelítését követve minden mag számára zárolásmentes, kétszintű hibrid gyorsítótárat valósít meg.

  Az első szint memóriában futó `S3-FIFO` gyorsítótár, a második szint pedig helyi NVMe-meghajtón lévő területi gyorsítótár. Egy frekvenciaszűrő csak az ismételten hozzáférített, forró adagblokkokat menti lemezre, így az alkalmi, nagy táblákra irányuló szkennelések nem üríthetik ki a forró gyorsítótárat.

  A ugyanahhoz az adagblokkhoz érkező egyidejű adatvisszaolvasási kérések automatikusan egyesülnek és deduplikálódnak, megelőzve, hogy a forró blokkok kiesése gyorsítótár-összeomlást okozzon.

- Finom szemléletű, igény szerinti hideg betöltés:

  Amikor egy hideg lekérdezés nem talál adatot a gyorsítótárban, nem szükséges a teljes adagfájl letöltése.

  A pontszerű lekérdezés alapértelmezés szerint 16 KB-os adatblokkokkal (4 KB és 64 KB között állítható) végzi a pontos tartományú lekérést; amikor először olvassa egy hideg fájl végét, 64 KB-os egységben, egyesítve hozza vissza az indexet és a szűrőt.

  A tartományos beolvasás az egymás melletti blokkokat automatikusan legfeljebb 1 MB-os folyamatos olvasássá vonja össze, így egyensúlyt teremt a hidegindítási késleltetés és a szekvenciális áteresztőképesség között.

## Állapotmentes számítás és tartósítási garancia

- A számítási réteg állapotmentes, bármikor bővíthető vagy csökkenthető, meghibásodás esetén sem jelent terhet:

  A kapcsolatokért és a lekérdezések végrehajtásáért felelős SQL-kapu teljesen állapotmentes: helyileg semmilyen tartós adatot nem tárol, ezért a forgalom függvényében bármikor növelhető vagy csökkenthető a csomópontok száma.

  A partíciók olvasását és írását végrehajtó kulcs-érték számítási csomópontok szintén nem támaszkodnak helyi lemezre a mérvadó adatok tárolásához: a memóriában lévő íráspuffer és a kétszintű gyorsítótár csupán bármikor eldobható gyorsítóréteg; a csomópontok kizárólag lízingelt kizárólagos joggal szolgálják a partíciókat.

  Bármely számítási csomópont váratlan áramkimaradása, leállítása vagy közvetlen kivezetése esetén nincs szükség kézi helyreállításra vagy a helyi lemezről történő másolásra.

  Amikor a régi csomópont lízingje lejár (alapértelmezett 15 másodperc, igény szerint konfigurálható), vagy a csomópont önként leáll és átadja a feladatokat, a kluster többi csomópontja automatikusan átveszi a partíciókat: előbb az objektáttárolási rétegen atomikusan növeli az éraszámmal a zárat, így közvetlenül elutasítja a régi csomóponttól esetlegesen maradt késett írásokat, megakadályozva az agyhasadást; majd az objektáttárolásból beolvassa a legfrissebb listát és újra lejátsza a lemezre még nem írt naplóbejegyzéseket, így gyorsan helyreállítható a szolgáltatás.

- Tartósítási garancia (a beküldött tranzakciók elvesztésének kizárása):

  A relációs adatbázis minden tranzakciójának beküldése – akárcsak egyetlen partíción belüli, akár több partícióra kiterjedő – kötelezően a szinkron csoportos beküldési útvonalon keresztül történik: az egyidejű tranzakciók előírt naplóbejegyzéseit kötegeli, és csak akkor adja vissza az ügyfélnek a beküldés sikerét, miután a tartós írás az objektáttárolási rétegben megtörtént és a visszaigazolás megérkezett.

  Többcsomópontú klusterben a naplóbejegyzések az alrétegi többgépes redundáns lemezírás során haladnak át; amennyiben az ügyfél sikeres `COMMIT`-t kap, még ha a számítási csomópont a következő milliszekundumben le is kapcsol, a beküldött adatok semmiképpen nem vesznek el (nulla adatvesztés), a be nem küldött tranzakciók pedig a hibahelyreállítás után automatikusan visszavonásra kerülnek.

  Az alsórétegű kulcs-érték motor opcionális aszinkron tömeges lemezírási módot is fenntart, amelyet azokra a gyorsítótár-alapú esetekre lehet igény szerint használni, amelyekben a rendkívül rövid időablakban bekövetkező adatvesztés elfogadható és a maximális áteresztőképesség a cél; a szabványos SQL-tranzakciók alapértelmezés szerint szigorúan garantálják a szinkron lemezírást.

## Elosztott tranzakciók megvalósítása

- Központi időszinkronizálás nélküli, többverziós pillanatképek:

  Az AnyDB nem támaszkodik különálló központi időszinkronizáló szerverre, így elkerülhető a központi egység szűk keresztmetszete és a csomópontok közötti időbélyeg-lekérés további oda-vissza kommunikációja.

  Minden csomópont hibrid logikai órát (HLC) használ a globálisan monoton növekvő verzióidőbélyegek generálására; az összes adatot kulcs és időbélyeg alapján több verzióban tárolja, az olvasási kérések pedig közvetlenül a megfelelő pillanatképi verziót olvassák be, így az olvasás és az írás nem akadályozza egymást.

- Helyi íráspuffer és könnyű mentési pontok:

  A tranzakció végrehajtása közbeni módosítások először a helyi felülíró rétegben pufferelődnek, így a beküldés előtt nem szennyezik az alrétegi tárolást.

  A beágyazott `SAVEPOINT` és a részleges visszavonás csak az adott altranzakció által módosított kulcsokat vonja vissza; a költség arányos az altranzakció módosításainak mennyiségével, így összetett üzleti logikákhoz és hibakezeléshez egyaránt alkalmas.

- Egyetlen partícióra korlátozott, koordináció nélküli gyors útvonal:

  A legtöbb egyetlen adatbázisra vagy egyetlen partícióra vonatkozó tranzakció nem igényli a bonyolult kétfázisú beküldés elindítását.

  Ha a beküldéskor minden módosítás ugyanabba a partícióba esik, a motor közvetlenül, a partíción belül sorozatosan ellenőrzi az írási ütközéseket és az előfeltételeket; egyetlen szinkron csoportos beküldéssel beírja a naplóba és atomikusan érvényesíti az eredményt – további tranzakciós állapot rögzítése vagy csomópontok közötti koordinációs költség nélkül.

- Több partícióra kiterjedő, igény szerinti kétfázisú beküldés:

  Amikor egy tranzakció egyszerre több partíciót módosít, automatikusan kétfázisú beküldésre vált, amely a főkulcsot használja egyetlen atomi beküldési pontként:

  Első fázis (előkészítés): egyidejűleg minden érintett partícióba tartós szándékkulcsokat (a főkulcs helyét és lejárati idejét rögzítve) és függőben lévő rekordokat ír, majd szinkronban lemezre menti; ha bármelyik partíció ütközést észlel, azonnal megszakítja és törli a szándékkulcsokat.

  Második fázis (a főkulcs atomi beküldése): a főkulcsot tartalmazó partícióba beírja a beküldött állapotot és a beküldés időbélyegét, majd szinkronban lemezre menti. Amint ez a lépés sikeres, az egész elosztott tranzakció atomikusan érvényessé válik; még ha a koordináló csomópont ebben a pillanatban össze is omlik, a később maradt szándékkulcsokra bukkant kérések automatikusan lekérdezik a főkulcs állapotát, és vagy folytatják a beküldést, vagy törlik a lejárt kulcsokat.

  Harmadik fázis (a másodlagos partíciók érvényesítése): egyidejűleg a többi érintett partíció szándékkulcsait hivatalos adateverziókká alakítja, és letörli a kulcsnyilvántartásokat.

- Teljes izolációs szintek és pesszimista sorzárak:

  Natívan támogatja a PostgreSQL szabványos `READ COMMITTED` (alapértelmezett: minden utasítás a legfrissebb beküldött pillanatképet olvassa), `REPEATABLE READ` (tranzakciószintű pillanatképi izoláció) és elosztott `SERIALIZABLE` (a beküldéskor ellenőrzi az olvasott halmazt és az állítások éráját, megelőzve az írási ferdeséget) izolációs szinteket.

  Egyidejűleg a `SELECT ... FOR UPDATE` és a `FOR SHARE` pesszimista sorzárakat is támogatja: nagy versenyintenzitású forrósorok frissítése esetén közvetlenül sorba állítják a zárolási kéréseket, így elkerülhető az optimista újrapróbálkozás felesleges ciklusozása.

## Végtelen adatbázisok és végtelen táblák

A natív PostgreSQL minden adatbázis- vagy táblakreáláskor új könyvtárat és több fizikai fájlt hoz létre a fájlrendszerben, valamint lemásolja a rendszerkönyvtárakat; ez több megabájtnyi tárhelyet, jelentős állandó memóriát és fájlemezkezelőt foglal el, és tízezer darab felett már összeomlaszthatja a csomópontot.

Az AnyDB-ben minden szervezet, adatbázis és tábla csupán egy egységes, rendezett kulcstér könnyű, számozott előtagja; az összes soradat, index és rendszerkönyvtár egységes kulcs-érték kódolással kerül tárolásra.

Adatbázis- és táblakreáláskor nem jönnek létre fizikai fájlok, nem kerül kiosztásra különálló folyamat vagy rögzített memóriapool: egy üres szervezet vagy adatbázis létrehozása mindössze körülbelül 1 KB metaadatot jelent a lemezen; egy üres tábla létrehozása pedig csupán néhány száz bájt táblastruktúra-metaadatot.

A futásidőbeli metaadatok és adagtömbök igény szerint töltődnek be, az üresen maradtak pedig automatikusan kikerülnek a memóriából. Még ha a klusterben több millió, az intelligens ügynökök által létrehozott, hosszú ideje inaktív adatbázis és tábla is található, kérés hiányában a memóriaigény szinte nulla; kérés érkezésekor azonnal reagál, és üzleti csúcsforgalom esetén ugyanaz az alrétegi partíciós mechanizmus automatikusan vízszintesen bővíti a rendszert.

## Hogyan osztják meg a PostgreSQL és a Valkey az alrétegi képességeket

A PostgreSQL és a Valkey különböző ügyfél-protokollokat használ, ugyanakkor közös bérlői könyvtárat, tranzakciós tárolást és felhasználási összesítési mechanizmust alkalmaznak. A két rendszer adatait kulcselőkötésekkel elkülönítik, így az alkalmazásoknak nem kell minden bérlőhöz külön Valkey-példányt üzembe helyezniük.

A rendszergazda a PostgreSQL-ben az `anydb.valkey_enable()` meghívásával aktiválja az erőforrást, majd a csakolvasási rendszerleíró táblákon keresztül lekérdezi a jogosultságokat és a replikációs beállításokat. Az alkalmazás a Valkey portján keresztül olvas és ír kulcs-érték párokat, a szkriptben szereplő parancsok pedig ugyanazt a tranzakciót használják fel.

A MariaDB- és Oracle-protokollok tervezési szakaszban vannak.

## Következő lépés

- [Függvény-futamkörnyezet és bővítményszolgáltatások](./runtime.md): Ismerje meg a ugyanabban a folyamatban futó szerver nélküli függvényeket, az időzített feladatokat és a webhely háttérinfrastruktúráját.
- [PostgreSQL aktiválása és jogosultságkezelése](../pg/provision.md): Hozzon létre szervezeteket, adatbázisokat és szerepköröket, valamint engedélyezze a beépített bővítményeket.
- [Csatlakozás és mindennapi használat](../pg/usage.md): Használja a `psql`-t, a nyelvi illesztőprogramokat, a vektoros keresést, az időzített feladatokat és a számlázási lekérdezéseket.
- [Valkey aktiválása és engedélyezése](../valkey/provision.md)
- [Éles klaszterek](../deploy/cluster.md): Helyezzen üzembe háromcsomópontú, magas rendelkezésre állású vagy a tárolást és a számítást szétválasztó klasztereket.
