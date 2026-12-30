# Aðgæsla og setja upp

Sjálfvirk vottunareining AnyDB byggir á [gagnagrunnsskilyrðastaflur + SQL-spriðar + tímasettur skoðunarferli + fallkjarri] til að sjálfvirkja útgáfu og endurnýjun vottana í heildarferlinu og skrifar vottanir í `anydb.tls_cert_store` til heitaheildunar án endurræsingar fyrir póstþjónustu og gagnagrunn.

Efniskóða einingarinnar er í `proto/cert/`. Staða ferlis er öll varanleg geymd í gagnagrunnssöfnum, án þess að reiða á minni til að geyma verkefnastaða. Ferlið getur sjálfkrafa endurheimtað eftir endurræsingu.

## Samsetning og eftirlögur

- `pg_cron`: Þegar `cron.nt` er virkjað, notar tímasettur ferli reglulega vekjur fyrir heildarskoðun (`worker:///cert/scan`).
- Fallkjarri: Virkja `worker.nt`, setja upp sjálfvirkar vottunarfall og tengja gagnagrunn.
- DNS-mótek vaðna: Styður sjálfvirkum skrif og lestur ásamt hreinsun á ACME `DNS-01` staðfestingarskrá `TXT` með DNS API frá Alibaba Cloud, Huawei Cloud og Tencent Cloud.

## Setningarathæfi

1. Flyttu inn upphafstillunarforritun í `proto/cert/sql/` (stofnun tafna, skilyrðafall, spriðar og tímasettur skoðunarferli) í markgagnagrunn.
   - Spriðar vekja fall með `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` og `anydb.invoke('/cert/alert')`; sjá ítarlegri upplýsingar í [Spriðar kalla fall](../fn/trigger.md).
   - Tímasettur ferlarforrit `50_cron.sql` skráir skoðunarferli á hverjum mínútu:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Setja upp sjálfvirkar vottunarfall (`proto/cert/package/worker/`), tryggja að slóðin sem `anydb.invoke` notar vísi í sama fallfang, og stilla falllykla samkvæmt [Aðgæsla og setja upp](../fn/provision.md) (DNS lykilupplýsingur og ACME aðgangsráð eru geymd með hneturnum-krufun og ekki skrifin í forritunarpakka).
3. Skrefa vaðn sem þarfnast sjálfstæðra vottunarstýringar og samsvarandi DNS aðgangsráð í `cert.*` skilyrðataflum.

`proto/cert/deploy.js` inniheldir staðlaða atferli fyrir ofangreindan SQL-flutning og fallsetningu og getur notað beint sem vísbót fyrir sjálfvirkri setningu.

## Útgáfa og hreinsun: Skilyrðavega

- Vottanarútgáfa: Fer í röð um stofnun nýs ferlis, bið eftir því að DNS áskorun gerist virk, skrunað ACME ferli, senda CSR og vista vottun; við mistök farið í vaxandi eftirbið, og eftir að endurprófunar eru þær niðurnærðar er skrifað í `ops.err_log` og viðvörunarfalli veitt.
- Hreinsun DNS áskorana: Staðfestingarskrá fer sjálfkrafa í hreinsunaröð sínum tíma loki; athuga eiginleika skrárrar áður en DNS er breytt til að forðast að eyða `TXT` skrá sem kerfið stjórna ekki.

## Næstu skref

- [Heitaheildun og fjölenda útvarp](./sync.md): Lærðu hvernig vottanir heitaheilda í póstþjónustu og eru útvarpaðar á DNS CDN eða TCP mark.
- [Póstaðgæsla og vaðnstaðfesting](../mail/provision.md): Endurnýta sjálfvirkar vottunar TLS vottanir í póstþjónustunni.
