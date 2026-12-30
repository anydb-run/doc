# Kuanzisha na Kudhibitisha

Moduli ya outomatiki ya vicheti ya AnyDB inajengwa kwenye «meja ya hali ya databeasi + trigger za SQL + ukaguzi wa wakati + rasilimali ya namba» ili kufikisha mchakato kamili wa utoaji na usawazishaji wa vicheti kwa outomatiki, na kuandika vicheti kwenye `anydb.tls_cert_store` ili huduma ya barua pepe na databeasi ziweze kuboresha bila kusimamisha.

Chanzo cha moduli chipo kwenye `proto/cert/`, hali ya mchakato zote zimehifadhiwa kwa uendelevu kwenye meja za databeasi, hazitegemei kumbukumbu kuhifadhi hali ya majukumu, na baada ya kufungusha rasilimali mchanganyiko unajilinda upya kwa outomatiki.

## Vipengele na Vitendakazi

- `pg_cron`: baada ya kuwasha `cron.nt`, jukumu la wakati huathibu ukaguzi kamili kwa awamu (`worker:///cert/scan`).
- Rasilimali ya namba: washa `worker.nt`, dhibitisha namba ya outomatiki ya vicheti na kuiunganisha na databeasi.
- Kiingilio cha DNS ya jina la wavuti: kinaruhusu kuandika, kusoma na kusafisha kwa outomatiki rekodi za `TXT` za uthibitisho wa `DNS-01` ya ACME kupitia API za DNS ya awamu za Alibaba Cloud, Huawei Cloud na Tencent Cloud.

## Hatua za Udhibitisho

1. Ingiza script za uanzisho zilizoko chini ya `proto/cert/sql/` kwenye databeasi lengo (kujenga meja, namba za hali, trigger na majukumu ya ukaguzi wa wakati).
   - Trigger hudhihirisha namba kupitia `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`, angalia [Namba zikitwa na Trigger](../fn/trigger.md).
   - Script ya jukumu la wakati `50_cron.sql` hujikita kazi ya ukaguzi kila dakika:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Dhibitisha namba ya outomatiki ya vicheti (`proto/cert/package/worker/`), hakikisha kuwa njia inayotumwa na `anydb.invoke` inafanana na mlango mmoja wa namba, na weka kizinduo cha namba kulingana na [Kuanzisha na Kudhibitisha](../fn/provision.md) (vituambishi vya DNS ya awamu na kizinduo cha akaunti ya ACME vinahifadhiwa kwa usimbaji wa enzi, havikandwi kwenye kifurushi cha kodi).
3. Kwenye meja za hali za `cert.*`, andika majina ya wavuti yanayohitaji usimamizi wa outomatiki wa vicheti pamoja na akaunti za DNS zinazolingana nayo.

`proto/cert/deploy.js` imekaza mchakato wa uingizaji wa SQL na udhibitishaji wa namba uliotajwa hapo juu, na inaweza kutumika moja kwa moja kama kiambishi cha udhibitishaji wa outomatiki.

## Mashine ya Hali ya Kutoa na Kusafisha

- Utoaji wa cheti: kufuata kwa mpangilio wa kuunda oda mpya, kutesea ukatili wa DNS kufanya kazi, kuuliza kwa awamu oda ya ACME, kutoa CSR na kuhifadhi cheti; kwa kushindwa, ingia kwenye mrejesho wa takamunda, baada ya kugharimu michakani ya upya, andika kwenye `ops.err_log` na kudhihirisha namba ya tahadhia.
- Usafishaji wa ukatili wa DNS: baada ya rekodi za uthibitisho kumalizika muda wao, kwa outomatiki zingia kwenye mstari wa kusafisha; kabla ya kubadilisha DNS, kwanza thibitisha rekodi za mwenendo ili kuzuia kufuta kwa kosa rekodi za `TXT` zisizosimamiwa na mfumo huu.

## Hatua Zifuatazo

- [Kuboresha Bila Kusimamisha na Usafirishaji kwa Matomo Mengi](./sync.md): jinsi cheti zinavyoingizwa bila kusimamisha kwa huduma ya barua pepe, na kusafirishwa kwa CDN ya awamu au lengo la TCP.
- [Kuanzisha Huduma ya Barua Pepe na Uthibitisho wa Jina la Wavuti](../mail/provision.md): kutumia upya vicheti vya TLS vilivyotoa kwa outomatiki kwenye huduma ya barua pepe.
