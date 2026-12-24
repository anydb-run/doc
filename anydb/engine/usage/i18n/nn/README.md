# anydb_usage

Skriv inn CPU-tid og lagerskapendringar for ulike organisasjonar i bulk til TiKV. Foregrunnsforespurnader sender berre inkrementa til køa på maskinen. PostgreSQL- og Valkey-tenestene brukar `UsageReceiver::into_metered` og skriv berre fakturabelte detaljar og innsendingsfremskritt. Diagnostiske måltal som inloggingsroller, nettverkstrafikk og les/skrivtal lagrast i minnevisinga på administrasjonssida.

## Samla CPU per brukar

Akkumuler faktisk trådkjøretid i nanosekundar per organisasjon, motor, databaseinstans, UTC-time og databasbrukarnummer. Fleire tilkoplingar, rollar og nodar med same brukarnummer slåst saman. Same brukarnummer i ulike organisasjonar, motorar eller databaseinstansar er kvar for seg. Forespurnader utan bunden brukarnummer listast separat. Systemforespurnader og dedikerte administrasjonsdatabasar vert ikkje fakturerte.

`TiKvUsageStore::cpu_usage` les heile timeintervall for ein database per `UsagePeriod`, inklusivt startpunkt, eksklusivt sluttunkt. Éin nøkkelområde med sidelesing hentar akkumulerte nanosekundar for alle brukarar; `None` i retneverdien tyder utildele bruksmengd. Totalen for heile instansen er summen av alle detaljar, utan ekstra lagring eller fakturering for instansen som heil. Einheitskonvertering berre ved utskrift; to setningar på kvar 500 nanosekundar gir i alt 1 mikrosekund.

`cpu_usage`, `storage_usage` og `database_usage` er grundleggjande samsvaringsgransnitt som brukar intervallet kallarparten oppgjev. Utgjeing av faktura brukar `confirmed_usage` og verifiserer samstundes varig fremskritt.

## Avstemming for heile instansen

`TiKvUsageStore::database_usage` les CPU og kapasitet frå same TiKV-snapshot. CPU les berre det angitte intervallet. Kapasitet les endringshistorikken for instansen per eigar og time med sidelesing, og rekonstruerer saldoen med nettoendringane før startpunktet. Mellom sider lagrast berre reknestatusen for gjeldande eigar og samla brukarleiar.

Til dømes: i månaden før vart det skriven 24 byte, og første dag i gjeldande månad var det ingen operasjonar, men det var likevel 24 byte·dagar av okkupasjon heile dagen. Ved bakgrunnslesing vert denne tida rekna opp i etterkant, utan å skrive timestegte postar for stiltikkande databasar. Historiske endringar brukast òg til å gjenopprette startsaldoen, og må vere heilt bevarte før innføring av overføringsposter.

Retneverdien skiljer `Share` per brukarnummer. CPU tilfaller utføraren, kapasitet til eigaren. Uteldele element listast separat. Lesing av bruksmengd skrivast ikkje til TiKV; jo fleire historiske endringar, jo fleire lesingar som krevst ved gjenrekning.

## Oppfrisking

- `UsageCollector::flush_in` gjev tid til neste innsending. Registrerte skriveendingar i tomgang ventar berre til neste UTC-stund utan å starte ein timer per organisasjon. Alle organisasjonar for same innsamlar deler ein frist.
- Detaljar og innsendingsfremskritt for PostgreSQL finst under `<prefix>_pg`, for Valkey under `<prefix>_valkey`. Endringar i kvar mål-nøkkelrymd er sorterte per nøkkel og innsende i blokkar. Ved gjenforsøk av innsendte partar hoppast ferdige blokkar over. Gjenforsøksintervall er den minste av konfigurasjonssyklus og 5 sekund, utan å vente på nye forespurnader.
- I blandet drift samlar PostgreSQL og Valkey kvar si bruksmengd frå alle arbeidskjerne. Dei deler administrasjonsvisinga, men skriv innsendingsfremskritt uavhengig. Administrasjonsvisinga er berre til observasjon og kan ikkje brukast til gjenteken innskiving.

Når køen er full, gjenforsøker PostgreSQL før neste måling. Er køen framleis full ved gjenforsøk, vert nye setningar avviste for å unngå at innebygde kallar ventar på seg sjølv for å frigjere køen i same oppgåve. Valkey bevargar den gamle tildelinga ved bytte av identitet eller database og ventar til køen har plass før levering. Ventetid vert ikkje rekna inn i CPU. Ved lagringsfeil der CPU-detaljar ved skrive når terskelen, set innsamlaren paus for å hente nye data frå køen og innsender partane på ny. Ved nedstenging av PostgreSQL hentar `finish_input` resten i køen før siste part innsending. Partgjenforsøk kan berre handtere gjenopprettbare poster, ikkje minnedata som ikkje vart innsendte før proses vart avslutta unormalt.

## Berre skriv endra lagers bruksmengd

Kvar prosess akkumulerer lokale kapasitetsendringar uavhengig. CPU innsendast i bulk kvar minutt som standard. Når netto endring i lagring når 128 MB, innsendast ved minuttgrense. Andre endringar ventar til neste UTC-stund. Instansar utan endringar gjev ingen poster. Normal avslutting, eksplisitt oppfrisking og kapasitetspress kan gjere tidlegare innsending.

## Duplikatfjerning på fleire nodar

Berre gjenforsøk av same part får duplikatfjerning. To nodar som kvar brukar 5 ms, slåst saman til 10 ms sjølv om verdiane er like. To nodar som kvar aukar med 80 MB lagrast kvar på sin eigen maskin til stundsskifte, utan kryssnodeforespurning for å avgjere om 128 MB er overskride.

To nodar som kvar aukar med 128 MB, gjev samla auke på 256 MB. TiKV les innsendingsfremskritt og endra rader i bulk i same transaksjon, slå saman og skriv atomart. Tidsuttlop gjenforsøket rebrukar opphavlege partnummer. Innsendte blokkar hoppast over, konfliktblokkar lesast på ny. Kvar skriveending må ha eige nodenummer; ein forretningsendring givast til éin skriveending.

- Lokal estimering brukar nettoendringa rapportert av sessionen og tilordnar ho til time basert på samlingstid. PostgreSQL førelegger linjedata; indeks-sletting manglar fullstendig opphavleg verdi-storleik. Valkey-streng-skriveover reknar netto endring basert på gammal lengd i skrive-transaksjon; bulk-setjing av same nøkkel tel berre siste verdi. Utdeild kapasitet listast separat. Endringar som var nullstilte før sessionsrapport kan ikkje gjenopprettast.
- Når kvar endring er tilgjengeleg, bruk `StorageBatch::record` med eigar, innsendingstid og byte-tal før/etter endringa. Kall `advance` for minuttet angjeve av kjelda, deretter innsamlar sin `flush`. Ein part endringar skal berre ha éin kjelde.
- `TiKvUsageStore::storage_usage` gjev ende-kapasitet og akkumulerte byte-mikrosekund basert på start-kapasitet og stadfastgjorde timeintervall. Forespurnad hoppar over stiltikkande periodar og reknar direkte på saldo og intervall. Auke på 100 MB halve time før tomming; dersom begge endringar er rapporterte, telles dette som 50 MB·time.

## Avgjere om alt er rapportert

Kvar node per motor rebrukar éin rad for innsendingsfremskritt. Ved tenestestart kallast `register_writer` for å registrere tidsstempel for denne prosessen i TiKV. Arbeidskjernene tek mot forretningsforespurnader etter at registreringa er fullført. Partsekvens aukar per mål-nøkkelrymd; gjenleik er uavhengig av prosessingsrekkeførga til andre motorar. Under rullegåande utskaling må kvar samtidige skriveending ha eige nodenummer.

Ved kvar stund behandlar `flush_metered` alleregi kødde data først, og oppdaterer fremskritt etter at alle blokkar er innsendte. Sjølve om noden ikkje har bruksmengd, oppdaterast berre denne rada. Innsamlaren stadfastgjev etter leverte inkrement. CPU levert etter stengd periode tilordnast til enno opne timar; kapasitetsestimering bokførast ved samlingstid. Endringar som ikkje er leverte eller som er nullstilte kan ikkje gjenopprettast.

`source_progress` gjev nodenummer og tilstand. Tima er ein fristverdi som ikkje er omfatta av stadfastgjorde intervall.

- `Starting` tyder at nodenummeret er registrert og stadfestingstid for kvar node i motoren er under samsvar. No kan ein ikkje skrive bruksmengd. Ved mislukka kontroll kan same nodenummer brukast på nytt utan at det oppstår tomrom.
- `Active` tyder at skriving er tillaten. Etter at noden har vorte forlata, står fremskritt ved siste stadfesting.
- `Closed` indikerer at nedstengingssendinga er fullført. Dersom det framleis finst skriveendar, treng ein ikkje vente på stengde nodar. Når alle er stengde, kan ein maksimalt lese den siste stadfesta heile timen.
- `Gap` indikerer unormalt overtak, nedstenging utan utdrainering eller tapte kapasitetsoppteikningar. Einsamlinga kan fortsetje, og omstart fjernar ikkje automatisk gapet.
- `Unknown` indikerer at det finst ikkje registrerte skrivingar. Når det ikkje finst nokre registrerte oppteikningar eller kjelda er ukjend, vert stadfestinga avvist.

`confirmed_usage` les bruk for alle nodar i motoren og for éin database i same TiKV-snapshot. Stadfestingstida vert sett til den minste verdien mellom aktive og manglede nodar. Registrerte nodar kan berre avgrense denne tida, ikkje alene dokumentere at bruket er null. Eit gap i éin node hindrar alle organisasjonar i same motor å framsende etterfølgjande periodar. Ved feilsøking bør ein først krysse av nodenummer, tid og rådata, behalde sendingsskritt og setje på vent for påverka periodar. Gapreparasjon og ny stadfesting er framleis ikkje koba saman.

Denne gongen er den binære forma for sendingsskritt justert. Prototypen og integrasjonstesten brukar eit tomt testnøkkelsrom. Lesing av det gamle formatet vil gje feil, og ein kan ikkje berre slette skrittrader og gjenta gamle batar.

Uavsendt minnedata, fleire nodar som einsamlar same hending i fleire omgangar og omstart med nytt batenummer for gjentaking krev alle kalibrering frå oppestreymen. Estimatdata vert ikkje direkte avregna.

## Lesedøme

`examples/read_cpu.rs` demonstrerer eit påliteleg bakgrunnslèsing av eit stadfastsett intervall. Dømet les berre eksisterande nøkkelsrom og lagar ingen ressursar. Nedstreymbrukarar bør hente data via det autoriserte berre-lesande fakturagrensesnittet, ikkje fordela TiKV-kredensialar.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Utganga listar fyrst nodaskritt som startar med `source`, deretter kvar rad med databasebrukarnummer og CPU-nanosekund. Brukarnummer null indikerer utilordna. Timenummeret startar frå Unix-æra, og stadfestingstida i dømet må erstattast med den faktiske fristsen for kjelda sine rapporteringar.
