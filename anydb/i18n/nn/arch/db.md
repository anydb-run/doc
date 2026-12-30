# Relasjonsdatabaselag

Over objektlagringlaget byggjer vi ein distribuert relasjonsdatabase som er opphavleg kompatibel med PostgreSQL, og som kombinerer lettvektsdrift på éin maskin med moglegheit for horisontal skalering.

## PostgreSQL-kompatibilitet

- Opphavleg protokoll- og økosystemkompatibilitet:

  Full direkte kompatibilitet med PostgreSQL-linjeprotokollen gjer at `psql` og eksisterande drivarar for ulike språk kan koplast til utan endringar i forretningskoden.

  Støttar fullstendige transaksjonar, spørringsoptimalisering, endringar av tabellar under drift og logisk replikering. I tillegg til å køyre som ein sjølvstendig hovuddatabase kan ein abonnere på ein eksisterande logisk replikeringsstraum frå PostgreSQL for sikkerheitskopiering, avlasting av berre-lesing eller problemfri migrering.

- Innebygde pluginar som er klare til bruk:

  Vi har skrive om følgjande vanlege PostgreSQL-pluginar på nytt med Rust og bygd dei direkte inn i motoren. Det trengst ingen eksterne dynamiske bibliotek, og dei kan aktiverast med `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorlagring og liknandeheitssøking for minne i intelligente agentar og semantisk søking.
  - [pg_cron](https://github.com/citusdata/pg_cron): Innebygde tidsstyrte oppgåver i databasen som køyrer SQL regelmessig med standard Cron-syntaks.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Tekstbasert uskarpt matching og liknandeheitssøking med trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vanlege krypterings- og dekrypteringsfunksjonar for hashing, kryptering og passorddigest.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genererer globale unike identifikatorar (UUID) i fleire standardformat.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Strengtype som ignorerer stor og liten bokstav, ofte brukt til e-postadresser og brukarnamn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjernar aksentteikn frå fleire språk for å forenkle einsarta søking.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Reknar ut redigeringsavstand og uttalelikskap mellom strengar.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lagrar lette nøkkel-verdi-samlingar i éin enkelt kolonne.

  Motoren støttar dessutan opphavleg fulltekstsøking på kinesisk og fleire andre språk, og tilbyr eit opphavleg kompatibilitetslag for C-utvidingar som gjer det mogleg å laste eksterne PostgreSQL-pluginar ved behov.

## Nøkkel-verdi-motor bygd på objektlagring

- Distribuert motor for objektlagring (sjå [SlateDB](https://github.com/slatedb/slatedb)):

  Tradisjonelle databasar skriv tabellar og indeksar direkte til ei rekkje lokale filer, noko som er avgrensa av kapasiteten til éin maskin og talet på filehandtak.

  AnyDB byggjer, med utgangspunkt i ideane i [SlateDB](https://github.com/slatedb/slatedb), ein distribuert LSM-motor direkte over objektlagringlaget: skrivingar går først til eit forhandskrivingslogg, og etter at dataa er flussa til disk blir dei til uforandrelege, ordna datafilar og versjonsregister som lagrast i objektlagringlaget.

  Samanlikna med tradisjonelle distribuerte databasar med tre replikar, der dataa lagrast i tre kopiar og kvart sett blir samla saman på nytt for seg, nyttar ein direkte implementasjon over objektlagringlaget naturleg fordelane med erasurkoding og transparent komprimering. Dette reduserer diskbruken med meir enn halvparten og eliminerer det ekstra forbruket av skriving og reknkraft som oppstår når fleire replikar må slås saman på nytt.

  Samanslåing av datafilar og søppelsanking i bakgrunnen treng berre utførast éin gong. Arbeidet kan òg delast opp og utførast asynkront av ein eigen prosess, `anydb-compactd`, som køyrer på lågprismaskiner, slik at CPU og diskbandbreidde for pågåande spørringar ikkje blir belasta.

- Integrasjon av objektlagring og databasemotoren eliminerer kostnaden ved eksterne kallingar:

  I vanlege løysingar som kombinerer ein database med objektlagring i skyen, må kvar lagring av ein logg eller henting av kalde data frå skyen gå gjennom ein HTTPS-kalling til ein ekstern S3-teneste. Dette omfattar domenenamnoppslag, kryptert handhelsing, signaturautentisering og videresending gjennom ein gateway. Eitt enkelt førespurnad tek vanlegvis 10 til 50 millisekund, medan langhaleverdiar ofte når 50 til 150 millisekund eller meir. Høgt skrivevolum fører dessutan til merkande kostnader for API-kallingar.

  AnyDB integrerer objektlagring og databasemotoren i eitt system og omgår dermed heile den eksterne S3-gateway-kjeda:

  På éin maskin eller ein node med blanda rekne- og lagringskapasitet kallar databasemotoren objektlagringlaget direkte innanfor same prosess. Det finst ingen nettverksoverhead til serialisering, og lesing og skriving går direkte over lokal NVMe, med ein tur-retur-tid på 0,1 til 0,5 millisekund.

  I klynger med fleire nodar nyttar nodane òg lette, binære, vedvarande QUIC-tilkoplingar for direkte kommunikasjon, òg når lesing og skriving skjer mellom ulike maskiner. Internt i nettverket blir data som standard sende direkte utan kryptering, med CRC32C-kontroll, medan tovegs TLS-kryptering og -autentisering kan aktiverast ved behov over offentlege nettverk. Ein tur-retur-tid i eit lokalt nettverk ligg vanlegvis mellom 0,5 og 2 millisekund.

  Etter ei samla vurdering kan AnyDB, samanlikna med arkitekturar som nyttar ekstern objektlagring i skyen, redusere forseinkinga på dei to hovudvegane – synkronisert lagring av transaksjonsloggar og henting av kalde data ved spørringar – med typisk 10 til 50 gonger, frå fleire titals millisekund ned til under eitt millisekund eller 1 til 2 millisekund. Samstundes blir alle kostnader for eksterne objektlagringstjenester per førespurnad eliminerte.

  I ein YCSB-benchmark med 8 kjernar var median forseinkinga for endetil-endes SQL-punktsøkingar om lag 0,13 millisekund, medan median forseinkinga under blanda lese- og skrivebelastning var om lag 0,86 millisekund. Den samla responsen ligg nær nivået til ein lokal database.

## To-nivå blanda hurtigbuffer og kaldlesing ved behov

- To-nivå blanda hurtigbuffer med minne og lokal disk (sjå [foyer](https://github.com/foyer-rs/foyer)):

  For å kombinere den låge kostnaden og den uavgrensa kapasiteten til objektlagring med den låge forseinkinga til ein lokal database, har motoren, med utgangspunkt i [foyer](https://github.com/foyer-rs/foyer), implementert ein låsfri to-nivå blanda hurtigbuffer per kjerne.

  Første nivå er ein `S3-FIFO`-hurtigbuffer i minnet, medan andre nivå er ein hurtigbuffer på lokale NVMe-diskområde. Ein frekvensfilter sørgjer for at berre datablokkar som blir tilgangte fleire gonger, blir skrive til disken, slik at sporadiske skanningar av store tabellar ikkje tømmer den varme hurtigbufferen.

  Samtidige førespurnader om å hente same datablokk blir òg automatisk slått saman og duplikatfjerna, slik at tap av cache for populære data ikkje utløyser ein fullstendig hurtigbufferkrasj.

- Finmasket kaldlesing ved behov:

  Når ein kald spørring ikkje treffer i hurtigbufferen, treng ikkje heile datafila lastast ned.

  Punktsøkingar hentar nøyaktig det aktuelle området med standard blokkstorleik på 16 KB (justerbar frå 4 KB til 64 KB). Når enden av ein kald fil blir lese for første gong, blir indeksen og filteret henta samla i éin blokk på 64 KB.

  Omfangssøkingar slår derimot saman tilstøytande blokkar til kontinuerlege lesingar på høgst 1 MB, slik at ein finnar ei balanse mellom forseinkinga ved kald oppstart og den sekvensielle gjennomstrøyminga.

## Tilstandslaus berekning og garanti for varig lagring

- Rekningslaget er tilstandslaust: kan skalast opp og ned når som helst, og driftsutfall er utan belastning:

  SQL-gatewayen som handterer tilkoplingar og utføring av spørringar, er heilt tilstandslaus og lagrar ingen varige data lokalt. Nodear kan til og frå når som helst i tråd med trafikken.

  Key-value-rekningsnodane som handterer lesing og skriving i shardar, er heller ikkje avhengige av lokal disk for å halde autoritative data: minnebuffert for skriving og to nivå med hurtigminne er berre akselereringslag som når som helst kan kassast. Nodane betener shardane utelukkande via eksklusiv rett med leigeavtale.

  Uansett om ein rekningsnode mister straum av utilsikte årsaker, blir drepen eller tekst direkte utanfor drift, trengst det ingen manuell redding eller kopiering av lokal disk.

  Når leigeavtalen til ein eldre node går ut (standard 15 sekund, kan konfigurerast etter behov) eller ved frivillig nedstenging og overlevering, tek andre nodear i klyngjen automatisk over sharden: Først aukast epokenummeret atomært i objektlagringslaget for å reise ein sperre, noko som direkte avviser eventuell forsinka skriving som den gamle noden kanskje har att, og hindrar hjernekløyving. Deretter les den nyaste lista frå objektlagringa og spelar att loggar som enno ikkje er skrive til disk, slik at tenesta raskt kan gjenopptakast.

- Varig lagring – garantien (null tap av kommiterte transaksjonar):

  All transaksjonskommitering i relasjonsdatabasen – uansett om det gjeld éin shard eller fleire – skal gå gjennom den synkroniske gruppekommitteringsvegen: Forhandskrivingsloggar frå fleire samtidige transaksjonar blir samla til partiar, og klienten får først beskjed om vellykka kommitering etter at varig skriving til objektlagringslaget er stadfesta.

  I ein fleirnodesklynge blir loggar lagra med redundant skriving til disk på fleire maskinar i det underste laget. Så lenge klienten mottar stadfesting om at `COMMIT` er vellukka, går kommiterte data aldri tapt – sjølv om rekningsnoden mistar straumen millisekundan etter (null datatap) – medan ikkje-kommiterte transaksjonar automatisk rullast tilbake ved gjenoppretting.

  Det underste key-value-motoret har òg ein valfri asynkron batch-modus for skriving til disk, som kan veljast etter behov i hurtigminnesituasjonar der ein toler svært korte vindauge med datatap for å oppnå maksimal gjennomstrøyming. Standard SQL-transaksjonar garanterer derimot strengt synkron skriving til disk som standard.

## Distribuert transaksjonsimplementering

- Utan sentral tildeling av tidsstempel, med fleirversjonssnøggbilete:

  AnyDB er ikkje avhengig av ein eigen sentral tildelingstenar for tidsstempel, noko som unngår sentralt enkeltfeilspunkt og ekstra tur-retur mellom nodear for å hente tidsstempel.

  Kvar node nyttar ein blanda logisk klokke (HLC) for å generere globalt monotont aukande versjonstidsstempel. All data blir lagra i fleirversjonar ved nøkkel pluss tidsstempel. Leseførespurnader leser direkte det aktuelle snøggbiletet, og lesing og skriving blokkerer ikkje kvarandre.

- Lokalt skrivebuffert og lette sparingspunkt:

  Endringar under utføringa av ein transaksjon blir først buffert i eit lokalt overlegg. Underste lagringslaget blir ikkje forureina før kommitering.

  Innbyrdes `SAVEPOINT`-ar og delvis tilbakerulling rullar berre tilbake nøklane som deltransaksjonen sjølv har endra. Kostnaden er proporsjonal med storleiken på endringane i deltransaksjonen, noko som passar for kompleks forretningslogikk og feilhåndtering.

- Snarveg utan samordning for éin shard:

  Dei aller fleste transaksjonar på éin database eller éin shard treng ikkje starte den komplekse tofasekommitteringa.

  Ved kommitering, dersom alle endringar ligg innanfor same shard, validerer motoren skrivekonfliktar og førehandsvilkår sekvensielt i sharden. Ein enkelt synkron gruppekommitteringsskriv til loggen gjer endringane atomært i kraft, utan ekstra transaksjonsstatus eller samordningskostnad mellom nodear.

- Tofasekommittering ved behov på tvers av shardar:

  Når ein transaksjon endrar fleire shardar samstundes, oppgraderast ho automatisk til tofasekommittering der primærnøkkelen er det einaste atomære kommitteringspunktet:

  Fase ein (førebuing): Samstundes skrivar systemet varige intensjonslåsar (som registrerer primærnøkkelposisjon og utløpstidspunkt) og ventande postar til alle deltakarshardar, med synkron skriving til disk. Dersom ein av shardane oppdagar ein konflikt, stansar han umiddelbart og ryddar intensjonslåsen.

  Fase to (atomær kommitering av primærnøkkelen): Skriving av kommitert status og kommitteringstidsstempel til sharden som inneheld primærnøkkelen, med synkron skriving til disk. Så snart dette steget er vellukka, er heile den distribuerte transaksjonen atomært sett i kraft. Sjølv om koordineringsnoden kollapser akkurat då, vil seinare førespurnader som finn attgjevne intensjonslåsar automatisk slå opp statusen til primærnøkkelen, anten å fullføra kommitteringa eller rydde utgåtte låsar.

  Fase tre (aktivering i sekundærshardar): Samstundes omformer systemet intensjonslåsane i dei andre deltakarshardane til formelle dataversjonar og ryddar låsregistreringane.

- Fullstendig isolasjonsnivå og pessimistiske radlåsar:

  Opphavleg støtte for PostgreSQL-standardane `READ COMMITTED` (standard – kvar setning leser det nyaste kommiterte snøggbiletet), `REPEATABLE READ` (transaksjonsnivå med snøggbilete-isolasjon) og distribuert `SERIALIZABLE` (validerer lesesett og predikat-epoke ved kommitering for å hindre skriveavvik).

  Støttar òg pessimistiske radlåsar via `SELECT ... FOR UPDATE` og `FOR SHARE`. Oppdateringar av hettrader med høg konkurranse køyer lås direkte, noko som unngår at optimistiske nyprøvingar spenner tom.

## Ubegrensa databasar og ubegrensa tabellar

I opphavleg PostgreSQL krevst det å opprette ein ny katalog, fleire fysiske filer og kopiere systemkatalogar kvar gang ein opprettar ein database eller tabell. Dette brukar fleire MB diskplass og merkbar mengd permanent minne og filhandtak. Oppretting av ti tusen og fleir vil overbelaste noden.

I AnyDB er kvar organisasjon, database og tabell berre eit lettvekts nummerert prefiks i eit samla, ordna nøkkelrom. Alle rader, indeksar og systemkatalogar blir lagra med samla key-value-koding.

Oppretting av databasar og tabellar skaper ikkje fysiske filer, tildeler ikkje eigne prosessar eller faste minnebasar: Ein ny tom organisasjon eller database legg berre til om lag 1 KB metadata på disk, og ein ny tom tabell legg til berre nokre hundre byte med tabellstrukturmetadata.

Metadata og datablokkar lastast ved behov og kassast automatisk når dei ikkje er i bruk. Sjølv om klyngjen inneheld millionar av databasar og tabellar som agentar har oppretta og som har ligge inaktive lenge, er minnekostnaden nesten null utan førespurnader. Ved førespurnader svarar systemet straks, og den same underste shardmekanismen skalerer automatisk horisontalt ved store forretningsmengder.

## Langsiktige planar

Seinare vil støtte for Valkey-, MariaDB- og Oracle-protokollar utvidast på same grunnplattform.

Dette er ikkje berre å stoppe fleire databasar i same prosess, men følgje av den frikopla utforminga på lågt nivå:

- Frikopling mellom protokollar og lagrings- og utføringssjikt:

  Objektlagring, distribuert transaksjon key-value, indeksar, fulltekstsøking og generelle SQL-spørringsplanar og -utførarar er alle frikopla frå spesifikke database-protokollar.

  For å integrere ein ny databaseprotokoll, treng ein berre å implementere den tilhøyrande nettverksprotokollen og dialekttilpassing, og gjenbruke den utprøvde lagrings- og utføringssjiktet.

- Samla fleirbrukar- og nøkkelromsisolasjon:

  Nettverkshøyring, organisasjonsisolasjon, rettigheitsvalidering og sanntidsmåling av forbruk er frå start abstraherte etter motortype. Ulike protokollar lagrar data under eigne nøkkelromsprefiks utan å forstyrre kvarandre.

  Når fleire databaseprotokollar blir tekne i bruk i framtida, treng ein framleis berre å vedlikehalde eitt og same lagringsklynge og driftssystem, utan å måtte distribuere og sikkerkopiere kvar database separat.

## Neste steg

- [Funksjonskjøring og utvidingstenester](./runtime.md): Lære om serverlause funksjonar i same prosess, tidsstyrte oppgåver og nettstadsbackendinfrastruktur.
- [PostgreSQL-aktivering og rettigheiter](../pg/provision.md): Opprette organisasjonar, databasar og roller, og aktivere innebygde utvidingar.
- [Tilkopling og dagleg bruk](../pg/usage.md): Bruke `psql`, språkdrivarar, vektorsøking, tidsstyrte oppgåver og fakturaforespurnader.
- [Produsjonssklynge](../deploy/cluster.md): Setje opp ein tre-nodes høgtilgjengeleg sklynge eller ein sklynge med skilte lagra- og rekningsressursar.
