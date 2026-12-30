# Įrengimas ir diegimas

AnyDB sertifikatų automatizavimo modulis, veikia remiantis „duomenų bazės būsenos lentele + SQL trigeriai + planuotas skenavimas + funkcijų vykdytojas", automatiškai išduoda ir atnaujina sertifikatus visuose etapuose, o sertifkatą įrašo į `anydb.tls_cert_store` – taip el. pašto paslauga ir duomenų bazė gali jį įkelti karštai be sistemos paleidimo.

Modulio šaltinio kodas yra `proto/cert/` kataloge; viso proceso būsena išsaugoma duomenų bazės lentelėse, nesaugoma atmintyje, todėl po proceso paleidimo ji automatiškai atstatoma.

## Sudėtis ir priklausomybės

- `pg_cron`: įjungus `cron.nt`, planuotomis užduotimis periodiškai aktyvuojamas pilnas skenavimas (`worker:///cert/scan`).
- Funkcijų vykdytojas: įjunkite `worker.nt`, diekite sertifikatų automatizavimo funkciją ir susiekite ją su duomenų baze.
- Domeno DNS sąsaja: palaiko automatinius ACME `DNS-01` patvirtinimo `TXT` įrašų skaitymą, rašymą ir šalinimą per Aliba Cloud, Huawei Cloud ir Tencent Cloud debelio DNS API.

## Diegimo žingsniai

1. Tikslinėje duomenų bazėje importuokite inicializavimo skriptus iš `proto/cert/sql/` katalogo (lentelių kūrimas, būsenos funkcijos, trigeriai ir planuoto skenavimo užduotys).
   - Trigeriai aktyvuoja funkcijas per `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` – išsamiau žr. [Trigerių funkcijų iškvietimas](../fn/trigger.md).
   - Planuoto užduoties skriptas `50_cron.sql` registruoja kas minučių skenavimo užduotį:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Diekite sertifikatų automatizavimo funkciją (`proto/cert/package/worker/`), įsitikinkite, kad `anydb.invoke` kelias nurodo tą pačią funkcijos įėjimo tašką, ir pagal [Įrengimas ir diegimas](../fn/provision.md) sukonfigūruokite funkcijos raktus (debelio DNS patvirtinimo duomenys ir ACME paskyros raktai saugomi apvalkalo šifravimo būdu, neįrašomi į kodo paketą).
3. Į `cert.*` būsenos lenteles įtraukite domenus, kuriems reikia automatinio sertifikatų valdymo, ir atitinkamas DNS paskyras.

`proto/cert/deploy.js` jau apima aukščiau aprašytą SQL importavimo ir funkcijų diegimo procesą – jį galima tiesiogiai naudoti kaip automatizuoto diegimo pradžios tašką.

## Sertifikatų išdavimo ir šalinimo būsenų automatas

- Sertifikato išdavimas: iš eilės – naujo užsakymo sukūrimas, laukimas, kol DNS iššūkis įsijungia, ACME užsakymo klausimas, CSR pateikimas ir sertifikato išsaugojimas; klaidos atveju taikomas eksponentinis atšilimas, o išnaudojus bandymus įrašoma į `ops.err_log` ir aktyvuojama signalizacijos funkcija.
- DNS iššūkių šalinimas: patikrinimo įrašui pasibaigus galiojimo laikui, jis automatiškai patenka į šalinimo eilę; prieš keičiant DNS, patikrinamas įrašo savininkas, kad išvengtume netyčingo `TXT` įrašų, kurių ši sistema nenegežuoja, ištrylinimo.

## Toliau

- [Karštas įkėlimas ir siuntimas į kelis taškus](./sync.md): sužinokite, kaip sertifikatai karštai įkeliami į el. pašto paslaugą ir siunčiami į debelio CDN ar TCP tikslus.
- [El. pašto įrengimas ir domeno patvirtinimas](../mail/provision.md): el. pašto paslaugoje naudokite jau automatiškai išduotus TLS sertifikatus.
