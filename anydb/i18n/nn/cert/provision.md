# Aktivering og utplassering

Sertifikatautomatiseringsmodulen i AnyDB er bygd på «database-status.tabell + SQL-triggere + planleggt scanning + funksjonskjern» og gjennomfører heilautomatisk utstedjing og forlenging, og skriv sertifikata inn i `anydb.tls_cert_store` for varmlading utan omstart i e-posttjenester og database.

Kjeldekoda for modulen ligg i `proto/cert/`, all prosessstatus er lagd permanent i databasetabellar, utan avhengigheit av minne for oppgåvestatus. Etter ei prosessomstart gjenopprettast systemet automatisk.

## Oppbygging og avhengigheiter

- `pg_cron`: Når `cron.nt` er aktivert, vert planlegde oppgåver brukt for å vekje full scanning med jevne mellomrom (`worker:///cert/scan`).
- Funksjonskjern: Aktiver `worker.nt`, utplass sertifikatautomatiseringsfunksjonen og knyt ho til databasen.
- Dømane DNS-grenseflate: Understøttar automatisk lesing/skriving og opprydding av ACME `DNS-01`-verifiserings-`TXT`-opptak via DNS-API for Alibaba Cloud, Huawei Cloud og Tencent Cloud.

## Utplasseringssteg

1. Importer initieringsskripta under `proto/cert/sql/` i mål-databasen (tabellskaping, statusfunksjonar, triggere og planlegde scanningstasker).
   - Triggere vekjer funksjonane ved `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` og `anydb.invoke('/cert/alert')`, sjå [Triggere kallar funksjonar](../fn/trigger.md) for meir detaljar.
   - Planleggingskriptet `50_cron.sql` registrerer ein scanningstid som kjører kvart minutt:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Utplass sertifikatautomatiseringsfunksjonen (`proto/cert/package/worker/`), sørg for at stien `anydb.invoke` brukar peikar til same funksjonsinngang, og konfigurer funksjonsnøkkelar i samsvar med [Aktivering og utplassering](../fn/provision.md) (Cloud DNS-pålogging og ACME-kontonøkkelar lagast med konvoluttkryptering og skrivast ikkje inn i kodepakken).
3. Registrer dei dømane som krev automatisk sertifikatadministrering og dei tilhøyrande DNS-kontoene i `cert.*`-statustabellene.

`proto/cert/deploy.js` har samla inn den over nemnde SQL-importen og funksjonsutplasseringsprosessane, og kan brukast direkte som inngang for automatisert utplassering.

## Tilstandsautomat for utstedjing og opprydding

- Sertifikutstedjing: Går i rekkjefølgje gjennom oppretting av ny ordre, vente på at DNS-utfordringa trei i kraft, polling av ACME-ordre, innsending av CSR og lagring av sertifikatet; ved feil startar eksponentiell backoff, og etter at omprøvingar er brukt opp skriv han til `ops.err_log` og utløser varslingsfunksjonen.
- Opprydding av DNS-utfordring: Når verifiseringsopptaka går ut, vert dei automatisk lagt inn i oppryddingskøen; før ein endrar DNS, vert eigarskapsopptaka først verifiserte for å unngå feilaktig sletting av `TXT`-opptak som ikkje handterer av dette systemet.

## Neste steg

- [Varmlading og flergrenspushing](./sync.md): Lær meir om korleis sertifikata vert varmladda i e-posttjenester, pusha til cloud-CDN eller TCP-mål.
- [E-postaktivering og dømeneverifisering](../mail/provision.md): Gjenbruk automatisk utstilte TLS-sertifikat i e-posttjenester.
