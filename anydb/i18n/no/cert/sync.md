# Varmlasting og push til flere endepunkter

Når utstedelse eller forlengelse av sertifikatene er fullført, distribuerer AnyDB automatisk sertifikatene til interne tjenester og eksterne edge-noder, noe som unngår manuell kopiering av private nøkkeler eller omstart av prosessen i produksjon.

## Integrasjon med e-posttjenesten uten omstart

AnyDB e-posttjenesten (implisitt TLS på `465` og eksplisitt STARTTLS på `587`) leser direkte de kryptert lagrede sertifikatene og private nøklene fra systemtabellen `anydb.tls_cert_store`:

- Etter at automatisert sertifisatthåndtering har fullført utstedelse eller forlengelse, skrives det nyeste sertifikatet inn i `anydb.tls_cert_store`.
- E-posttjenesten laster varmt automatisk når den oppdager en ny sertifikatversjon; produksjonskoblinger trenger ikke å avbrytes, og prosessen behøver ikke å startes på nytt.
- Hvis du trenger å skrive sertifikater manuelt eller via ekstern flyt, kan du også kalle administrasjonsportgrensesnittet `POST /api/v1/tls-cert/upsert` (krypterte SQL-funksjoner vil bli tilgjengeliggjert i senere versjoner; se [Kontrollplanet – rollfordeling og token](../deploy/control.md)).

## Cloud-CDN-bindinger og TCP-push

- CDN-binding: Når et sertifikat legges til eller oppdateres, genererer triggeren nye generasjonsoppgaver for alle aktiverte CDN-bindinger. Støtter automatisk synkronisering av sertifikater til Alibaba Cloud CDN/ESA, Cloudflare SaaS og Tencent Cloud EdgeOne, samt daglig opprydding av utløpte Cloud-sertifikater.
- TCP-push: Understøtter pushing av sertifikater til konfigurerte eksterne mål-endepunkter; når et mål aktiveres eller et sertifikat oppdateres, vekkes push-prosessen automatisk via triggeren `anydb.invoke('/cert/push')`.

## Alarmering og feilsøking

- Når retries for utstedelse, push eller daglig rydding er uttømt, skrives det til `ops.err_log`, og alarmfunksjonen vekkes via triggeren `anydb.invoke('/cert/alert')` for å sende varsling.
- Hvis funksjonen er midlertidig utilgjengelig, vil den registrerte planlagde skanningsoppgaven `cert-scan` automatisk overta ubehandlede oppgaver som sikkerhetsnett når funksjonen er gjenopprettet.
- Feil relatert til selve triggerleveringen eller logg for sikring mot ringløkker kan søkes opp i `anydb.trigger_error` iht. [Triggere som kaller funksjoner](../fn/trigger.md).

## Neste steg

- [Aktivering og deploy](./provision.md): Gå tilbake gjennom trinnene for deploy av sertifikatstatus-tabellen, triggere og planlagte oppgaver.
- [E-postaktivering og domeneverifisering](../mail/provision.md): Bruk de automatisk tilberedde domenesertifikater for å aktivere kryptert sending og mottak av e-post.
