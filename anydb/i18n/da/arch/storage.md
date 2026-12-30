# Objektlager-lag

Objektlagelaget er hele systemets persistent grundplatform. Det bruger et peer-to-peer-nodedesign, etablerer konsensus uden eksterne tjenester, opbevarer data med korrigerende koder og lagdelt gennemsigtig komprimering, og understøtter online varmt scaling uden nedetid.

## S3-protokolkompatibilitet

- Standardgrænsereder klar til brug:

  Native S3-protokolkompatibilitet: understøtter signaturbaseret godkendelse, delt opload, versionskontrol, server-side kryptering, adgangspolitikker, cross-origin-konfiguration og automatisk oprydning ved levetidens udløb.

  Eksisterende S3-klienter og -værktøjer på alle sprog kan direkte tilsluttes uden ændringer.

- Optimering af både små og store objekter:

  Små objekter pakkes og samles automatisk før skrivning, så et stort antal små filer ikke overbelaster indeksen. Store objekter læses og skrives strømsbaseret, så hele filen ikke buffers i hukommelsen.

  Lagrebuckets og objektmetadata genbruger det distribuerede nøgle-værdi-lag, mens faktiske datachunks skrives direkte til objektlagelaget.

## Korrigerende kodeopbevaring

- Fleksibel konfiguration efter clusterstørrelse:

  Korrigerende koder opdeler data i `K` datachunks, beregner derefter `M` kontrolblocks – i alt `K+M` fragmenter, som fordeles til forskellige noder eller hårddiske.

  Uanset om det er data- eller kontrolblocks, der er ødelagte, kan den oprindelige data rekonstrueres fuldstændigt fra vilkårlige `K` af de tilbageværende fragmenter, så længe højst `M` fragmenter er ødelagte samtidigt.

  F.eks. giver `2+1` i alt 3 fragmenter – selvom et vilkårligt fragment går tabt, kan de 2 tilbageværende rekonstruere dataen. `4+2` giver i alt 6 fragmenter – selvom to vilkårlige fragmenter går tabt samtidigt, kan dataen rekonstrueres fuldstændigt.

  Standalone-systemer skriver som standard direkte (`1+0`) uden ekstra redundans.

  Jo flere clusternoder, desto flere datachunks kan kontrolblocks fordeles på, hvilket sænker omkostningerne pr. enhed effektiv lagerplads.

  Små 3-node-clusters kan konfigureres med `2+1` og kræver kun 1,5x lagringsplads – en besparelse af 50 % hårddiskplads i forhold til tredobbet replikering. Med 6+ diske kan `4+2` bruges, hvilket ved samme 1,5x plads tålér to diskfejl samtidigt. Store 10+ disk-clusters kan konfigureres med `8+2` eller `16+4` og kræver kun 1,25x plads – over 58 % besparelse af hårddiskplads i forhold til tredobbet replikering.

- Omspring af langsomme diske og parallel læsning:

  Systemet overvåger hver harddisks sundhed i realtid og springer langsomme eller defekte diske automatisk over.

  Ved læsning hentes data parallelt fra flere diske. Så snart `K` fragmenter er samlet, rekonstrueres den komplette data øjeblikkeligt – en enkelt langsom disk forhindrer ikke den overordnede respons.

- Baggrundsselvforhaling og automatisk aftrapning:

  Baggrundsprocesser udfører periodiske inspektioner og reparerer ødelagte eller manglende datafragmenter.

  Ved detektering af travle online læse/skriv-load, sænker selvforhalingen automatisk tempo for ikke at forbruge forretningsmæssig båndbredde.

## Lagdelt gennemsigtig komprimering

- Komprimering efter kolde/hedde data:

  Underlaget integrerer ren Rust-baseret `mzstd` (Zstandard) og LZ4.

  Hedde data komprimeres med ekstrem lav latens, mens lunne/kolde data bruger `mzstd` med høj komprimeringsratio og understøtter delte ordbøger. For almindelige datatyper som databaseposter, JSON, logs og tekst kan der typisk yderligere spares 50–75 % plads.

- Automatisk spring komprimeringsuforudlige data over:

  Systemet genkender automatisk komprimerede formater som JPEG, PNG, WebP, MP4, GZIP samt krypterede højentropidata. Hvis data ikke kan komprimeres, skrives den uændret til disken uden spild af CPU. Hvis komprimeringsgevinsten er minimal, gemmes også originalen uændret.

- Samlet omkostningsreduktion:

  Korrigerende koder i kombination med gennemsigtig komprimering reducerer typisk hårddiskforbruget for almindelig tekst og strukturerede data til en fjerdedel–en ottendedel i forhold til konventionel ukomprimeret tredobbet replikering.

## Online varmt scaling og elegant nedtagning

- Online opgradering af nye pools (f.eks. `2+1` → `8+2`):

  Eksisterende lagringspools har et låst `K+M` disklayout; udvidelse kræver ikke, at gamle diske nulstilles og dataen beregnes om.

  Når clusteret udvides, tilføjes blot nye maskiner som en ny pool med en mere pladseffektiv fordeling (f.eks. `8+2`). Når systemets forudkontrol har bekræftet, at alle nye noder er online, diskantalene matcher, og der ingen adressekonflikter er, aktiveres poolen atomart – uden nedetid.

  Hver node overvåger clustertopologiændringer kontinuerligt. Når noder tilføjes, fjernes eller skifter adresse, opdateres forbindelserne automatisk i varmt – ingen genstart af tjenesten kræves.

- Vægtbaseret styring af ny data:

  Hver pool kan uafhængigt justeres for skrivevægt. Når en ny pool aktiveres, hæves vægten, og ny data flydes automatisk til den mere pladseffektive pool, mens ældre data forbliver i den oprindelige pool og kan læses som normalt.

- Ratebegrænset dræning og sikker udfasning af gamle pools:

  Når en ældre `2+1`-pool skal udgå eller gamle maskiner skal trækkes tilbage, sættes den gamle pools vægt til 0, så den går i dræningstilstand.

  Baggrundsprocesser migrerer ratebegrænset gammel data til den nye pool med understøttelse af genoptagelse efter afbrydelse og indholdskontrol. Indeks skiftes først, hvorefter gamle data slettes. Samtidige skrivninger undgås automatisk, og når al data er flyttet, kan den gamle pool trygt fases ud eller maskinerne resirkuleres.

## Konsensusprotokol og konsistent routing

- QuePaxa vidne-konsensus:

  Baseret på selvudviklet [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) til styring af clustermedlemskab, fragmenttilhørsforhold og primær/sekundær-overgang – uden afhængighed af en uafhængig metadata-cluster.

  Under normale forhold kræves kun én netværksrunde for at bekræfte en commit. Ved netværksforstyrrelser eller nodefejl skifter systemet automatisk konvergens for at undgå split-brain.

- MementoHash konsistent routing:

  Baseret på [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) til at fordele fragmenter jævnt på tværs af noder, uden at skulle vedligeholde en tung virtuel nodering.

  Når noder tilføjes eller trækkes tilbage, migreres kun den lille del af data, der påvirkes, hvilket undgår, at udvidelse udløser en masse-migration af hele datasets.

## Lokale mapper og direkte skrivning til rådiske på Linux

Udvikling og lette installationer kan direkte læse/skrive lokale mapper – klar til brug uden ekstra opsætning.

Linux-produktionsclusters kan direkte overtage råhårddiske og omgå filsystemet for at minimere overhead.

## Næste trin

- [Relationsdatabase-lag](./db.md): Lær om den distribuerede nøgle-værdi-motor bygget over objektlagelaget, to-niveauer-cache og PostgreSQL-kompatibel implementering.
- [Objektlager-provisionering og deployment](../storage/provision.md): Konfigurér lagringspools og adgangsnøgler.
- [Læs/skriv og klient-tilslutning](../storage/usage.md): Brug AWS CLI og SDK'er til at læse/skrive objekter.
- [Online udvidelse og drift](../storage/ops.md): Forudkontrol, tilkobling af nye pools, vægtstyring og dræning af gamle pools.
- [Konfigurationsfil-referance](../deploy/config.md): Se den fulde konfiguration af `obj.nt` og `s3.nt`.
