# Aktivering en Implementering

AnyDB se sertifikatoomatiseringsmodule is gebaseer op 「databasestatuskaart + SQL-ontstokers + gereelde skanning + funksie-runtime」 om die volledige prosesis van outomatiese uitreiking en vernuwing te implementeer, en skryf die sertifikate in `anydb.tls_cert_store` vir e-posdienste en databasis se nul-herslae-hotlaaiing.

Die modulesoekode is geleë in `proto/cert/`; die prosessstatus is heeltemal in databasistabelle gepersisteerd, sonder afhanklikheid op geheue om taakstatus te stoor, en kan outomaties herstel word na 'n prosesherslaa.

## Samestelling en Afhanklikhede

- `pg_cron`: Nadat `cron.nt` aktief gemaak is, word gereelde taake gebruik om die volledige skanning gereeld aan te wek (`worker:///cert/scan`).
- Funksie-runtime: Maak `worker.nt` aktief, implementeer die sertifikatoomatiseringsfunksies en bind die databasis.
- Domeinnaam DNS-koppelvlak: Ondersteun outomatiese lees/skryf en opruiming van ACME `DNS-01`-verifikasie-`TXT`-rekordes via die wolk DNS API's van Aliyun, Huawei Cloud en Tencent Cloud.

## Implementeringsstappe

1. Importeer die inisialiseringsskripte onder `proto/cert/sql/` in die teikendatabasis (tabelskepping, statusfunksies, ontstokers en gereelde skanderingstake).
   - Ontstokers wek funksies aan deur `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; sien [Ontstokers roep funksies aan](../fn/trigger.md) vir besonderhede.
   - Die gereelde taakskrif `50_cron.sql` registreer 'n elke-minute-skanderingstaak:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Implementeer die sertifikatoomatiseringsfunksies (`proto/cert/package/worker/`), verseker dat die pad wat `anydb.invoke` gebruik na dieselfde funksie-ingangspunt kaarteer, en konfigureer die funksie-sleutels volgens [Aktivering en Implementering](../fn/provision.md) (wolk DNS-kredensials en ACME-rekening-sleutels word via omhulselsversleuteling gestoor en nie in die kodepakket geskryf nie).
3. Registreer die domeinne wat outomatiese sertifikabeheur benodig en die ooreenstemmende DNS-rekeninge in die `cert.*` statuskaarte.

`proto/cert/deploy.js` het die bogenoemde SQL-import- en funksie-implementeringsprosedures gekapsel en kan direk as outomatiese implementeringstoegangspunt verwys word.

## Uitreiking- en Opruimingstoestasmienne

- Sertifikatuitreiking: beweeg opeenvolgend deur nuwe bestellingskepping, wag vir DNS-uitdaging in werking te tree, pols ACME-bestellings, dien die CSR in en stoor die sertifikaat; by mislukking tree eksponensiële terugtrekking in, en nadat herhaalde pogings uitgeput is, word in `ops.err_log` geskryf en die alarmfunksie getrig.
- DNS-uitdaging opruiming: nadat verifikasie-rekordes verval het, tree hulle outomaties in die opruimingskoeë in; voor DNS-wysigings, verifieer die eienaarskaprekordes om onbedoelde opskorting van `TXT`-rekordes wat nie deur hierdie stelsel bestuur word nie, te vermy.

## Volgende stap

- [Hotlaaiing en multi-knoop-verspreiding](./sync.md): Ontdek hoe sertifikate hot-gelaai word na e-posdienste en na wolk-CDN's of TCP-doelwitte versprei word.
- [E-pos-aktivering en domeinverifikasie](../mail/provision.md): Hergebruik outomaties uitgereikte TLS-sertifikate in e-posdienste.
