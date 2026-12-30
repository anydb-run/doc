# Aktivácia a nasadenie

Certifikátová automatizácia v AnyDB sa realizuje na základe „tabuľky stavu databázy + SQL trigerov + pravidelného skenovania + funkčného runtime" pre plnú automatizáciu výdaja a obnovenia certifikátov. Certifikáty sa zapisujú do `anydb.tls_cert_store` na hot reload poštového service a databázy bez reštartu.

Zdrojový kód modulu sa nachádza v `proto/cert/`. Stav procesov sa ukladá výlučne do tabuľky databázy – nezávisí od stavu v pamäti – a po reštarte procesu sa automaticky obnoví.

## Zloženie a závislosti

- `pg_cron`: Po zapnutí `cron.nt` sa pomocou pravidelných úloh periodicky spúšťa plné skenovanie (`worker:///cert/scan`).
- Funkčný runtime: Zapnutie `worker.nt`, nasadenie funkcie certifikátového automatizovania a prepojenie s databázou.
- Doménové DNS rozhranie: Podporuje automatické čítanie, zapisovanie a čistenie ACME `DNS-01` overovacích `TXT` záznamov prostredníctvom cloudových DNS API Alibaba Cloud, Huawei Cloud a Tencent Cloud.

## Kroky nasadenia

1. Do cieľovej databázy importujte inicializačné skripty z `proto/cert/sql/` (vytvorenie tabuľiek, stavové funkcie, triggery a pravidelná skenovacia úloha).
   - Triggery spúšťajú funkcie pomocou `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; podrobnosti pozri [Volanie funkcií trigerami](../fn/trigger.md).
   - Skript pravidelnej úlohy `50_cron.sql` zaregistruje skenovanie každú minútu:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Nasaďte funkciu certifikátového automatizovania (`proto/cert/package/worker/`), uistite sa, že cesta použitá v `anydb.invoke` smeruje na ten istý vstupný bod funkcie, a podľa [Aktivácie a nasadenia](../fn/provision.md) konfigurujte kľúč funkcie (úvery cloudového DNS a kľúč ACME účtu sa ukladajú pomocou obalového šifrovania, nie do kódového balíka).
3. V stavových tabuľkach `cert.*` zaznamenajte domény, ktoré vyžadujú automatické spravovanie certifikátov, a príslušný DNS účet.

`proto/cert/deploy.js` obsahuje zapouzdrený proces importu SQL a nasadenia funkcií, ktorý možno priamo použiť ako referenčný vstupný bod pre automatizované nasadenie.

## Stavový automat výdaja a čistenia

- Vydanie certifikátu: postupne prechádza vytvorením novej objednávky, čakaniem na platnosť DNS výzvy, opytovaním stavu ACME objednávky, odoslaním CSR a uložením certifikátu. Pri zlyhaní sa prechádza do exponenciálneho odmeškania; po vyčerpaní opakovaní sa zapíše do `ops.err_log` a spustí sa funkcia upozornenia.
- Čistenie DNS výzvy: Po vypršaní lehoty overovacieho záznamu sa automaticky zaradí do fronty čistenia. Pred úpravou DNS sa overí vlastníctvo záznamu, aby sa predišlo náhodnému zmašaniu `TXT` záznamov, ktoré nespravuje tento systém.

## Ďalšie kroky

- [Hot reload a push na viacero koncových bodov](./sync.md): Zistite, ako sa certifikáty hot reloadujú do poštového service a ako sa pushujú na cloudový CDN alebo TCP cieľ.
- [Aktivácia poštového service a overovanie domény](../mail/provision.md): Znovupoužitie automaticky vydaného TLS certifikátu v poštovom service.
