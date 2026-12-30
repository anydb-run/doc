# Functieruntime en extensiediensten

Bovenop de basis van objectopslag en relationele databases integreert AnyDB in hetzelfde proces een serverless-functieruntime, gedistribueerde geplande taken en de gebruikelijke communicatie- en domeinname-infrastructuur voor websitebackends.

## Serverless-functieruntimelaag

Integreert de open source-engine [workerd](https://github.com/cloudflare/workerd) van Cloudflare als serverless-functieruntime, ondersteunt het direct uitvoeren van JavaScript- en WebAssembly-code en stelt agenten en ontwikkelaars in om bedrijfslogica direct naast de data te deployen.

- Directe verbinding in hetzelfde proces met de database, objectopslag en e-mail:

  Functies worden uitgevoerd binnen hetzelfde servicesysteem van AnyDB. Via ingebouwde bindingen is er directe toegang tot de database van de organisatie (alleen-lezen of lees-schrijf), objectopslagbakken en de e-mailverzendingsfunctie.

  Zakelijke code hoeft geen externe verbindingsreeksen en een schil API-sleutels van derden meer samen te stellen, en bespaart bovendien de extra vertraging van het doorlopen van een externe netwerkpoort.

  Biedt tevens encryptie-sleutelbeheer, standaard-`fetch`-aanroepen en beheer van het uitgaande netwerkbeleid.

- Atomaire publicatie en gebeurtenisactivering via transacties:

  Codepakketten worden atomaire gepubliceerd en omgeschakeld via versie-maniesten; bij de implementatie worden de gerelateerde geplande-taakconfiguraties automatisch gesynchroniseerd.

  Ingebouwde gebeurtenisactivering via de transactieve outbox van de database: terwijl de zakelijke logica gegevens schrijft, worden triggergebeurtenissen binnen dezelfde transactie geregistreerd, wat zorgt voor strikte consistentie tussen data-commit en functieactivering; mislukte bezorging wordt automatisch opnieuw geprobeerd met exponentiële backoff.

- Multitenancy-isolatie en resourcebeperkingsmechanismen:

  Werkt binnen geïsoleerde V8-sandboxes, beheert het aantal concurrente instanties per kern en stelt limieten in op het geheugengebruik per instantie (standaard 64 MB) en de uitvoertijd per enkele uitvoering (standaard 30 seconden), om te voorkomen dat defecte scripts een knoop laten crashen.

## Geplande-taaklaag

Een gecentraliseerde planningslaag bovenop de gedistribueerde key-value-basis: één engine dekt zowel periodieke databasetaken als het ingepland wakker maken van serverless-functies, zonder dat er een apart extern planningsysteem nodig is.

- Compatibel met `pg_cron` en planning over services heen:

  In de database natief compatibel met `pg_cron` 1.6; met standaard SQL zijn periodieke taken en eenmalige ingeplande taken te beheren en is de uitvoergeschiedenis opvraagbaar.

  Dezelfde planningsengine kan ingeplande serverless-functies of eventstreams rechtstreeks activeren, ideaal voor regelmatige data-opruimingen, ingeplande rapportaggregaties en het ingepland wakker maken van agenten.

- Gedistribueerde dubbelvoeringspreventie en zelfherstel bij storingen:

  De planningsstatus wordt gepersisteerd in gedistribueerde key-value-shards, in combinatie met sharded-epoch-fences en taakleases (standaard 30 seconden) voor het claimen van uitvoeringen.

  Elke verstreken taak wordt op hetzelfde tijdstip slechts eenmaal geclaimd door de legitieme masterknoop; crasht de uitvoerknoop onderweg, dan nemen andere knopen na verloop van de lease automatisch over, zodat er geen uitvoeringen worden gemist en er geen dubbele uitvoeringen plaatsvinden.

- Gebeurtenisgestuurd wakker worden en concurrentiebesturing:

  De planningslus slaapt en wordt exact gewekt op basis van de vroegste vervaltijd; bij het registreren van nieuwe taken of bij sharding-overgangen reageert de lus onmiddellijk, wat hoogfrequent lege polling en onnodig CPU-verbruik voorkomt. Tegelijk wordt het maximum aantal gelijktijdige taken per knoop beperkt om te voorkomen dat geconcentreerde activering downstream-diensten overbelast.

## E-mail, certificaten en domeinresolutie

Voor het scenario 'een complete website online zetten met een enkele zin' kan de gebruikelijke netwerk- en communicatie-infrastructuur voor websitebackends op aanvraag worden ingeschakeld, binnen hetzelfde opslagsysteem en dezelfde multitenancy-rechten:

- E-mailservice: schakel op aanvraag inkomende ontvangst en uitgaande verzending in, met ondersteuning voor de verwerking van e-mail in combinatie met serverless-functies.
- Certificeringsautomatisering: centrale verificatie, opslag en distributie van TLS-certificaten voor domeinnamen, waarmee HTTPS-beheer van meerdere domeinen wordt vereenvoudigd.
- Autoritatieve domeinresolutie: ingebouwde UDP/TCP autoritatieve domeinresolutieservice die, in combinatie met de database en objectopslag, volledige sitehosting in één pakket mogelijk maakt.

## Volgende stappen

- [Architectuuroverzicht](./overview.md): een terugblik op de gelaagde structuur, multitenancy-governance en integratiemechanismen van de diverse lagen.
- [Ontwikkelomgeving](../deploy/dev.md): een enkelknooppomgeving snel starten via Docker.
- [Configuratiebestandenreferentie](../deploy/config.md): raadpleeg de configuratiedocumentatie van `worker.nt`, `cron.nt`, `mail.nt` en `dns.nt`.
- [Functieruntime inrichting en implementatie](../fn/provision.md): functies publiceren, planningexpressies configureren en sleutels beheren.
- [Domeinresolutie](../dns/provision.md): autoritatieve zones, records en dynamisch gegenereerde records.
- [Certificeringsautomatisering](../cert/provision.md): automatisch uitgeven, verlengen en hot-reload zonder herstart.
- [E-mailservice](../mail/provision.md): e-mailservice inschakelen, domeinverificatie en routingaccountconfiguratie.
