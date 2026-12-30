# Paratoi a Phlethu

Mae modwl awtomatig cyfadd AnyDB yn seiliao ar "tabell cyflym data + triglwyr SQL + sganiad wedi'i seilio amser + amgylchedd rhedeg gweithrediadau" i weithredu cynhyrchu a hadnewyddu cyfadd yn llawn awtomatig, ac yn ysgrifennu'r cyfadd i `anydb.tls_cert_store` er mwyn i wasanaeth post a'r data eu llwytho'n bryf heb adferi.

Mae cod man ffynhonnell y modwl yn lleoli mewn `proto/cert/`; mae cyflwr y broses yn cael ei baratoi ar y ddaear mewn tablau data, nid yw'n dibynnu ar gof i storio cyflwr dasg, ac mae'n adfer yn awtomatig ar ôl adferi'r broses.

## Cydrannau a Dibyniaethau

- `pg_cron`: ar ôl galluogi `cron.nt`, defnyddir dasg amserlenedig i waffru sganiad llawn ar drod (`worker:///cert/scan`).
- Amgylchedd rhedeg gweithrediadau: galluogwch `worker.nt`, plithwch weithrediadau awtomatig cyfadd a pherthyn y data.
- Rhyngwyneb DNS domein: cynhwysir darllen, ysgrifennu a glanhau recordau `TXT` dilysu `DNS-01` ACME yn awtomatig trwy API DNS ymgleid Alibaba Cloud, Huawei Cloud a Tencent Cloud.

## Camau Plethu

1. Mewnsodwch y sgripti paratoi o dan `proto/cert/sql/` (crab tablau, gweithrediadau cyflym, triglwyr a dasg sganiad amserlenedig) yn y data targed.
   - Mae triglwyr yn gaffru gweithrediadau trwy `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; gweler [Triglwyr sy'n galw gweithrediadau](../fn/trigger.md) am fanylle.
   - Bydd y sgript dasg amserlenedig `50_cron.sql` yn cofrestru dasg sganiad bob munud:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Plithwch weithrediadau awtomatig cyfadd (`proto/cert/package/worker/`), sicrhewch fod llwybr `anydb.invoke` yn cyfeirio at fynegyn y gweithrediad yr un fath, a pharatoi allwedd y gweithrediad yn ôl [Paratoi a Phlethu](../fn/provision.md) (mae creddyddion DNS ymgleid a allwedd cyfrif ACME yn cael eu storio trwy amgwlud amgylch, ac nid eu ysgrifennu yn y pecyn cod).
3. Cofrestrwch domainau sydd angen rhwymo cyfadd awtomatig a chreidiannau DNS cyfatebol yn y tablau cyflym `cert.*`.

Mae `proto/cert/deploy.js` wedi amgáu'r broses llawn o fewnosod SQL a phlith gweithrediadau uchod, ac mae'n gallu gweithredu fel mynegyn paratoi awtomatig.

## Peiriant Cyflym Cynhyrchu a Glanhau

- Cynhyrchu cyfadd: yn dilyn drefn - crando newid, aros effeithio her DNS, sganio drefn ACME, cyflwyno CSR a chadw'r cyfadd; ar fethiant, mynnwn i gynffon esbonyddol, ac ar dderfnyddu aildalwenni, ysgrifennir i `ops.err_log` ac awgrym y gweithrediad rhybudd.
- Glanhau her DNS: ar ôl i recordau dilysu dod i ben, maent yn mynd i'r ciw glanhau'n awtomatig; cyn newid DNS, dilyswch recordau priodoledd i osgoi dileu recordau `TXT` sydd ddim dan reolaeth y system hon yn anghywir.

## Camau Nesaf

- [Llwytho'n bryf a gwasgu i amgylcheddau lluosog](./sync.md): deall sut mae cyfadd yn cael eu llwytho'n bryf i wasanaeth post, eu gwasgu i CDN ymgleid neu nodedd TCP.
- [Paratoi post a dilysu domain](../mail/provision.md): ailddefnyddio cyfadd TLS a ddaethant yn awtomatig yn y gwasanaeth post.
