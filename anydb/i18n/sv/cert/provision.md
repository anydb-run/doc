# Aktivering och distribution

AnyDB:s certifikatautomatiseringsmodul bygger på 「databasstatusbord + SQL-triggers + schemalagd scanning + funktionsruntime」 för fullständigt automatisk utfärdning och förnyelse, och skriver certifikat till `anydb.tls_cert_store` för varmladdning utan omstart i e-postservicen och databasen.

Modulens källkod befinner sig i `proto/cert/`. Flödesstatusen är helt persistent i databasbord, beror inte på minne för att spara uppgiftsstatus, och kan återställas automatiskt efter processomstart.

## Sammansättning och beroenden

- `pg_cron`: När `cron.nt` är aktiverat används schemalagda uppgifter för att regelbundet starta en fullständig skanning (`worker:///cert/scan`).
- Funktionsruntime: Aktivera `worker.nt`, distribuera certifikatautomatiseringsfunktioner och koppla till databasen.
- DNS-gränssnitt för domännamn: Stödjer automatisk läsning, skrivning och rensning av ACME `DNS-01`-verifikations `TXT`-poster via Aliyun, Huawei Cloud och Tencent Clouds DNS API.

## Distributionssteg

1. Importera initieringsskripten under `proto/cert/sql/` i måldatabasen (tabellskapning, statusfunktioner, triggers och schemalagda skanningsuppgifter).
   - Triggers startar funktioner via `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` och `anydb.invoke('/cert/alert')`. Se [Triggers anropar funktioner](../fn/trigger.md).
   - Schemalagd uppgiftsskriptet `50_cron.sql` registrerar en skanningsuppgift per minut:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Distribuera certifikatautomatiseringsfunktionerna (`proto/cert/package/worker/`). Se till att sökvägen som `anydb.invoke` använder mappas till samma funktionsingång, och konfigurera funktionsnycklar enligt [Aktivering och distribution](../fn/provision.md) (moln-DNS-autentiseringsuppgifter och ACME-kontonnycklar lagras med konvolutkryptering, ej i kodbunten).
3. Registrera domännamn och motsvarande DNS-konton för certifikat som ska hanteras automatiskt i `cert.*`-statusbord.

`proto/cert/deploy.js` kapslar in ovanstående SQL-import och funktionsdistribution och kan användas direkt som referens för automatiserad distributionsingång.

## Utfärdning och rensningsstatusmaskin

- Certifikatutfärdning: Går igenom ny order, inväntar att DNS-utmaningen träder i kraft, pollar ACME-ordern, skickar in CSR och sparar certifikat. Vid misslyckande övergår till exponentiell backoff och skriver till `ops.err_log` samt aktiverar varningsfunktionen när alla försök är slut.
- DNS-utmaningsrensning: Verifikationsposter lägger automatiskt in i rensningskön när de löper ut; innan DNS ändras verifieras ägarposten för att undvika att oavsiktligt ta bort `TXT`-poster som inte hanteras av detta system.

## Nästa steg

- [Varmladdning och multiendpointpushning](./sync.md): Lär dig hur certifikat varmladdas till e-postservicen och pushas till moln-CDN eller TCP-mål.
- [E-postsaktivering och domänverifiering](../mail/provision.md): Återanvänd automatiskt utfärdade TLS-certifikat i e-postservicen.
