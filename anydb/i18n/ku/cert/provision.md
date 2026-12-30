# Çalakirin û Dabarkirin

Modûla otomasyona sertîfîkaya AnyDB li ser "tabloya rewşa databêzê + tetîkên SQL + şeqavandina bernamekirî + runtime-a fonksiyonê" ye, nîşandina û nûjenkirina otomatîk a hemû pêvajo pêk tîne, û sertîfîka li `anydb.tls_cert_store` de dihewîne ji bo barandina germ a bê restart a karwana mailê û databêzê.

Koda çavkanî ya modûlê li `proto/cert/` ye, rewşa hemû pêvajoyan li tabloyên databêzê de dihewîne, ne li ser bîrê rewşa karan diparêze, piştî restarta pêvajoyê dikare otomatîk vegerîne.

## Beş û Girêdayî

- `pg_cron`: piştî çalakkirina `cron.nt`, bi karên bernamekirî bi awayekî periyodîk şeqavandina giştî radiwestinê (`worker:///cert/scan`).
- Runtime-a fonksiyonê: `worker.nt` çalak bike, fonksiyonên otomasyona sertîfîkayê dabirke û databêzê bi ve girêbide.
- API-a DNS-a navçeyê: piştgiriya xwendin, nivîsîn û paqijkirina otomatîk a têkilî `TXT` yên verîfîkasyona `DNS-01` ya ACME bi API-yên xwezaya DNS a Alibaba Cloud, Huawei Cloud, Tencent Cloud pêk tîne.

## Gava Dabarkirinê

1. Li databêza armanc de skripteke destpêkê ya li bin `proto/cert/sql/` de import bike (avakirina tabloyan, fonksiyonên rewşê, tetîk û kare şeqavandina bernamekirî).
   - Tetîk bi `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` fonksiyonê radiwestinê, binihûre li [Tetîk Fonksiyonê Dixe Kar](../fn/trigger.md).
   - Skripta karê bernamekirî `50_cron.sql` kare şeqavandina her deqeyekê qeyd dike:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Fonksiyonên otomasyona sertîfîkayê dabirke (`proto/cert/package/worker/`), piştrast bike ku rêya `anydb.invoke` ya ku tê bikarhatin heman deriyê fonksiyonê dixe, û li gorî [Çalakirin û Dabarkirin](../fn/provision.md) koda fonksiyonê veqetîne (navnîşên xwezaya DNS û koda hesabê ACME bi şifreya qopê tên parastin, ne li pakêta kodê de tên nivîsîn).
3. Li tabloya rewşa `cert.*` de navçeyên ku pêwîstiya wan bi rêveberiya otomatîk a sertîfîka heye û hesabên DNS ên têkildar qeyd bike.

`proto/cert/deploy.js` gava SQL-a importkirin û dabarkirina fonksiyonê yên jorîn pak dike, dikare raster wekî deriyek dabarkirina otomatîk wekî referans were bikarhatin.

## Makîna Rewşa Nîşandin û Paqijkirinê

- Nîşandina sertîfîkayê: bi rê ve navîna derxistina nû, çawê destpêbûna çavkeriya DNS, şeqavandina derxistina ACME, raberkirina CSR û parandina sertîfîkayê; carê teqîn de, li rewşa vegerîna eksponansiyel dikeve, piştî wîdanîna dubareyê li `ops.err_log` de nivîse û fonksiyona alarmê radiwestinê.
- Paqijkirina çavkeriya DNS: piştî wergihîştina dema têkilî de otomatîk li navçeya paqijkirinê dikeve; berî guhertina DNS, têkilî xwebûnê piştrast bike, ji bo pêşîgirtina jêbirina têkilî `TXT` yên ku ne ji hêla vê sîstemê ve tên rêveberî.

## Gava Piştre

- [Barandina Germ û Şandin li Ser Çend Rûberan](./sync.md): fêm bike ka sertîfîka çawa bi karwana mailê ve tê barandina germ û li xwezaya CDN an armancên TCP de tê şandin.
- [Çalakirina Mailê û Verifikirina Navçeyê](../mail/provision.md): li karwana mailê de sertîfîkaya TLS-a ku hatî otomatîk nîşandinê dubare bi kar bîne.
