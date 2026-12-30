# Hentilslæsning og push til flere endpunkter

Når udstedelse eller forlængelse af certifikatet er fuldført, fordeler AnyDB automatisk certifikatet til interne tjenester og eksterne kantnoder, så du undgår at kopiere privatnøglen manuelt eller genstarte produktionsprocesser.

## Genstartsfri integration med e-mailtjenesten

AnyDBs e-mailtjeneste (`465` implicit TLS og `587` eksplicit STARTTLS) læser de krypteret opbevarede certifikater og privatnøgler direkte fra systemtabellen `anydb.tls_cert_store`:

- Når automatiseringsprocessen for certifikater har fuldført udstedelse eller forlængelse, skrives det nyeste certifikat til `anydb.tls_cert_store`.
- Når e-mailtjenesten detekterer en opdatering af certifikatversionen, udføres hentilslæsning automatisk – ingen afbrydelse af produktionsforbindelser eller genstart af processer.
- Hvis certifikater skal skrives manuelt eller via en ekster pipeline, kan administrationsportens API `POST /api/v1/tls-cert/upsert` kaldes (krypterede SQL-funktioner leveres i en senere version, se [Ansvarsfordeling for kontrolplan og tokens](../deploy/control.md)).

## Cloud-CDN-bindinger og TCP-push

- CDN-bindinger: Når et certifikat tilføjes eller opdateres, genererer triggere nye generationsopgaver for alle aktiverede CDN-bindinger. Understøtter automatisk synkronisering af certifikater og daglig oprydning af udløbende cloud-certifikater for Alibaba Cloud CDN/ESA, Cloudflare SaaS og Tencent Cloud EdgeOne.
- TCP-push: Certifikater kan pushes til konfigurerede eksterne målendpunkter. Når et mål aktiveres eller certifikatet opdateres, vækkes push-processen automatisk via triggere `anydb.invoke('/cert/push')`.

## Advarsler og fejlfinding

- Når genprøvegrænser for udstedelse, push eller daglige oprydningsopgaver er nået, skrives poster til `ops.err_log`, og advarselsfunktionen vækkes via `anydb.invoke('/cert/alert')` for at sende en notifikation.
- Hvis funktionen midlertidigt er utilgængelig, overtager den registrerede planlagte scan-opgave `cert-scan` automatisk de ubehandlede opgaver, når funktionen er genoprettet.
- Fejl eller circuit-breaker-optegnelser relateret til selve triggerafleveringen kan søges i `anydb.trigger_error` iht. [Triggerkald af funktioner](../fn/trigger.md).

## Næste skridt

- [Oprettelse og udrulning](./provision.md): Genkiggo trinene for udrulning af certifikattilstandstabellen, triggere og planlagte opgaver.
- [E-mailoprettelse og domæneverifikation](../mail/provision.md): Brug det automatisk forberedte domæne-certifikat til at aktivere krypteret afsending og modtagelse.
