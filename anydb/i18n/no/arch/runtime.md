# Funksjonskjører og utvidede tjenester

På grunnlaget av objektlagring og relasjonelle databaser integrerer AnyDB serverless funksjonskjører, distribuerte tidsstyrte oppgaver samt kommunikasjons- og domenegrunnlag som er vanlige på bakkesider for nettsteder – alt i samme prosess.

## Serverless funksjonskjørlag

Den åpne kildekode-motoren fra Cloudflare, [workerd](https://github.com/cloudflare/workerd), er integrert som serverless funksjonskjører og støtter direkte kjøring av JavaScript og WebAssembly-kode, slik at agenter og utviklere kan deploye forretningslogikk rett ved siden av dataene.

- Direkte tilkobling til database, objektlagring og e-post i samme prosess:

  Funksjonene kjører i samme tjenestearkitektur som AnyDB og aksesserer via innebygde bindinger organisasjonens database (kun-lesing eller lese/skrive), objektlagringsbukker og e-postsendingskapasitet.

  Forretningskoden behøver ikke lenger å montere eksterne tilkoblingsstrenger og en haug med tredjeparts API-nøkler, og man unngår også ekstra latens via eksterne nettverksportaler.

  Tilbyr dessuten krypteringsnøkkel- og hemmelighetsforvaltning, standard `fetch`-forespørsler og kontroll av utgående nettverkspolicy.

- Atomær utgivelse og transaksjonsbasert hendelsestrigg:

  Kodepakker utgis og byttes atomært ved hjelp av versjonsmantisk, og relaterte tidsstyrte oppgaveoppsetninger synkroniseres automatisk ved utlevering.

  Innbygd hendelsesutløsningsmekanisme basert på database-transaksjonens utgangsboks: når forretningskoden skriver til databasen, registreres utløshendelsen i samme transaksjon, slik at datakommittment og funksjonsutløsning er strengt konsistente; ved mislykket levering gjenopprettes automatisk med eksponentiell backoff.

- Flerleietaker-isolasjon og resurssikringer:

  Kjører i en V8-isolasjonssandbox, kontrollerer antallet samtidige instanser per kjerne og setter begrensninger på minne per instans (standard 64 MB) samt tidsutløp per enkeltkjøring (standard 30 sekunder) for å forhindre at unormale skript knekker noder.

## Tidsstyringslag

En forent tidsstyringslag bygget over et distribuert nøkkels- og verdigrunnlag. Én motor dekker både databaseperiodiske oppgaver og tidsstyrt vekking av serverless funksjoner, uten at man trenger å deploye eksterne skikkingsystemer.

- Kompatibel med `pg_cron` og tverrgående tjenestetidsstyring:

  Innbygd i databasen, kompatibelt med `pg_cron` 1.6 – bruk standard SQL til å forvalte periodiske oppgaver og engangstidsstyrte oppgaver, og du kan hente ut utføringshistorikk.

  Den samme skikkingsmotoren kan også utløse serverless funksjoner eller hendelsesstrømmer etter plan, og passer for regelmessig datarensing, tidsstyrte rapportsummeringer og tidsstyrt vekking av agenter.

- Distribuert forebyggelse av dobbeltutførelse og selvberging ved feil:

  Skikkingsstatusen er persistert i distribuerte nøkkels- og verdiselementer, og kombineres med segment-epokegjerder og oppgaveløyter (standard 30 sekunder) for å overta utførelse.

  Hver forfalte oppgave tas kun opp én gang ved ett tidspunkt av en legitim primernode; om utførelsesnoden knekker midt i kjøringen, overtas den automatisk av andre noder når løyten utløper – ingen hopp, ingen dobbeltutførelse.

- Hendelsesstyrt vekking og samtidighetskontroll:

  Skikkingsløkken sover nøyaktig til det tidligste utløpstidspunktet og vaknes umiddelbart ved nye oppgaver eller segmentbytte, noe som unngår hyppig tom polling som sliter på CPU; samtidig begrenses maksimal samtidighet per maskin for å forhindre at konsentrert utløsning overbelaster nedstrøms.

## E-post, sertifikater og domeneoppløsning

Rettet mot «én setning – hele nettstedet online»-scenarier, kan man aktivere etter behov og få på plass vanlige nett- og kommunikasjonstjenester for bakkesider for nettsteder – alt med felles lagring og flerleietaker-tillatelsessystem:

- E-posttjeneste: aktivér innkommende mottak og utgående sending etter behov, med mulighet for kobling til serverless funksjoner for e-posthåndtering.
- Automatisert sertifikatsøknad: sentral validering, lagring og utlevering av TLS-sertifikater for domener, forenkler HTTPS-drift for flere domener.
- Autoritativ domeneoppløsning: innbygd UDP/TCP autoritativ DNS-tjeneste som, kombinert med database og objektlagring, fullfører stedsHosting i ett.

## Neste steg

- [Arkitekturoversikt](./overview.md): Seig på delte struktur, flerleietakerforvaltning og integrasjonsmekanismer mellom lagene.
- [Utviklermiljø](../deploy/dev.md): Start opp en enkeltknute raskt med Docker.
- [Konfigurasjonsfilreferanse](../deploy/config.md): Se konfigurasjonsbeskrivelser for `worker.nt`, `cron.nt`, `mail.nt` og `dns.nt`.
- [Aktivering og utlevering av funksjonskjører](../fn/provision.md): Utgi funksjoner, konfigurere tidsuttrykk og forvalte nøkler.
- [Domeneoppløsning](../dns/provision.md): Autoritative soner, poster og dynamisk sammensatte poster.
- [Automatiserte sertifikater](../cert/provision.md): Automatisk utstedelse, forlengelse og varmlading uten omstart.
- [E-posttjeneste](../mail/provision.md): Aktiviser e-posttjeneste, domenevalidering og konfigurasjon av rutingskonti.
