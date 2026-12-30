# Funksjonskjernar og utvidings tenester

På grunnlaget av objektlagring og relasjonelle databasar integrerer AnyDB i same prosess ein serverlaus funksjonskjernar, distribuerte planlagde oppgåver og kommunikasjon- og domeneinfrastruktur som vanlegvis finst i nettsidebakendar.

## Serverlaus funksjonskjernar-lag

Integrerer Cloudflare si open source-motor [workerd](https://github.com/cloudflare/workerd) som serverlaus funksjonskjernar, med støtte for direkte kjørsel av JavaScript og WebAssembly-kode, slik at agentar og utviklarar kan plassere forretningslogikk rett ved dataget.

- Direkte tilgang til database, objektlagring og e-post frå same prosess:

  Funksjonane køyrast i same tenestearkit som AnyDB og kan, via innebyrde bindingar, direkte tilgange databaseen (berre-lesing eller lese/skrive), objektlagringstuben og e-postsendeevna for organisasjonen.

  Forretningskoden treng ikkje lenger setje saman eksterne tilkoplingsstrenger og ein haug tredjeparts-nøkklar, og sparar òg bort den ekstra fordrøyninga frå eksterne nettverksportar.

  Krypteringsnøkkelhald, standard `fetch`-forespurningar og styring av utgåande nettverkspolitikk blir òg tilgjengelege.

- Atomar publisering og transaksjonshendingar-utløyser:

  Kodepakkar blir publiserte og bytte ut atomar via versjonslister; ved deploy synkroniserer det automatisk knytte planlagde oppgåvesetjingar.

  Innebygd utløyse-mekanisme basert på database-transaksjons utgjeande-boks: medan forretningskoden skriv til databaseen, registrerer den i same transaksjon kva hendingar som skal utløyse funksjonar. Dette sikrar at dataet og funksjonsutløysinga er strengt samsvarende; ved mislykt levering skjer automatisk nytt forsøk med eksponentiell avventing.

- Flertenant-isolasjon og ressursgrenser:

  Køyrast i V8-isolasjonsandbox, med kontroll over samanhengande instansar per kjernar, og grenser for minne per instans (standard 64 MB) og køyrselstid (standard 30 sekund), for å hindre at uregelmessige skript knekkjer noden.

## Lag for planlagde oppgåver

Eit samla skaduleslag bygd over den distribuerte nøkkel-verdi-grunnplassa. Eini motor dekkjer både periodiske databaseoppgåver og periodisk vekking av serverlause funksjonar, utan at det trengst å deploye eit eksternt skadulesystem.

- Kompatibel med `pg_cron` og tvers-tenest skadulering:

  Nativt kompatibelt med `pg_cron` 1.6 i databasen; med standard SQL kan ein styre periodiske og einskilde planlagde oppgåver og slå opp køyringshistorikk.

  Same skadulemotor kan òg i planlagte intervall direkte utløyse serverlause funksjonar eller hendingstrøymar, eigna for periodisk rydde opp i data, planlagde samanfoldingar av rapportar og periodisk vekking av agentar.

- Distribuert dubletverne og sjulverande feilhending:

  Skadulestatus vert halden i den distribuerte nøkkel-verdi-sharken; i kombinasjon med sharkedreiar-sperre og oppgåveløyse (standard 30 sekund) sikrast at berre éin noduleg køyrar kvar oppgåve.

  Kvar forfalla oppgåve vert berre teken i mottak av éin lovleg hovudnodule i same tidspunkt; køyrar noden køyrast midt i, vert løysinga overteken automatisk av annan nodule etter at løysinga er gått ut – verken hoppa over eller køyre to gonger.

- Hendingstrygd vekking og samanhengskontroll:

  Skadulesyklusen held seg nøyaktig i dvale til tidlegaste overfalls tid og reagerer umiddelbart når nye oppgåver blir skrive eller sharker byttest, for å unngå at høg polling frekvens brenn CPU; samstundes set det tak på maksimum samanhengande køyringar per maskin for å hindre at samla utløysing knekkjer nedstrøms tenester.

## E-post, sertifikatar og domeneoppløysing

Retta mot «å setje opp ein fullstendig nettside med éin setning» – slå på nettverk- og kommunikasjonstenester for nettsidebakendene etter behov; dei deler same lagring og flertenant-tillatelsesystem:

- E-postteneste: Slå på mottak og sending av e-post etter behov, og støttar knytting til serverlause funksjonar for behandling av e-post.
- Automatisk sertifikatingjering: Sentral verifisering, lagring og utlevering av TLS-sertifikat for domene, som enklare operering av HTTPS for fleire domene.
- Autoritativ domeneoppløysing: Innebygd UDP/TCP autoritativ domeneoppløysingsteneste, som saman med database og objektlagring gjer det mogleg å hoste nettsider på éin plett.

## Neste steg

- [Arkitekturgrunntekst](./overview.md): Ta igjen lagstruktur, flertenant-styring og integrasjonsmekanismar i kvar lag.
- [Utviklingsmiljø](../deploy/dev.md): Startar raskt ein enkeltknute med Docker for å prøve.
- [Konfigurasjonsfilreferans](../deploy/config.md): Sjå konfigurasjonsspesifikasjonane for `worker.nt`, `cron.nt`, `mail.nt` og `dns.nt`.
- [Funksjonskjernar: påsetting og deploy](../fn/provision.md): Publisere funksjonar, setje planlagde uttrykk og forvalte nøklar.
- [Domeneoppløysing](../dns/provision.md): Autoritative soner, poster og dynamisk samansette poster.
- [Automatiske sertifikatar](../cert/provision.md): Automatisk utgjeing, forlenging og null-omstart varmlading.
- [E-postteneste](../mail/provision.md): Påsetting av e-posttenest, domeneverifisering og routing-kontusetjing.
