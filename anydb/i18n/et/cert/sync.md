# Soojalaadimine ja mitme sihtpunkti poole edastamine

Pärast sertifikaadi väljastamise või uuendamise lõpetamist edastab AnyDB sertifikaadi automaatselt siseste teenuste ja väliste äärsõlmede poole, vältides privaatvõtme käsitsi kopeerimist ja tooteprotsessi taaskäivitamist.

## Postiteenusega koostöö taaskäivitamata

AnyDB postiteenus (`465` impliitsne TLS ja `587` ekspliitsne STARTTLS) loeb krüpteeritud salvestusega sertifikaadid ja privaatvõtmed otse süsteemitablest `anydb.tls_cert_store`:

- Sertifikaatide automaatse protseduuri väljastamise või uuendamise lõpetamisel kirjutatakse uusim sertifikaat tabeli `anydb.tls_cert_store`.
- Postiteenus tuvastab sertifikaadi versiooni uuenduse ja laeb sertifikaadi automaatselt sooja — tooteühendused katkestamata ning protsessi taaskäivitamata.
- Kui sertifikaat tuleb kirjutada käsitsi või välise töövooga, saab kasutada haldusliidese liideset `POST /api/v1/tls-cert/upsert` (hilisemates versioonides pakkuda ka krüpteeritud SQL-funktsiooni, vt [Juhtimistase vastutusjaotus ja tokenid](../deploy/control.md)).

## Pilve CDN seos ja TCP edastamine

- CDN seos: Sertifikaadi lisamisel või uuendamisel loob käivitaja kõigile aktiveeritud CDN seoste jaoks uue generatsiooni ülesanded, mis toetavad Aliyun CDN / ESA, Cloudflare SaaS ja Tencent EdgeOne sertifikaatide automaatset sünkroniseerimist ning aegunud pilvesertifikaatide päevapuhastust.
- TCP edastamine: Toodab sertifikaadi edastamist konfigureeritud väliste sihtpunktide poole; sihtpunkti aktiveerimisel või sertifikaadi uuendamisel käivitub edastamisprotsess automaatselt käivitaja `anydb.invoke('/cert/push')` teel.

## Hoiatused ja rikete diagnostika

- Pärast väljastamise, edastamise või igapäevase puhastamise ülesande uuest püüdlust varumise kirjutatakse sisse `ops.err_log` ja käivitaja `anydb.invoke('/cert/alert')` käivitab hoiatusfunktsiooni, et saata teavitus.
- Kui funktsioon on ajutiselt kättemata, võtab registreeritud ajastatud skaneerimisülesanne `cert-scan` funktsiooni taastumisel automaatselt üle ootel ülesanded.
- Käivitaja esitamise enda käes toimunud ebaõnnestumised või tsüklivastase kaitsme kirjeldused on leitud [Käivitaja funktsiooni kutse](../fn/trigger.md) kaudu tabelist `anydb.trigger_error`.

## Järgmine samm

- [Aktiveerimine ja kehtestamine](./provision.md): Vaadake üle sertifikaadi olekutaabeli, käivitajate ja ajastatud ülesannete kehtestamisetapid.
- [Posti aktiveerimine ja domeeni kinnitus](../mail/provision.md): Kasutage automaatselt valmis oleku domeen sertifikaati krüpteeritud saatmise ja vastuvõtmise aktiveerimiseks.
