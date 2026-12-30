# Aktivace a nasazení

Modul automatizace certifikátů AnyDB je založen na kombinaci tabulky stavu databáze, spouštěčů SQL, plánovaného skenování a běhového prostředí funkcí, které společně umožňují plně automatizované vydávání i obnovování certifikátů. Certifikáty se zapisují do tabulky `anydb.tls_cert_store` a jsou bez restartu dynamicky načteny do mailového servisu i databáze.

Zdrojový kód modulu se nachází v `proto/cert/`. Stav procesu je trvale uložen v tabulkách databáze a nezávisí na uchovávání stavu úloh v paměti; po restartu procesu se automaticky obnoví.

## Součásti a závislosti

- `pg_cron`: po zapnutí `cron.nt` se pomocí plánovaných úloh pravidelně spouští plné skenování (`worker:///cert/scan`).
- Běhové prostředí funkcí: zapněte `worker.nt`, nasadte funkce automatizace certifikátů a přiřaďte je databázi.
- API pro DNS domén: podporuje automatizované čtení, zápis a odstraňování záznamů `TXT` pro ověření `DNS-01` protokolu ACME prostřednictvím cloudových DNS API od Aliyun, Huawei Cloud a Tencent Cloud.

## Kroky nasazení

1. Do cílové databáze importujte inicializační skripty z adresáře `proto/cert/sql/` (vytvoření tabulek, stavové funkce, spouštěče a úloha plánovaného skenování).
   - Spouštěče volají funkce přes `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` a `anydb.invoke('/cert/alert')`; podrobnosti viz [Spouštěče volající funkce](../fn/trigger.md).
   - Skript plánované úlohy `50_cron.sql` zaregistruje skenování každou minutu:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Nasadte funkce automatizace certifikátů (`proto/cert/package/worker/`), ujistěte se, že cesta použitá v `anydb.invoke` odkazuje na stejný vstupní bod funkce, a nakonfigurujte klíč funkce podle [Aktivace a nasazení](../fn/provision.md) (přístupové údaje k cloudovému DNS i klíč ACME účtu se ukládají pomocí obalového šifrování, nikoli do kódového balíčku).
3. V stavových tabulkách `cert.*` zaregistrujte domény, jejichž certifikáty mají být automaticky spravovány, a příslušné DNS účty.

`proto/cert/deploy.js` již zahrnuje výše uvedený proces importu SQL a nasazení funkcí a lze ho přímo použít jako vstupní bod pro automatizované nasazení.

## Stroj stavů pro vydávání a čištění

- Vydávání certifikátu: postupně proběhnou vytvoření objednávky, čekání na nabytí účinnosti DNS výzvy, dotazování objednávky ACME, odeslání CSR a uložení certifikátu; při selhání přejde do režimu exponenciálního zpomalování, po vyčerpání opakování se zápis provede do `ops.err_log` a spustí se funkce varování.
- Čištění DNS výzvy: po vypršení platnosti ověřovacího záznamu se automaticky zařadí do fronty čištění; před úpravou DNS se nejprve ověří vlastnictví záznamu, aby se předešlo náhodnému smazání záznamů `TXT`, které tento systém nespravuje.

## Další kroky

- [Dynamické načítání a distribuce na více cílů](./sync.md): Jak se certifikáty bez restartu dynamicky načítají do mailového servisu a distribují na cloudové CDN nebo TCP cíle.
- [Aktivace mailového servisu a ověření domény](../mail/provision.md): Využití již automaticky vydaných TLS certifikátů v mailovém servisu.
