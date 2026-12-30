# Aktivering og utplassering

AnyDBs mod for automatisert sertifisering er basert på «databasestatus-tabeller + SQL-triggere + tidsstyrt skanning + funksjonskjøring» og gjennomfører fullautomatisk utstedelse og fornyelse av hele prosessen. Sertifikater skrives til `anydb.tls_cert_store` for varmlasting uten omstart av e-postservicen og databasen.

Modulens kildkode ligger i `proto/cert/`. All prosessen status er persistert i databasens tabeller og er ikke avhengig av minne for lagring av oppgavestatus. Ved prosessgjenstart gjenopprettes den automatisk.

## Oppbygging og avhengigheter

- `pg_cron`: Når `cron.nt` er aktivert, brukes tidsstyrte oppgaver til periodisk å vekke opp full skanning (`worker:///cert/scan`).
- Funksjonskjøring: Aktiver `worker.nt`, utplasser funksjonen for automatisk sertifisering og binder den til databasen.
- DNS-grensesnitt for domenenavn: Understøtter automatisk lesing, skriving og oprydding av ACME- `DNS-01`-verifiserings- `TXT`-poster via sky-DNS APIer fra Alibaba Cloud, Huawei Cloud og Tencent Cloud.

## Utplasseringssteg

1. Importer initieringsskriptene under `proto/cert/sql/` i måldatabasen (tabelloppretting, statusfunksjoner, triggere og tidsstyrte skanningsoppgaver).
   - Triggere vekker opp funksjoner via `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` og `anydb.invoke('/cert/alert')`. Se [Triggere kaller funksjoner](../fn/trigger.md) for detaljer.
   - Tidsstyrte oppgavaskriptet `50_cron.sql` registrerer en minuttvis skanningsoppgave:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Utplasser funksjonen for automatisk sertifisering (`proto/cert/package/worker/`), og sikrer at stien som `anydb.invoke` bruker, peker mot samme funksjonseinngang. Konfigurer funksjonstester i henhold til [Aktivering og utplassering](../fn/provision.md) (sky-DNS-bevis og ACME-kontonøkkel lagres med konvoluttkryptering og skrives ikke inn i kodepakken).
3. Registrer domenenavnene som skal ha automatisk sertifikatstyre og de tilhørende DNS-kontoene i `cert.*`-statustabellene.

`proto/cert/deploy.js` inkapsulerer den ovennevnte prosessen for SQL-import og funksjonsutplassering, og kan brukes direkte som referanse for automatisk utplassering.

## Tilstandsautomat for utstedelse og oprydding

- Sertifikating: Går gjennom oppretting av ny bestilling, venting på at DNS-utfordringen trer i kraft, polling av ACME-bestilling, innsending av CSR og lagring av sertifikat. Ved feil overgår til eksponentiell tilbaking, og etter at gjenforsøkene er oppbrukt, skrives til `ops.err_log` og en alarmfunksjon utløses.
- Oprydding av DNS-utfordring: Når verifiseringspostene utløper, overgår de automatisk til opryddingskøen. Før DNS endres, bekreftes eierpostene for å unngå utilsiktet sletting av `TXT`-poster som ikke styres av dette systemet.

## Neste steg

- [Varmlasting og multiplattform-push](./sync.md): Lær hvordan sertifikater varmlastes til e-postservicen og pusher til sky-CDN eller TCP-mål.
- [Aktivering av e-post og domeneverifisering](../mail/provision.md): Gjenbruk automatisk utstedte TLS-sertifikater i e-postservicen.
