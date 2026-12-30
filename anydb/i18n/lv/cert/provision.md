# Aktivēšana un izvietojums

AnyDB sertifikātu automatizācijas modulis, izmantojot "datubāzes stāvokļa tabulu + SQL trigerus + periodisku skenēšanu + funkciju izpildes vidi", nodrošina pilnā procesa automātisko sertifikātu izdošanu un atjaunošanu un ieraksta sertifikātus `anydb.tls_cert_store`, lai e-pasta pakalpojums un datubāze var tos karsti ielādēt bez restartēšanas.

Moduļa avota kods atrodas `proto/cert/`. Visi procesa stāvokļi tiek pastāvīgi saglabāti datubāzes tabulās, neatkarīgi no atmiņas, un pēc procesa restartēšanas tiek automātiski atjaunoti.

## Sastāva daļas un atkarības

- `pg_cron`: pēc `cron.nt` ieslēgšanas izmanto periodiskus uzdevumus, lai regulāri aktivizētu pilnu skenēšanu (`worker:///cert/scan`).
- Funkciju izpildes vide: ieslēgt `worker.nt`, izvietot sertifikātu automatizācijas funkcijas un piesaistīt datubāzi.
- Domēna DNS saskarne: atbalsta ACME `DNS-01` verifikācijas `TXT` ierakstu automātisko lasīšanu, rakstīšanu un attīrīšanu, izmantojot Alibaba Cloud, Huawei Cloud un Tencent Cloud mākoņa DNS API.

## Izvietojuma soļi

1. Mērķdatubāzē importējiet `proto/cert/sql/` sākotnējo skriptu kopumu (tabulu izveide, stāvokļa funkcijas, trigeri un periodiskie skenēšanas uzdevumi).
   - Trigeri izsauc funkcijas, izmantojot `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; sīkāku informāciju skatīt [Trigera izsauktās funkcijas](../fn/trigger.md).
   - Periodiskā uzdevuma skripts `50_cron.sql` reģistrē minūšu skenēšanas uzdevumu:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Izvietojiet sertifikātu automatizācijas funkcijas (`proto/cert/package/worker/`), pārliecinieties, ka `anydb.invoke` izmantotais ceļš ir saistīts ar tā paša funkcijas ieeju, un, saskaņā ar [Aktivēšana un izvietojums](../fn/provision.md), konfigurējiet funkcijas atslēgas (mākoņa DNS pieteikumi un ACME konta atslēgas tiek glabātas ar apvalka šifrēšanu un netiek rakstītas kodola paketē).
3. `cert.*` stāvokļa tabulā reģistrējiet domēnus, kuriem nepieciešama sertifikātu automātiskā pārvaldība, un atbilstošos DNS kontus.

`proto/cert/deploy.js` satur iepriekšminētā SQL importēšanas un funkciju izvietojuma procesa apvalku, ko var tieši izmantot kā automatizētā izvietojuma sākumpunktu.

## Izdošanas un attīrīšanas stāvokļu mašīna

- Sertifikātu izdošana: secīgi iziet cauri jaunā pasūtījuma izveidei, gaidīšanai, kam DNS izaicinājums stājas spēkā, ACME pasūtījuma nodaļai, CSR iesniegšanai un sertifikāta saglabāšanai; pie kļūdas tiek aktivizēta eksponenciālā atpakaļgaita, un, beidzoties atkārtotajiem mēģinājumiem, ieraksta `ops.err_log` un izsauk brīdinājuma funkciju.
- DNS izaicinājuma attīrīšana: pēc verificācijas ieraksta derīguma beigas tas automātiski iekļauj attīrīšanas rindā; pirms DNS izmaiņām vispirms pārbaudītu piederības ierakstu, lai izvairītos no `TXT` ierakstu, kurus šī sistema nepārvalda, nejaušas dzēšanas.

## Nākamais solis

- [Karšā ielāde un daudzu galu nodaļa](./sync.md): uzziniet, kā sertifikāti tiek karši ielādēti e-pasta pakalpojumā un nosūtīti uz mākoņa CDN vai TCP mērķiem.
- [E-pasta aktivēšana un domēna verifikācija](../mail/provision.md): e-pasta pakalpojumā atkārtoti izmantojiet jau automātiski izdotos TLS sertifikātus.
