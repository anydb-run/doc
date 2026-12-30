# Zagon in namestitev

Modul za samodejno izdajanje certifikatov v AnyDB se temelji na "tabelah stanja v BDI + SQL sprožilcih + obdobjskem skeniranju + tekočem okolju za funkcije" in omogoča samodejno izdajanje ter podaljševanje v celotnem postopku. Certifikati se zapišejo v `anydb.tls_cert_store`, kjer so na voljo za toplo nalaganje brez ponovnega zagona v pošti storitvi in v bazi podatkov.

Izvorna koda modula je v `proto/cert/`. Vsa stanja postopka so trajno shranjena v tabelah baze podatkov, brez odvisnosti od pomnilnika za ohranjanje stanja nalog; po ponovnem zagonu procesa se stanje samodejno obnovi.

## Sestava in odvisnosti

- `pg_cron`: Ko je omogočeno `cron.nt`, se z načrtovano nalogo periodično zbudi popolno skeniranje (`worker:///cert/scan`).
- Tekoče okolje za funkcije: Omogočite `worker.nt`, namestite funkcijo za samodejno izdajanje certifikatov in jo povežite s bazo podatkov.
- DNS vmesnik za domenska imena: Podpira samodejno branje, pisanje in čiščenje zapisov `TXT` za preverjanje ACME `DNS-01` prek oblak DNS API-jev Alibabe, Huaweija in TenCenta.

## Postopki namestitve

1. V ciljni bazi podatkov uvozite inicializacijske skripte iz `proto/cert/sql/` (ustvarjanje tabel, funkcije stanja, sprožilci in naloge za obdobjsko skeniranje).
   - Sprožilci prek `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` in `anydb.invoke('/cert/alert')` zbudijo funkcije. Podrobnosti glejte v [Klic funkcij s sprožilci](../fn/trigger.md).
   - Skript načrtovane naloge `50_cron.sql` registrira nalog skeniranja vsako minuto:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Namestite funkcijo za samodejno izdajanje certifikatov (`proto/cert/package/worker/`), da je pot, ki jo uporablja `anydb.invoke`, usklajena z isto funkcijo vstopne točke, in po [Zagon in namestitev](../fn/provision.md) konfigurirajte ključe funkcij (oblak DNS poverila in ACME ključi računa se shranjujejo z ovojno šifriranje in se ne zapišejo v kodo paketa).
3. V tabelah stanja `cert.*` zabeležite domena imena, za katera želite samodejno upravljanje certifikatov, in ustrezne DNS račune.

`proto/cert/deploy.js` že vsebuje navedeni postopek uvoza SQL in namestitve funkcij ter ga je mogoče neposredno uporabiti kot začetno točko za samodejno namestitev.

## Stanjski avtomat za izdajanje in čiščenje

- Izdajanje certifikatov: postopoma poteka ustvarjanje naročila, čakanje na veljavnost DNS izziva, vpraševanje ACME naročila, oddaja CSR in shranjevanje certifikata; ob neuspehu se preklopi v eksponentno odstopanje, po izčrpanju ponovnih poskusov se zapiše v `ops.err_log` in sproži funkcija opozorila.
- Čiščenje DNS izzivov: Ko poteka rok veljavnosti zapisa za preverjanje, se ta samodejno uvrsti v vrsto za čiščenje; pred spremembo DNS se preveri lastništvo zapisa, da se izognete nesretnemu brisanju zapisov `TXT`, ki jih ne upravlja ta sistem.

## Naslednji korak

- [Toplo nalaganje in posredovanje na več ciljev](./sync.md): Spoznajte, kako se certifikati toplo naložijo v pošto storitev in posredujejo v oblak CDN ali TCP cilje.
- [Zagon pošte in preverjanje domenskih imen](../mail/provision.md): Ponovno uporabite samodejno izdane TLS certifikate v pošti storitvi.
