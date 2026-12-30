# Objectopslaglaag

De objectopslaglaag vormt de permanente basis van het gehele systeem. De peer-to-peer architectuur vereist geen externe services om consensus te bereiken. Data wordt opgeslagen met erasure coding in combinatie met transparante gelaagde compressie, en online hot-scaling zonder downtime wordt ondersteund.

## S3-protocol compatibiliteit

- Standaard interfaces direct inzetbaar:

  Extern natief compatibel met het S3-protocol, met ondersteuning voor signaturen-authenticatie, multipart-upload, versiebeheer, serverzijde-versleuteling, toegangsbeleid, cross-origin-configuratie en automatische opruiming van verlopen objecten op basis van levenscyclusbeleid.

  Bestaande S3-clients en -tools in talloze programmeertalen kunnen ongewijzigd direct worden aangesloten.

- Gecombineerde optimalisatie voor kleine en grote objecten:

  Kleine objecten worden vóór het schrijven automatisch gebundeld, zodat een enorme hoeveelheid kleine bestanden de index niet overbelast. Grote objecten gebruiken gestreamde lees- en schrijfbewerkingen, waardoor een volledig bestand niet in het geheugen wordt gecached.

  De metadata van opslagbuckets en objecten hergebruikt de gedistribueerde sleutel-waardelaag; de feitelijke datablokken worden rechtstreeks op de objectopslaglaag geschreven.

## Opslag met erasure coding

- Flexibel instelbaar op basis van de clustergrootte:

  Erasure coding splitst een dataset in `K` datablokken en berekent daarnaast `M` pariteitsblokken, wat in totaal `K+M` fragmenten oplevert die verspreid worden opgeslagen op verschillende nodes of schijven.

  Ongeacht of datablokken of pariteitsblokken beschadigd zijn, zolang er maximaal `M` fragmenten tegelijk defect zijn, kan de oorspronkelijke data volledig worden gereconstrueerd uit willekeurig `K` van de overgebleven fragmenten.

  Bijvoorbeeld: bij `2+1` (in totaal 3 fragmenten) volstaat 2 overgebleven fragmenten om te herstellen wanneer 1 defect is; bij `4+2` (in totaal 6 fragmenten) is volledige herstel mogelijk wanneer er tegelijk 2 fragmenten defect zijn.

  Enkele node: standaard rechtstreeks schrijven (`1+0`), zonder extra redundantie.

  Hoe meer nodes het cluster bevat, hoe beter de pariteitsblokken zich kunnen verdelen over de datablokken, wat de opslagkosten per effectieve eenheid verlaagt.

  Een klein cluster van 3 nodes kan `2+1` configureren: slechts 1,5× opslagruimte nodig, wat 50% schijven bespaart ten opzichte van drievoudige redundantie. Met 6 of meer schijven is `4+2` mogelijk, wat bij dezelfde 1,5× ruimte twee gelijktijdige schijfuitval toelaat. Grote clusters met 10 of meer schijven kunnen `8+2` of `16+4` gebruiken: slechts 1,25× ruimte, wat 58% of meer schijven bespaart ten opzichte van drievoudige redundantie.

- Trage schijven automatisch overslaan en parallel lezen:

  Het systeem monitorde de gezondheidsstatus van elke schijf in real time en slaat trage of defecte schijven automatisch over.

  Bij het lezen wordt parallel van meerdere schijven data opgehaald. Zodra `K` fragmenten zijn vergaard, wordt de volledige data onmiddellijk samengesteld, zonder dat de algehele respons wordt afgeremd door één enkele trage schijf.

- Automatisch herstel in de achtergrond en overdracht aan prioriteitsverkeer:

  In de achtergrond worden periodiek controles uitgevoerd en beschadigde of ontbrekende datafragmenten hersteld.

  Wanneer drukte op de productieschrijf- en leesbanen wordt gedetecteerd, verminderen herstelprocessen automatisch hun doorvoersnelheid om de businessbandbreedte niet te verknappen.

## Transparante gelaagde compressie

- Compressie met koude/hotte gelaagden:

  De onderste laag integreert `mzstd` (Zstandard) en LZ4, beide in pure Rust geschreven.

  Hete data wordt ultra-snel gecomprimeerd om de latente onder controle te houden; warme en koude data wordt met `mzstd` in een hoge verhouding gecomprimeerd, met ondersteuning voor een gedeeld dictaat. Voor gangbare databankrecords, JSON, logbestanden en tekst kan meestal nog eens 50% tot 75% opslagruimte worden bespaard.

- Onuitdraaglijke data automatisch overslaan:

  Het systeem herkent automatisch reeds gecomprimeerde formaten zoals JPEG, PNG, WebP, MP4 en GZIP alsmede versleutelde data met hoge entropie. Wanneer compressie geen voordeel oplevert, wordt de data ongewijzigd op schijf geschreven, zonder CPU te verbruiken. Ook wanneer de opbrengst van compressie verwaarloosbaar is, wordt automatisch de oorspronkelijke data bewaard.

- Gecombineerde kostenreductie:

  Erasure coding in combinatie met transparante compressie zorgt dat gangbare tekst- en gestructureerde data gemiddeld tot een kwart of een achtste van de schijfruimte beslaat in vergelijking met de traditionele ongewijzigde drievoudige-redundantie-oplossing.

## Online hot-scaling en ordelijke decommissie

- Nieuwe pools online upgraden (bijv. van `2+1` naar `8+2`):

  De `K+M`-configuratie van bestaande opslagpools staat vast op schijf; bij uitbreiding hoeven bestaande schijven niet te worden hergeformatteerd of de data herrekend.

  Na uitbreiding van het cluster volstaat het om nieuwe servers in een ruimere, opslagbesparende verhouding (bijv. `8+2`) op te nemen in een nieuwe pool. Het systeem voert een vooronderzoek uit waarin het controleert of alle nieuwe nodes online zijn, of het aantal schijven overeenkomt en of er geen adresconflicten zijn; daarna wordt de nieuwe pool atomaal geactiveerd, zonder downtime.

  Elke node luistert in de achtergrond naar veranderingen in de clustertopologie. Bij toevoeging of verwijdering van nodes, of verandering van adressen, worden verbindingen automatisch warm vernieuwd, zonder dat services opnieuw gestart hoeven te worden.

- Nieuwe data sturen op basis van gewichten:

  Elke pool heeft een onafhankelijk instelbaar schrijfgewicht. Nadat een nieuwe pool is geactiveerd en het gewicht verhoogd is, stroomt nieuwe data automatisch naar de opslagbesparende nieuwe pool; bestaande data blijft in de oorspronkelijke pool en is gewoon leesbaar.

- Ontruiming met beperkte snelheid en veilige decommissie van oude pools:

  Wanneer een oude `2+1`-pool of verouderde servers moeten worden uitgefaseerd, stel je het gewicht van de oude pool op 0 in, zodat deze in de ontruimingsmodus gaat.

  De achtergrond verplaatst de oude data met een beperkte snelheid naar de nieuwe pool, met ondersteuning voor hervatting na onderbreking en inhoudsvalidatie. Na de indexwissel wordt de oude data verwijderd. Simultane schrijfbewerkingen worden automatisch omzeild. Nadat alles is overgeplaatst, kan de oude pool veilig worden uitgefaseerd of de servers worden hergebruikt.

## Consensusprotocol en consistente routing

- QuePaxa-getuigen consensus:

  Op basis van in-house ontwikkelde [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) worden clusterleden, shard-toewijzing en failover beheerd, zonder een apart metadatacluster te vereisen.

  Onder normale omstandigheden is één netwerk-rtt (round-trip time) voldoende om een commit te bevestigen. Bij netwerkfluctuaties of knooppuntuitval wordt automatisch omgeschakeld voor convergentie, om splitsing (brain-split) te voorkomen.

- MementoHash consistente routing:

  Op basis van [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) worden shards gelijkmatig verdeeld over de nodes, zonder het handhaven van een omvangrijk ring van virtuele nodes.

  Bij toevoeging of verwijdering van nodes wordt alleen het kleine aandeel beïnvloede data gemigreerd, zodat uitbreiding niet leidt tot een systematische dataverplaatsing over het hele netwerk.

## Lokale mappen en Linux-raw disk direct schrijven

Ontwikkeling en lichte installaties gebruiken lokale mappen direct, direct inzetbaar.

Linux-productieclusters kunnen directe schijven overnemen en de bestandslaag omzeilen om de extra overhead te verminderen.

## Volgende stappen

- [Relationele databanklaag](./db.md): meer over de gedistribueerde sleutel-waardelaag bovenop objectopslag, de tweevoudige cache en de PostgreSQL-compatibele implementatie.
- [Objectopslag inrichten en implementeren](../storage/provision.md): opslagpools en toegangskeys configureren.
- [Lezen, schrijven en client-aanmelding](../storage/usage.md): AWS CLI en SDK's gebruiken om objecten te lezen en te schrijven.
- [Online uitbreiding en exploitatie](../storage/ops.md): pre-checks, nieuwe pools koppelen, sturen op basis van gewichten en ontruiming van oude pools.
- [Configuratiebestanden referentie](../deploy/config.md): volledige beschrijving van de configuratie-opties van `obj.nt` en `s3.nt`.
