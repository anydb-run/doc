# anydb_usage

Skriv CPU-tid og lagerændringer for forskellige organisationer i partier til TiKV. Foregrundsanmodninger overfører kun inkrementer til den lokale kø. PostgreSQL- og Valkey-tjenesterne bruger `UsageReceiver::into_metered` og skriver kun fakturingsdetaljer og commit-fremskridt. Diagnostiske indikatorer som indlogningsroller, netværkstrafik og læse/skriveantal beholdes i administrationsgrænsefladens mindevisning.

## CPU pr. bruger

Saml de faktiske trådcPU-nanosekunder pr. organisation, engine, databaseinstans, UTC-time og databasebrugernummer. Når flere forbindelser, roller og noder bruger samme brugernummer, kombineres de. Samme brugernummer i forskellige organisationer, engines eller databaseinstanser er hver for sig. Anmodninger uden tilknyttet brugernummer registreres adskilt. Systemanmodninger og dedikerede administratordatabases faktureres ikke.

`TiKvUsageStore::cpu_usage` læser et fuldt timeinterval for en database pr. `UsagePeriod`, inklusive start, eksklusive slut. Et pagineret nøgleområde henter de kumulative nanosekunder for alle brugere i én gang; `None` i returnværdien indikerer utilskrevet forbrug. Databasens samletotal beregnes som summen af alle detaljer uden at der opbevares eller debiteres en ekstra hel-database-post. Enhedskonvertering sker kun ved output; to sætninger à 500 nanosekunder udgør i alt 1 mikrosekund.

`cpu_usage`, `storage_usage` og `database_usage` er laverns kontrolinterfaces, der bruger intervallet angivet af kalleren. Fakturaudstilling bruger `confirmed_usage` og verificerer samtidig det persistente fremskridt.

## Hel-database afstemning

`TiKvUsageStore::database_usage` læser CPU og kapacitet fra samme TiKV-snapshot. CPU læser kun det angivne interval. Kapacitet læser i partier pr. indehaver og time databasens ændringshistorik og genopretter periodens startbalance ved at fratrække nettoændringer fra før periodens start. Ved sidegrænse-overgange beholdes kun den aktuelle indehaavers beregningsstatus og de samlede brugerlæsninger.

Eksempel: Skriver 24 bytes i forgående måned, ingen operationer den første dag i den aktuelle måned, der er stadig en besættelse på 24 bytes·dage hele dagen. Ved baggrundslæsning suppleres denne periode beregningsmæssigt uden at skrive timebaserede poster for stillestående databases. Historiske ændringer bruges også til at genoprette startbalancen og skal bevares i sin helhed, før der indføres overførselsposter.

Returnværdien differentierer pr. brugernummer med `Share`. CPU tilhører udøveren, kapacitet tilhører indehaveren. Utilskrevne poster registreres adskilt. Læseforbrug skrives ikke til TiKV; jo flere historiske ændringer, desto flere læsninger kræves ved genberegning.

## Flush

- `UsageCollector::flush_in` returnerer tidspunktet til næste fremlæggelse. Når registrerede skriveender er inaktive, venter de kun på det næste UTC-timetryk uden at starte separate tidsudløsninger pr. organisation. Alle organisationer i samme samler deler en fælles udløbetid.
- PostgreSQLs detaljer og skrivefremskridt befinder sig i `<prefix>_pg`, Valkeys i `<prefix>_valkey`. Ændringer i hvert mål-nøglesamle sorteres pr. nøgle og fremlægges i blokke. Ved genfremlæggelse af fremlagte partier springes færdige blokke over. Gentaksinterval er det mindste af konfigurationsperioden og 5 sekunder, uden at der ventes på nye anmodninger.
- Ved blandet udrulning samler PostgreSQL og Valkey hver for sig forbrug fra alle arbejdskerner. De deler administrationsgrænsefladens visning og registrerer commit-fremskridt hver for sig. Administrationsgrænsefladens visning er kun til observation og kan ikke genindlægges som postering.

Ved fuld kø genprøver PostgreSQL før næste måling. Ved fortsat fuld kø afvises nye sætninger for at undgå, at indlejrede kaller i samme opgave venter på deres egen kø-plads. Valkey bevarer den gamle tildeling ved identitetsskift eller databaseskift og venter på ledig kø-plads før levering. Ventetid tæll ikke i CPU. Ved persistente fejl med ventende CPU-detaljer over trækkel pauser samleren at trække nye data fra køen og genfremlægger i oprindelige partier. Ved PostgreSQL-nedlukning udledes den resterende kødata via `finish_input`, før den sidste batch fremlægges. Batch-genfremlæggelse kan kun behandle gendannelsesevige poster og kan ikke gendanne mindeposter fra før en unormal procesafslutning.

## Skriv kun ændret lagerforbrug

Hver proces samler lokale kapacitetsændringer uafhængigt. CPU fremlægges som standard i minutlige partier. Når netto lagerændring når 128 MB, fremlægges ved minutgrænse. Øvrige ændringer venter til næste UTC-timetryk. Databases uden ændringer genereres ikke poster for. Normal afslutning, eksplicit refresh og kapacitetspres kan fremlægge forud.

## Multinode-deduplikering

Kun genfremlæggelse af samme batch deduplikeres. To noder forbruger hver 5 millisekunder, selv med samme værdi summeres de til 10 millisekunder. To noder tilføjer hver 80 MB og holdes hver for sig på deres respektive maskiner til timetryk uden at udløse cross-node-spørgsmål for at vurdere, om 128 MB overskrides.

To noder tilføjer hver 128 MB, og i alt skal der tilføjes 256 MB. TiKV læser commit-fremskridt og ændrede rækker samlet i samme transaktion og skriver de sammenslåede resultater atomarisk. Tidsudløbsgenfremlæggelse genbruger det oprindelige batch-id. Fremlagte blokke springes over, og konfliktblokke læses på ny. Hver skriveend skal have et unikt node-id, og samme forretningsændring skal kun overføres til én skriveend.

- Lokal estimering følger den nettoændring, sessionen rapporterer, og tilskrives timeintervallet efter samlingstidspunkt. PostgreSQL bogfører foreløbigt rækdata; indeks-sletninger mangler den fulde oprindelige størrelse. Valkey-strengoverskrivelser beregner nettodifferencen baseret på den gamle længde, som skrivtransaktionen læser; batch-indstilling af samme nøgle tæller kun den sidste værdi. Uidentificeret kapacitet registreres adskilt. Ændringer, der allerede er neutraliseret før sessionsrapportering, kan ikke genoprettes.
- Når hver ændring kan fås, overføres indehaver, commit-tidspunkt og byteantal før/efter via `StorageBatch::record`. Pr. kildebekræftet minut kaldes `advance`, derefter samlerens `flush`. For samme partier af ændringer vælges kun én kilde.
- `TiKvUsageStore::storage_usage` returnerer slutkapacitet og kumulative bytes·millisekunder baseret på startkapacitet og bekræftede fulde timeintervaller. Spørgsmålet springer stilleperioder over og beregner direkte baseret på balance og interval. Tilføjes 100 MB og tømmes efter en halv time; hvis begge ændringer er rapporteret, beregnes som 50 MB·time.

## Vurdér om rapportering er komplet

Hver engines hver node genbruger en fremlæggelsesfremskridtsrække. Ved tjenestestart kaldes `register_writer`, der registrerer processens tidsstempel i TiKV. Arbejdskerner modtager forretningsanmodninger først efter registrering er færdig. Batch-sekvensnumre inkrementeres uafhængigt pr. mål-nøglesamle, og genfremlæggelse forudsætter ikke andre engines behandle-rækkefølge. Under rullende udrulning skal hver samtidigt kørende skriveend have et unikt node-id.

Ved hvert timetryk behandler `flush_metered` først ventende data, og alle blokke fremlægges først, før fremskridtet opdateres. Selvom noden ikke har forbrug, opdateres kun denne række. Samleren bekræfter de leverede inkrementer. CPU leveret efter lukning af en periode tilskrives en ikke-lukket periode; kapacitetsestimater bogføres ved samlingstidspunkt. Ændringer, der ikke er leveret eller allerede er neutraliseret, kan ikke genoprettes.

`source_progress` returnerer node-id og status. Timen er en afgrænsningsværdi, der ikke indgår i det bekræftede interval.

- `Starting` indikerer, at node-id er registreret, og at bekræftede tidspunkter for hver node af denne engine verificeres. I denne fase kan der ikke skrives forbrug. Ved fejl i verifikation kan der forsøges igen med samme node-id, uden at det skaber et hul.
- `Active` indikerer, at skriving er tilladt. Ved nodefrakobling stopper fremskridtet ved det sidste bekræftede tidspunkt.
- `Closed` indikerer, at commit ved nedlukning er afsluttet. Hvis der stadig er skrivekilder, skal man ikke vente på lukkede noder. Når alle er lukket, læses højst det sidste bekræftede hele timepunkt.
- `Gap` indikerer abnormal overtagelse, at nedlukning ikke har drænet eller at kapacitetsdata er gået tabt. Indsamling kan fortsætte herefter, men genstart fjerner ikke gapet automatisk.
- `Unknown` indikerer, at der findes uregistrerede skriver. Hvis der ingen registreringsposter foreligger, eller kilden er ukendt, afvises bekræftelse.

`confirmed_usage` læser alle noder og brug pr. database for motoren i samme TiKV-snapshot. Bekræftelsestidspunktet er det mindste af aktive og manglende rapporterende noder. En registreret node kan kun begrænse dette tidspunkt, men beviser ikke alene, at brugen er nul. Et gap på én node forhindrer alle organisationer i samme motor i at udgive efterfølgende perioder. Ved fejlfinding skal man først verificere node-id, tidspunkt og rå detaljer, bevare commit-fremdrift og pause afregning for de berørte perioder. Gap-reparation og genbekræftelse er ikke endnu koblet sammen.

Denne gang er binærformatet for commit-fremdrift ændret. Prototypens integrationstest bruger et tomt testnømelrum. Læsning af det gamle format giver fejl, og man kan ikke blot slette fremdriftslinjen og genafspille de gamle partier.

Ikke-commitet hukommelsesdata, gentagen indsamling af samme hændelse på flere noder og genafspilning med nyt batchnummer efter genstart kræver alle opstrømskalibrering. Estimerede data afregnes ikke direkte.

## Læseeksempel

`examples/read_cpu.rs` demonstrerer pålidelig baggrundslæsning af et bekræftet interval. Eksemplet læser kun eksisterende nømelrum og opretter ingen ressourcer. Nedsstrømsbrugere skal forespørge via et autoriseret

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Udstrømningen viser først nodeprogreesser for noder, der starter med `source`, hvorefter hver linje henholdsvis angiver databasens bruger-ID og CPU-nanosekunder. Bruger-ID nul angiver ingen tildeling. Timeidentifikatorer starter ved Unix-æraen, og bekræftelsestidspunktet i eksemplet skal erstattes med den faktiske frist, hvor alle kilder har indberettet.
