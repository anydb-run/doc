# Vruće učitavanje i distribucija na više destinacija

Nakon završetka izdavanja ili produljenja certifikata, AnyDB automatski distribuir certifikat na unutarnje usluge i vanjske rubne čvorove, izbjegavajući ručno kopiranje privatnih ključeva ili ponovno pokretanje produkcijskih procesa.

## Integracija s uslugom e-pošte bez ponovnog pokretanja

Usluga e-pošte AnyDB (`465` implicitni TLS i `587` eksplicitni STARTTLS) izravno čita enkriptirane certifikate i privatne ključeve iz sustavne tablice `anydb.tls_cert_store`:

- Nakon što postupak automatizacije certifikata završi izdavanje ili produljenje, najnoviji certifikat upisuje se u `anydb.tls_cert_store`.
- Usluga e-pošte nakon otkrivanja ažuriranja verzije certifikata automatski vrši vruće učitavanje; produkcijske veze se ne prekidaju i nije potrebno ponovno pokretanje procesa.
- Ako je potrebno ručno ili putem vanjskog pipelinea zapisati certifikat, može se pozvati upravljački endpoint `POST /api/v1/tls-cert/upsert` (u budućim verzijama dostavit će se i enkriptirana SQL funkcija, detalji u [Podjela kontrolne ravnine i tokeni](../deploy/control.md)).

## Vezanje cloud CDN-a i TCP push

- Vezanje CDN-a: pri dodavanju ili ažuriranju certifikata okidač generira zadatak nove generacije za sva aktivna CDN vezanja; podržava automsku sinkronizaciju certifikata i dnevno čištenje isteklih certifikata u oblaku za Aliyun CDN / ESA, Cloudflare SaaS i Tencent Cloud EdgeOne.
- TCP push: podržava slanje certifikata na konfigurirane vanjske ciljne endpointe; pri aktiviranju cilja ili ažuriranju certifikata okidač `anydb.invoke('/cert/push')` automatski pokreće postupak pusha.

## Upozorenja i dijagnostika

- Nakon iscrpljivanja ponovnih pokušaja zadataka za izdavanje, push ili dnevno čišćenje, zapis se upisuje u `ops.err_log`, a putem okidača `anydb.invoke('/cert/alert')` pokreće se funkcija upozorenja za slanje notifikacije.
- Ako je funkcija privremeno nedostupna, registrirani periodički skenirajući zadatak `cert-scan` automatski preuzima obradu čekanog posla nakon oporavka funkcije.
- Neuspjesi vezani uz samu dostavu okidača ili zapise o zaustavljanju petlje (circuit breaker) mogu se upitati u `anydb.trigger_error` prema [Okidač poziva funkcije](../fn/trigger.md).

## Sljedeći koraci

- [Otvapanje i implementacija](./provision.md): ponovno pregledajte korake implementacije tablice stanja certifikata, okidača i periodičkih zadataka.
- [Otvapanje e-pošte i provjera domene](../mail/provision.md): koristite automatski pripremljene certifikate domene za omogućivanje šifriranog slanja i primanja e-pošte.
