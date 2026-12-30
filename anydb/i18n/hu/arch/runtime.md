# Futtatási idő és kiterjesztett szolgáltatások

Az objektustárhely és a relációs adatbázis alapjára építve az AnyDB egy folyamatban integrálja a serverless függvényfuttatási környezetet, az elosztott időzített feladatokat, valamint a webes backend-ekhez szokásos kommunikációs és doméninfrastruktúrát.

## Serverless függvényfuttatási réteg

A Cloudflare nyílt forráskódú [workerd](https://github.com/cloudflare/workerd) motorját integrálja serverless függvényfuttatási környezetként, amely közvetlenül futtathat JavaScript- és WebAssembly-kódot, lehetővé téve az intelligens ágensek és fejlesztők számára, hogy az üzleti logikát közvetlenül az adatok mellé telepítsék.

- Egyetlen folyamatból közvetlen hozzáférés az adatbázisokhoz, objektustárhelyekhez és e-mailhöz:

  A függvények az AnyDB szolgáltatási keretrendszerében futnak; beépített kötéseken keresztül közvetlenül elérhetők az adott szervezet adatbázisai (csak olvasható vagy olvasható-írható), objektustárhely-tárolói és e-mailküldési képességei.

  Az üzleti kód nem igényel külső kapcsolati hálózatot és számos harmadik féltől származó API-kulcsot, továbbá elhagyja a külső hálózati kapun keresztüli többletkésleltetést is.

  Egyúttal titkosítási kulcs-kezelést, szabványos `fetch` kéréseket és kimenő hálózati stratégiák irányítását is kínál.

- Atomikus kiadás és tranzakciós eseménykioldás:

  A kódcsomagok verziós manifest alapján atomikusan adják ki és váltják; a telepítés során automatikusan szinkronizálja a kapcsolódó időzített feladatkonfigurációkat.

  Beépített, adatbázis-tranzakciós kimenő postaláda alapú eseménykioldási mechanizmus: az üzleti írás közben ugyanabban a tranzakcióban regisztrálja a kioldási eseményt, így az elkötyezés és a függvénykioldás szigorú konzisztenciáját biztosítja; a sikertelen szállítás esetén exponenciális backoff-fal automatikusan újrapróbálkozik.

- Többbérlő-elválasztás és erőforrásvédőkorlátok:

  V8 izolált homokozóban fut, a magonkénti párhuzamos példányszámot korlátozza, továbbá határt állít a példányonkénti memóriára (alapértelmezett: 64 MB) és a futási időtúllépésre (alapértelmezett: 30 másodperc), hogy megakadályozza a hibás scriptek csomópontok leterhelését.

## Időzített feladatok rétege

Elosztott kulcs-érték alapra épített egységes ütemezési réteg; egyetlen motor egyszerre lefedheti az adatbázis ciklikus feladatait és a serverless függvények időzített ébresztését, így nem kell külön külső ütemezési rendszert telepíteni.

- `pg_cron` kompatibilitás és szolgáltatáson átívelő ütemezés:

  Az adatbázisban natív `pg_cron` 1.6 kompatibilitás; standard SQL-vel kezelhetők a ciklikus és az egyszeri időzített feladatok, továbbá lekérdezhető a futási előzmény.

  Azonos ütemező motor ütem szerint közvetlenül indíthat serverless függvényeket vagy eseményfolyamokat; ideális az adatok rendszeres takarításához, az időzített összesítő jelentésekhez és az intelligens ágensek időzített ébresztéséhez.

- Elosztott duplikációmentesség és hibaönszabályozás:

  Az ütemezési állapotok elosztott kulcs-érték szektorokban tárolódnak; a szektor-epoch korlát és a feladatlízing (alapértelmezett: 30 másodperc) alapján történő átvétellel.

  Minden lejárati feladatot ugyanabban az időpontban csak a jogos főcsomópont ismeri fel egyszer; ha egy futó csomópont leáll, a lízing lejártával más csomópont veszi át automatikusan – így sem marad el, sem nem fut le duplán.

- Eseményvezérelt ébresztés és párhuzamosság-irányítás:

  Az ütemezési ciklus a legkorábbi lejárati idő alapján pontosan alszik és ébred; új feladat beírásakor vagy szektorváltáskor azonnal reagál, így elkerülve a magas gyakoriságú üres polling CPU-terhelését. Ugyanakkor korlátozza az adott gépen a maximális párhuzamosságot, hogy a tömeges indítás ne terhelje le a downstream rendszereket.

## E-mail, tanúsítványok és doménfeloldás

A „egy mondatban teljes weboldal élébe helyezése" szcenárióra, igény szerinti bekapcsolással kiegészíthető a webes backend-ekhez gyakori hálózati és kommunikációs infrastruktúra, közös tárhely- és többbérlős jogosultsági rendszert megosztva:

- E-mail-szolgáltatás: igény szerinti bejövő és kimenő e-mailképeség, valamint serverless függvényekkel való együttműködés az e-mailek feldolgozására.
- Tanúsítvány-igénylés automatizálása: központosított érvényesítés, tárolás és kimenő domén TLS tanúsítványok, a többdoménes HTTPS működtetés egyszerűsítésével.
- Hiteles doménfeloldás: beépített UDP/TCP hiteles doménfeloldási szolgáltatás, adatbázissal és objektustárhellyel egységes állomás-hosting-biztosításhoz.

## Következő lépések

- [Architektúra áttekintése](./overview.md): a réteges felépítés, a többbérlős kezelés és a rétegek közötti integrációs mechanizmusok áttekintése.
- [Fejlesztői környezet](../deploy/dev.md): Dockerrel gyorsan indítható egy csomópontos élmény.
- [Konfigurációs fájl referencia](../deploy/config.md): a `worker.nt`, `cron.nt`, `mail.nt` és `dns.nt` konfigurációs leírások megtekintése.
- [Függvényfuttatás aktiválása és telepítése](../fn/provision.md): függvények kiadása, időzített kifejeések konfigurálása és titkosítási kulcsok kezelése.
- [Doménfeloldás](../dns/provision.md): hiteles zónák, bejegyzések és dinamikus szintézisű bejegyzések.
- [Tanúsítvány-automatizálás](../cert/provision.md): automatikus kiállítás és megújítás, újraindítás nélküli forróbetöltéssel.
- [E-mail-szolgáltatás](../mail/provision.md): e-mail-szolgáltatás aktiválása, domén-érvényesítés és útválasztási fiókok konfigurálása.
