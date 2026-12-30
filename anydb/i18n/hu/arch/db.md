# Relációs adatbázis-réteg

A objektumtárolási réteg felett egy natívan PostgreSQL-kompatibilis, elosztott relációs adatbázist építünk fel, amely egyszerre kínál könnyű, egygépes működést és horizontális skálázhatóságot.

## PostgreSQL-kompatibilitás

- Natív protokoll- és ökoszisztéma-kompatibilitás:

  Közvetlenül kompatibilis a PostgreSQL vezetékes protokollal; a `psql` és a különböző nyelvek meglévő vezérlőprogramjai (driver) segítségével zökkenőmentesen csatlakoztatható, anélkül, hogy az üzleti kódot át kelljen írni.

  Teljes transzakciókezelést, lekérdezés-optimalizálást, online sémamódosítást és logikai replikációt támogat; nemcsak önálló primárként működik, hanem meglévő PostgreSQL logikai replikációs streameket is előfizethet tartalékolásra, csak-olvasású terheléselosztásra vagy sima migrálásra.

- Azonnal használható beépített kiegészítők:

  Az alábbi, gyakran használt PostgreSQL-kiegészítőket Rustban írtuk újra; közvetlenül a motorba építve, külső dinamikus könyvtárak telepítése nélkül, a `CREATE EXTENSION` parancs futtatásával azonnal engedélyezhetők:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorok tárolása és hasonlósági keresés, az intelligens ügynökök memóriájához és szemantikai kereséshez.
  - [pg_cron](https://github.com/citusdata/pg_cron): Beépített adatbázis-időzített feladatok, amelyek szabványos Cron-szintaxissal hajtanak végre rendszeres SQL-műveleteket.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigrámák alapú, laza szövegillesztés és hasonlósági keresés.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gyakori titkosítási és visszafejtési műveletek, például hashelés, titkosítás és jelszó-összegzés.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Több szabványos formátumú, globálisan egyedi UUID-ek generálása.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Kis- és nagybetűket figyelmen kívül hagyó karakterlánc-típus, amelyet gyakran e-mail-címek és felhasználónevek kezelésére használnak.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Ékezetes jelek eltávolítása több nyelven, az egységes keresés elősegítésére.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Karakterláncok editálási távolságának és kiejtésbeli hasonlóságának kiszámítása.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Könnyű kulcs-érték-párok tárolása egyetlen oszlopon belül.

  Emellett a motor natívan támogatja a kínai és többnyelvű teljesszöves keresést, valamint natív C kiegészítő-kompatibilitási réteget biztosít, amellyel szükség szerint tölthetők be külső PostgreSQL-kiegészítők.

## Objektumtárolásra épülő kulcs-érték motor

- Objektumtárolásra épülő elosztott motor (lásd: [SlateDB](https://github.com/slatedb/slatedb)):

  A hagyományos adatbázisok közvetlenül helyi fájlokként írják a táblákat és indexeket, amelyek a csomópont kapacitásán és a fáyllajtok számán keresztül korlátozottak.

  Az AnyDB a [SlateDB](https://github.com/slatedb/slatedb) megközelítését követve az elosztott LSM motort közvetlenül az objektumtároló rétegre építi: a feliratások először az előre írt naplóba (WAL) kerülnek, az adatok diszkre írása után változhatatlan, rendezett adatfájlokká és verziós manifesztummá alakulnak, amelyek mind az objektumtároló rétegben oszlanak szét.

  A hagyományos hárompéldányos elosztott adatbázisokhoz (ahol az adat három példányban tárolódik, és mindegyik példány külön-külön hajt végre fúziót) képest a közvetlen objektumtároló rétegre írás természetes módon örököli a hibajavító kódolás és a átlátható tömörítés előnyeit: a lemezhasználat több mint feledével csökken, és megszűnik a többpéldányos redundáns fúzió okozta felesleges írás és számítási erőforrás-pazarlás.

  A háttérben végzett adatfájl-egyesítés és szemétgyűjtés mindössze egyszerre fut, és ki is szedhető egy külön `anydb-compactd` folyamatba, amelyet olcsó gépekre telepítve aszinkron módban végez el, anélkül, hogy az online lekérdezések CPU- és lemez-sávszélességét szennyezné.

- Objektumtárolás és adatbázis-motor összeolvasztása, a távoli hívások költségének elhagyása:

  A piacon terjedt „adatbázis + felhőalapú objektumtárolás" megoldásoknál minden naplóírás és hideg adat betöltése esetén HTTPS-en keresztül kell elérni a külső S3-szolgáltatást, amelynek útja átmegy a doménmegoldáson, a titkosított kézenfogáson, az aláírás-alapú hitelesítésen és a gateway-en való továbbításon. Egyetlen kérés általában 10–50 ms-ot vesz igénybe, a hosszú farok gyakran 50–150 ms fölé nyúl, a magas írási sűrűség pedig jelentős API-hívási díjat generál.

  Az AnyDB az objektumtárolást és az adatbázis-motort egyetlen rendszerbe ötvözi, ezzel teljes mértékben megkerülve a külső S3-gateway útvonalat:

  Egyetlen csomóponton vagy kevert tárolás–számítás-csomóponton a motor ugyanazon a folyamaton belül közvetlenül hívja az objektumtároló réteget, nulla hálózati sorosítási költséggel, közvetlen helyi NVMe-olvasásra és -írásra; egyetlen oda-visszaút 0,1–0,5 ms nagyságrendű.

  Többcsomópontos klaszterekben, még csomópontok közötti írások és olvasások esetén is a csomópontok közvetlenül, könnyűsúlyú QUIC bináris hosszú kapcsolaton kommunikálnak (belső hálózaton alapértelmezetten titkosítatlan közvetlen továbbítás CRC32C-ellenőrzéssel, nyilvános hálózaton igény esetén kétrányú TLS-titkosított hitelesítéssel); a helyi hálózaton egy oda-visszaút jellemzően 0,5–2 ms körüli.

  Átfogó becslés alapján a külső felhőalapú objektumtárolós architektúrához képest az AnyDB a transzakcionális napló szinkron lemezre írásánál és a hideg lekérdezés forrásból való betöltésénél, a két kritikus útvonalon jellemzően 10–50-szeres csökkenést ér el a késleltetésben (több tíz ms-ról szubmillisekunderre vagy 1–2 ms-re), miközben teljesen elkerüli a külső objektumtároló kérésenkénti díját.

  8 magos YCSB benchmark teszten az end-to-end SQL pontlekérdezés medián késleltetése kb. 0,13 ms, az olvasás–írás kevert terhelésnél kb. 0,86 ms; az összhálózati válaszidő a helyi adatbázis szintjéhez közelít.

## Kétszintű hibrid gyorsítótár és igény szerinti hideg betöltés

- Memória + helyi lemez két szintű hibrid cache (lásd: [foyer](https://github.com/foyer-rs/foyer)):

  Annak érdekében, hogy az objektumtárolás alacsony költsége és korlátlan kapacitása mellett helyi adatbázisszerű alacsony késleltetést is érjünk el, a motor a [foyer](https://github.com/foyer-rs/foyer) megközelítését követve magonként záratmentes (lock-free) két szintű hibrid cachet valósít meg.

  Az első szint a memóriában tárolt `S3-FIFO` cachet használja, a második a helyi NVMe zónás lemezre épülő cachet; a gyakoriságszűrő révén csak a többször is hozzáférthető forró adatblokkok kerülnek lemezre, így egy esetleges nagy táblájú lekeresés nem mossa ki a forró cachet.

  Az ugyanazon adatblokkra érkező párhuzamos forrás-betöltési kéréseket automatikusan összevonja és deduplikálja a rendszer, így megakadályozza, hogy egy forró pont érvénytelenné válása cache-áttörést okozzon.

- Finomszemcséjű, igényalapú hideg olvasás:

  Amikor a hideg lekérdezés nem talál cache-ben, nem kell az egész adatfájlt letölteni.

  A pontlekérdezés az alapértelmezett 16 KB-os adatblokkok szerint (4–64 KB között állítható) pontos tartományt húz le; a hideg fájl végét első olvasáskor 64 KB-os egybevonott letöltéssel hozza vissza az indexet és a szűrőt.

  A tartomány-keresés automatikusan összevonja a szomszédos blokkokat maximum 1 MB-os folytonos olvasássá, egyensúlyt teremtve a hideg indítás késleltetése és a szekvenciális átviteli kapacitás között.

## Állapotmentes számítás és kitartósági garancia

- A számítási réteg állapotmentes: bármikor skálázható fel és le, a kiesés terhet nem ró.

  A kapcsolatok és lekérdezések végrehajtásáért felelős SQL-kapu teljesen állapotmentes: helyben nem tárol tartós adatokat, és a forgalom alapján bármikor növelheti vagy csökkentheti a csomópontok számát.

  A shardolvasási- és -írási kulcs-érték számítási csomópontok szintén nem helyi lemezre támaszkodnak a hiteles adatok tárolásához: a memóriaíró puffer és a kétszintű gyorsítótár mind bármikor eldobható gyorsítási rétegek; a csomópontok kizáróan lízingalapú exkluzív joggal látják el a shardeket.

  Bármely számítási csomópont váratlan áramkiesése, processztörlése vagy közvetlen kivezetése esetén sem szükséges kézi mentés vagy helyi lemez másolása.

  A régi csomópont lízingjának lejárta (alapértelmezetten 15 mp, testre szabható) vagy az aktív leállás utáni átadás után a klüster többi csomópontja automatikusan átvállalja a shardeket: először az objektumtároló rétegben atomi módon növeli az epochaszámot, kerítést (fence) állítva fel, amely közvetlenül elutasítja a régi csomópont esetleges késleltetett írásait az agyfelezés megelőzésére; ezután az objektumtárolóból beolvassa a legfrissebb jegyzéket és újra futtatja a ki nem írt naplóbejegyzéseket, így gyorsan helyreállítja a szolgáltatást.

- Tartóssággarancia (commit-elt transactionoknál nulla adatvesztés):

  A relációs adatbázis minden transaction commit-je – legyen az single-shard vagy cross-shard – kötelezően a szinkron csoportos commit útvonalon történik: a több egyidejű transaction WAL-jeit batchbe összevonják, és csak akkor adják vissza a klienst a commit sikerét, miután a tartós írás az objektumtároló rétegben lezárult és visszaigazolást kaptak.

  Többcsomópontos klüsterben a napló az alapszintű, több gépes redundáns kiíráson halad; amint a kliens `COMMIT` sikert kap, még ha a számítási csomópont azonnal ezután áramot is veszít, a commit-elt adatok soha nem vesznek el (nulla adatvesztés), a commit-elt transactionok pedig a hiba utáni helyreállításkor automatikusan rollback-lik.

  Az alapszintű kulcs-érték motor opcionális aszinkron batch kiírási módot is megőriz, amelyet a rendkívül rövid ablakban adatvesztést tűrő, maximális throughputot célzó cache-forgatókönyvek igény szerint választhatnak; a standard SQL transactionok alapértelmezetten szigorú szinkron kiírást garantálnak.

## Disztributált transaction megvalósítása

- Központi időszinkronizáció és többverziós snapshotok nélkül:

  Az AnyDB nem függ egy önálló központi időszerverről, elkerülve ezzel a központi single-point bottlenecket és a csomópontok közötti timestamp-szerzés miatt szükséges extrálandó körutakat.

  Minden csomópont hybrid logical clock (HLC) alapján generál globálisan monoton növekvő verzió timestamp-eket; az összes adat kulcs + timestamp alapján többverziósan tárolódik. Az olvasási kérések közvetlenül a megfelelő snapshot verziót olvassák, olvasás és írás nem akadályozza egymást.

- Helyi írópuffer és könnyűsúlyú savepoint-ek:

  A transaction végrehajtása során a módosítások először a helyi overlay-ben pufferbe kerülnek; commit előtt az alapszintű tároló érintetlen marad.

  A nested `SAVEPOINT` és a lokális rollback csak annak az altransactionnak a saját maga által módosított kulcsait vonja vissza; a költsége az altransaction módosításainak mértékével arányos, így jól illik a komplex üzleti logikához és a kivételekezeléshez.

- Single-shard, koordináció nélküli gyorsút:

  A single-database vagy single-shard transactionok túlnyomó többsége nem igényel komplex two-phase commit indítását.

  Commitkor, ha minden módosítás egyetlen shardon belül történik, a motor sorban validálja az írási konfliktusokat és az előfeltételeket a shardon belül; egyetlen szinkron csoportos commit írás a naplóba atomikusan hatályba lép, nincs extra transaction-állapot-nyilvántartás, és nincs cross-node koordinációs költség sem.

- Cross-shard igény szerinti two-phase commit:

  Amikor egy transaction egyszerre több shardot módosít, automatikusan two-phase commitre eskalálódik, ahol a primary key a egyetlen atomi commit pont:

  1. fázis (prepare): párhuzamosan az összes résztvevő shardra tartós intent lockokat (a primary key helye és lejárati ideje rögzítéssel) és pending rekordokat ír, szinkron kiírással; ha bármely shard konfliktust detektál, azonnal abort-ol és feloldja az intent lockokat.

  2. fázis (primary key atomi commit): a primary keyt tartalmazó shardra írja a commit-elt állapotot és a commit timestamp-ot, szinkron kiírással. Amint ez a lépés sikeres, az egész disztributált transaction atomikusan hatályba lép; még akkor is, ha a koordináló csomópont ekkor lezuhan, a későbbi, maradvány intent lockot olvasó kérések automatikusan lekérdezik a primary key állapotát, továbbítják a commitet vagy feloldják a lejárt lockokat.

  3. fázis (követő shard-ek hatályba lépése): párhuzamosan az egyéb résztvevő shard-eken az intent lockokat formális adatverzióvá konvertálja, és feloldja a lock rekordokat.

- Teljes izolációs szintek és peszszimista row lock-ek:

  Natívan támogatja a PostgreSQL standard `READ COMMITTED` (alapértelmezett; minden statement a legfrissebb commit-elt snapshot-ot olvassa), `REPEATABLE READ` (transaction-szintű snapshot izoláció) és disztributált `SERIALIZABLE` (commitkor read-set és predicate epoch validáció, write-skew megelőzés) izolációs szintjeit.

  Támogatja a `SELECT ... FOR UPDATE` és `FOR SHARE` peszszimista row lockokat is: a magas konkurenciájú hot row frissítések közvetlenül sort állnak lockra, elkerülve az optimista retry pörgetését.

## Korlátlan adatbázisok és táblák

A natív PostgreSQL minden adatbázis- vagy táblalétrehozásnál új könyvtárat, több fizikai fájlt és rendszerkatalógus-másolatot kell létrehoznia a fájlrendszerben, ami több MB lemezterületet és jelentős részenlevő memóriát, valamint fájl-kezelőt foglal el; tízezer tábla létrehozása már túlterheli a csomópontot.

Az AnyDB-ben minden organization, adatbázis és tábla mindössze egy könnyűsúlyú számozott prefix az egységes, rendezett key space-ben; az összes soradat, index és rendszerkatalógus egységes key-value kódolással tárolódik.

Adatbázis- és táblalétrehozás nem hoz létre fizikai fájlokat, nem oszt ki külön processzust vagy fix memóriapoolt: egy új üres organization vagy adatbázis létrehozása lemezen mindössze ~1 KB metadata-t jelent; egy új üres tábla mindössze néhány száz byte táblaszerkezet-metadata-t.

A futásidő metadata és data block-ek igény szerint betöltődnek, inaktivitás esetén automatikusan kiesnek. Még akkor is, ha a klüsterben milliószámra vannak ügynökök által létrehozott, hosszú ideig inaktív adatbázisok és táblák, kérés hiányában a memóriaköltség gyakorlatilag nulla, érkezésükre azonnal válaszol; üzleti púpa esetén ugyanaz az alapszintű sharding mechanizmus automatikusan vízszintesen skáláz.

## Hosszú távú tervek

Később ugyanarra a platformra bővítve Valkey, MariaDB és Oracle protokoltámogatást valósítunk meg.

Ez nem egyszerűen több adatbázis belepakolása ugyanabba a processzbe, hanem az alapszintű decoupling designból fakad:

- Protokoll és storage–exekúció decoupling:

  Objektumtárolás, disztributált transaction key-value, indexek, full-text keresés, valamint a generikus SQL query planner és executor – mindez decoupled minden specifikus adatbázis wire protokolltól.

  Új adatbázis protokoll csatlakoztatásához elegendő a megfelelő hálózati protokollt és szintaktikai dialektust implementálni, közvetlenül felhasználva a kipróbált storage és exekúciós magot.

- Egységes multi-tenant és key space izoláció:

  Hálózati figyelés, organization izoláció, jogosultsági ellenőrzés és valós idejű használati mérés design-tól kezdve engine típus szerint absztrahálva van; a különböző protokollok önálló key space prefixek alatt tárolják az adataikat, egymást nem zavarva.

  A jövőben, ha több adatbázis protokoll is élesedik, továbbra is egyetlen storage klüster és ops rendszer karbantartása szükséges; nem kell minden adatbázist külön deploy-olni és menteni.

## Következő lépések

- [Függvény-futtatási környezet és extension szolgáltatások](./runtime.md): Ismerje meg a same-process serverless függvényeket, ütemezett feladatokat és a web-backend infrastruktúrát.
- [PostgreSQL beüzemelés és jogosultságok](../pg/provision.md): Organizationok, adatbázisok és role-ok létrehozása, beépített extensionok engedélyezése.
- [Csatlakozás és mindennapi használat](../pg/usage.md): A `psql`, nyelvi driver-ek, vektorkeresés, ütemezett feladatok és számlakérdezés használata.
- [Éles klüsterek](../deploy/cluster.md): Háromcsomópontos high-availability vagy storage–compute szétválasztott klüster telepítése.
