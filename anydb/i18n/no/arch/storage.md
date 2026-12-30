# Objektlaget

Objektlaget er det varige grunnlaget for hele systemet. Det benytter en peer-to-peer-arkitektur som kan oppnå konsensus uten eksterne tjenester, lagrer data ved hjelp av korrigeringsekoder og hierarkisk transparent komprimering, og støtter online varmkapacitet med null nedetid.

## S3-kompatibel protokoll

- Standardgrensesnittet fungerer rett ut av boksen:

  Eksternt innebygd S3-kompatibilitet, med støtte for signert godkjenning, delt opplastning, versjonskontroll, serversidekryptering, tilgangsstrategier, tverrgående konfigurasjon og automatisk utløpsrydding basert på livssykkel.

  Eksisterende S3-klienter og verktøy i ulike programmeringsspråk kan kobles rett inn uten endringer.

- Optimalisert for både store og små objekter:

  Små objekter pakkes og slås automatisk sammen før skriving for å unngå at enorme mengder småfiler oversvømmer indeksen; store objekter bruker strømmend lesing og skriving slik at hele filen ikke behøves i minnet.

  Hukk og objektmetadata gjenbruker det distribuerte nøkkel-verdi-laget; faktiske datablokker skrives direkte til objektlaget.

## Lagring med korrigeringsekoder

- Fleksibel konfigurasjon etter clusterstørrelse:

  Korrigeringsekoder deler en dataoppsetning opp i `K` datablokker, regner deretter ut `M` kontrolblokker, til sammen `K+M` fragmenter, som lagres spredd utover ulike noder eller harddisker.

  Uansett om det er datablokker eller kontrolblokker som er ødelagt, så lenge ikke mer enn `M` fragmenter samtidig er skadet, kan den opprinnelige dataen gjenopprettes fullstendig fra ethvert sett på `K` gjenværende fragmenter.

  For eksempel ved `2+1` (i alt 3 fragmenter) kan dataen gjenopprettes fra de to gjenværende fragmentene hvis ett er ødelagt; ved `4+2` (i alt 6 fragmenter) kan dataen gjenopprettes fullstendig selv om to samtidig er ødelagt.

  Enkelmaskin skriver direkte som standard (`1+0`), med ingen ekstra redundans.

  Jo flere noder i clusteret, jo mer kan kontrolblokkene fordeles over flere datablokker, og jo lavere er den effektive lagringskosten per enhet.

  Et lite cluster på 3 noder kan konfigureres med `2+1`, som krever bare 1,5 ganger plassen og sparer 50 % disk sammenlignet med tre replikasjoner; fra 6 disker kan man bruke `4+2`, som ved samme 1,5-gangs rom tåler to diskfeil samtidig; store cluster med 10 disker eller mer kan bruke `8+2` eller `16+4`, som krever bare 1,25 ganger plassen og sparer over 58 % disk sammenlignet med tre replikasjoner.

- Hopping over sakte disker og parallelle reads:

  Systemet sporer helsetilstanden til hver harddisk i sanntid og hopper automatisk over sakte eller defekte disker.

  Ved lesing hentes data parallelt fra flere disker; så snart `K` fragmenter er samlet, settes de umiddelbart sammen til fullstendig data uten at en enkelt langsom disk forsinkelser den samlede responstiden.

- Bakgrunns-selvkorrigering og automatisk vike:

  I bakgrunnen utføres regelmessige kontroller og reparasjon av ødelagte eller manglende datafragmenter.

  Når systemet registrerer tung lesing/skriving i forgrunnen, reduserer selvkorrigeringen automatisk farten for ikke å overta forretningsbandbredde.

## Hierarkisk transparent komprimering

- Temperaturbasert komprimering (varmt/lunt/kaldt):

  Underlaget integrerer en ren Rust-implementasjon av `mzstd` (Zstandard) og LZ4.

  Varm data bruker ultrahurtig komprimering for lav forsinkelse; lun og kald data bruker høkkomprimerende `mzstd` med felles ordbok; for vanlige datasetyr som databaseposter, JSON, logger og tekst, spares typisk ytterligere 50 % til 75 % plassen.

- Automatisk helling over ikke-komprimerbar data:

  Gjenkjenner automatisk allerede komprimerte formater som JPEG, PNG, WebP, MP4, GZIP samt kryptert høyentropi-data; om komprimering gir lite eller ingen gevinst, skrives dataen uendret direkte til disk uten å sløse med CPU-syklus.

- Kumulativ kutt i kostnad:

  Med korrigeringsekoder kombinert med transparent komprimering kan diskbruket for vanlig tekst og strukturert data reduseres til ett fjerdedel til ett åttedele av det tradisjonelle ukomprimerte tre-replikka-systemet.

## Online varmkapacitet og elegant nedkjøring

- Online oppgradering av nye pooler (f.eks. fra `2+1` til `8+2`):

  `K+M`-oppsettet i eksisterende lagringspooler er låst på disk; kapasitetsøkning krever ikke at gamle disker tas ut og dataen recalculeres.

  Etter at clusteret er utvidet fra en mindre skala, trenger man bare å tilknytte nye maskiner som en ny pool med et romsligere forhold (f.eks. `8+2`); når systemet har verifisert at alle nye noder er online, at disktallet samsvarer og at adressene ikke kolliderer, kan poolen tas i bruk atomart, helt uten nedetid.

  Hver node overvåker kontinuerlig i bakgrunnen endringer i clustertopologien; ved tilføying eller fjerning av noder eller endring av adresser forbindes tilkoblingene automatisk oppdatert uten at tjenesten må restartes.

- Vekterbasert fordeling av ny data:

  Hver pool kan uavhengig justere sin skrivevekt. Når en ny pool er i drift, økes vekten slik at ny data automatisk fordeles til den mer romsparende nye poolen, mens gammel data forblir i opprinnelig pool og leses som vanlig.

- Hastighetsbegrenset uttømming og sikker pensjonering av gamle pooler:

  Når en gammel `2+1`-pool skal pensjones eller gamle maskiner skal tas ut av drift, settes poolens vekt til 0 og den går inn i uttømmingstilstand.

  I bakgrunnen migreres gammel data til den nye poolen med hastighetsbegrensning, med støtte for gjenvinning av avbrutt overføring og innehalskontroll; indeksen byttes først før gammel data slettes. Ved parallell skriving unngås automatisk kollisjon; når overføringen er fullført, kan den gamle poolen trygt pensjones eller de gamle maskiner resirkuleres.

## Konsensusprotokoll og konsistent routing

- QuePaxa vitnesbyrd-konsensus:

  Basert på in-house-utviklet [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) for administrasjon av clustermedlemmer, fragmenttilhørighet og primær/sekundær-skift, uten avhengighet av et separat metadata-cluster.

  Under normale forhold kreves bare én nettverks-rundtur for å bekrefte committing; ved nettverksustabil eller nodefeil skifter systemet automatisk til konvergensmodus for å unngå split-brain.

- MementoHash konsistent routing:

  Basert på [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) som jevnt mapper fragmenter til nodene, uten behov for å vedlikeholde en tung virtuell node-ring.

  Ved tilføying eller fjerning av noder migreres kun den lille delen av dataet som påvirkes, slik at kapasitetsøkning ikke utløser en systembred dataflyt.

## Lokale mapper og Linux rådisk-skriver

For utvikling og lette installasjoner leses og skrives lokale mapper direkte, klare til bruk med en gang.

Linux produksjonscluster kan ta direkte kontroll over råe harddisker og forbigår filsystemet for å redusere unødvendig overhead.

## Neste steg

- [Relasjonal database­lag](./db.md): Lær om det distribuerte nøkkel-verdi-motor bygd på objektlaget, to-nivå-cache og PostgreSQL-kompatibel implementasjon.
- [Aktivering og installasjon av objektlagring](../storage/provision.md): Konfigurer lagringspooler og tilgangsnøkler.
- [Lese/skrive og klient­tilkobling](../storage/usage.md): Bruk AWS CLI og SDK for å lese og skrive objekter.
- [Online kapasitetsøkning og drift](../storage/ops.md): Forhånds­kontroll, montering av nye pooler, vekt­basert fordeling og uttømming av gamle pooler.
- [Konfigurasjonsfil-referanse](../deploy/config.md): Fullstendig dokumentasjon av konfigurasjonspunkt i `obj.nt` og `s3.nt`.
