# Objektlagring

Objektlagringa er det varige grunnlaget for heile systemet. Ho byggjer på likstilte noder (peer-to-peer) som kan oppnå konsensus utan avhengigheit av eksterne tenester, lagrar data med ersevrekkje og hierarkisk gjennumsiktig komprimering, og støttar online varmt utviding utan nedstenging.

## S3-protokollkompatibilitet

- Standardgrensesnittet er klart til bruk rett ut av boksen:

  Eksternt er systemet innebygd kompatibelt med S3-protokol, med støtte for signert autentisering, delt opplasting, versjonskontroll, tenarsidekryptering, tilgangsreglar, kryssdomen-konfigurasjon og automatisk rydding ved livssyklusutløyp.

  Eksisterande S3-klientar og verktøy på ulike programeringsspråk kan knytast direkte inn utan endringar.

- Optimalisering for store og små objekt i eitt og same system:

  Små objekt blir automatisk pakka saman før skriving for å unngå at store mengder små filar sprengjer indeksen. Store objekt lesast og skrivast strømsvis, utan at heile fila lastast inn i minnet.

  Lagringshukar og objektmetadata gjenbrukar den fordelte nøkkel-verdi-laget, medan eigentlege datablokk skrivast direkte til objektlagringa.

## Ersevrekkjelagring

- Fleksibel konfigurasjon etter klusterstorleik:

  Ersevrekkjer kuttar ei datamengd i `K` datablokkar og reknar ut `M` kontrollblokkar, samla `K+M` delar, fordelte over ulike noder eller diskar.

  Uansett om det er datablokkar eller kontrollblokkar som er øydelagde, kan den opphavlege datamengda gjenoppreastast fullstendig frå kva som helst `K` av dei gjenvæande delane, så lenge ikkje meir enn `M` er skadde samstundes.

  Til dømes gir `2+1` totalt 3 delar; mistar ein av dei, kan ein gjenopprette frå dei to gjenverande. `4+2` gir totalt 6 delar; mistar to samstundes, kan ein framleis gjenopprette heile datamengda.

  Ein einskild maskin brukar standard direkte skriving (`1+0`), utan noka ekstraredundans.

  Jo fleire noder klusteret har, jo meir kan kontrollblokkane fordelast over fleire datablokkar, og kostnaden per eining effektiv lagring fell.

  Ett lite kluster med 3 noder kan setjast opp med `2+1`, som berre krev 1,5 gonger plassen, og sparar 50 % disk samanlikna med tre kopiar. Ved 6 eller fleire diskar kan ein bruke `4+2`, som i same 1,5 gonger plassen tolar at to diskar fell samstundes. Store cluster med 10 eller fleire diskar kan setjast opp med `8+2` eller `16+4`, som berre krev 1,25 gonger plassen, og sparar over 58 % disk samanlikna med tre kopiar.

- Hopp over sakte diskar og parallelle lesingar:

  Systemet følgjer med på helsen til kvar disk i sanntid, og hoppar automatisk over sakte eller feila diskar.

  Ved lesing holtast data samstundes frå fleire diskar; så snart `K` delar er samla, setast heile datamengda saman med ein gong, utan at ei einskild sakte disk bremsar helhetsresponsen.

- Bakgrunnsautoreparasjon og automatisk avstikkje:

  I bakgrunnen utførast regelbundne kontroller der skadde eller manglande datadelar blir reparerte.

  Ved travle lesings- og skriveoperasjonar i drift, saktar reparasjonsoppgåvene automatisk ned og gjev vike, slik at forretningsbandbreidd ikkje blir teken i bruk av reparasjonene.

## Hierarkisk gjennumsiktig komprimering

- Komprimering etter kald- og varmtdata:

  Underlaget integrerer `mzstd` (Zstandard) og LZ4, begge implementerte i rein Rust.

  Varmt data blir komprimert med maksimal raskheit for å halde forsinkinga låg, medan mild-kaldt og kaldt data brukar `mzstd` med høg komprimeringsrate og delte ordbøker. For vanlege datatypar som databaseopptek, JSON, loggar og tekst, kan ein vanlegvis spare ytterlegare 50–75 % plass.

- Automatisk hopp over ikkje-komprimerbart data:

  Systemet kjenner automatisk att allereie komprimerte format som JPEG, PNG, WebP, MP4 og GZIP, samt krypterte data med høg entropi. Kan ikkje data bli komprimert, skrivast det rett på disket slik det er, utan å spenne bort CPU. Er komprimeringsvinsten svært liten, lagrast originaldata automatisk uendra.

- Kombinert kostnadsreduksjon:

  Ersevrekkje i kombinasjon med gjennumsiktig komprimering gjev, samanlikna med tradisjonelt ukomprimert tre-kopie-løysing, vanlegvis nedgang i diskbruk for vanlege tekst- og strukturerte data til ein fjerdedel til ein åttedel av opphavleg verdi.

## Online varmt utviding og elegant nedstenging

- Online oppgradering av nye puler (til dømes frå `2+1` til `8+2`):

  K+M-oppsettet i eksisterande lagringpular er låst på disk; utviding krev ikkje at gamle diskar blir øydelagde og data rekna på nytt.

  Når klusteret veks frå ein mindre storleik, treng ein berre å leggje dei nye maskinane i ein ny pul med ein meir plassbesparande K+M-forhold (til dømes `8+2`). Systemet utførar førekontroll av at alle nye noder er online, at diskantal stemmer og at det ikkje er adressekonflikter, før den nye pulen blir sett i gang atomarisk – heile prosessen går utan nedstenging.

  Kvar nod overvakar i bakgrunnen endringar i klusteretopologien; når noder blir tilsette eller fjerna, eller endrar adresse, oppdaterast tilkoblingane automatisk utan at tenesta startast på nytt.

- Vektbasert retting av nye data:

  Kvar pul kan ha eigne skrivevektar som kan justerast separat. Når ein ny pul blir sett i gang, aukast vekta si, og nye data blir automatisk retta til den nye, meir rombesparande pulen, medan gamle data framleis lesast frå den opphavlege pulen.

- Hastigheitsbegrensa utleieming og trygg pensjonering av gamle puler:

  Må ein pensjonere ein gammal `2+1`-pul eller fjerne gamle maskinar, set vekta på den gamle pulen til 0 for å gå i utleiemodus.

  I bakgrunnen migrerast gammalt data til den nye pulen med hastigheitsbegrensing. Det støttar gjenvikling frå der stansing skjedde og kontroll av innhald; indeksen bytest først når alt er flytta, og då kan gamalt data slettast. Ved samstundes skriveoperasjonar saktar flyttinga ned automatisk. Når alt er flytta, kan den gamle pulen pensjonerast trygt eller dei gamle maskinane kan gjevast.

## Konsensusprotokoll og konsistent routing

- QuePaxa vitnekonsensus:

  Basert på eigeutvikla [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) for å handtere klustermedlemmer, deltilhøyring og hovud/standby-skifte, utan avhengigheit av eit eigenstandande metadata-kluster.

  I vanlege tilfelle rekk ein éin nettverksrunda for å stadstegne ein sending. Ved nettverksrykk eller nodefeil skiftar systemet automatisk og konvergerer for å unngå splittra konsensus (brain split).

- MementoHash konsistent routing:

  Basert på [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) som fordel delar jamt over alle noder, utan behov for å halde ei tung ring av virtuelle noder.

  Ved tilsetjing eller nedstenging av noder blir berre den påverka delen av dataa flytta, slik at utviding ikkje gir behov for å flytte alt data i heile nettet.

## Lokale katalogar og Linux raudisk-skriving

For utvikling og lette installasjonar lesast og skrivast rett frå lokale katalogar, klart til bruk rett ut av boksen.

I Linux produksjonscluster kan systemet tekme seg direkte av nakne diskar, og dermed omgå filsystemet for å redusere overflødig overhead.

## Neste steg

- [Relasjonelt databaselag](./db.md): Lær meir om den fordelte nøkkel-verdi-motoren bygga over objektlagringa, det to nivåer cache- og den PostgreSQL-kompatible implementasjonen.
- [Oppretting og installasjon av objektlagring](../storage/provision.md): Konfigurering av lagringpular og tilgangsnøklar.
- [Lesing/skriving og klienttilgang](../storage/usage.md): Bruk av AWS CLI og SDK for å lese og skrive objekt.
- [Online utviding og drift](../storage/ops.md): Førekontroll, kopling av nye puler, vektbasert retting og utleieming av gamle puler.
- [Konfigurationsfilreferanse](../deploy/config.md): Sjå fullstendige forklaringar på konfigurationsval i `obj.nt` og `s3.nt`.
