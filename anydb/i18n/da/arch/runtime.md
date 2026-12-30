# Funktionsruntime og udvidede tjenester

Bygger på objektgemme og relationelle databaser, integrerer AnyDB i samme proces en serverless-funktionsruntime, distribuerede planlagte opgaver samt den kommunikations- og DNS-infrastruktur, der typisk bruges i webbackends.

## Serverless-funktionsruntidelag

Integrerer Cloudflares open-source-motor [workerd](https://github.com/cloudflare/workerd) som serverless-funktionsruntime med direkte understøttelse af JavaScript og WebAssembly-kode, så agenter og udviklere kan distribuere forretningslogik direkte ved siden af dataene.

- Direkte tilkobling til database, objektgemme og e-mail i samme proces:

  Funktionerne kører inden for AnyDBs samme servicesystem og giver via indbyggede bindinger direkte adgang til organisationens databaser (kun-læs eller læs/skriv), objektbeholdere og e-mail-udsendelse.

  Forretningskoden skal ikke længere sammensætte eksterne tilkoblingsstreng og en række tredjeparts-API-nøgler, og undgår samtidig den ekstra forsinkelse ved at gå gennem eksterne gateways.

  Leverer samtidig krypteringsnøglehåndtering, standard-`fetch`-anmodninger og kontrol af udgående netværkspolitikker.

- Atomare udrullinger og transaktionsbaserede hændelsestriggere:

  Kodepakker udrulles og skiftes atomart via versionsmanifester, og tilknyttede planlagte opgavekonfigurationer synkroniseres automatisk ved udrulning.

  Indbygget hændelsessparringsmekanisme baseret på database-transaktionsudsendelseskassen: Mens forretningslogikken skriver til databasen, registreres triggehændelsen i samme transaktion, hvilket sikrer streng konsistens mellem datacommit og funktionsudløsning; udleveringsfejl genforsøges automatisk med eksponentiel backoff.

- Multi-tenant-isolering og ressourcegrænser:

  Kører i V8-isolerede sandkasser med parallel instansbegrænsning pr. kerne samt tilsagn for hukommelse pr. instans (standard: 64 MB) og eksekveringstid pr. kørsel (standard: 30 sekunder), for at forhindre, at anomale scripts bringer noderne ned.

## Planlagte opgavelag

Et unificeret planlægningsslag opbygget på en distribueret key-value-grund, hvor én motor dækker både periodiske databaseopgaver og planlagte serverless-funktionsudløsninger – uden behov for separat udrulning af eksterne planlægningssystemer.

- Kompatibel med `pg_cron` og tværgående servicescheduling:

  Nativt kompatibel med `pg_cron` 1.6 i databasen – periodiske og engangsplanlagte opgaver administreres med standard SQL, og eksekveringshistorik kan søges.

  Den samme planlæggingsmotor kan også direkte udløse serverless-funktioner eller hændelsesstrømme efter plan, hvilket egner sig til periodisk oprydning af data, planlagte rapportopgøringer og planlagte vækkelse af agenter.

- Distribueret forebyggelse af dobbeltudførelse og automatisk fejlreparation:

  Planlægningsstatus er persistent i distribuerede key-value-shards, med shard-baserede ærbarrierer og opgaveleje (standard: 30 sekunder) til udføringsgodkendelse.

  Hver forfaldne opgave tildeles kun én gang af den legitime primærnode på det pågældende tidspunkt; hvis udføringsnoden falder ud midvejs, overtager andre noder automatisk, når lejen udløber – hverken misshåndet eller dobbeltudført.

- Hændelsesdrevet vågnelse og konkurrenskontrol:

  Planlægningsløkken sover og vågner præcist baseret på tidligste forfaldstidspunkt, reagerer øjeblikkeligt ved nye opgaveopslag eller shard-skift for at undgå højfrekvent tom polling, der dræner CPU; samtidig begrænses maksimalt antal concurrente eksekveringer pr. maskine for at forhindre, at koncentrationerede udløsninger overbelaster downstream.

## E-mail, certifikater og DNS

Rettet mod scenariet \"ét klik bringer hele en website i drift\" – aktiveres efter behov for at supplere den netværks- og kommunikationsinfrastruktur, der typisk bruges i webbackends, med samme gemme- og multi-tenant-rettighederssystem:

- E-mail-tjeneste: Aktiver indgående modtagelse og udgående udsendelse efter behov, med understøttelse af integration med serverless-funktioner til e-mailbehandling.
- Automatiseret certifikathåndtering: Centraliseret validering, gemme og uddeling af domæne-TLS-certifikater, der forenletter HTTPS-drift for flere domæner.
- Autoritativ DNS: Indbygget UDP/TCP-autoritativ DNS-tjeneste, der i kombination med database og objektgemme muliggør komplet site-udhostning fra ét sted.

## Næste skridt

- [Arkitekturoversigt](./overview.md): Gennemgang af lagstrukturen, multi-tenant-governance og integrationsmekanismerne mellem lagene.
- [Udviklingsmiljø](../deploy/dev.md): Hurtig start med single-node-opstilling via Docker.
- [Konfigurationsfil-reference](../deploy/config.md): Se konfigurationsdokumentation for `worker.nt`, `cron.nt`, `mail.nt` og `dns.nt`.
- [Funktionsruntime – aktivering og udrulning](../fn/provision.md): Udgivelse af funktioner, konfiguration af cron-udtryk og nøglehåndtering.
- [DNS](../dns/provision.md): Autoritative zoner, records og dynamisk syntetiserede records.
- [Automatiseret certifikatherhæng](../cert/provision.md): Automatisk udstedelse, forlængelse og nul-restart-hotlindelelse.
- [E-mail-tjeneste](../mail/provision.md): Aktivering af e-mail-tjenesten, domæneverifikation og routing-konfiguration af konti.
