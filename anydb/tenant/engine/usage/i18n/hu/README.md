# anydb_usage

A különböző szervezetek CPU-idő- és tárhely-változásai batchként kerülnek beírásra a TiKV-ba. Az előtérbeli kérések csak a delta-t adják át a lokális sorba. A PostgreSQL és a Valkey szolgáltatás a `UsageReceiver::into_metered` metódust használja, és kizárólag a díjszámítási részleteket és a beküldési előrehaladást írja. A bejelentkezési szerepek, a hálózati forgalom, az olvasás- és írásszám és egyéb diagnosztikai metrikák az adminisztrációs oldali memóriabeli nézetben maradnak.

## CPU összesítése felhasználónként

Szervezet, motor, adatbázis-példány, UTC óra és adatbázis-felhasználói azonosító szerint halmozza a tényleges szál-CPU nanoszekundumokat. Ha több kapcsolat, szerep és csomópont ugyanazt a felhasználói azonosítót használja, összevont formában kezelik őket. Azonos azonosítójú, de különböző szervezetek, motorok vagy adatbázis-példányok egymástól függetlenül származnak. A felhasználói azonosítóhoz nem köthető kérések külön sorban szerepelnek. A rendszerkérések és a dedikált adminisztrációs adatbázis nem vonható díjszámítás alá.

A `TiKvUsageStore::cpu_usage` a `UsagePeriod` szerinti teljes órai intervallumot olvassa ki az adott adatbázis számára, a kezdetpontot tartalmazva, a végpontot nem. Egyetlen, kulcs szerinti lapozott elolvasással minden felhasználó halmozott nanoszekundum-értékét kéri; a visszatérési értékből a `None` a nem besorolt használatot jelenti. Az adatbázis összesített értéke az egyes részletek összege – nem tárolnak és nem is számláznak külön az egész adatbázis alapján. Az egységváltás kizárólag a kimenetnél történik: két 500 nanoszekundumos utasítás összesen 1 mikroszekundumot ad.

A `cpu_usage`, `storage_usage` és `database_usage` alapszintű egyeztetési interfészek, a hívó által megadott intervallumot használják. A számla kiállításához a `confirmed_usage` metódust kell alkalmazni, miközben a perzisztens előrehaladást is ellenőrzi.

## Adatbázis-szintű egyeztetés

A `TiKvUsageStore::database_usage` ugyanabból a TiKV-snapshot-ból olvassa ki a CPU-t és a kapacitást. A CPU-t csak a megadott intervallumból veszi. A kapacitást a tartó és óra szerinti lapozott elolvasással dolgozza fel az adott adatbázis változási történetét; az időszak eleje előtti nettó változásokból állítja vissza a egyenleget. Lapok között kizárólag az aktuális tartó számítóállapota és az összesített felhasználói mérési értékek maradnak meg.

Például, ha a múlt hónapban 24 bájt írtak, és a jelen hónap első napján egyetlen művelet sem történt, akkor az egész nap folyamán 24 bájt·nap kapacitásigény fennmarad. A háttérfolyamat olvasása közben számolódik ez a periódus – nem szükséges az inaktív adatbázisok óránkénti bejegyzése. A változási történetet az időszak eleji egyenleg visszaállításához is használják; az átvitt bejegyzések bevezetése előtt teljes egészében meg kell őrizni.

A visszatérési értékek felhasználói azonosító szerint különítik el a `Share`-eket. A CPU a végrehajtóhoz, a kapacitás a tartóhoz tartozik. A nem besorolt tételek külön sorban szerepelnek. Az olvasási használat nem kerül beírásra a TiKV-ba; minél gazdagabb a változási történet, annál több elolvasást igényel az újszámítás.

## Levezetés

- A `UsageCollector::flush_in` a következő beküldésig hátralévő időt adja vissza. Ha a regisztrált írásoldalak inaktívak, csak a következő UTC egész óráig várakoznak – nem indítanak külön időzítőt minden szervezethez. Ugyanazon gyűjtő szervezetei egy közös határidőt használják.
- A PostgreSQL részletei és az írási előrehaladása a `<prefix>_pg` kulcstéren, a Valkey-é a `<prefix>_valkey` kulcstéren található. Minden célkulcstér változásait kulcs szerinti sorrendben, blokkokban adják be. A már beküldött batch újrapróbálásakor az elkészült blokkok kihagyva vannak. Az újrapróbálási időköz a konfigurált ciklus és 5 másodperc közül a kisebbik; nem szükséges új kérésre várni.
- Keverék telepítés esetén a PostgreSQL és a Valkey külön-külön összesíti az összes munkamag használatát. Mindkettő megosztja az adminisztrációs nézetet, de a beküldési előrehaladást függetlenül rögzíti. Az adminisztrációs nézet kizárólag megfigyelési célt szolgál; ismételt könyveléshez nem használható.

Telített sor esetén a PostgreSQL a következő mérés előtt újrapróbál. Ha az újrapróbáláskor is telt marad, az új utasításokat elutasítja, hogy a beágyazott hívó ne ugyanabban a feladatban várja saját sorának felszabadulását. A Valkey azonosító- vagy adatbázisváltáskor a régi besorolást megtartja, és addig nem adja tovább, amíg a sorban szabad hely nem keletkezik. A várakozási idő nem kerül a CPU-időhöz. Ha a perzisztálás meghiúsul és az írandó CPU-részletek a küszöbértéket érik el, a gyűjtő szünetelteti a sorból való új adatfelvételt, és az eredeti batch szerint adja be újra. A PostgreSQL leállásakor a `finish_input` segítségével a sorban maradt adatot kiveszi, majd beküldi az utolsó batch-t. A batch újrapróbálása kizárólag a még visszaállítható bejegyzéseket kezeli; a folyamat váratlan leállása előtt nem beküldött memóriabeli adatot nem lehet visszaszerezni.

## Csak a megváltozott tárolókapacitás-használatot írjuk

Minden folyamat függetlenül halmozza fel a helyi kapacitásváltozásokat. A CPU-használat alapértelmezetten percenkénti kötegként kerül leadásra. Amikor a nettó tárolókapacitás-változás eléri a 128 MB-ot, a perc határértékénél kerül leadásra. A többi változást a következő UTC egész óráig tároljuk. A változatlan adatbázisok nem generálnak rekordot. Normál kilépés, explicit frissítés és kapacitásnyomás esetén előzetes leadás lehetséges.

## Többcsomontos duplikáták elhárítása

Csak ugyanazon köteg újrapróbálkozása esetén végezhetünk deduplikációt. Ha két csomóp mindegyike 5 ms-ot fogyaszt, akkor is 10 ms-t összesítünk, még ha az értékek megegyeznek is. Ha két csomóp mindegyikén 80 MB növekedés keletkezik, mindkét rész helyben marad és az egész óráig vár a leadásra; nem indítunk csomóp-illeszkedéses lekérdezést a 128 MB küszöb túllépésének ellenőrzéséhez.

Ha két csomóp mindegyikén 128 MB növekedés keletkezik, a teljes növekedésnek 256 MB-nak kellene lennie. A TiKV egyetlen tranzakcióban tömbben olvassa le a leadási haladást és a módosított sorokat, majd atomikusan írja vissza az egyesített eredményt. Időtúllépés esetén az újrapróbálkozás az eredeti kötegszámot használja. A már leadott darabokat kihagyjuk, az ütköző darabokat újraolvaszuk. Minden írórészlegnek egyedi csomópszám kell, és azonos üzleti módosítás csak egy írórészleghez jut el.

- A helyi becslés a munkamenet által jelentett nettó változást használja, a gyűjtés időpontja szerinti órába sorolva. A PostgreSQL csak a soradatokat számolja ideiglenesen; az index törlésekor hiányzik az eredeti érték teljes mérete. A Valkey sztringfelülírásnál a nettó különbséget az írótranzakció által olvasott régi hossz alapján számoljuk; azonos kulcs tömeges beállításakor csak az utolsó érték számít. Az ismeretlen tartozású kapacitás külön sorba kerül. A jelentés előtt már kioltott változásokat nem lehet visszaállítani.
- Amikor minden módosítás adata elérhető, a `StorageBatch::record` segítségével a birtokos, a leadási időpont és a módosítás előtti és utáni bájtérték adható meg. A forrás által megerősített perc szerint hívjuk meg az `advance`-t, majd a gyűjtő `flush`-ét. Ugyanazon módosításcsomag esetén csak egyetlen forrást választhatunk.
- `TiKvUsageStore::storage_usage` a kezdőkapacitás és a megerősített teljes óra-intervallumok alapján a zárókapacitást és az összesített bájt-miliszekunder-értékét adja vissza. A lekérdezés kihagyja az inaktív időszakokat, és közvetlenül az egyenleg és az időköz alapján számol. Ha 100 MB növekedés után fél órával kiürítik, és mindkét módosítás jelentve lett, 50 MB·órával számolunk.

## A teljes jelentés ellenőrzése

Minden motor minden csomóponja egy leadási haladás-sorban osztozik. A szolgáltatás indításakor a `register_writer` hívásával a TiKV-be regisztráljuk a jelenlegi folyamat időbélyegét. A dolgozó magok a regisztráció befejezése után fogadnak üzleti kéréseket. A kötegsorszámozás a cél kulcsnévtér szerint külön-külön növekszik; az újrajátszás nem függ más motorok feldolgozási sorrendjétől. A fokozatos kiadás alatt minden egyszerre futó írórészlegnek saját csomópszáma kell.

Minden egész órakor a `flush_metered` először a sorban álló adatokat dolgozza fel, a haladást csak az összes darab leadása után frissíti. Ha a csomópon nincs használata, akkor is csak ezt az egy sort frissíti. A gyűjtő a leadott inkrementumok alapján erősít. A zárt számlázási időszak után érkezett CPU-használatot az még nem zárt órába soroljuk; a kapacitásbecslést a gyűjtés időpontjában könyveljük el. Az át nem adott vagy már kioltott változásokat nem lehet visszaállítani.

`source_progress` a csomópszámot és az állapotot adja vissza. Az óraérték a megerősített intervallumon kívüli felső határ.

- `Starting` azt jelzi, hogy a csomópszám regisztrálva van, és az adott motor csomóinak megerősítési idejének egyeztetése folyamatban van. Ekkor nem lehet kapacitást írni. Az egyeztetés sikertelensége esetén ugyanazzal a csomópszámmal újra próbálkozhatunk, nem keletkezik hiány a semmiből.
- `Active` azt jelzi, hogy az írás engedélyezve van. A csomóp megszakítása után a haladás az utolsó megerősített pozíciónál marad.
- A `Closed` azt jelzi, hogy a leállítási bejelentés teljesítve van. Ha továbbra is vannak író oldali csomópontok, nem kell megvárni a már lezárt csomópontokat. Amikor mind le van zárva, legfeljebb az utolsó megerősített egész óra olvasható ki.
- A `Gap` rendellenes átvetelést, a leállítás utáni kiürítés elmaradását vagy a kapacitási rekord elvesztését jelzi. Ezután folytatható az adatgyűjtés, de az újraindítás nem szünteti meg automatikusan a hiányt.
- Az `Unknown` azt jelzi, hogy regisztrálatlan írás létezik. Ha nincs egyetlen regisztrációs rekord sem, vagy a forrás ismeretlen, a megerősítést meg kell tagadni.

A `confirmed_usage` ugyanabban a TiKV-képernyőképen olvassa le a motor összes csomópontjának és az egyes adatbázisoknak a használati adatait. A megerősítési időként az aktív és a hiányjelentéssel rendelkező csomópontok közül a kisebbik értéket használjuk. A regisztrált csomópontok csak ezen az időn korlátozhatnak, de önmagukban nem bizonyítják, hogy a használat nulla. Egyetlen csomópont hiánya megakadályozza, hogy ugyanannak a motornak az összes szervezete közzétegye a következő időszeletek adatait. Hibakeresésnél először a csomópontazonosítót, az időpontot és a nyers részleteket ellenőrizze, őrízze meg a bejelentési előrehaladást, és szüneteltesse az érintett időszak elszámolását. A hiány javítása és az újbóli megerősítés összekapcsolása még nincs megvalósítva.

Ezúttal módosítottuk a bejelentési előrehaladás bináris formátumát. A prototípus-együttteszteléshez üres teszt kulcsnémeteret használtunk. A régi formátum olvasása hibát ad; nem szabad az előrehaladási sorokat egyszerűen törölni és az előző adagokat újból lejátszani.

A be nem jelentett memóriaadatokat, az ugyanazon esemény több csomópont általi ismételt rögzítését, valamint az újraindítás után más adagszámra történő újralejátszást a felsőbb szintű rendszerben kell kalibrálni. Becsült adatokat nem lehet közvetlenül elszámolni.

## Olvasási példa

Az `examples/read_cpu.rs` egy megerősített időszak megbízható háttérrendszerből való lekérését mutatja be. A példa csak a már meglévő kulcsnémetert olvassa, és nem hoz létre erőforrásokat. Az alsó szintű felhasználóknak hitelesített, csak-olvasásos számlázási interfészen keresztül kell lekérdezniük az adatokat, és nem szabad TiKV-hitelesítő adatokat terjeszteniük.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

A kimenet először a `source`-kal kezdődő csomópontok előrehaladását sorolja fel, majd minden sorban egymás után az adatbázis-felhasználói azonosító és a CPU-nanoszekundumos érték következik. A nullás felhasználói azonosító azt jelzi, hogy nem került hozzárendelésre. Az óraszámok az Unix-korszaktól számítanak; a példában szereplő megerősítési időt a forrás által ténylegesen bejelentett utolsó határidőre kell cserélni.
