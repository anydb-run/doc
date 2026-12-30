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

  Végtelen számú, bármikor létrehozható, hosszú ideig alvó mikro-adatbázis előtt a hardver szűkös erőforrása tehetetlenséggel küzd.

- Nagy üzemeltetési komplexitás:

  A fejlesztési költségek folyamatos csökkenésével a »mondj meg egyet, és kész is a weboldalam« válik normává.

  Az ügynökök környezetének felépítése és titkokának beállítása új üzemeltetési költséget jelent.

  Adatbázisok, objektumtárolás, domainek, tanúsítványok, e-mailek és ütemezett feladatok – és így tovább.

  A szolgáltatások mindegyike saját zongorán játszva működik, ami magas karbantartási költséget von magával.

- Korlátozott skálázhatóság:

  A [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) mintájú megoldás a SQLite-re és az objektumtárolásra épül: könnyű az indulás, de az adatbázis maximális mérete mindössze 10 GB, az írások pedig egyedi ponton keresztül, sorban futnak.

  Amint egy tetszés szerint létrehozott alkalmazás hirtelen megugró forgalmat és adatnövekedést tapasztal, hamar összeütközik a kapacitás és a tranzakciósebesség architekturális plafonjával.

Az új kornak új architektúra kell.

Az AnyDB pontosan erre született: Rustban, nulláról felépítve, kifejezetten a mesterséges intelligencia kora végtelen adattárainak teljes stack-alapjaként.

AnyDB = objektumtárolás + adatbázis + serverless függvényfutási környezet + ütemezett feladatok + e-mail-szerver + automatikus tanúsítványkérés + doménfeloldás + …

## Architektúra előnyei

### Végtelen adattárak és végtelen számú táblák támogatása

A hagyományos adattáraknál minden új adatbázis vagy tábla létrehozásakor a fájlrendszerben új mappát és több fizikai fájlt kell létrehozni, a rendszerkatalógust másolni, ami több MB lemezterületet és jelentős memória- és fájlkezelő-erőforrást igényel; tízezerszámra létrehozva a csomópontot összeomlasztja.

Az AnyDB-ben minden szervezés (organization), adatbázis és tábla csupán egy egységes kulcs-területen belüli könnyű, számolt előtag; nem hoz létre fizikai fájlt, nem foglal önálló folyamatot vagy fix memóriapoolt.

Egy új, üres szervezés vagy üres adatbázis létrehozása mindössze kb. 1 KB metaadatot ad lemezre; egy új, üres tábláé néhány száz bájt metaadat.

Az adatok és metaadatok igény szerint betöltődnek, tevékenység hiányában automatikusan kiürülnek: még ha a klásterben több millió, alkaton (agent) létrehozott, hosszú ideig alvó adatbázis és tábla is elhegyezi magát, kérés hiányában a memória-kiadás gyakorlatilag nulla, kérés esetén azonnali a válasz.

### Egy alaprendszer a teljes technológiai szakra, csökkenti az üzemeltetési költséget

Egyetlen kép (image) hordoz egy teljes webes hátsó véghez szükséges teljes képességet, igény szerint aktiválható:

- Disztribúlt relációs adatbázis (PostgreSQL-t kompatibilis, beépített vektor- és teljes szövegkeresővel)
- S3-kompatibilis objektumtárolás
- Serverless függvényfuttatási környezet
- Disztribúlt időzített feladatok
- E-mail-szerver
- Hitelesítési tanúsítványok automatikus kikérés
- Hatályos (authoritative) DNS feloldás

Nem kell több külső felhőszolgáltatás között kulcsokat beállítgatni; egyetlen szervezethez köthető egységes jogosultsággal, korláttal és egy kattintásos visszavonással.

A serverless függvényfuttatási környezet, az adattármotor és az objektumtárolás egyetlen folyamatba integrálása közvetlenül kiküszöböli a szolgáltatások közti kommunikációs terhet, jelentős teljesítmény-javulást eredményezve:

- Több ugrásos hálózati és kapu (gateway) költségek elkerülése:

  A hagyományos felhőalapú architektúrában egy függvény adattárához való lekérdezése hálózaton keresztül TLS-kézfogást és kapcsolati medence-ügynököket (connection pool proxy) igényel (azonos adatközpontban tipikusan 1–5 ms, zónákat átnyelelve vagy HTTP-kapun át 10–30 ms); a függvények vagy az adattár felhőalapú objektumtárolásához való írás-olvasás HTTPS-en keresztül, aláírásos hitelesítéssel és kapu (gateway) továbbítással történik (egyedi 10–50 ms, hosszú far 50–150 ms-ig).

  Egy üzleti kérés, amely csupán néhány adattár-olvasást és egy-két fájl-olvasást/írását tartalmazza, már a szolgáltatások közti hálózati oda-vissza utakra is néhány tized- és százmilliseperdet veszít el.

- Folyamatbelső közvetlen kapcsolat, jelentős végpont-tól-végpontig gyorsulás:

  Az AnyDB a beágyazott `workerd` függvényfuttatási környezetet, az adattármotort és az objektumtárolást egyetlen folyamatba integrálja, közös `hio` eseménykörgövel; a függvények a lokális csomópont adattárához, objektumtárolásához és esemény-triggerjeihez közvetlenül folyamatbelső csatornán jutnak el — nulla HTTP, nulla extra titkosított kézfogás, nulla külső kapu továbbítás.

  A lokális csomóponton belül egyetlen adattár-olvasás és objektum írás-olvasás 0,1–0,5 ms-os nagyságrendbe csökken (a klásteren belüli csomópontok közti belső hálózatú QUIC közvetlen kapcsolat sem túllépi a 0,5–2 ms-t).

  A hagyományos, több szolgáltatásból összeállított architektúrával szemben egyetlen tárolási és adattár-kommunikációs késleltetés 10–50-szerre csökken; az olyan tipikus API- és alkati (agent) feladatoknál, ahol egy kérésen belül sorban történik adattár-olvasás, fájl-írás/olvasás és visszahívás-aktiválás, a végpont-tól-végpontig válaszidő általában 5–20-szeresre javul, a magas párhuzamosság melletti hosszú far-késleltetés is jelentősen szűkül.

### Tárhelyi költség drasztikus csökkenése

- Objektumtárolás: Errosztó kód és rétegzett, átlátható tömörítés

  Amíg a hagyományos háromszoros másolat 3-szoros lemezterületet emészt, addig az erroresztó kód csupán 1,5-szoros (kis klásztereknél `2+1`, `4+2`) vagy akár 1,25-szoros (nagy klásztereknél `8+2`, `16+4`) — a csupán redundanciaformával elért megtakarítás 50–58% felett van.

  Ehhez hozzá a tiszta Rustban megvalósított `mzstd` és LZ4 rétegzett, átlátható tömörítés, amely naplókra, JSON-fájlokra és szöveges objektumokra jellemzően további 50% és 75% közötti csökkentést tesz lehetővé (a már tömörített audiovizuális és képfájlokat automatikusan kihagyja, nem pazarol számítási erőt).

- Relációs adatbázis: Drámai költségcsökkentés a hagyományos PostgreSQL háromszoros másolatához képest

  A hagyományos, magas rendelkezésre állású (HA) PostgreSQL tipikusan egy fő- és két követő-másolatból álló, három példányos elrendezést alkalmaz; a tábladatokat, indexeket és naplókat is három példányban tárolja.

  Emellett a PostgreSQL alapértelmezetten csak a 2 KB-ot meghaladó nagy mezőkre aktivál egyedi érték tömörítést (TOAST, `pglz` vagy `lz4` használatával); a tipikus üzleti táblákban a sok kis sor, rövid szöveg és indexlap gyakorlatilag nem tömörödik.

  Az AnyDB a táblákat és indexeket adatblokk-szinten, rétegzett tömörítéssel (meleg réteghez LZ4, hűvös/hideg réteghez magasabb tömörítési arányú `mzstd`, közös szótárral) kezeli, majd erroresztó kód (1,5- vagy 1,25-szoros) alapján írja lemezre, háttérben egyetlen egyszeri integrálást (consolidációt) végezve.

  A tömörítési arány és az erroresztó kód előnyeinek együttes hatására: még ha az üzleti adatok elsősorban nagy szövegből állnak is (amikor a PostgreSQL már TOAST-tömörítést indított), az össztárhely-igény jellemzően a hagyományos háromszoros másolat egyharmadára vagy egyötödére csökken; ha a tipikus kis sorok és indexek dominálnak, az even csupán egyötödre vagy egytizedre csökkenthető.

### Adatbázisonkénti felső korlát túllépése, zökkenőmentes vízszintes skálázás

- Könnyű indulás, nincs adatbázis-vándorlás a hirtelen adatnövekedésnél:

  Az AnyDB alaprétege eleve disztribúlt, csempezett (shard) tárolásra épül.

  A könnyen létrehozott mikro-adatbázisok a forgalom hirtelen megnövekedésekor automatikusan szelvényeken és csomópontokon át skálázódnak, leállás, szétválasztás vagy motorváltás nélkül.

- Állapotfüggetlen számítóréteg:

  Minden perzisztens adat az objektumtárolási rétegben oszlik meg; a számítócsomópontok helyben csak bármikor eldobható gyorsítótárat tartanak fenn.

  A számítócsomópontok forgalom szerint bármikor növelhetők vagy csökkenthetők; váratlan leállás esetén sem kell helyi lemez mentése — a bérlési idő (alapértelmezetten 15 mp, igény szerint állítható) lejárta után más csomópontok automatikusan átveszik a szerepet, a lezárt tranzakciók zero veszteséggel.

- Meleg skálázás (hot scaling) támogatása:

  A tárolócsomópontok és tárolási medencék egészében keresztül támogatják a leállás nélküli, online bővítést; nem szükséges leállás, adatátvitel vagy régi adatok újratelepítése.

  Például az induláskor 3 géppel `2+1` tárolási medencét hoztak létre; ahogy nő az adatmennyiség, új gépek beszerzése után közvetlenül a helytakarékosabb `8+2` arányú új medencét csatolhatjuk, s az új medence súlyának emelésével az új adatok automatikusan odai áramolnak.

  Az öreg gépek kivonásakor a régi medence súlyát nullára csökkentve a háttér automatikusan, sebességhatárolással áthelyezi a régi adatokat az új medencébe, közben helyet adva az élősorozatos (online) olvasásnak/írásnak; az áthelyezés után a régi medence biztonságosan visszavonható.

- Háttér-egyesítés és online lekérdezések szétválasztása:

  A lemez-intenzív adatintegrálás és szemétgyűjtés (garbage collection) külön, alacsony költségű gépekre szűrhető, aszinkron futtatással; nem szorítja el az élő lekérdezések számítási és lemez-sávszélesség-erőforrásait, így a magas párhuzamosság melletti késleltetés stabilitását is megőrzi.

### Saját fejlesztésű alapszintű futtatókörnyezet és kapcsolat-szunnyasztás

- Saját fejlesztésű aszinkron futtatókörnyezet és hálózati könyvtár:

  Az alapréteg a saját fejlesztésű [hio](https://atomgit.com/anydb/hio) könyvtáron nyugszik, amely teljes körűen lefedi az aszinkron ütemezést, fájl-I/O-t, valamint a TCP, UDP, TLS, HTTP és QUIC hálózati réteget; Linuxon alapértelmezetten `io_uring`-gal fut, és automatikusan kompatibilis az `epoll`-al.

  Magonként egyetlen szálú architektúrát használ; a munkaszálak egy-egy CPU-maghoz kötnek, minden mag saját, külön eseménykörgét és memóriapoolt használ, így a forró (hot) útvonalakon nincsenek magok közti zárbírási versenyek vagy kontextusváltások.

  11 platformfüggetlen valós gépen, 103 referenciaszcénás összehasonlításban a legelterjedtebb Rust aszinkron futtatókornál átlagosan ×1,4-szer gyorsabb.

- Hatalmas számú inaktív kapcsolat alig foglal memóriát:

  Linuxon mérve 20 000 üres TCP-kapcsolat mindössze 311,2 KiB halommemóriát foglal, azaz kapcsolatanként 15 bájt.

  Ha egy kapcsolat beáll, a rendszer felszabadítja olvasás-írás gyorsítótáráit és futási kontextusát, csak egy apró jelölőt (marker-t) hagyva meg a figyelési (listen) porton; ekkortól már nem puszta a memória.

  Hosszabb ideig tétlen kapcsolatoknál a munkameneti (session) állapotot tovább tömörítve, csomagolva tárolják; az így felszabadított fizikai memóriát rendszeresen rendezik, és visszaadják az operációs rendszernek.

  Ha a kliens új kérést ad, a rendszer azonnal ébred és visszaállítja a helyszínt, az üzleti folyamat szempontjából észrevétlenül.

## Gyors kipróbálás

Dockerrel egyetlen paranccsal elindítható egy perzisztens kötetes (volume) egycsomópontos példány (a jelszót cserélje sajátjára):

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

További helyi fejlesztési, egészségügyi ellenőrzési és Compose-összeállításokért lásd: [Fejlesztői környezet](./deploy/dev.md); a termelési, meztelen (bare metal) bináris telepítésért és a magas rendelkezésre állású (HA) klásterért lásd: [Éles kláster](./deploy/cluster.md).

A(z) `ANYDB_POSTGRESQL_PASSWORD` kizárólag az alapértelmezett PostgreSQL jelszó beállítására szolgál; amennyiben az S3 objektumtárhely-hozzáférési kulcsokat is egyben inicializálni kell, tekintse meg az [Inicializálás és hitelesítési adatok kezelése](./deploy/init.md) dokumentumot.

## Dokumentum-navigáció

- [Architektúra-áttekintés](./arch/overview.md): teljes réteges architektúra, többbérletű (multi-tenant) kezelés és a rétegek azonos folyamatbeli egysége mechanizmusai.
- [Objektumtárhely-réteg](./arch/storage.md): S3-kompatibilis protokoll, hibaigényes kódolása (erasure coding), réteges tömörítés, meleg skálázás, konszenzusalapú routing és a nyers lemezre közvetlen írás.
- [Relációs adatbázis-réteg](./arch/db.md): PostgreSQL-kompatibilitás, objektumtárhely-alapú kulcs-érték motor, kétszintű cache, állapotmentes számítás és elosztott tranzakciók.
- [Függvényfutó és bővített szolgáltatások](./arch/runtime.md): beágyazott `workerd` függvényfutó, elosztott ütemezett feladatok, e-mail, tanúsítványok és domainnév-feloldás.
- [Fejlesztői környezet](./deploy/dev.md): Docker egyetlen csomópontos gyorsindítás, persistálási ellenőrzés, szervezeti kezelés és Compose-irányítás.
- [Éles klaszter](./deploy/cluster.md): Linux bináris telepítő csomag és systemd-alapú telepítés, három csomópontos, magas elérhetőségű tárolás–számítás szétválasztott klaszter.
- [Inicializálás és hitelesítési adatok kezelése](./deploy/init.md): egy csomópontos jelszó, teljes motor inicializálás (PostgreSQL és S3 kulcsok) valamint root admin helyreállítás.
- [Vezérlőréteg feladatmegosztása és tokenek](./deploy/control.md): adatbázis és HTTP interfész feladatmegosztása, valamint egységes token-model.
- [PostgreSQL üzembe helyezés és jogosultságok](./pg/provision.md): több szervezeti, több adatbázis kezelése, szerepi jogosultsági beállítások és beépített kiterjesztések.
- [Objektumtárhely üzembe helyezése és telepítése](./storage/provision.md): tárhely-poolok, hozzáférési kulcsok, kliens-csatlakoztatás és online bővítés.
- [Függvényfutó üzembe helyezése és telepítése](./fn/provision.md): függvény publikálása, triggerek hívása és folyamaton belüli kötés.
- [Konfigurációs fájlok kézikönyve](./deploy/config.md): a `node.nt` és az opcionális szerepek `.nt` fájljainak, valamint a környezeti változóknak a teljes leírása.
- [Domainnév-feloldás](./dns/provision.md): autoritáns DNS-zónák és rekordok, e-mail dinamikusan generált rekordok.
- [Tanúsítvány-automatizálás](./cert/provision.md): ACME alapú automatikus kiállítás és megújítás, meleg betöltés és többpontos push.
- [E-mail szolgáltatás](./mail/provision.md): e-mail domain feloldása, DKIM, útválasztás és továbbítás, valamint küldőfiók beállítása.

## Forráskódból történő összeállítás

Ha szerepek szerint csökkenteni szeretné a bináris méretét, vagy részt venne a magfejlesztésben, a nyílt forráskódú `anydb` tárolót közvetlenül klónozva és fordítva (Rust toolchain és [Bun](https://bun.sh) előzetes telepítése mellett):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# A lockolt verziójú, önálló workerd letöltése (az alkalmazás munkaterület-függőségeinek feloldásához)
./sync.js

# Szerver (anydbd) és parancssori eszköz (anydb) fordítása
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Az alapértelmezett build már tartalmazza a PostgreSQL, S3, objektumtárhely, elosztott kulcs-érték, konszenzus, ütemezett feladatok, domainnév-feloldás és e-mail képességeket, Bazel telepítése nem szükséges. Ha a serverless függvényfutót (`workerd`) szintén be kell építeni, telepítse a Bazel-t, majd kapcsolja be a `worker_workerd` feature-t.

Példa szerepkörök szerinti különálló összeállításra:

```sh
# Csak a tárolási alapot állítsuk össze (objektumok, kulcs-érték tároló, konszenzus és tömörítés)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Csak a PostgreSQL- és S3-átjárót állítsuk össze
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ha részt szeretne venni a fejlesztésben és lefuttatni a tesztcsomagot, futtassa az `./init.sh`-t a megosztott fejlesztői szkriptek telepítéséhez, majd a `./test.sh`-t. A build előtt a `./sync.js --dry-run` segítségével előzetesen ellenőrizheti a munkaterület-címeket. További munkaterület-ellenőrzési, modulonkénti tesztelési és offline build utasításokért lásd: [Egytárolós build és tesztelés](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Kapcsolódó tárolók és további olvasnivalók

- [Docker Hub hivatalos képei](https://hub.docker.com/r/anydb/anydb): Linux AMD64 és ARM64 architektúrákra előre készített képek.
- [Konténer-orchestráció és egygombos fejlesztői környezet](https://github.com/anydb-run/docker): egygépes és kettős adatbázisú fejlesztői orchestráció, natív PostgreSQL referenciakörnyezet és webes konzol.
- [Kompatibilitási tesztkészlet](https://atomgit.com/anydb/compat): valódi driverekre és nyílt forráskódú alkalmazásokra szóló végponttól végpontig terjedő kompatibilitásellenőrzés.
- [Teljesítménymértéki munkaterület](https://atomgit.com/anydb/bench): YCSB, TPC-H és objektumtárhely kevert terhelésű referenciamérések.
