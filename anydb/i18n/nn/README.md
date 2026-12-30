<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klikk for å prøve AnyDB, ein distribuert database" />
    </picture>
  </a>
</p>

# AnyDB

I den kunstigintelligente tidsalderen er dei viktigaste brukarane av databasar i ferd med å gå frå menneske til intelligente agentar.

Éin samtale, éin oppgåve, éin generert applikasjon – databasar blir oppretta når som helst og kvar som helst, og held fram med å vekse.

Denne nye modellen med uendelege databasar bryt direkte gjennom den tradisjonelle databasearkitekturen:

- Uhaldbare mengder av mikrobasar:

  Tradisjonelle databasar tildeler prosessar, delt minne og tilkoplingsbasseng per instans, og brukar mykje minne sjølv når dei står tomme.

  Når ein står overfor uendeleg mange mikrobasar som blir oppretta når som helst og ligg i dvale over lang tid, går korkje maskinvare eller rekningar opp.

- Høg kompleksitet i drift og vedlikehald:

  Etter kvart som utviklingskostnadene blir lågare, har «lag ein heil nettside med éi setning» blitt vanleg.

  Å setje opp miljø og konfigurere nøklar for intelligente agentar er i ferd med å bli ein ny driftskostnad.

  Databasar, objektlagring, domenenamn, sertifikat, e-post, tidsstyrte oppgåver og så bortetter.

  Fleire tenester opererer kvar for seg, og vedlikehaldskostnadene blir høge.

- Begrensa skalerbarheit:

  Løysingar som [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) er bygd på SQLite og objektlagring. Sjølv om dei er lette å starte, har éin database ein øvre lagringsgrense på berre 10 GB, og skrivinga er òg avgrensa av ei enkelt seriekobla prosess.

  Så snart trafikken og datamengda til ein tilfeldig oppretta applikasjon eksploderer, møter han raskt arkitekturens tak for kapasitet og gjennomstrøyming.

Den nye tidsalderen krev ein ny arkitektur.

AnyDB er skapt nettopp for dette og er bygd frå grunnen av med Rust.

## Teknisk arkitektur

AnyDB = objektlagring + database + serverlaus funksjonskøyrer + tidsstyrte oppgåver + e-posttenar + automatisk sertifikatinnhenting + domenenamsgjennomføring + …

### Objektlagringlaget

Objektlagringlaget er det permanente grunnlaget for heile systemet. Det nyttar ein design med jamverdige nodar som kan oppnå konsensus utan å vere avhengige av eksterne tenester. Data blir lagra med eraserkoding og transparent komprimering i fleire nivå, og systemet støttar online utviding utan tenestestans.

#### Kompatibelt med S3-protokollen

- Standardgrensesnitt klart til bruk:

  Systemet har innbygd kompatibilitet med S3-protokollen og støttar signaturautentisering, opplasting i delar, versjonskontroll, kryptering på tenarsida, tilgangspolicyar, konfigurasjon for kryssdomene og automatisk utløping av ressursar basert på levetid.

  Eksisterande S3-klientar og -verktøy for ulike språk kan koplast direkte til utan endringar.

- Optimalisering av både store og små objekt:

  Små objekt blir automatisk pakka og slått saman før skriving, slik at eit enormt tal små filer ikkje overbelastar indeksen. Store objekt blir lese og skrive som straumar, utan at heile fila blir halden i minnet.

  Metadata for lagringsbøtter og objekt blir delte med det distribuerte nøkkel-verdi-laget, medan dei faktiske datablokkene blir lagrade direkte i objektlagringlaget.

#### Eraserkoda lagring

- Fleksibel konfigurasjon etter klasterstorleik:

  Eraserkoding deler éin datamengde opp i `K` datablokker og reknar deretter ut `M` kontrollblokker. Til saman blir `K+M` delar lagrade spreidd på ulike nodar eller diskar.

  Uansett om det er datablokker eller kontrollblokker som blir skadde, kan den opphavlege dataen reknast ut fullstendig frå dei attverande delane, så lenge høgst `M` delar blir skadde samstundes.

  Til dømes har ein `2+1`-konfigurasjon totalt 3 delar – kan ein av dei bli skadd, kan dei attverande 2 delane gjenopprette dataen. Ein `4+2`-konfigurasjon har totalt 6 delar og kan òg gjenopprette dataen fullstendig om 2 av dei blir skadde samstundes.

  Ein enkelt maskin skriv standard direkte (`1+0`), utan ekstra redundans.

  Jo fleire nodar klasteret har, desto fleire datablokker kan kontrollblokkene fordelast over, og kostnaden per eining effektiv lagring blir lågare.

  Eit lite klaster med 3 nodar kan konfigurerast med `2+1` og treng berre 1,5 gonger så mykje plass, noko som sparer 50 % diskplass samanlikna med tre replikar. Med 6 eller fleire diskar kan ein velje `4+2` og toler feil på to diskar samstundes med same 1,5 gonger plassen. Store klaster med 10 eller fleire diskar kan velje `8+2` eller `16+4` og treng berre 1,25 gonger plassen, noko som sparer over 58 % diskplass samanlikna med tre replikar.

- Hopp over treige diskar og samtidige lesingar:

  Systemet følgjer kontinuerleg med på tilstanden til kvar disk og hoppar automatisk over treige eller defekte diskar.

  Ved lesing hentar systemet data frå fleire diskar samstundes. Så snart `K` delar er samla, blir dataen sett saman og sendt tilbake, slik at éin treig disk ikkje trekkjer ned heile responstida.

- Automatisk reparasjon i bakgrunnen og prioritering:

  Bakgrunnssystemet utfører regelmessig inspeksjon og reparerer skadde eller manglande datablad.

  Når systemet oppdagar mykje lesing og skriving, senkar det automatisk farten på reparasjonsoppgåvene for å prioritere tenestene og ikkje ta over driftsbåndbreidda.

#### Transparent komprimering i fleire nivå

- Komprimering med inndeling i varme og kalde data:

  Det lågare laget integrerer `mzstd` (Zstandard) og LZ4, begge implementerte reint i Rust.

  Varme data blir komprimerte raskt for å halde forsinkingane nede, medan varme og kalde data nyttar `mzstd` med høg komprimeringsgrad og støttar delte ordbøker. For vanlege data som databasepostar, JSON, loggar og tekst kan dette vanlegvis spare ytterlegare 50 % til 75 % plass.

- Hoppar automatisk over data som ikkje kan komprimerast:

  Systemet gjenkjenner automatisk komprimerte format som JPEG, PNG, WebP, MP4 og GZIP, samt krypterte data med høg entropi. Slike data blir lagrade uendra for å spare CPU. Når komprimeringsgevinsten er svært liten, blir òg originaldataen lagra.

- Stabelvis kostnadsreduksjon:

  Ved å kombinere eraserkoding med transparent komprimering kan diskbruka for vanleg tekst og strukturerte data vanlegvis reduserast til ein firedel eller ein åttedel av nivået med tradisjonelle, ukomprimerte tre replikar.

#### Online utviding og elegant nedstenging

- Online oppgradering av eksisterande lagringsbasseng (til dømes frå `2+1` til `8+2`):

  `K+M`-dataa i det eksisterande lagringsbassengen blir låste på disk, og utvidinga krev ikkje at gamle diskar blir rivne ned og data rekna om.

  Når klasteret blir utvida frå ein liten skala, treng ein berre å samle dei nye maskinene i eit nytt basseng med ein meir plassbesparende brei proporsjon (til dømes `8+2`). Etter at systemet har kontrollert at alle nye nodar er online, at talet på diskar stemmer, og at ingen adresser kolliderer, kan bassenget setjast online atomært utan tenestestans.

  Kvar node følgjer kontinuerleg med på endringar i klastertopologien i bakgrunnen. Når nodar blir lagde til eller tekne ut, eller adresser blir endra, blir tilkoplingane oppdaterte online utan at tenestene må startast på nytt.

- Retning av ny data etter vekt:

  Kvart basseng kan ha sin eigen skrivevekt. Når eit nytt basseng blir teke i bruk, kan vekta høgast, slik at ny data automatisk blir send til det meir plassbesparende bassenget, medan gammal data blir verande i det opphavlege bassenget og kan lesast som vanleg.

- Utomtaling med fartsgrenser og trygg uttak av gamle basseng:

  Når eit gammalt `2+1`-basseng skal takast ut av drift eller gamle maskiner skal fasast ut, blir vekta til bassenget sett til 0, slik at det går inn i ein uttomtalingstilstand.

  Bakgrunnssystemet flyttar deretter gammal data til det nye bassenget med fartsgrenser. Det støttar gjenopptaking etter avbrot og innhaldskontroll. Etter at indeksen er bytt, blir den gamle dataen sletta. Systemet unngår automatisk samtidige skrivingar, og når overføringa er ferdig, kan det gamle bassenget takast trygt ut av drift eller dei gamle maskinene kan gjenbrukast.

#### Konsensusprotokoll og konsistent ruting

- QuePaxa-vitnekonsensus:

  Systemet nyttar den eigenutvikla [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) til å administrere klastermedlemmer, eigarskapen til delar og byte mellom primær- og sekundærnodar, utan å vere avhengig av eit eige metadatklaster.

  Under normale omstende kan ein innsending stadfestast med éi nettverksreise fram og tilbake. Ved nettverksustabilitet eller nodefeil går systemet automatisk over og stabiliserer seg for å unngå hjernekløft.

- MementoHash-konsistent ruting:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) blir brukt til å kartleggje delar jamt til nodane, utan behov for ein tungvint ring med virtuelle nodar.

  Når nodar blir lagde til eller tekne ut, blir berre den vesle delen av data som er påverka flytta. Dette hindrar at utvidingar utløyser ei omfattande dataflytting gjennom heile nettverket.

#### Lokale katalogar og direkte skriving til Linux-diskar

For utvikling og lett drift kan systemet lese frå og skrive direkte til lokale katalogar, og er klart til bruk med ein gong.

Linux-produksjonskluster kan overta blanke harddiskar direkte og gå forbi filsystemet for å redusere overflødig overhead.

### Relasjonsdatabaselag

Bygging over objektlagringa: ein distribuert relasjonsdatabase som er opphavleg kompatibel med PostgreSQL, med lettvektsdrift på éin maskin og moglegheit for horisontal skalering.

#### Kompatibel med PostgreSQL

- Opphavleg protokoll- og økosystemkompatibilitet:

  Direkte kompatibel med PostgreSQL-linjeprotokollen. Kan koplast sømlaust til `psql` og eksisterande drivarar for ulike språk utan at forretningskoden må endrast.

  Støttar fullstendige transaksjonar, spørringsoptimalisering, tabellendringar under drift og logisk replikering. I tillegg til å køyre som ein sjølvstendig primærdatabase, kan han abonnere på ein eksisterande logisk replikeringsstraum frå PostgreSQL for sikkerheitskopiering, berre-lesande avlasting eller problemfri migrering.

- Innebygde tillegg klare til bruk:

  Vi har skriven om følgjande vanlege PostgreSQL-tillegg i Rust og bygde dei direkte inn i motoren. Det trengst ingen eksterne dynamiske bibliotek – `CREATE EXTENSION` er alt som trengst:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorlagring og likskapssøk, brukt til agentminne og semantisk søk.
  - [pg_cron](https://github.com/citusdata/pg_cron): Innebygde planlagde oppgåver i databasen; køyrer SQL i intervall med standard Cron-syntaks.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Fuzzy tekstmatching og likskapssøk basert på trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vanlege funksjonar for hashing, kryptering og kryptografiske digestar.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genererer globalt unike UUID-identifikatorar i fleire standardformat.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Strengtype som ser bort frå skriftstorleik, ofte brukt til e-postadressar og brukarnamn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjerner aksentar og diakritiske teikn i fleire språk for å gjere søk meir einsarta.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Reknar ut redigeringsavstand og fonetisk likskap mellom strengar.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lagrar lette nøkkel–verdi-samlingar i éin enkelt kolonne.

  I tillegg støttar motoren opphavleg fulltekstsøk på kinesisk og fleire andre språk, og tilbyr òg eit opphavleg kompatibilitetslag for C-utvidingar som gjer at eksterne PostgreSQL-tillegg kan lastast ved behov.

#### Nøkkel–verdi-motor bygd på objektlagring

- Distribuert motor for objektlagring (sjå [SlateDB](https://github.com/slatedb/slatedb)):

  Tradisjonelle databasar skriv tabellar og indeksar direkte som ei mengd lokale filar, avgrensa av kapasiteten til éin maskin og talet på filhandtak.

  AnyDB byggjer, med utgangspunkt i [SlateDB](https://github.com/slatedb/slatedb), ein distribuert LSM-motor direkte over objektlagringa: Skrivingar landar først i eit forhandskrivingslogg; når dataa er flushe til diska blir dei til uforandrelege, ordna datafilar og ein versjonsliste – alt lagrast i objektlagringa.

  Samanlikna med tradisjonelle distribuerte databasar med tre replikar (dataa lagrast i tre kopiar som kvar for seg samlar saman), nyttar ein løysing som ligg direkte på objektlagringa naturleg fordelane med erasure coding og transparent komprimering. Diskplassbehovet reduserast med meir enn halvparten, og det ekstra forbruket av skriving og reknkraft frå samanslåing av fleire replikar forsvinn.

  Samanslåing av datafilar og søppelsanking i bakgrunnen treng berre utførast éin gong. Arbeidet kan dessutan skiljast av til ein eigen prosess, `anydb-compactd`, som kan køyre asynkront på billege maskinar utan å ta CPU- eller diskbandbreidde frå pågåande spørringar.

- Fusjon av objektlagring og databasemotor eliminerer overhead frå fjerne kallar:

  I vanlege «database pluss skyobjektlagring»-løysingar må kvar loggpost som skal på disk eller henting av kalde data gå gjennom ein HTTPS-kall til ein ekstern S3-teneste. Domeneoppslag, kryptert forhandling, signaturautentisering og gateway-videresending gjer at eitt enkelt krav vanlegvis tek 10–50 ms, medan langhalekrav ofte tek 50–150 ms eller meir. Høgt skrivevolum gir òg merkande API-kostnader.

  AnyDB byggjer objektlagring og databasemotor i eitt system og går heilt rundt den eksterne S3-gateway-kjeda:

  På éin maskin eller ein node med blanda lagring og reknekraft, kallar databasemotoren objektlagringa direkte innan same prosess – ingen nettverksoverhead frå serialisering, berre direkte lesing og skriving frå lokal NVMe. Éin rundtur ligg i 0,1–0,5 ms-intervalet.

  I eit fleirnodekluster nyttar nodane, sjølv ved lesing og skriving mellom maskiner, lette binære QUIC-langtidskoplingar for direkte kommunikasjon (intern nettverk sende som standard utan kryptering med CRC32C-kontroll; tosidig TLS-kryptering og -autentisering kan aktiverast ved behov over offentlege nettverk). Ein rundtur på eit LAN ligg vanlegvis rundt 0,5–2 ms.

  Etter ei samla reknesum kan AnyDB, samanlikna med arkitekturar med ekstern skyobjektlagring, redusere latens på dei to hovudvegane – synkronisert loggpost-flushing og henting av kalde data ved spørringar – med 10–50 gonger (frå titals ms ned til sub-ms eller 1–2 ms). Samstundes blir alle kostnadane for eksterne objektlagring per kall heilt fjerna.

  I ein 8-kjerne YCSB-benchmark var median latens for ende-til-ende SQL-punktsøking om lag 0,13 ms, medan median latens under blanda lese–skriv-belasting var om lag 0,86 ms. Den samla responsen ligg nær nivået til ein lokal database.

#### To-nivå blanda hurtigminne og kaldlesing ved behov

- To-nivå blanda hurtigminne (minne + lokal disk, sjå [foyer](https://github.com/foyer-rs/foyer)):

  For å kombinere den låge kostnaden og den uavgrensa kapasiteten til objektlagring med den låge latensen til ein lokal database, har motoren, med utgangspunkt i [foyer](https://github.com/foyer-rs/foyer), implementert eit to-nivå blanda hurtigminne utan lås per kjerne.

  Første nivå er eit `S3-FIFO`-hurtigminne i minnet; andre nivå er eit lokalt NVMe-område-lagringshurtigminne. Ein frekvensfilter sørgjer for at berre datablokkar som blir tilgangstilte fleire gonger, blir lagde på diska, slik at sporadiske store tabellskanningar ikkje tappar det varme hurtigminnet.

  Samtidige tilgangskrav til same datablokk blir automatisk slått saman og avdupliserte, slik at tap av varme data ikkje utløyser ein hurtigminnekollaps.

- Finmasket kaldlesing ved behov:

  Når ei kald spørring ikkje treff i hurtigminnet, treng ikkje heile datafila lastast ned.

  Punktsøking hentar nøyaktig det aktuelle området med standard datablokkar på 16 KB (justerbar frå 4 KB til 64 KB). Når ein kald fil blir lese for første gong frå slutten, blir indeks og filter henta samla i eitt 64 KB-oppdrag.

  Områdeskanning slår automatisk saman tilstøytande blokker til kontinuerlege lesingar på opptil 1 MB, slik at både kalstartslatens og sekvensiell gjennomstrøyming blir tatt omsyn til.

#### Tilstandslaus berekning og garantiane for persistens

- Berekningslaget er tilstandslaust og kan skalast opp eller ned når som helst, utan belastning ved nedfall:

  SQL-gatewayen som handterer tilkoplingar og utføring av spørringar, er heilt tilstandslaus. Han lagrar ingen varige data lokalt og kan auke eller minke antal nodar etter trafikk når som helst.

  Nodane for nøkkel–verdi-berekning som handterer lesing og skriving i shardar, er heller ikkje avhengige av lokal disk for å lagre autoritative data: minnebffer for skriving og to nivå med hurtigbuffer er berre akselerasjonslag som kan kastast når som helst. Nodane handterer shardar berre gjennom tenester med leigde eksklusive rettigar.

  Uansett om ein berekningsnode mistar straum uventa, blir drepen eller tekast ut direkte, treng ein ikkje manuell gjenoppretting eller kopiering av lokal disk.

  Når leigeperioden til ein gammal node går ut (standard 15 sekundar, kan konfigurerast etter behov) eller han frivillig stengjer ned og overlet oppgåvene, tek andre nodar i klyngen automatisk over sharden: Først aukar dei atomært epoketalet i objektlagringa for å reise ein sperre, slik at eventuelle forsekte skrivingar frå den gamle noden blir avvise direkte og ein unngår hjarteklysje. Deretter les dei den nyaste inventarlista frå objektlagringa og spelar att loggar som enno ikkje er skrive til disk, slik at tenesta raskt kan takkast opp att.

- Garanti for persistens (null tap av kommiterte transaksjonar):

  Alle transaksjonskommiteringar i relasjonsdatabasen – uansett om dei gjeld éin shard eller fleire – må følgje den synkrone gruppekommitteringsvegen: Forhandskrivne loggar frå fleire samtidige transaksjonar blir samla i parti, og klienten får først tilbakemelding om vellykka kommitering etter at dataa er skrive permanent til objektlagringa og stadfesting er motteken.

  I ein klynge med fleire nodar blir loggane lagrade redundant på fleire maskiner på lågt nivå. Så lenge klienten har mottatt `COMMIT`-stadfesting, vil kommiterte data aldri gå tapt, sjølv om berekningsnoden mistar straum neste millisekund (null datatap). Transaksjonar som ikkje er kommiterte, blir automatisk rulla tilbake etter feilgjenoppretting.

  Nøkkel–verdi-motoren på lågt nivå tilbyr òg ein valfri modus for asynkron batchskriving til disk, tiltenkt hurtigbufferscenarion der ein toler svært korte vindauge med datatap og prioriterer maksimal gjennomstrøyming. Standard SQL-transaksjonar garanterer derimot som utgangspunkt streng synkron skriving til disk.

#### Implementering av distribuerte transaksjonar

- Sentralisefri tidsstyring og fleirversjonssnøggbilder:

  AnyDB er ikkje avhengig av ein eigen sentral tidsstyringsteneste, noko som unngår flaskehalsar ved sentrale enkeltfeilspunkt og ekstra tur-retur-kommunikasjon for å hente tidsstempel mellom nodar.

  Kvar node bruker ein blanda logisk klokke (HLC) til å generere globalt monotont aukande versjonstidsstempel. Alle data blir lagrade i fleire versjonar med nøkkel kombinert med tidsstempel. Leseførespurnader les direkte det aktuelle snøggbiletversjonen, slik at lesing og skriving ikkje blokkerer kvarandre.

- Lokal skrivesjiktbuffer og lette sparingspunkt:

  Endringar under utføringa av ein transaksjon blir først buffra i eit lokalt overlegg, slik at det underliggjande lagra ikkje blir forurena før kommitering.

  Nytte `SAVEPOINT` og lokal tilbakerulling gjer berre om endringane som den underordna transaksjonen sjølv har gjort. Kostnaden er proporsjonal med mengda endringar i den underordna transaksjonen, noko som eignar seg for kompleks forretningslogikk og unntakshandtering.

- Rask veg utan samordning for éin shard:

  Dei aller fleste transaksjonar som gjeld éin database eller éin shard, treng ikkje starte den kompliserte tofasekommitteringa.

  Dersom alle endringane ved kommiteringa høyrer til same shard, verifiserer motoren lokalt i sharden skrivekonfliktar og førehandsvilkår i rekkjefølgje. Ein einaste synkron gruppekommitering skriv loggen, og endringane blir atomært gjeldande – utan ekstra transaksjonsstatus og utan samordningskostnader mellom nodar.

- Tosfasekommitering ved behov for fleire shardar:

  Når ein transaksjon endrar fleire shardar samstundes, blir ho automatisk oppgradert til tofasekommitering der primærnøkkelen fungerer som det einaste atomære kommitteringspunktet:

  Første fase (førebuing): Skriv samtidige, persistente intensjonslåsar (som registrerer posisjonen til primærnøkkelen og utløpstida) og ventande postar til alle involverte shardar, og synkroniser dei til disk. Dersom ein av shardane oppdager ein konflikt, blir prosessen straks avbroten og intensjonslåsane rydda.

  Andre fase (atomær kommitering via primærnøkkelen): Skriv kommitert status og kommiteringstidsstempel til sharden som inneheld primærnøkkelen, og synkroniser det til disk. Så snart dette steget er vellykka, er heile den distribuerte transaksjonen atomært gjeldande. Sjølv om koordineringsnoden går ned akkurat no, vil førespurnader som seinare møter attverande intensjonslåsar, automatisk undersøkje statusen til primærnøkkelen og føre kommitteringa vidare eller rydde utløyste låsar.

  Tredje fase (gjerande på sekundærshardane): Samtidige intensjonslåsar i dei andre involverte shardane blir konverterte til formelle dataversjonar, og låserekordane rydda.

- Fullt spekter av isolasjonsnivå og pessimistiske radlåsar:

  Systemet støttar opphavleg standardane for PostgreSQL: `READ COMMITTED` (standard – kvar setning les det nyaste kommiterte snøggbilete), `REPEATABLE READ` (transaksjonsnivå isolasjon med snøggbilete) og distribuert `SERIALIZABLE` (ved kommitering verifiserer ein lesesettet og predikatepokata for å hindre skriveavvik).

  Det støttar òg pessimistiske radlåsar med `SELECT ... FOR UPDATE` og `FOR SHARE`. Oppdateringar av populære rader med høg konkurranse blir lagde i kø for å få lås, slik at optimistiske nyforsøk utan resultat blir unngitte.

#### Ubegrensa tal databasar og tabellar

I opphavleg PostgreSQL må ein for kvar ny database eller tabell opprette ei ny katalog i filsystemet, fleire fysiske filer og kopiere systemkatalogar. Dette tek fleire MB med diskplass og ein merkbar mengd permanent minne og filhandtak. Når ein opprettar titusenvis av desse, kan noden bli overbelast.

I AnyDB er kvar organisasjon, database og tabell berre eit lettvektsnummerert prefiks i eit felles ordna nøkkelrom. Alle raddata, indeksar og systemkatalogar lagrast med ein felles nøkkel–verdi-koding.

Oppretting av databasar og tabellar skaper ikkje fysiske filer og tildeler ikkje eigne prosessar eller faste minnebasar: Ei ny tom organisasjon eller database legg berre til om lag 1 KB metadata på disk, medan ei ny tom tabell berre legg til nokre hundre byte med tabellstrukturmetadata.

Metadata og datablokker blir lasta inn etter behov under køyring og fjerna automatisk når dei er i bruk. Sjølv om millionar av databasar og tabellar oppretta av agentar ligg inaktive over lang tid i klyngen, er minnebruken nesten null når ingen førespurnader kjem. Når det kjem ein førespurnad, svarar systemet med ein gong, og ved kraftig auke i forretningsmengda skalerer det same underliggjande shardingssystemet horisontalt automatisk.

#### Framtidsplanar

Seinare skal støtta for Valkey-, MariaDB- og Oracle-protokollar utvidast på same grunnlag.

Dette er ikkje berre å stappe fleire databasar inn i same prosess, men følgjer av den frikopla utforminga på lågt nivå:

- Frikopling mellom protokollar og lagringsutføring:

  Objektlagring, distribuerte transaksjonsnøkkel–verdi-tenester, indeksar, fulltekstsøking, samt generelle SQL-spørringsplanar og -utførarar, er alle frikopla frå den spesifikke databasekabelprotokollen.

  For å kople til ein ny databaseprotokoll treng ein berre implementere den tilhøyrande nettverksprotokollen og dialekttilpassinga, og kan så reuse den beviste kjernen for lagring og utføring.

- Eininga fleirbrukarisolering og nøkkelromisolering:

  Nettverkshøyring, organisasjonsisolering, rettighetskontroll og måling av forbruk i sanntid er frå starten av abstraherte etter motortype. Data for ulike protokollar lagrast med separate prefiks i nøkkelrommet, utan å forstyrre kvarandre.

  Når fleire databaseprotokollar blir tekne i bruk seinare, treng ein framleis berre halde ved like eitt og same lagringsklynge- og driftssystem, utan å måtte distribuere og sikkerheitskopiere kvar database separat.

### Tjenestelaus funksjonskjøretid

AnyDB integrerer den opne kjernen frå Cloudflare, [workerd](https://github.com/cloudflare/workerd), som køretid for tjenestelause funksjonar. Dette gjer det mogleg å køyre JavaScript- og WebAssembly-kode direkte, slik at agentar og utviklarar kan distribuere forretningslogikken sin rett ved dataa.

- Direkte tilkopling til database, objektlagring og e-post i same prosess:

  Funksjonane køyrast innanfor det same tenestesystemet som AnyDB, og med innebygde bindingar kan dei få direkte tilgang til databasen (berre lesing eller lesing og skriving), objektlagringsbeholdarane og e-postutsendinga for organisasjonen.

  Forretningskoden treng ikkje lenger setje saman eksterne tilkoplingsstrengar og ei mengd nøklar for tredjepartstenester, og ho slepp òg den ekstra latensen som kjem av å gå gjennom ein ekstern nettverksgateway.

  Systemet tilbyr òg styring av krypteringsnøklar, standard `fetch`-førespurnader og kontroll av retningslinjer for utgåande nettverk.

- Atomær publisering og transaksjonsutløyste hendingar:

  Kodepakkar blir publiserte og skifta atomært med ein versjonsliste, og ved distribusjon blir tilhøyrande planlagde oppgåver automatisk synkroniserte.

  Det finst ein innebygd mekanisme for hendingar utløyste av databasetransaksjonar: Samstundes som forretningsdata skrivast til databasen, blir utløysingshendingar registrerte i same transaksjon. Dette sikrar streng konsistens mellom databasekommiteringa og funksjonsutløysinga, og mislukka levering blir prøvd på nytt automatisk med eksponentiell tilbakehald.

- Fleirbrukarisolering og ressursvernar:

  Kør i isolert V8-sandkasse, kontrollerer talet på samtidige instansar per kjerne, og set grenser for minne per instans (standard 64 MB) og kjøretid per eksekvering (standard 30 sekund) for å hindre at unormalar skript tek ned noden.

### Oppgåvslagsjikt

Eit samla oppgåvslagsjikt byggt på den distribuerte nøkkelt-verdigrunna, der ein og same maskin dekkar både periodiske databaseoppgåvar og tidsavgrensa vekking av serverless-funksjonar, utan at ein treng å setje opp eit eksternt oppgåvslovingssystem separat.

- Kompatibel med `pg_cron` og tjenesttversande oppgåvslaging:

  Innbygd `pg_cron` 1.6-kompatibilitet i databasen; standard SQL rekk for å styre periodiske og éngangsplanlagde oppgåvar, og ein kan slå opp utføringshistorikk.

  Same oppgåvsmaskin kan òg utløse serverless-funksjonar eller hendingssirklar i tråd med planen, og eignar seg for regulær rydding av data, planlagde samandrag av rapportar og periodisk vekking av agentar.

- Distribuert vern mot doble køyringar og sjølvkorrigering ved feil:

  Oppgåvslagsstillstanden heldst i distribuerte nøkkelt-verdi-splittar, i kombinasjon med split-epoke-sperringar og oppgåveleiar (standard 30 sekund) for å reservere køyringa.

  Kvart forfallande oppgåve blir berre reservert ein gong av den gyldige hovudnoden til same tidspunkt; om den kjernoden krasjar midtis, tek andre noder over automatisk når leijaren går ut, slik at ingen køyring blir oversett eller utført to gonger.

- Hendingssdrive vekking og samtidingskontroll:

  Oppgåvslagsløpa sover og vaknar presist ved det tidlegaste forfallstidspunktet, og reagerer umiddelbart når nye oppgåvar blir skrivne eller split bytest, for å unngå høgfrekvens tomstulling som etar CPU; samstundes set ein ein øvregrense for samtidigheit per noder for å hindre at konsentrerte utøyingar overbelaster nedstrøms.

### E-post, sertifikatar og domeneoppløysing

Retta mot «setje opp heile ein nettstad med éin setning»-scenario, kan ein slå på infrastrukturen for nett og kommunikasjon som vanlegvis trengst for backend til nettstadar, etter behov – alt delar same lagring og multi-tenant-løyningsskjema:

- E-posttjeneste: Slå på mottak av innkommande post og utsending av utgåande post etter behov, med støtte for samspel med serverless-funksjonar ved e-posthåndtering.
- Automatisk søknad om sertifikatar: Sentralisert validering, lagring og distribusjon av TLS-sertifikat for domener, som forenklar HTTPS-drift med fleire domener.
- Autoritativ domeneoppløysing: Innbygd UDP/TCP-authoritativ DNS-tjeneste som saman med database og objektlagring gjer hosting av nettstader komplett i eitt.

### Multi-tenant styringsjikt

Eina samla multi-tenant-mekanisme gjengir alle protokollar, og gjer at store mengder organisasjonar kan dele same kluster trygt.

- Lette isolasjon:

  Datarom og løyningar blir isolerte per organisasjon og database; inaktive organisasjonar brukar knapt nok faste trådar eller minne.

- Tidsavbrot og kvoter:

  Understøtter fire nivå med tidsavbrot – organisasjon, database, rolle og sesjon – med samla resurskvotering for PostgreSQL og S3.

- Reeltidsmåling:

  Kontinuerleg statistikk over utrekning, lese/skrive og lagringsbruk per organisasjon, som gjer det enkelt å kople rett ut til fakturering og kostnadsfordeling.

### Korleis lagene integrerast

Layersjikt tyder ikkje at fleire mikrotjenestear sender meldingar fram og tilbake. AnyDB samler alle evnene til eitt heilskapleg heilt med to mekanismar.

- Direkte samanspel i same prosess og gjennomsiktig bytting mellom noder:

  Ved enkelmaskinsoppsetning blir lagene kalla direkte i same prosess, utan nettverksserialiseringskostnad.

  Når systemet blir fordelt på fleire maskin, bytting grensesnittet automatisk over til QUIC-nettverkskall mellom nodar (intranett standard: ikkje-kryptert + CRC32C-sjekksum for lågare overhald; over offentleg nettverk: gjensidig TLS-kryptering og autentisering), medan logikken øvst i systemet er uendra.

- Tilpassing etter behov og katalogbasert rolleoppsett:

  Tenaren støtter modulkutting ved kompiling etter behov; ved køyring rekk det å leggje den tilhøyrande `.nt`-fila i konfigurasjonskatalogen for å bestemme rollen for lokal maskin.

  Same bilete kan startast som ein allround-enkelnode, eller delast opp i rene lagringsnoder, konsensusvitsjesnoder, bakgrunnsmergernoder eller statless protokollportar.

## Arkitekturfordelar

### Høg tetthet av mikrodatabasar med svært låg inaktivitetskostnad

- Svært lågt støyfundament per kjerne:

  Underlaget er bygd på eigeutvikla enkelttråds-runtime per kjerne, [hio](https://atomgit.com/anydb/hio). Fast minnebruk per kjerne er under 64 KB, med låsfrí oppgåvslaging innan kvar kjerne.

  I samanlikning på 11 virkelege maskinar over plattformer og 103 benchmarkscenarion, snittalast Æ 1,4 gongar raskare enn vanlege Rust-async-runtime.

- Store mengder inaktive tilkoplar brukar nesten ingen minne:

  Målingar på Linux viser at 20 000 inaktive TCP-tilkoplar berre brukar 311,2 KiB haugminne, noko som svarer til 15 byte per tilkopling (sjå [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Langvarig inaktive sesjonar blir automatisk «avfuktet» og sendte i søvn, og inaktivt fysisk minne blir gjeve tilbake til operativsystemet.

- Inaktive mikrodatabasar har ingen faste prosessar:

  Organisasjonar og databasar blir lett isolerte i eit samla nøkkelrom; inaktive databasar får ingen eigen prosess eller fast minnepool, og éin maskin kan berre store mengder sovande databasar.

### Markant lågare lagringskostnader

- Erasure coding kombinert med gjennomsiktig kompresjon:

  Erasure coding sparar først 50 % til over 58 % diskplass samanlikna med tradisjonelle tre kopiar, og i kombinasjon med lagdelt gjennomsiktig kompresjon med `mzstd` og LZ4 kan faktisk diskbruk for strukturerte og tekstbaserte data reduserast til ein fjerdel til åttandele av tradisjonelle ukomprimerte tre kopiar.

- Frå med eksterne objektlager-reknings:

  Data lagrast direkte på eigne diskar, utan kostnad for yttringar og utgåande trafikk frå eksternt sky-objektlager.

### Overskriding av enkeltdatabase-tak, jamn horisontal skalering

- Svært lett start, ingen databasemigrering ved volumutbrott:

  I motsetnad til løysingar der éin database er avgrensa til 10 GB og eitt skrivepunkt, er underlaget i AnyDB naturleg byggt på distribuert splitlagring.

  Mikrodatabasar oppretta ad hoc utvidast automatisk over splitter og noder ved trafikkøkking, utan nedstøyng, deling eller migrering mellom motorar.

- Bakgrunnsmerging avkopla frå online-spørringar:

  Diskintensiv datamerging og gjenvinning kan flyttast til eigne lågkostnads-maskinar, og sikrar stabile spørringsforsinkingar ved høg samtidigheit.

### Eitt underlag dekkjer heile stakkelen, lågare driftskostnad

- Farvel med fleire eksterne tenestear samansette:

  Eitt bilete bærar database (inkludert vektor- og fulltekstsøk), S3-objektlager, og etter behov domeneoppløysing, automatisk sertifikatsøking, e-post, planlagde oppgåvar og serverless-runtime.

  Ein treng ikkje lenger gjentatt konfigurasjon av nøklar i ei rekke eksterne skytenestear; rundt éin organisasjon kan løyningar, kvoter og tilbakekalling handterast sentralt i éin operasjon.

- Innbygd vern og bruksbasert måling:

  Fire nivå med tidsavbrot, resurskvotering og reeltidsmåling dekkjer alle protokollar – både for å stoppe oppgåvar som er ute av kontroll og for direkte fakturering etter faktisk forbruk.

## Enkelmaskin-utviklingsveileder

Offisielt bilete er publisert på [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), tilgjengeleg for Linux AMD64 og ARM64, bygd på uprivilegerte `distroless`.

Biletet inneber innbygde tenar `anydbd`, klient `anydb` og standard enkeltnode-konfigurasjon; ved oppstart slår ein på objektlagring, PostgreSQL, S3-porte og administrasjons- og overvakingsgrensesnitt.

### Start med éin kommando

Hent biletet og start ein enkeltnode-instans med varig volum; bytt ut løgnordet med ditt passord:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Standard lokale portar som er opne:

- `127.0.0.1:5432`: PostgreSQL-protokollinngang, standard brukarnamn og databasenamn er begge `anydb`.
- `127.0.0.1:9000`: S3-objektlager-inngang, SigV4-signaturkontroll er slått på som standard.
- `127.0.0.1:9187`: Drift- og administrasjoninngang, med `/livez` livskontroll, `/healthz` klarheitskontroll og `/metrics` overvakingsindikatorar.

Dersom du ønskjer å henge data direkte i ein vertsmaskin-katalog, kjem det til å passa å sende inn `--user` som samsvarar med gjeldande brukar, for å unngå manglande skrivehovud i uprivilegert container (standard UID `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Kontroller nodehelsa

Bekreft at noden er klar, og sjå utskrifta av måleverdiane:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Du kan òg køyre den innebygde diagnostikk-kommandoen i image-et direkte for å teste PostgreSQL-protokollstaden:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Kople til databasen og verifisere at dataa er varige

Image-et har med seg klienten `anydb`, slik at du kan opprette tabellar og utføre spørringar direkte, sjølv om `psql` ikkje er installert på vertsmaskina:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Dersom `psql` eller ein PostgreSQL-drivar for eit vilkårleg språk er installert lokalt, kan du kople til på standard måte:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Start om containeren, og bekreft at dataa er lagra varig i objektlagringa under:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Prøv styring av fleire organisasjonar og S3-gatewayen

Opprett ein organisasjon med den innebygde klienten, og vis organisasjonslista:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kontroller S3-gatewayporten på noden. Anonym tilgang til rotstien gir `403 AccessDenied` i samsvar med S3-spesifikasjonen, noko som viser at godkjenningskjeda er aktiv:

```sh
curl -i http://127.0.0.1:9000/
```

Når du har utferda ei tilgangsnøkkel for organisasjonen, kan du peike endpointen til eit vilkårleg S3-kompatibelt SDK eller kommandolinjeverktøy mot `http://127.0.0.1:9000` og lese og skrive objekt i same instans.

### Orkestrer det lokale utviklingsmiljøet med Compose

For langvarig lokal utvikling tilrår vi å bruke `compose.yaml` til å administrere passord, datavolum og helsetestar:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Start og vent til helsetesta går god:

```sh
docker compose up -d --wait
docker compose ps
```

Dersom du ønskjer éinklikksorkestrering med passordfri nettbasert konsoll (til dømes pgAdmin 4 eller DbGate) eller eit opphavleg PostgreSQL-jamferingsmiljø, kan du bruke det separate [containerdepotet](https://github.com/anydb-run/docker) (kinesisk spegel: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Rettleiing for klusterdrift

Overgangen frå éin maskin til eit kluster krev ikkje å bytte image eller innføre eksterne koordineringskomponentar.

Du treng berre førebu ei [NestedText](https://nestedtext.org/)-konfigurasjonsmappe for kvar vert og montere henne på `/etc/anydb` for å starte eit tre-nodes kluster med høg tilgjengelegheit, eller vidare dele det opp i ein arkitektur med skild lagring og rekning.

### Planlegging av portar og nettverk

I tillegg til portane som er eksponerte utåt (`5432`, `9000` og `9187`), bruker QUIC-kommunikasjonen mellom nodar tre påfølgjande UDP-portar frå `peer_listen` og opp (standard `9200` til `9202`).

Opne denne gruppa med UDP-portar i brannmuren til klusternettverket før driftsetablering.

### Scenario éin: Symmetrisk tre-nodes kluster med høg tilgjengelegheit

Gå ut frå at dei tre interne vertane er `10.0.0.1` (node 1), `10.0.0.2` (node 2) og `10.0.0.3` (node 3). Dei dreg saman eit tre-replika vitne-konsensuskluster og ein `2+1`-erasure-kodet objektpool som toler at éin node går ned utan datatap eller tenestestopp.

Opprett konfigurasjonsmappa `./conf` på node 1, og skriv inn dei fire filane nedanfor:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Bruk den same mappa på node 2 og node 3, men endre berre `node_id` og `peer_listen` i `node.nt` til høvesvis `2` / `10.0.0.2:9200` og `3` / `10.0.0.3:9200`.

Monter lokale konfigurasjons- og datamappar på kvar av dei tre vertane, og start containerane i nettverksmodusen til vertsmaskina:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Når alle dei tre nodane er starta, skal du verifisere at dei er klare, og at vitne-konsensusmedlemmene er registrerte:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Data som skrivast til port `5432` eller `9000` på kva som helst node, blir automatisk replikerte mellom nodar via shard-routing og objektlagringa. Forretningskoden kan kople til ein vanleg fire-lags load-balansar i frontenden for å tilby éin felles inngang utåt.

### Scenario to: Del klustret opp i skild lagring og rekning etter rolle

Når forretningsgjennomstrøyminga aukar vidare, kan du skilje mellom tilstandsbevarande lagring og tilstandsfrårekningsinngangar og skalere kvar del uavhengig.

- Uavhengig protokollgateway utan tilstand (til dømes node 4 `10.0.0.4`):

  Slå av lokal lagring og konsensus i `node.nt`, hald berre att rutelista til bakgrunnsklustret, og legg berre `pg.nt` eller `s3.nt` i konfigurasjonsmappa.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Uavhengig node for asynkron kompaktering:

  Konfigurer `compact.nt` på ein lågkostnadsmaskin, og køyr `anydbd --roles compact` eller den separate bakgrunnstenesta `anydb-compactd`.

  Flytt LSM-foreining og søppelsanking bort frå nodane som handsamar nettverksspørringar.

- Tovegs TLS-sikring mellom datasalar:

  Når nodar kommuniserer over det offentlege nettet, må `tls`-seksjonen i `node.nt` innehalde fullstendige `peer_ca_cert`, `peer_cert` og `peer_key` for å aktivere tovegs godkjenning og kryptering mellom nodar via QUIC.

- Direkteskriving til NVMe på Linux:

  På produksjonsnodar for lagring kan du oppge stiar til råe blokkeiningar i `nvme_li` i `obj.nt`.

  Ved den første initialiseringa av ein tom rådisk må du uttrykkeleg godkjenne einingsidentiteten med `--roles obj --init-raw-cluster <32-bitars heksadesimal klusteridentifikator> --init-raw-device <hovudenheitsnummer:underenheitsnummer:bytetal>` for å unngå feilskriving til systemdisken.

### Snøggleiing for konfigurasjonsparametrar

Forklaringar av vanlege felt i `node.nt`:

- `node_id`: Det unike nodenummeret i klustret.
- `worker_core_cnt`: Talet på arbeidskjernar. Systemet bind kvar arbeidskjerne til ein eigen hendingssløyfe og held i tillegg ei infrastrukturkjerne fri for bakgrunnsreinsking og endringsstraumar.
- `pin_cpu_li`: Ei valfri liste over CPU-kjerner som noden skal bindast til (til dømes `1,2,3,4`), for å isolere kjernar i produksjonsmiljøet.
- `keyspace_prefix`: Den logiske prefiksen for nøkkelrommet som alle motorar deler.
- `data_dir`: Stien der lokale objektlagrar og katalogmetadata blir lagrade på disk.
- `admin_listen`: Adressa der helsetestar, overvakingsmåleverdiar og administrasjonsgrensesnitt lyttar.
- `peer_listen`: Adressa der den interne QUIC-kanalen mellom nodar lyttar.
- `consensus`: Klusteridentifikatoren `cluster_id`, konsensusmedlemmene `consensus_peer_li`, seed-adressene `seed_li`, vitnelista `witness_li` og talet på opphavlege shardar `shard_count`.
- `tls`: Sikringsinnstillingar for kommunikasjon med klientar og mellom nodar, inkludert `mode` (`disabled`, `allow`, `require`), `cert`, `key` og `peer_ca_cert`, `peer_cert` og `peer_key` for tovegs godkjenning mellom nodar.
- Valfrie rollefiler: I den same mappa kan du leggje til eller fjerne `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` og `mail.nt` etter behov.

## Bygg frå kjeldekode

Dersom du ønskjer å kutte ned binærstorleiken etter rolle eller delta i utviklinga av kjernen, kan du initialisere og kompilere i rotmappa til hovuddepotet:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Døme på uavhengig bygg basert på rollekombinasjonar:

```sh
# Bygg berre lagringsgrunnlaget (objekt, nøkkel-verdi, konsensus og kompaktering)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Bygg berre PostgreSQL og S3-gatewayen
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Retting av eittlager-arbeidsområdet, testing modulvis og rettleiing for frakopla byggjing, sjå [Eittlager-byggjing og -testing](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterte arkiv og vidare lesing

- [Offisielle Docker Hub-image](https://hub.docker.com/r/anydb/anydb): førehandbygde image for både Linux AMD64 og ARM64.
- [Kontainerorkjestrering og utviklingsmiljø med eitt klikk](https://github.com/anydb-run/docker): orkjestrering for utvikling på éin maskin og med to databasear, samanlikningsmiljø med opphavleg PostgreSQL og nettbasert konsoll.
- [Kompatibilitetstestsett](https://atomgit.com/anydb/compat): ende-til-ende-kompatibilitetsvalidering for verkelege drivarar og open kjelde-applikasjonar.
- [Arbeidsområde for ytelsesmåling](https://atomgit.com/anydb/bench): benchmarktestar med blanda last for YCSB, TPC-H og objektlagring.
