# anydb_usage

Skriv CPU-tid og lagringsendringer fra ulike organisasjoner til TiKV i partier. Foregrunnsforespørsler leverer kun inkrementer til lokal kø. PostgreSQL- og Valkey-tjenestene bruker `UsageReceiver::into_metered` og skriver kun faktura poster og innsendingssprog. Diagnostikkindikatorer som påloggingsroller, nettverkstrafikk og les/skrivekall beholdes i det minnebaserte synet på administrasjonsiden.

## CPU oppsummert per bruker

Oppsummer faktisk trådcpu-nanosekunder per organisasjon, motor, databaseinstans, UTC-time og databasebruker-ID. Når flere tilkoblinger, roller og noder deler bruker-ID, samles de. Ulike organisasjoner, motorer eller databaseinstanser med samme ID holdes separate. Forespørsler uten bruker-ID listes separat. Systemforespørsler og dedikerte administrasjonsdatabaser faktureres ikke.

`TiKvUsageStore::cpu_usage` leser komplette timeintervaller for en database etter `UsagePeriod`, inklusiv start, eksklusiv slutt. Ett paginert nøkkelområde-leseoppråp henter samlet nanosekunder for alle brukere; `None` i returverdien indikerer ufordelt bruk. Databaseens totale sum er summen av alle poster, uten ekstra lagring eller fakturering på databasenivå. Enheter konverteres kun ved utdata; to setninger på 500 nanosekunder hver gir i alt 1 mikrosekund.

`cpu_usage`, `storage_usage` og `database_usage` er grunnleggende konsolideringsgrensesnitt som bruker intervallet gitt av kalleren. Faktura utstedes med `confirmed_usage` som samtidig verifiserer vedvarende sprog.

## Rekonsering per database

`TiKvUsageStore::database_usage` leser CPU og kapasitet fra samme TiKV-snapshot. CPU leser kun det angitte intervallet. Kapasitet leser endringshistorikk for databaseen paginert per eier og time, og rekonstruerer saldo fra nettoendringer før perioden. Mellom sider beholdes kun beregningsstatus for gjeldende eier og samlet brukerviser.

For eksempel: forrige måned skrevs 24 byte, og den første dagen i denne måneden har ingen operasjoner, men det er fortsatt en besetning på 24 byte·døgnet. Ved bakgrunnslesing beregnes denne perioden på nytt uten å skrive timevise poster for den stille databaseen. Historiske endringer brukes også til å gjenopprette inngående saldo og må beholdes komplett før overføringsposter innføres.

Returverden deles i `Share` per bruker-ID. CPU tilhører utføreren, kapasitet tilhører eieren. Ufordelte poster listes separat. Lest av bruk skrives ikke til TiKV; jo flere historiske endringer, jo flere lesinger som trengs ved gjenberegning.

## Oppdatering

- `UsageCollector::flush_in` returnerer tiden til neste innsending. Registrerte skrivesider som er idle venter kun til neste UTC-klokka; det lages ikke en separat timer per organisasjon. Alle organisasjoner i samme kollektor deler én frist.
- PostgreSQLs poster og innsendingssprog ligger i `<prefix>_pg`, Valkeys i `<prefix>_valkey`. Endringer i hvert mål-nøkkelrom sorteres etter nøkkel og sendes i blokker. Ved gjenprøving av sendte partier hoppes ferdige blokker over. Gjenprøvingssprang er den minste av konfigurert periode og 5 sekunder; ingen nye forespørsler trengs.
- I blandede installasjoner summariserer PostgreSQL og Valkey hver sin bruk over alle arbeidskjerner. De deler administrasjonssyn, men registrerer innsendingssprog uavhengig. Administrasjonssyn brukes kun til observasjon og kan ikke bokføres på nytt.

Når køen er full, prøver PostgreSQL på nytt før neste måling. Hvis den fortsatt er full ved nyprøving, avslås nye setninger for å unngå at innebygde kaller ventet på seg selv i samme oppgave. Valkey beholder gammel tilknytning ved bytte av identitet eller database og venter på plass i køen før levering. Vartid telles ikke med i CPU. Når vedvarende skrive mislykkes og antall uskrivne CPU-poster når terskelen, pauser kollektoren ny data fra køen og sender originalet på nytt. Ved PostgreSQL-avslutting hentes gjenværende data i køen via `finish_input` før siste parti sendes. Partinyprøving håndterer kun gjenopprettelige poster, ikke minnedata som var usendt før prosessens uforutsettet avslutting.

## Skriv kun lagringsbruk som har endret seg

Hver prosess akkumulerer lokale kapasitetendringer uavhengig. CPU sendes som standard i partier hvert minutt. Når netto lagringsendring når 128 MB, sendes ved minuttgrense. Andre endringer ventes til neste UTC-klokka. Databaseer uten endringer genererer ingen poster. Normal avslutting, eksplisitt oppdatering og kapasitetspress kan fremskynde innsending.

## Deduplisering over flere noder

Deduplisering gjelder kun gjenprøving av samme parti. To noder som hver bruker 5 ms summeres til 10 ms selv om verdiene er like. To noder som hver legger til 80 MB beholdes lokalt og sendes ved klokka, uten tverrgående node-spørringer for å avgjøre om 128 MB er overskredet.

To noder som hver legger til 128 MB gir i alt 256 MB. TiKV leser innsendingssprog og endringsrader i ett parti i samme transaksjon, slår dem sammen og skriver atomarisk. Ved tidtout gjenprøves med originalet parti-ID. Sendte blokker hoppes over, konfliktblokker leses på nytt. Hver skriveside må ha egen node-ID, og én forretningsendring leveres kun til én skriveside.

- Lokale estimater følger nettoendringene rapportert av sesjonen, tilskrevet time ved kolleksjonstid. PostgreSQL akkumulerer foreløpig raderdata; indeks-sletting mangler fullstendig opprinnelig størrelse. Valkey strengdekseiling beregner nettoendring med den gamle lengden lest i skrive-transaksjonen; bulk-settning av samme nøkkel teller kun siste verdi. Kapasitet med ukjent tilhørighet listes separat. Endringer som var utlignet før sesjonrapportering kan ikke gjenopprettes.
- Når endringene er tilgjengelig, kalles `StorageBatch::record` med eier, innsendingstid og byte-tall før og etter endring. Minuttvis for kildebekreftede kalles `advance`, deretter `flush` i kollektoren. Per endringsparti velges én kilde.
- `TiKvUsageStore::storage_usage` returnerer avsluttende kapasitet og kumulative byte-millisekunder basert på inngående kapasitet og bekreftede heltimer. Spørringer hopper over stille perioder og beregnes direkte fra saldo og intervaller. 100 MB lagt til og tom 30 minutter senere, hvis begge endringer er rapportert, telles 50 MB·time.

## Avgjøre om alt er rapportert

Hver node for hver motor deler én innsendingssprog-rad. Ved tjenestestart kalles `register_writer` for å registrere prosessets tidsstempel i TiKV. Arbevskjerner mottar forretningsforespørsler etter at registrering er fullført. Partiserie økes per mål-nøkkelrom; gjenprøving er uavhengig av andre motorers prosessrekkefølge. Under rullende utrolling må hver samtidige skriveside ha egen node-ID.

Hver time behandler `flush_metered` først kødat og oppdaterer sprog først når alle blokker er sendt. Selv om noden ingen bruk har, oppdateres kun denne raden. Kollektoren bekrefter etter levert inkrement. CPU levert etter at perioden er lukket tilskrives en uavsluttet time; kapasitetsestimat bokføres ved kolleksjonstid. Endringer som ikke er levert eller var utlignet kan ikke gjenopprettes.

`source_progress` returnerer node-ID og status. Time er en frist som ikke er inkludert i det bekreftede intervallet.

- `Starting` betyr at node-ID er registrert og at bekreftelsestidspunkt for hver node i motoren sjekkes. Bruk kan ikke skrives nå. Ved mislykket sjekk kan samme node-ID gjenprøves uten å skape hull.
- `Active` betyr at skriving er tillatt. Når noden er koblet fra, stopper sprog ved siste bekreftede posisjon.
- `Closed` betyr at nedstengingen er fullført og innsendt. Hvis det fortsatt finnes skriveender, behøver man ikke å vente på nodene som allerede er lukket. Når alle er lukket, leses i høyeste tilfellet den siste bekreftede hele timen.
- `Gap` betyr unormal overtakelse, at avstengingen ikke er tømt, eller at kapasitetsoppføringen er tapt. Innsamlingen kan fortsette, men en omstart fjerner ikke gapet automatisk.
- `Unknown` betyr at det finnes uregistrerte skriver. Hvis det ikke finnes noen registreringsposter, eller kilden er ukjent, nektes bekreftelse.

`confirmed_usage` leser all nodedata og bruken for én database innenfor samme TiKV-øyeblikksbilde for motoren. Bekreftelsestiden er det minste av aktivitetstiden og tiden for noder som ikke har rapportert. Registrerte noder kan bare begrense denne tiden; de kan ikke alene underbygge at bruken er null. Et gap på én node hindrer alle organisasjoner i samme motor i å publisere senere tidsperioder. Ved feilsøking kontrolleres først nodenummer, tid og opprinnelige detaljer, innsendingsfremskrittet beholdes, og avregningen for de berørte periodene settes på pause. Gap-reparasjon og ny bekreftelse er ennå ikke koblet sammen.

Denne gangen er binærformatet for innsendingsfremskritt justert. Prototypen og fellesjusteringen bruker et tomt testnøkkelrom. Lesing med det gamle formatet gir feil, og man kan ikke bare slette fremskrittspostene og deretter spille inn den gamle batchen på nytt.

Ikke-kommittede minnedata, gjentatt innsamling av samme hendelse fra flere noder og omstart med nytt batchnummer krever alle kalibrering fra oppstrøms. Estimerte data reguleres ikke direkte.

## Lesingseksempel

`examples/read_cpu.rs` demonstrerer hvordan en pålitelig bakgrunnstjeneste leser et bekreftet tidsintervall. Eksemplet leser bare et eksisterende nøkkelrom og oppretter ingen ressurser. Nedstrømsbrukere bør hente data via en autorisert, bare-lesende fakturainterfase, og de skal ikke distribuere TiKV-legitimasjon.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Utdataene viser først nodenes fremskritt som begynner med `source`. Deretter følger databasens brukernummer og CPU-tid i nanosekunder på hver linje. Brukernummer null betyr at noden er uregistrert. Timenummeret regnes fra Unix-epoken. Bekreftelsestiden i eksemplet må erstattes med den faktiske fristen for når kilden har rapportert alt.
