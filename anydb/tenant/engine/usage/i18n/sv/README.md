# anydb_usage

Batch-skriv CPU-tid och lagringsförändringar för olika organisationer till TiKV. Frontendbegäranden lämnar endast increment till den lokala kön. PostgreSQL- och Valkey-tjänsterna använder `UsageReceiver::into_metered` och skriver enbart fakturingsdetaljer och commit-progress. Diagnostiska mått som inloggade roller, nätverkstrafik och antalet läs-/skrivhändelser behålls i en minnesvy på adminsidan.

## CPU samlat per användare

Summera faktisk tråd-CPU i nanosekunder per organisation, motor, databasinstans, UTC-timme och databasanvändar-ID. Flera anslutningar, roller och noder som använder samma användar-ID slås ihop. Olika organisationer, motorer eller databasinstanser med samma ID hanteras var för sig. Begäranden utan tilldelat användar-ID listas separat. Systembegäranden och dedikerade administratordatabaser faktureras inte.

`TiKvUsageStore::cpu_usage` läser en databas fullständiga timintervall enligt `UsagePeriod`, inklusive start, exklusive slut. En paginerad key-range-läsning hämtar sammanlagda nanosekunder för alla användare på en gång. `None` i returvärdet anger oåterförda mängder. Databastotalsumman är summan av alla poster utan extra lagring eller fakturering per databas. Enhetskonvertering sker endast vid utmatning; två satser à 500 nanosekunder ger sammanlagt 1 mikrosekund.

`cpu_usage`, `storage_usage` och `database_usage` är gränssnitt för underliggande verifiering och använder det intervall som anroparen anger. Fakturautgivning använder `confirmed_usage` och verifierar samtidigt persisterad progression.

## Rekonciliation för hel databas

`TiKvUsageStore::database_usage` läser CPU och kapacitet från samma TiKV-snapshot. CPU läser endast det angivna intervallet. Kapacitet läser förändringshistoriken för databasen paginerat per ägare och timme och återskapar saldon från nettoförändringar före periodstart. Mellan sidor bevaras endast den aktuella ägarens beräkningsstatus och sammanställda användarläsningar.

Till exempel: 24 byte skrevs föregående månad; ingen åtgärd den första dagen i innevarande månad – fortfarande 24 byte·dags anlagd i hela dygnet. Bakgrundsläsningen beräknar efteråt perioden utan att skriftställa timmvis poster för inaktiva databaser. Historiska förändringar används även för att återställa öppningssaldo och måste vara kompletta innan överföringsposter införs.

Returvärden är uppdelade per användar-ID i `Share`. CPU tillfaller utföraren, kapacitet tillfaller ägaren. Icke-tilldelade poster listas separat. Läsuttag skrivs inte till TiKV; ju fler historiska förändringar, desto fler läsningar krävs för nyberäkning.

## Uppdatering

- `UsageCollector::flush_in` returnerar tiden till nästa commit. Registrerade skrivare i vänteläge väntar endast på nästa UTC-hel timme utan att starta separata timrar per organisation. Alla organisationer under samma samlare delar ett gemensamt deadline.
- PostgreSQL-poster och skrivprogression placeras under `<prefix>_pg`, Valkeys under `<prefix>_valkey`. Förändringar i varje målnyckelutrymme sorteras efter nyckel och kommuniceras i block. Vid återförsök till en kommunicerad batch hoppas slutförda block över. Återförsöksintervall är det minsta av konfigurerad cykel och 5 sekunder; inget nytt begärande behöver väntas på.
- I blandad deployment sammanställer respektive PostgreSQL och Valkey uttaget från alla arbetsmoduler. De delar en adminvy men registrerar commit-progress separat. Adminvyn avser enbart övervakning och får inte dubbelbeläggas.

Vid full kö försöker PostgreSQL igen före nästa mätning. Vid fortsatt fullt vägras nya satser för att undvika att inbäddade anropare väntar på sig själva i samma uppgift. Valkey behåller gammal tillhörighet vid byten av identitet eller databas och levererar först när kön har plats. Väntetid räknas inte in i CPU. Vid persistencefel och om väntande CPU-poster når tröskelvärdet pausar samlaren tagning av nya data och skickar om enligt originalbatch. Vid PostgreSQL-stängning hämtas all återstående ködata genom `finish_input` innan sista batch kommuniceras. Batchåterförsök kan endast hantera återvinnbara poster; minnesdata ej kommunicerade före abnormal processavslutning går inte att återställa.

## Skriv endast lagringsuttag som förändrats

Varje process summerar lokala kapacitetsförändringar självständigt. CPU kommuniceras som standard var minut som batch. När nettolagringsförändringen når 128 MB utförs kommunikation vid minutgräns. Övriga förändringar väntar till nästa UTC-hel timme. Databaser utan förändringar genererar inga poster. Normal avslutning, explicit uppfräschning och kapacitetsbelastning kan påskynda kommunikation.

## Deduplicering över flera noder

Deduplicering gäller enbart återförsök inom samma batch. Två noder som var och en förbrukar 5 ms summeras till 10 ms trots identiska värden. Två noder som var och en ökar 80 MB kvarstår lokalt till hel timme; ingen inter-nodfråga görs för att avgöra om 128 MB överskridits.

Två noder som var och en ökar 128 MB bör sammanlagt öka 256 MB. TiKV läser commit-progress och förändrade rader i en batch inom samma transaktion, slår ihop och skriver atomart. Återförsök vid timeout återanvänder originalbatch-ID. Kommunicerade block hoppas över; konflikterande block läses om. Varje skrivare behöver ett unikt noder-ID och varje affärsmässig förändring levereras till endast en skrivare.

- Lokal uppskattning använder sessionsrapporterade nettoförändringar och tilldelas timmen enligt insamlingstid. PostgreSQL bokför tillfälligt raddata; indexborttagning saknar fullständig ursprunglig storlek. Valkey-strängöverstyrning beräknar netto efter äldre längd läst i skrivtransaktionen; batchinställning av samma nyckel räknar enbart sista värdet. Kapacitet med okänd tillhörighet listas separat. Nettoförändringar som nollställdes före sessionsrapport kan inte återskapas.
- När varje förändring kan fås, använd `StorageBatch::record` med ägare, kommuniceringstid och byteantal före respektive efter. Anropa `advance` per källbekräftad minut, sedan samlarens `flush`. Välj enbart en källa per batch av förändringar.
- `TiKvUsageStore::storage_usage` returnerar slutkapacitet och sammanlagda byte-millisekunder baserat på öppningskapacitet och bekräftade hela timintervall. Frågan hoppar över inaktiva perioder och beräknar direkt utifrån saldo och intervall. Om 100 MB tillförts och sedan rensas efter en halvtimme, förutsatt att båda förändringarna rapporterats, bokförs 50 MB·timme.

## Kontrollera om allt rapporterats

Varje nod för varje motor återanvänder en rad för commit-progress. Vid tjänststart anropas `register_writer` som registrerar processens tidsstämpel i TiKV. Arbetsmoduler tar emot affärsbegäranden först när registreringen är klar. Batchnumrering ökar separat per målnyckelutrymme; replay är inte beroende av andra motorers behandlingsordning. Under rullande publicering behöver varje samtid aktiva skrivare ett unikt noder-ID.

Varje hel timme hanterar `flush_metered` först köade data; progression uppdateras först efter att alla block kommunicerats. Även om noden har inget uttag uppdateras endast denna rad. Samlaren bekräftar enligt levererade increment. CPU som överlämnas efter stängning av en period bokförs i en ej stängd timme; kapacitetsuppskattning bokförs vid insamlingstid. Förändringar som inte lämnats eller nollställts kan inte återskapas.

`source_progress` returnerar noder-ID och status. Timmefältet anger ett cutoff-värde som ej ingår i det bekräftade intervallet.

- `Starting` anger att noder-ID är registrerat och verifiering av bekräftningstider för motorns noder pågår. Uttag får inte skrivas denna stund. Vid misslyckad verifiering kan återförsök göras med samma noder-ID utan att luckor uppstår.
- `Active` anger att skrivning är tillåten. Vid noderavbrott stannar progressionen vid senaste bekräftade position.
- `Closed` indikerar att avstängnings-commiten är slutförd. När det fortfarande finns skrivare väntar man inte på stängda noder. När alla är stängda läses högst den senast bekräftade timmen.
- `Gap` indikerar onormal övertagning, avstängning utan töjning eller förlorade kapacitetsuppgifter. Inkommande insamling kan fortgå; en omstart eliminerar inte automatiskt bristen.
- `Unknown` indikerar att det finns oregistrerade skrivhändelser. Vid avsaknad av registreringsposter eller okänd källa avslås bekräftelsen.

`confirmed_usage` läser alla noders och enskildes databasförbrukning inom samma TiKV-snapshot. Bekräftelsestidpunkten sätts till minsta värdet bland aktiva och underrapporterande noder. Registrerade noder kan endast begränsa denna tidpunkt och bevisar inte på egen hand nollförbrukning. En brist på en nod förhindrar alla organisationer inom samma motor från att publicera efterföljande perioder. Vid felsökning verifierar man först nodnummer, tidpunkt och ursprungliga detaljer, bevarar commitförloppet och pausar avräkning för påverkade perioder. Bristreparation och ombekräftelse är ännu inte anslutna.

Binärformatet för commitförlopp har justerats. Prototypsamverkan använder tomt testnyckelutrymme. Läsning av gammalt format ger fel; progressrader får inte raderas direkt och gamla batcher spelas inte upp igen.

Ocommittad minnesdata, dubbelinsamling av samma händelse av flera noder samt omstart med batchnummersbyte för uppspelning kräver alla uppströmsjustering. Uppskattade data avräknas inte direkt.

## Läs-exempel

`examples/read_cpu.rs` demonstrerar ett betrodat bakgrundsläs av ett bekräftat intervall. Exemplet läser endast befintliga nyckelutrymen och skapar inga resurser. Nedströmmande användare ska söka via auktoriserade skrivskyddade avräkningsgränssnitt; TiKV-intyg får inte distribueras.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Utmatningen listar först nodförlopp med prefixet `source`, varefter varje rad i sin tur anger databasanvändarnummer och CPU-nanosekunder. Användarnummer noll innebär otilldelad. Timnumrering påbörjas från Unix-epoken; bekräftelsestidpunkten i exemplet ska ersättas med källans faktiskt rapporterade deadline.
