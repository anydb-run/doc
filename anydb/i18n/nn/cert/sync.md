# Varmlading og push til fleire endepunkt

Etter at eit sertifikat er utstelt eller forlenga, vil AnyDB automatisk distribuere sertifikatet til interne tenester og eksterne kantnoder, slik at ein unngår manuell kopiering av den private nøkkelen eller å starte prosessen på ny i produksjon.

## Samhandling med e-posttjenesta utan omstart

E-posttjenesta i AnyDB (`465` med implisitt TLS og `587` med eksplisitt STARTTLS) les direkte dei kryptert lagra sertifikata og dei private nøklane frå systemtabellen `anydb.tls_cert_store`:

- Når den automatiserte sertifiseringstruen har fullført utsteding eller forlenging, blir det nyaste sertifikatet skrive inn i `anydb.tls_cert_store`.
- E-posttjenesta lastar varmt automatisk når ho oppdagar ei oppdatering av sertifikatversjonen; produksjonsforbindingar treng ikkje å brytast, og prosessen treng ikkje startast på nytt.
- Dersom ein skal skrive sertifikat manuelt eller via ein ekstern pipeline, kan ein kalle administrasjonsporsgransesnittet `POST /api/v1/tls-cert/upsert` (krypterte SQL-funksjonar vil bli tilgjengelege i seinare versjonar, sjå [Deling av kontrollplan og token](../deploy/control.md)).

## Sky-CDN-binding og TCP-push

- CDN-binding: Ved tilslag eller oppdatering av sertifikatar vil triggaren generere nye generasjonsoppgåver for alle aktive CDN-bindingar, med automatisk sertifiseringssynkronisering og dagleg opprydding av utgåande sky-sertifikat i Aliyun CDN/ESA, Cloudflare SaaS og Tencent Cloud EdgeOne.
- TCP-push: Støtte for å sende sertifikatar til konfigurerte eksterne målendepunkt; når eit mål blir aktivert eller eit sertifikat oppdaterast, vekkar triggaren `anydb.invoke('/cert/push')` automatisk pushprosessen i gang.

## Varsling og feilsøking

- Når forsøksgrensa for utstedings-, push- eller daglege oppryddingsoppgåver er nådd, blir det logga i `ops.err_log`, og triggaren `anydb.invoke('/cert/alert')` vekkar varselsfunksjonen som sender varsel.
- Dersom funksjonen er midlertidig utilgjengeleg, vil den registrerte planlagde skanoppgåva `cert-scan` automatisk overta dei ventande oppgåvene når funksjonen er tilgjengeleg att.
- Feil ved triggarsending sjølv eller oppteikningar av kortslutting mot syklar kan ein sjå ved å søkje i `anydb.trigger_error` (jfr. [Triggarkall av funksjonar](../fn/trigger.md)).

## Neste steg

- [Oppretting og utplassing](./provision.md): Ta ein gjennomgang av utplassingsstega for sertifikatstatus-tabell, triggars og planlagde oppgåver.
- [Oppretting av e-post og domeneverifisering](../mail/provision.md): Bruk dei automatisk klarlagde domenesertifikata for å slå på kryptert sending og mottak av e-post.
