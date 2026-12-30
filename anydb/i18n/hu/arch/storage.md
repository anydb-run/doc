# Objektumtárolási réteg

Az objektumtárolási réteg a teljes rendszer tartós alapképzete. Peer-to-peer csomópontos felépítésű, külső szolgálatok nélkül is képes konszenzuszteremtésre. Az adatok tárolása erasure codingon és rétegzett, átlátható tömörítésen alapul; a rendszer szünetelés nélküli online meleg skálázást támogat.

## S3-protokoll kompatibilitás

- Szabványos interfész, azonnal használatra kész:

  Kifelően natívan kompatibilis az S3 protokkollal; aláírásalapú hitelesítést, darabos (multipart) feltöltést, verziókövetést, szerveroldali titkosítást, hozzáférési szabályokat, CORS-beállításokat és életciklus-alapú automatikus lejáratott törlést támogat.

  A meglévő S3 kliensek és eszközök minden nyelven módosítás nélkül közvetlenül bekötők.

- Nagy és kicsi objektumok egységes optimalizálása:

  A kis objektumok írás előtt automatikus csomagolásra (consolidációra) kerülnek, elkerülve, hogy az óriási kisfájl-mennyiség tönkretegye az indexet; a nagy objektumoknál áramlós (streaming) olvasás-írás történik, a teljes fájl nem kerül cache-be a memóriában.

  A tárolóvödrök (bucket) és objektumok metaadatai a disztribuált kulcs-érték réteget hasznosítják; a tényleges adatblokkok közvetlenül az objektumtárolási rétegben helyezkednek el.

## Erasure coding tárolás

- A cluster méretéhez igazodó rugalmas konfiguráció:

  Az erasure coding egy adategységet `K` darab adat-töredékre bont, majd `M` darab ellenőrző-töredéket számol ki, összesen `K+M` darab töredék, amelyet különböző csomópontokra vagy merevlemezekre szór szét.

  Legyen bármelyik, adat- vagy ellenőrző-töredék sérült: amíg egyszerre nem több mint `M` darab hiányzik, a megmaradt tetszőleges `K` darab töredékből teljesen visszajobbolható az eredeti adat.

  Például a `2+1` esetében összesen 3 darab töredék van: bármely 1 darab kiesése után a maradék 2 darabból teljes helyreállítás lehetséges. A `4+2`-nél összesen 6 darab töredék van: bármely 2 darab egyidejű kiesése után is teljes helyreállítás lehetséges.

  Egyetlen csomóponton az alapértelmezés szerint közvetlen írás (`1+0`), nulla további redundanciával.

  Minél több csomópont van a clusterben, annál több adat-töredékre terjed ki az ellenőrző-töredékek terhe, és annál alacsonyabb a hasznos tárhely egységköltsége.

  3 csomópontos kis clusterhez `2+1` konfigurálható – mindössze 1.5-szeres helyigénnyel, a hármas redundanciához képest 50% lemezbespórolással. 6 lemez felett `4+2` beállítható: ugyanazon 1.5-szeres helyigénnyel két lemez egyidejű hibáját is elviszi. 10 lemez felett már `8+2` vagy `16+4` használható, mindössze 1.25-szeres helyigénny

- Lassú lemez kihagyása és párhuzamos olvasás:

  A rendszer valós időben követi minden merevlemez egészségét; a lassú vagy hibás lemezeket automatikusan kihagyja.

  Olvasáskor több lemezből párhuzamosan adatot von; amint `K` darab töredék összegyűlik, azonnal rekonstruálja a teljes adatot – egyetlen lassú lemez nem lassítja a válaszidőt.

- Háttér-önjavítás és automatikus háttérbeállás:

  A háttérben futó rendszeres ellenőrzés javítja a sérült vagy hiányzó adat-töredékeket.

  Ha a rendszer észleli, hogy az élő olvasás-írás terheli a rendszert, az önjavítási feladat automatikusan háttérbe szorul, nem von el sávszéttel a szolgáltatástól.

## Rétegzett átlátható tömörítés

- Adatmelegség-alapú tömörítési fokozatok:

  Alsó rétegben tisztán Rust-ban megírt `mzstd` (Zstandard) és LZ4 tömörítők működnek.

  A forró adatoknál az alacsony késleltetés fenntartásához villámgyors tömörítést alkalmaznak, a hűvös és hideg adatoknál pedig a magas tömörítési arányú `mzstd`-ot, közös szótárral; az adatbázisjegyzetek, JSON, naplók és szövegek, valamint egyéb gyakori adatok esetében általában további 50–75% helymegtakarítás érhető el.

- Nem tömöríthető adatok automatikus kihagyása:

  A rendszer automatikusan felismeri a már tömörített formátumokat (JPEG, PNG, WebP, MP4, GZIP stb.) és a titkosított, magas entrópiájú adatokat: ha nem tömöríthető, az eredeti formában kerül lemezre, CPU-erőfeszítés nélkül; ha a tömörítés hozama elhanyagolható, az eredeti adatot őrzi meg.

- Összetett költségmegtakarítás:

  Erasure coding és átlátható tömörítés együttes alkalmazásával a hagyományos, tömörítetlen hármas redundanciához képest a gyakori szöveges és struktúrált adatok lemezigénye általában az eredeti negyedére–nyolcadára csökken.

## Online meleg skálázás és elegáns leszállítás

- Új pool online bővítése (pl. `2+1` → `8+2`):

  A meglévő tárolópool `K+M` elrendezése lemezre rögzítve van; a bővítés nem igényli a régi lemezek nulláról újraszámítását.

  A cluster növekedése után az új gépeket kevesebb helyigénnyel működő szélesebb arányba (pl. `8+2`) szervezve új pool-ként kell bekötetni. A rendszer előellenőrzése után – minden új csomópont online, a lemezek száma megegyezik, nincs címütközés – atomként lépteti élesbe; a folyamat végig szünetelés nélkül fut.

  Minden csomópont háttérben folyamatosan figyel a cluster topológiájának változásait; csomópontok hozzáadásakor, eltávolításakor vagy cím-váltáskor a kapcsolatok automatikusan meleg frissítést kapnak, szolgáltatás-újraindítás nélkül.

- Súlyozott irányszabályozás az új adatokra:

  Minden pool saját, egyénileg állítható írási súlya van. Az új pool élesítése után a súlya megemelése révén a bejövő új adatok automatikusan a helytakarékosabb új pool felé áramlanak; a régi adatok az eredeti poolban maradnak, olvashatóak szokás szerint.

- Sebességgel korlátozott kiürítés és régi pool biztonságos visszavonása:

  Ha a régi `2+1` poolt vagy az régi gépeket kell visszavonni, a régi pool írási súlyát 0-ra állítva kiürítési állapotba kerül.

  A háttér sebességgel korlátozva áthelyezi a régi adatokat az új poolba; a folyamat támogatja a töréspont-folytatást és a tartalom-ellenőrzést. Az indexváltás után a régi adatok törlhetők; párhuzamos írás esetén automatikusan kikerüli az ütközéseket. A kiürítés után a régi pool biztonságosan visszavonható, az régi gépek visszaállíthatók.

## Konszenzusprotokoll és konzisztens útválasztás

- QuePaxa tanú-alapú konszenzus:

  A saját fejlesztésű [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) alapján kezeli a cluster tagjait, a töredék-hozzárendelést és a fő-betakváltást, külső metaadat-cluster nélkül.

  Normál esetben egy hálózati oda-vissza utazás elegendő a commit megerősítéséhez; hálózati instabilitás vagy csomópont-hiba esetén automatikus konvergens átkapcsolás történik, elkerülve az agyrepülést (split-brain).

- MementoHash konzisztens útválasztás:

  A [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) alapján a töredékeket egyenletesen tömöríti a csomópontokra, nehéz virtuális csomópont-gyűrű karbantartása nélkül.

  Csomópontok hozzáadásakor vagy eltávolításakor csupán az érintett kis adatrész migrate, elkerülve a skálázás által kiváltott teljes hálózat-átmigrálást.

## Helyi könyvtár és Linux nyerslemez-közvetlen írás

Fejlesztési és kis méretű telepítési esetekben közvetlenül helyi könyvtárral dolgozik, azonnal használatra kész.

Linux production clusterben közvetlenül nyers merevlemezt vehet át, megkerülve a fájlrendszert az extra overhead csökkentése érdekében.

## Következő lépések

- [Relációs adatbázis réteg](./db.md): Ismerje meg a disztribuált kulcs-érték motor, a kétszintű cache és a PostgreSQL-kompatibilis megvalósítás, amelyek az objektumtárolásra épülnek.
- [Objektumtárolás előkészítése és telepítése](../storage/provision.md): Tárolópool és hozzáférési kulcsok konfigurálása.
- [Olvasás-írás és kliens csatlakoztatás](../storage/usage.md): AWS CLI és SDK használata objektumok olvasására és írására.
- [Online bővítés és operáció](../storage/ops.md): Előellenőrzés, új pool bekötése, súlyozott irányszabályozás és régi pool kiürítése.
- [Konfigurációs fájlok referencia](../deploy/config.md): A `obj.nt` és `s3.nt` teljes konfigurációs lehetőségeinek ismertetése.
