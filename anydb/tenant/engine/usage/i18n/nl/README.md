# anydb_usage

Schrijf de CPU-tijd en opslagveranderingen van verschillende organisaties in batches naar TiKV. Voorgrondverzoeken doorgeven alleen de incrementen aan de lokale wachtrij. De PostgreSQL- en Valkey-services gebruiken `UsageReceiver::into_metered` en schrijven uitsluitend facturatiepunten en submitvoortgang. Diagnose-indicatoren zoals inlogrol, netwerkverkeer en lees/schrijfcijfers blijven behouden in de geheueview op de beheerzijde.

## CPU-samenvatting per gebruiker

Accumuleer de daadwerkelijke thread-CPU-nanoseconden per organisatie, engine, database-instantie, UTC-uur en databasegebruikers-ID. Wanneer meerdere verbindingen, rollen of nodes dezelfde gebruikers-ID gebruiken, worden deze samengevoegd. Dezelfde ID binnen verschillende organisaties, engines of database-instanties is elk onafhankelijk. Verzoeken zonder een gekoppelde gebruikers-ID worden apart geregistreerd. Systeemverzoeken en gewijde beheerdatabases worden niet gefactureerd.

`TiKvUsageStore::cpu_usage` leest per `UsagePeriod` het volledige ureninterval van een database, inclusief het startpunt, exclusief het eindpunt. In één paginering op sleutelbereik worden de geaccumuleerde nanoseconden van alle gebruikers gelezen; `None` in de retourwaarde staat voor ontoegewezen gebruik. Het totaal per database is de som van alle items; er wordt geen apart totaal opgeslagen of in rekening gebracht. Eenheidswisseling vindt alleen bij de uitvoer plaats: twee instructies van elk 500 nanoseconden bedragen samen 1 microseconde.

`cpu_usage`, `storage_usage` en `database_usage` zijn onderliggende controle-interfaces die het door de aanroeper opgegeven interval gebruiken. Het publiceren van facturen gebruikt `confirmed_usage` en verifieert tegelijkertijd de persistente voortgang.

## Reconciliatie van de volledige database

`TiKvUsageStore::database_usage` leest CPU en capaciteit via dezelfde TiKV-snapshot. CPU leest alleen het gespecificeerde interval. Capaciteit leest per houder en per uur de veranderingshistoriek van de database in pagina's en herstelt het saldo met de netto veranderingen vóór het begin van de periode. Tussen pagina's wordt alleen de berekeningsstatus van de huidige houder en de geaggregeerde gebruikerswaarden behouden.

Bijvoorbeeld: vorige maand zijn 24 byte geschreven, op de eerste dag van deze maand vonden geen operaties plaats, maar er is de hele dag nog een bezetting van 24 byte·dag. Achtergrondleeswerk berekent dit interval achteraf, zonder per uur een record te hoeven schrijven voor een inactieve database. Veranderingen in de historie worden tevens gebruikt om het beginsaldo te herstellen; tot het invoeren van overdrachtsrecords moeten ze volledig bewaard blijven.

De retourwaarde onderscheidt per gebruikers-ID een `Share`. CPU wordt toegewezen aan de uitvoerder, capaciteit aan de houder. Ontoegewezen items worden apart weergegeven. Leesgebruik wordt niet naar TiKV geschreven; hoe meer historische veranderingen, hoe meer leesmoves er nodig zijn voor herberekening.

## Verversen

- `UsageCollector::flush_in` geeft de tijd tot de volgende submit terug. Een geregistreerde schrijfkant die inactief is, wacht alleen tot het volgende UTC-uur; er worden geen aparte timers per organisatie gestart. Alle organisaties binnen dezelfde collector delen één deadline.
- De details en schrijfvoortgang van PostgreSQL bevinden zich in `<prefix>_pg`, die van Valkey in `<prefix>_valkey`. Veranderingen per doelkeyruimte worden gesorteerd op sleutel en in blocks verzonden. Bij het opnieuw proberen van een al verzonden batch worden afgeronde blocks overgeslagen. Het retry-interval is de kleinste waarde van de geconfigureerde cyclus en 5 seconden; er hoeft niet gewacht te worden op nieuwe verzoeken.
- In een hybride implementatie tellen zowel PostgreSQL als Valkey het gebruik van alle werkcores afzonderlijk op. Ze delen een beheerzijde-view maar registreren onafhankelijk submitvoortgang. De beheerzijde-view is uitsluitend voor observatie en mag niet opnieuw worden geboekt.

Wanneer de wachtrij vol is, probeert PostgreSQL het opnieuw te meten vóór de volgende meting. Als de wachtrij bij de retry nog steeds vol is, worden nieuwe instructies gewezen, zodat een ingebedde aanroeper niet op zichzelf wacht om ruimte in de wachtrij vrij te maken. Valkey behoudt de oude toewijzing bij het wisselen van identiteit of database en levert pas op wanneer de wachtrij ruimte heeft. Wachttijd telt niet mee voor CPU. Wanneer persistentie faalt en de CPU-details die nog geschreven moeten worden de drempelwaarde bereiken, pauzeert de collector het ophalen van nieuwe gegevens uit de wachtrij en verstuurt de oorspronkelijke batches opnieuw. Bij het stoppen van PostgreSQL worden de resterende gegevens in de wachtrij via `finish_input` opgehaald voordat de laatste batch wordt verzonden. Batch-retries kunnen alleen herstelbare records verwerken; geheugendata die vóór een onverwachte afsluiting van het proces niet is verzonden, kan niet worden hersteld.

## Alleen veranderd opslaggebruik schrijven

Elk proces accumuleert onafhankelijk lokale capaciteitsveranderingen. CPU wordt standaard per batch per minuut verzonden. Wanneer de netto opslagverandering 128 MB bereikt, wordt er op een minuutgrens verzonden. Overige veranderingen wachten tot het volgende UTC-uur. Databases zonder veranderingen genereren geen records. Een normale afsluiting, een expliciete flush en capaciteitsdruk kunnen een vroegtijdige submit veroorzaken.

## Deduplicatie over meerdere nodes

Alleen de retries van dezelfde batch worden gedupliceerd. Twee nodes consumeren elk 5 milliseconden; zelfs als de waarden gelijk zijn, bedragen ze samen 10 milliseconden. Twee nodes verhogen elk de opslag met 80 MB; deze worden lokaal bewaard en op het uur afgerond verzonden, zonder dat er een cross-node query wordt uitgevoerd om te controleren of de drempel van 128 MB is overschreden.

Twee nodes verhogen elk de opslag met 128 MB; samen moet dit 256 MB opleveren. TiKV leest in één transactie batchgewijs de submitvoortgang en de veranderde regels, voegt ze samen en schrijft ze atomaal. Bij een timeout-retry wordt het oorspronkelijke batchnummer hergebruikt. Reeds verzonden blocks worden overgeslagen; conflicterende blocks worden opnieuw gelezen. Elke schrijfkant heeft een uniek nodenummer nodig; eenzelfde zakelijke verandering wordt aan slechts één schrijfkant doorgegeven.

- Lokale schattingen volgen de netto veranderingen die de sessie rapporteert, gegroepeerd per verzameluur. PostgreSQL telt voorlopig alleen rijdata; bij indexverwijzing ontbreekt de volledige oorspronkelijke waardegrootte. Valkey-stringoverschrijving berekent de netto difference op basis van de oude lengte die de schrijftransactie leest; bij batch-instellen van eenzelfde sleutel telt alleen de laatste waarde. Capaciteit met onduidelijke toewijzing wordt apart weergegeven. Veranderingen die vóór het rapporteren door de sessie al zijn opgeheven, kunnen niet worden hersteld.
- Wanneer elke verandering beschikbaar is, wordt via `StorageBatch::record` de houder, de submit-tijd en het aantal bytes vóór en na de verandering overgegeven. Per door de bron bevestigde minuut wordt `advance` aangeroepen, daarna wordt `flush` van de collector aangeroepen. Per batch aan veranderingen wordt slechts één bron geselecteerd.
- `TiKvUsageStore::storage_usage` retourneert het eindsaldo en de geaccumuleerde bytes-milliseconden op basis van het beginsaldo en het bevestigde ureninterval. De query slaat inactieve periodes over en berekent direct op basis van saldo en intervallen. Na een toename van 100 MB die halverwege wordt geleegd: als beide veranderingen zijn gerapporteerd, wordt 50 MB·uur bijgehouden.

## Beoordelen of alles is gerapporteerd

Per engine per node wordt één regel submitvoortgang hergebruikt. Bij het starten van de service wordt `register_writer` aangeroepen om de timestamp van dit proces in TiKV te registreren. Werkcores ontvangen zakelijke verzoeken pas nadat de registratie is voltooid. Batchvolgoraden lopen per doelkeyruimte apart op; bij herplay wordt niet afhankelijk van de verwerkingsvolgorde van andere engines. Tijdens een rollende release heeft elk gelijktijdig actieve schrijfkant een eigen nodenummer nodig.

Elke uur verwerkt `flush_metered` eerst de gearresteerde data; pas nadat alle blocks zijn verzonden wordt de voortgang bijgewerkt. Zelfs als de node geen gebruik heeft, wordt alleen deze regel bijgewerkt. De collector bevestigt op basis van de geleverde incrementen. CPU die pas ná het sluiten van een periode wordt aangeleverd, wordt toegewezen aan een nog niet afgesloten uur; capaciteisschattingen worden geboekt op het verzamelmoment. Veranderingen die nog niet zijn doorgegeven of al zijn opgeheven, kunnen niet worden hersteld.

`source_progress` retourneert het nodenummer en de status. Het uur is de deadline die niet in het bevestigde interval is opgenomen.

- `Starting` betekent dat het nodenummer is geregistreerd en de bevestigingstijden van de nodes van deze engine worden gecontroleerd. Op dit moment kan er geen gebruik worden geschreven. Bij een mislukte controle kan met hetzelfde nodenummer opnieuw worden geprobeerd; er ontstaat geen gat uit de lucht.
- `Active` betekent dat schrijfgemachtiging is verleend. Nadat de node is ontkoppeld, blijft de voortgang steken op het punt van de laatste bevestiging.
- `Closed` geeft aan dat de stopzetting is doorgegeven. Zolang er nog schrijfkanten actief zijn, hoeft niet op het gesloten knooppunt te worden gewacht. Nadat alle knooppunten zijn gesloten, wordt hoogstens de laatst bevestigde hele uur gelezen.
- `Gap` geeft aan dat er sprake is van een abnormale overname, een stopzetting die niet volledig is afgevoerd, of een verlies van capaciteitsrecords. De verdere meting kan worden voortgezet; een herstart verwijst de kloof niet automatisch.
- `Unknown` geeft aan dat er niet-geregistreerde schrijvers aanwezig zijn. Bij afwezigheid van registratierecords of bij onbekende oorsprong wordt bevestiging geweigerd.

`confirmed_usage` leest in dezelfde TiKV-snapshot alle knooppunten en het verbruik per database van de betreffende engine. De bevestigingstijd is de kleinste waarde van de actieve en de meldingsloze knooppunten. Geregistreerde knooppunten kunnen deze tijd uitsluitend beperken, maar kunnen het verbruik niet onafhankelijk tot nul aantonen. Een kloof bij één knooppunt verhindert dat alle organisaties binnen dezelfde engine latere perioden publiceren. Bij troubleshooting: controleer eerst de knooppuntnummers, tijden en oorspronkelijke details; behoud de doorgeefvoortgang en stel de afrekening van de beïnvloede perioden pauze. Reparatie van de kloof en herbekrachtiging zijn nog niet doorverbonden.

De binaire indeling van de doorgeefvoortgang is bij deze aanpassing gewijzigd. De prototype-integratie gebruikt een leeg test-keyspace. Lezen in de oude indeling levert een fout op; door alleen de voortgangsregels te verwijderen kan de oude batch niet direct worden herhaald.

Ongedoneerde geheugendata, duplicaatmeting van hetzelfde gebeurtenis door meerdere knooppunten, en herhaalafspeel met een gewisselde batchnaam na herstart vereisen alle een kalibratie stroomopwaarts. Geschatte data wordt niet rechtstreeks afgerekend.

## Leesvoorbeeld

`examples/read_cpu.rs` illustreert het betrouwbare achtergrondlezen van een bevestigd interval. Het voorbeeld leest uitsluitend een bestaande keyspace en creëert geen resources. Afnemerzijde gebruikers dienen via het geautoriseerde read-only factuuringsinterface te raadplegen; TiKV-authenticatiegegevens worden niet verspreid.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

De output begint met een lijst van knooppuntvoortgang die met `source` begint, waarna per regel achtereenvolgend het database-gebruikersnummer en de CPU-nanoseconden volgen. Gebruikersnummer nul staat voor niet-toegewezen. Uurnummers lopen vanaf de Unix-epoch; de bevestigingstijd in het voorbeeld dient te worden vervangen door de daadwerkelijke deadline die door de bron volledig is gemeld.
