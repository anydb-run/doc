# Aktivointi ja asennus

AnyDB:n sertifikaattien automaation moduuli perustuu rakenteeseen «tietokannan tilataulu + SQL-laukaisimet + aikataulutettu skannaus + funktioiden ajonaika», jolla toteutetaan koko prosessin automaattinen myöntäminen ja uusiminen. Sertifikaatit kirjoitetaan tauluun `anydb.tls_cert_store`, jotta sähköpostipalvelu ja tietokanta voivat suorittaa kuman latauksen ilman uudelleenkäynnistystä.

Moduulin lähdekoodi sijaitsee hakemistossa `proto/cert/`. Kaikki prosessin tilat tallennetaan tietokannan tauluihin, eikä järjestelmä käytä muistia tehtävien tilan säilyttämiseen. Prosessin uudelleenkäynnistyksen jälkeen se palautuu automaattisesti.

## Rakenne ja riippuvuudet

- `pg_cron`: Kun `cron.nt` on otettu käyttöön, aikataulutettu tehtävä herättää täysimittaisen skannauksen säännöllisesti (`worker:///cert/scan`).
- Funktioitten ajonaika: Ota `worker.nt` käyttöön, asenna sertifikaattien automaation funktiot ja liitä ne tietokantaan.
- Domainin DNS-rajapinta: Tukee ACME-tunnistustapauksen `DNS-01`-validoinnin `TXT`-tallennusten automaattista lukemista, kirjoittamista ja puhdistamista Aliyunin, Huawei Cloudin ja Tencent Cloudin pilvi-DNS-API:en kautta.

## Asennusohjeet

1. Tuo kohdetietokantaan inicialisointiskriptit hakemistosta `proto/cert/sql/` (taulujen luominen, tilafunktiot, laukaisijat ja aikataulutettu skannaustehtävä).
   - Laukaisijat herättävät funktiot komentoilla `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` ja `anydb.invoke('/cert/alert')`. Katso lisätietoja kohdasta [Laukaisijoiden kutsu funktioille](../fn/trigger.md).
   - Aikataulun tehtävän skripti `50_cron.sql` rekisteröi minuutin välein suoritettavan skannauksen:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Asenna sertifikaattien automaation funktiot (`proto/cert/package/worker/`), varmista, että `anydb.invoke`-polku osoittaa samaan funktion sisäänpääseen, ja määritä funktion avain [Aktivoinnin ja asennuksen](../fn/provision.md) ohjeiden mukaisesti (pilvi-DNS-tunnistustiedot ja ACME-tilin av tallennetaan envelope-salauksella, eikä niitä sisällytetä koodipakettiin).
3. Rekisteröi tauluihin `cert.*` domainit, joiden sertifikaatteja halutaan hallita automaattisesti, sekä vastaavat DNS-tilit.

`proto/cert/deploy.js` sisältää yllä mainitut SQL-tuonnin ja funktion asennuksen, ja sen voi käyttää automaattisen asennuksen lähtökohtana.

## Sertifikaattien myöntämisen ja puhdistuksen tilakone

- Sertifikaatin myöntäminen: Prosessi etenee vaiheittain: tilauksen luominen, odotetaan että DNS-haaste astuu voimaan, ACME-tilauksen pollaus, CSR:n toimittaminen ja sertifikaatin tallentaminen. Epäonnistuessa siirrytään eksponentiaaliseen backoffiin, ja kun yritykset loppuvat, virhe kirjataan tauluun `ops.err_log` ja herätetään varoitusfunktio.
- DNS-haasteen puhdistus: Kun validointitallennus vanhenee, se siirtyy automaattisesti puhdistusjonoon. DNS:n muuttaminen tarkistetaan etukäteen, että tallennus kuuluu tälle järjestelmälle, jotta vältetään vieraiden `TXT`-tallennusten vahinkojen poisto.

## Seuraavat vaiheet

- [Kuma lataus ja monipuolinen syöttö](./sync.md): Tutustu siihen, miten sertifikaatit ladataan kuumana sähköpostipalveluun ja syötetään pilvi-CDN:ään tai TCP-kohdetta.
- [Sähköpostin aktivointi ja domainin validointi](../mail/provision.md): Käytä sähköpostipalvelussa jo automaattisesti myönnettyjä TLS-sertifikaatteja.
