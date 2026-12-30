# Lämpölataus ja usean päätepisteen push

Sertifikaatin myöntämisen tai uusimisen jälkeen AnyDB jakaa sertifikaatin automaattisesti sisäisiin palveluihin ja ulkoisiin reunasolmuihin, jotta yksityisavainta ei tarvitse kopioida manuaalisesti eikä tuotantoprosesseja käynnistää uudelleen.

## Sähköpostipalvelun kanssa toiminta ilman uudelleenkäynnistystä

AnyDB:n sähköpostipalvelu (portti `465`: implisiittinen TLS ja `587`: eksplisiittinen STARTTLS) lukee salattuja sertifikaatteja ja yksityisavaimia suoraan järjestelmätaulusta `anydb.tls_cert_store`:

- Kun sertifikaatin automaatiovalinta on suorittanut myöntämisen tai uusimisen, uusin sertifikaati kirjataan tauluun `anydb.tls_cert_store`.
- Kun sähköpostipalvelu havaitsee sertifikaatin version päivityksen, se ladataan automaattisesti lämpölatauksella; tuotantoyhteyksiä ei tarvitse keskeyttää eikä prosessia käynnistää uudelleen.
- Jos sertifikaatit on kirjoitettava manuaalisesti tai ulkoista putketta käyttäen, voit kutsua hallintaportin rajapintaa `POST /api/v1/tls-cert/upsert` (myöhemmissä versioissa tarjotaan myös salattuja SQL-funktion, ks. [Ohjauskerroksen tehtäväjako ja tokenit](../deploy/control.md)).

## Pilvipohjainen CDN-yhtytys ja TCP-push

- CDN-yhtytys: Kun sertifikaati lisätään tai päivitetään, laukaisija luo uuden polven tehtävikset kaikille käytössä oleville CDN-yhteyksille, tukien Aliyun CDN / ESA:ta, Cloudflare SaaSia ja Tencent Cloud EdgeOne:ta – sertifikaatit synkronoidaan automaattisesti ja vanhentuneet pilvisertifikaatit siivotaan päivittäin.
- TCP-push: Sertifikaatteja voidaan pushata konfiguroiduille ulkoisille kohtepäätteille; kun kohde aktivoituu tai sertifikaati päivitetään, push-prosessi käynnistyy automaattisesti laukaisijan `anydb.invoke('/cert/push')` kautta.

## Hälytys ja vikadiagnostiikka

- Kun myöntämisen, pushin tai päivittäisen siivouksen tehtävän uudelleenyritykset ovat loppuneet, tapahtuma kirjataan tauluun `ops.err_log` ja hälytysfunktio käynnistetään laukaisijan `anydb.invoke('/cert/alert')` kautta ilmoitusta varten.
- Jos funktio on tilapäisesti käytössä estynyt, rekisteröity säännöllinen skannauskeho `cert-scan` ottaa automaattisesti varasuunnitelmana käsittelemättömät tehtävät hoitaakseen, kun funktio palautuu toimintakuntoon.
- Laukaisijatoimitukseen liittyvät epäonnistumiset tai silmukanestokatkaisun kirjaukset voidaan selvittää kyselyllä taulusta `anydb.trigger_error` (ks. [Laukaisijakutsut funktioille](../fn/trigger.md)).

## Seuraavat vaiheet

- [Aukaiseminen ja deployointi](./provision.md): tarkista sertifikaatin tilaustaulun, laukaisijoiden ja säännöllisten tehtävien deployointivaiheet.
- [Sähköpostin aukaiseminen ja domainin validointi](../mail/provision.md): ota käyttöön salattu lähettäminen ja vastaanotto käyttäen automaattisesti valmiina olevaa domain-sertifikaattia.
