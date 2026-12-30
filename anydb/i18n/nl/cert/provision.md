# Inrichting en implementatie

De certificatautomatiseringsmodule van AnyDB is gebaseerd op 'database statustabellen + SQL-triggers + periodieke scans + functieruntijd' voor volledig geautomatiseerde uitgifte en vernieuwing van certificaten. Certificaten worden geschreven naar `anydb.tls_cert_store` voor hot-loading door de mailservice en de database zonder herstart.

De broncode van de module bevindt zich in `proto/cert/`. Alle processtatussen worden persistent opgeslagen in databasetabellen en zijn niet afhankelijk van het geheugen voor het bewaren van takenstatus; na een herstart van het proces herstelt de module zich automatisch.

## Opbouw en afhankelijkheden

- `pg_cron`: na het inschakelen van `cron.nt` wordt via een geplande taak periodiek een volledige scan geactiveerd (`worker:///cert/scan`).
- Functietheruntime: schakel `worker.nt` in, implementeer de certificatautomatiseringsfunctie en koppel de database.
- Domein-DNS-interface: ondersteunt automatisch lezen, schrijven en opruimen van ACME `DNS-01`-validatie-`TXT`-records via de cloud-DNS-API's van Alibaba Cloud, Huawei Cloud en Tencent Cloud.

## Implementatiestappen

1. Importeer de initialisatiescripts onder `proto/cert/sql/` in de doeldatabase (tabellaanmaak, statusfuncties, triggers en geplande scantaken).
   - Triggers activeren functies via `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` en `anydb.invoke('/cert/alert')`; zie voor details [Triggers die functies aanroepen](../fn/trigger.md).
   - Het geplande-taakscript `50_cron.sql` registreert een scantak per minuut:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Implementeer de certificatautomatiseringsfunctie (`proto/cert/package/worker/`), zorg dat het pad dat `anydb.invoke` gebruikt naar dezelfde functie-ingangspunt wijst, en configureer de functiesleutels conform [Activering en implementatie](../fn/provision.md) (cloud-DNS-geloofsbewijzen en ACME-account-sleutels worden via envelop-versleuteling opgeslagen en niet in het codepakket geschreven).
3. Registreer in de `cert.*`-status-tabellen de domeinen die certificaten automatisch willen beheren en de bijbehorende DNS-accounts.

`proto/cert/deploy.js` omsluit het bovenstaande SQL-import- en functie-implementatieproces en kan rechtstreeks als referentie-ingangspunt voor geautomatiseerde implementatie worden gebruikt.

## Uitgifte- en opruimstatemachine

- Certificatuitgifte: loopt achtereenvolgens door nieuwe order aanmaken, wachten tot de DNS-uitdaging actief is, ACME-orders pollen, CSR indienen en certificaat opslaan; bij mislukking wordt exponentiële backoff toegepast en wordt na uitputting van de herpogingen geschreven naar `ops.err_log` en de alarmfunctie getriggerd.
- DNS-uitdaging opruimen: verlopen validatierecords gaan automatisch in de opruimwachtrij; voordat DNS wordt gewijzigd, wordt het eigendomsrecord eerst geverifieerd om het per ongeluk verwijderen van `TXT`-records die niet door dit systeem worden beheerd te voorkomen.

## Volgende stap

- [Hot reload en multi-endpoint push](./sync.md): leer hoe certificaten hot-ge worden geladen in de mailservice en worden gepusht naar cloud-CDN's of TCP-doelen.
- [Mailservice-activering en domeinverificatie](../mail/provision.md): hergebruik geautomatiseerd uitgegeven TLS-certificaten in de mailservice.
