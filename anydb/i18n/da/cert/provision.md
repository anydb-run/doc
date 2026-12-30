# Aktivering og udrulning

AnyDBs certifikatautomatiseringsmodul er baseret på »databasestatus-tabel + SQL-triggers + planlagt scanning + funktion-runtime« og realiserer fuld automatisk udstedelse og fornyelse af certifikater. Certifikater skrives til `anydb.tls_cert_store` for hot-loading uden genstart i e-mail-tjenesten og databasen.

Modullets kildekode ligger i `proto/cert/`. Hele processstatus er persistent i databasetabeller – der relies ikke på hukommelse til opbevaring af opgangssstatus – og efter en procesgenstart genoprettes tilstanden automatisk.

## Komposition og afhængigheder

- `pg_cron`: Når `cron.nt` er aktiveret, bruges planlagte opgaver til at udløse en fuld
- Funktionskørsel: Aktivér `worker.nt`, udrul automatiserede certificatsfunktioner og bind databasen.
- Domæne DNS-grænseflade: Understøtter automatisk læsning, skrivning og oprydning af ACME `DNS-01`-verificerings `TXT`-poster via Cloud DNS-API'er fra Alibaba Cloud, Huawei Cloud og Tencent Cloud.

## Udrulningstrin

1. Importér initialiseringsskripterne under `proto/cert/sql/` i mål-databasen (tabeloprettelse, statusfunktioner, triggere og planlagte scanningopgaver).
   - Triggere vækker funktioner via `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` og `anydb.invoke('/cert/alert')`. Se [Triggere kalder funktioner](../fn/trigger.md).
   - Skriptet for planlagte opgaver `50_cron.sql` registrerer en scanningopgave pr. minut:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Udrul automatiserede certificatsfunktioner (`proto/cert/package/worker/`), sørg for, at stien, der bruges af `anydb.invoke`, mapper til samme funktionsindgang, og konfigurér funktionsnøgler i henhold til [Åbning og udrulning](../fn/provision.md) (Cloud DNS-badlinger og ACME-kontonøgler gemmes med konvert-kryptering og skrives ikke i koden).
3. Registrér domæner, der kræver automatisk certificatsadministration, og de tilsvarende DNS-konti i `cert.*`-status-tabellerne.

`proto/cert/deploy.js` indeholder de ovennævnte trin til SQL-import og funktionsudrulning og kan direkte bruges som automatiseret udrulningsindgang.

## Statismaskine for udstedelse og oprydning

- Certificatsudstedelse: Går gennem oprettelse af ny ordre, venter på, at DNS-udfordringen træder i kraft, poller ACME-ordren, indsender CSR og gemmer certificat; ved fejl aktiveres eksponentielt tilbagefald, og efter gentagelser er udtømt skrives der til `ops.err_log` og advarselsfunktionen udløses.
- Oprydning af DNS-udfordring: Når verificeringsposterne udløber, sendes de automatisk i oprydningskøen; før DNS ændres, verificeres ejerskabsposterne først for at undgå utilsigtet sletning af `TXT`-poster, der ikke administreres af dette system.

## Næste skridt

- [Hotload og push til flere endepunkter](./sync.md): Se, hvordan certificater hotloades til e-mailtjenesten og push'es til Cloud CDN eller TCP-mål.
- [E-mailåbning og domæneverificering](../mail/provision.md): Genbrug af automatisk udstedte TLS-certificater i e-mailtjenesten.
