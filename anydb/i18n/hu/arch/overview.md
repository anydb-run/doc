# Építészeti áttekintés

Az AnyDB egyetlen processzus-alapba integrálja a protokoll-csatlakozást, a függvényfutási környezetet, a relációs adatbázist és az erőteljes hibaajánlókódos objektumtárhelyet; igény szerint önállóan skálázható szerepmi csomópontokra bontja.

```mermaid
flowchart TD
  subgraph app["Függvényfutási környezet és kiterjesztett szolgáltatások"]
    direction LR
    WEB["DNS / tanúsítvány / e-mail<br>igény szerinti engedélyezés"]
    WK["Függvényfutási környezet<br>beágyazott workerd"]
    CRON["Időzített feladatok<br>pg_cron / trigger"]
  end

  subgraph db["Adatbázis és interfészréteg"]
    direction LR
    PG["PostgreSQL protokoll<br>pgvector / teljes szövegű keresés"]
    KV["Elosztott kulcs-érték és tranzakciók<br>LSM / kétszintű hibrid gyorsítótár"]
    S3["S3 objektumkapu<br>9000"]
  end

  subgraph obj["Objektumtárhelyi réteg"]
    direction LR
    OBJ[("Erőteljes hibaajánlókódos objektumtárhely<br>rétegzett tömörítés / online bővítés")]
    CON["QuePaxa konszenzus<br>MementoHash útválasztás"]
  end

  subgraph base["Alsó rétegű motor"]
    direction LR
    HIO["hio aszinkron futás<br>io_uring / magkötés / kapcsolati alvás"]
    DISK["Tárhelyi közeg<br>lokális könyvtár / Linux nyers NVMe"]
  end

  WEB --> WK
  CRON -. ébresztés .-> WK
  WK ==>|SQL olvasás-írás| PG
  WK ==>|objektum olvasás-írás| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topológiai tag .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Rétegzett dokumentum-navigáció

- [Objektumtárhelyi réteg](./storage.md): S3 protokoll-kompatibilitás, erőteljes hibaajánlókód, rétegzett tömörítés, üzem közbeni bővítés, konszenzusú útválasztás és nyers lemezre közvetlen írás.
- [Relációs adatbázisréteg](./db.md): PostgreSQL-kompatibilitás, objektumtárhelyre épülő kulcs-érték motor, kétszintű gyorsítótár, állapotmentes számítás és elosztott tranzakciók.
- [Függvényfutási környezet és kiterjesztett szolgáltatások](./runtime.md): beágyazott `workerd` függvényfutási környezet, elosztott időzített feladatok, e-mail, tanúsítvány és névfeloldás.

## Hogyan integrálják a rétegek

A rétegzés nem jelent több mikro-szolgáltatás közötti újraküldést. Az AnyDB két mechanizmus segítségével integrálja az összes funkciót egyetlen egységgé.

- Azonos processzusban közvetlen hívás és átlátszó csomópontközi váltás:

  Egyetlen gépes telepítésnél a rétegek ugyanabban a processzusan közvetlenül hívják egymást, hálózati szerializációs költség nélkül.

  Több gépre szétválasztás után ugyanazok az interfészek automatikusan csomópontközi QUIC hálózati hívásokká alakulnak (belső hálózaton alapértelmezés szerint titkosítás nélkül, CRC32C ellenőrzéssel csökkentett ártékkel; nyilvános hálózaton kétirányú TLS titkosított hitelesítéssel), a felső réteg logikája pedig változatlan marad.

- Igény szerinti kivágás és könyvtárszerű szerepmi rendezés:

  A kiszolgáló a fordítási szakaszban lehetővé teszi a modulok igény szerinti kivágását; a futási időben a megfelelő `.nt` fájl elhelyezése a konfigurációs könyvtárban határozza meg a helyi csomópont szerepét.

  Egyetlen imagingből elindítható egy teljes funkcionalitású egyetlen csomópont, de szétválasztható tisztán tárhelyi csomópont, konszenzusú tanúsító csomópont, háttéreljárazó csomópont vagy állapotmentes protokollkapu is.

## Többbérletős irányítás

Egységes többbérletős mechanizmus hatol át minden protokollon, lehetővé téve, hogy hatalmas számú szervezet biztonságosan megossza ugyanazt a clustert.

- Könnyűsúlyú izoláció: szervezeten és adatbázison alapuló adattér- és jogosultság-elválasztás; az inaktív szervezetek gyakorlatilag nem foglalnak tartós szálakat vagy memóriát.
- Időtúllépés és kvóták: négy szinten (szervezet, adatbázis, szerep, munkamenet) időtúllépési korlátok támogatása, amelyek egységesen korlátozzák a PostgreSQL és S3 erőforrás-kvótákat.
- Valós idejű mérés: szervezetenkénti folyamatos statisztika a számítás, olvasás-írás és tárhely-használatról, közvetlen csatlakoztatással a számlázáshoz és a költségmegosztáshoz.

## További lépések

- [Objektumtárhelyi réteg](./storage.md): a perzisztens alaptervezés mélyebb megismerése.
- [Relációs adatbázisréteg](./db.md): az elosztott tranzakciók és a gyorsítótárgyűk mélyebb megismerése.
- [Függvényfutási környezet és kiterjesztett szolgáltatások](./runtime.md): a függvényfutási környezet és az időzített feladatok mélyebb megismerése.
- [Fejlesztői környezet](../deploy/dev.md): Docker használatával gyorsan indítható egyetlen csomópontos példány a helyi gépen.
