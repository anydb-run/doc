# Pagbukas at Pagsasadyo

Ang sertipiko-automation module ng AnyDB ay nakabase sa 「database status table + SQL trigger + scheduled scan + function runtime」 upang makamitigay ng awtomatikong pagpapalabas at pagpa-update ng sertipiko sa buong proseso, at inilalagay ang sertipiko sa `anydb.tls_cert_store` para sa zero-restart hot loading ng email service at database.

Nasa `proto/cert/` ang source code ng modulo; ang lahat ng status ng proseso ay permanenteng nakalagay sa database tables, hindi nakadepende sa memory para sa pag-iwas ng task status, kaya pagkatapos i-restart ang process, awtomatikong muling mabubuhay ang mga task.

## Mga Bahagi at Dependency

- `pg_cron`: Pagkatapos i-activate ang `cron.nt`, ginagamit ang scheduled task para sa regular na pag-activate ng full scan (`worker:///cert/scan`).
- Function runtime: I-activate ang `worker.nt`, mag-deploy ng sertipiko-automation function at i-bind ang database.
- Domain DNS interface: Sinusuportahan ang awtomatikong pagbabasa, pagsulat, at paglilinaw ng ACME `DNS-01` verification `TXT` records gamit ang cloud DNS API ng Alibaba Cloud, Huawei Cloud, at Tencent Cloud.

## Mga Hakbang sa Pag-deploy

1. Sa target database, i-import ang mga initialization script nasa `proto/cert/sql/` (table creation, status functions, triggers, at scheduled scan tasks).
   - Ang mga trigger ay nag-activate ng mga function gamit ang `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; tingnan ang detalye sa [Trigger Function Calls](../fn/trigger.md).
   - Ang scheduled task script `50_cron.sql` ay magre-register ng per-minute scan task:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Mag-deploy ng sertipiko-automation function (`proto/cert/package/worker/`), siguraduhing ang path na ginagamit ng `anydb.invoke` ay nakamapping sa parehong function entry point, at sundan ang [Pagbukas at Pagsasadyo](../fn/provision.md) para sa function secret configuration (ang cloud DNS credentials at ACME account key ay inia-archive gamit ang envelope encryption, hindi isinasaad sa code package).
3. Sa `cert.*` status tables, i-register ang mga domain na kailangan ng automated certificate management at ang korresponding DNS account.

Ang `proto/cert/deploy.js` ay naglalaman na ng nabanggit sa itaas na SQL import at function deployment process, kaya maaaring gamitin agad bilang automated deployment entry point reference.

## Mga Estado ng Pagpapalabas at Paglilinis

- Pagpapalabas ng sertipiko: Isusundan ang proseso ng paggawa ng bago mong order, paghihintay na gumana ang DNS challenge, pag-poll ng ACME order, pagsusumite ng CSR at pagsasave ng sertipiko; kapag nabigo, pumapasok sa exponential backoff, at pagkatapos maubusan ang mga retry, isusulat sa `ops.err_log` at i-trigger ang alert function.
- Paglilinis ng DNS challenge: Pagkatapos mag-expire ang verification record, awtomatikong pumasok sa cleanup queue; bago baguhin ang DNS, unang i-verify ang ownership record upang maiwasan ang pagkakamali sa pagtatanggal ng mga `TXT` record na hindingi-nakokontrol ng system na ito.

## Susunod na Hakbang

- [Hot Loading at Multi-end Push](./sync.md): Alamin kung paano hot-load ang sertipiko sa email service, at i-push sa cloud CDN o TCP target.
- [Email Provisioning at Domain Verification](../mail/provision.md): Gumamit ulit ng awtomatikong na-issueng TLS sertipiko sa email service.
