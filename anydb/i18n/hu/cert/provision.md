# Beüzlet és telepítés

Az AnyDB tanúsítvány-automatizálási modulja „adatbázis-állapot-tábla + SQL trigger + ütemezett szkenálás + függvényfutási környezet" alapján valósítja meg a teljes folyamat automatikus kiállítását és megújítását, a tanúsítványokat pedig az `anydb.tls_cert_store` táblába írodja a levélszolgáltatás és az adatbázis újraindítás nélküli melegbetöltéséhez.

A modul forráskódja a `proto/cert/` könyvtárban található. A folyamat állapotát kizárólag adatbázis-táblákban tároljuk, memóriában nem függünk a feladatállapottól, így a folyamat újraindítása után automatikusan helyreáll.

## Összetétel és függőségek

- `pg_cron`: a `cron.nt` engedélyezése után ütemezett feladattal rendszeresen felébred a teljes szkenálás (`worker:///cert/scan`).
- Függvényfutási környezet: a `worker.nt` engedélyezése, a tanúsítvány-automatizálási függvények telepítése és adatbázishoz kötésük.
- Domain DNS interfész: az Alibaba Cloud, Huawei Cloud és Tencent Cloud felhő DNS API-n keresztül lehetővé teszi az ACME `DNS-01` ellenőrzéshez szükséges `TXT` bejegyzések automatikus olvasását, írását és takarítását.

## Telepítési lépések

1. A cél-adatbázisban töltsd be a `proto/cert/sql/` könyvtár alatti inicializálási szkripteket (táblakészítés, állapotfüggvények, triggerek és ütemezett szkenálási feladat).
   - A triggerek az `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` és `anydb.invoke('/cert/alert')` hívásokkal ébresztik a függvényeket, részletek: [Trigger által hívott függvények](../fn/trigger.md).
   - A `50_cron.sql` ütemezett feladat szkript percrekénti szkenálási feladatot regisztrál:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Telepítse a tanúsítvány-automatizálási függvényeket (`proto/cert/package/worker/`), és győződjön meg arról, hogy az `anydb.invoke` által használt útvonal ugyanarra a függvénybelépési pontra mutat. A függvénykulcsokat a [Beüzlet és telepítés](../fn/provision.md) szerint állítsa be (a felhő DNS hitelesítő adatok és az ACME fiók kulcsa borítékos titkosítással tárolódik, nem kerül a kódcsomagba).
3. A `cert.*` állapot-táblákban jegyezze vissza azokat a domain-eket és a hozzájuk tartozó DNS-fiókokat, amelyek tanúsítványait automatikusan kell kezelni.

A `proto/cert/deploy.js` fájlból már tartalmazza a fenti SQL-beolvasási és függvénytelepítési folyamatot, így közvetlenül automatizált telepítési belépési pontként használható referencia.

## Kiállítási és takarítási állapotautomata

- Tanúsítvány kiállítása: sorban halad át az új rendelés létrehozásán, a DNS-challenge érvénybe lépésének várásán, az ACME rendelés lekérdezésén, a CSR benyújtásán és a tanúsítvány mentésén; hiba esetén exponentiális visszavonulás lép életbe, a próbálkozások kimerülése után pedig az `ops.err_log`-ba íródik, és riadófüggvény indul.
- DNS-challenge takarítás: az érvényesítési bejegyzések lejárvétele után automatikusan a takarítási sorba kerülnek; a DNS módítása előtt ellenőrizze a tulajdonosi bejegyzést, hogy elkerülje a nem ezen a rendszeren keresztül kezelt `TXT` bejegyzések véletlen törlését.

## Következő lépések

- [Melegbetöltés és többpontos push](./sync.md): hogyan kerülnek a tanúsítványok melegbetöltésre a levélszolgáltatásban, és hogyan jutnak el a felhő CDN-re vagy TCP célpontra.
- [Levélbeüzlet és domain-ellenőrzés](../mail/provision.md): az automatikusan kiállított TLS tanúsítványok újrahasznosítása a levélszolgáltatásban.
