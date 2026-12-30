# Melegbetöltés és többpontos kiküldés

A tanúsítvány kibocsátása vagy megújítása befejezése után az AnyDB automatikusan eljuttatja a tanúsítványt a belső szolgáltatásokhoz és a külső szélcsomópontokhoz, így elkerülve a magánkulcs kézi átmásolását vagy az éles folyamatok újraindítását.

## Nulla újraindítást igénylő összehangolás a levélszolgáltatással

Az AnyDB levélszolgáltatása (a `465-ös` implicit TLS és a `587-es` explicit STARTTLS) közvetlenül a `anydb.tls_cert_store` rendszertáblából olvassa ki a titkosítva tárolt tanúsítványt és magánkulcsot:

- A tanúsítvány-automatizálási folyamat a kibocsátás vagy megújítás befejezése után a legfrissebb tanúsítványt írja a `anydb.tls_cert_store` táblába.
- A levélszolgáltatás a tanúsítványverzió frissülésére automatikus melegbetöltéssel reagál: az éles kapcsolatok nem szakadnak meg, és a folyamat újraindítása sem szükséges.
- Ha manuálisan vagy külső pipeline-on keresztül kell a tanúsítványt felírni, a `POST /api/v1/tls-cert/upsert` adminport-felület is hívható (a későbbi verziókban titkosított SQL-függvény is érhető lesz, lásd: [Vezérlési sík feladatmegosztása és tokenek](../deploy/control.md)).

## Felhő-CDN-kötés és TCP-kiküldés

- CDN-kötés: Tanúsítvány létrehozásakor vagy frissítésekor a trigger minden aktív CDN-kötéshez új generációs feladatot generál, és támogatja az Aliyun CDN / ESA, a Cloudflare SaaS és a Tencent Cloud EdgeOne automatikus tanúsítványszinkronizálását, valamint a lejárt felhőtanúsítványok napi takarítását.
- TCP-kiküldés: Támogatja a tanúsítvány kiküldését a beállított külső célpontokra; a cél aktiválása vagy a tanúsítvány frissítése esetén a `anydb.invoke('/cert/push')` trigger automatikusan elindítja a kiküldési folyamatot.

## Riasztások és hibaelhárítás

- A kibocsátás, kiküldés vagy napi takarítási feladatok újrapróbáinak kimerülése után a hiba az `ops.err_log`-ba íródik, és a `anydb.invoke('/cert/alert')` trigger ébreszti a riasztó függvényt az értesítés elküldésére.
- Ha a függvény ideiglenesen nem érhető el, a bejegyzett időzített feladat, a `cert-scan`, a függvény visszaállása után automatikusan átveszi a feldolgozásra váró feladatokat.
- A trigger-átvitellel közvetlenül összefüggő hiba- és cikkmegelőzési biztosíték-nyilvántartásokat az [Trigger függvényszívása](../fn/trigger.md) szerint az `anydb.trigger_error`-ban lehet kikeresni.

## Következő lépések

- [Beüzemelés és telepítés](./provision.md): A tanúsítvány-állapottábla, a trigger és az időzített feladatok telepítési lépéseinek áttekintése.
- [Levél-beüzemelés és domén-hitelesítés](../mail/provision.md): Titkosított levélküldés és -fogadás engedélyezése a már automatikusan előkészített doméntanúsítvánnyal.
