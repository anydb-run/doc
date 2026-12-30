# Horúce načítanie a push do viacerých cieľov

Po dokončení výdaja alebo obnovy certifikátu AnyDB automaticky distribuuje certifikát do interných služieb a externých okrajových uzlov, čím sa zabráni manuálnemu kopírovaniu súkromného kľúča alebo reštartu produkčných procesov.

## Spojenie so službou e-mailu bez reštartu

Služba e-mailu AnyDB (implikovaný TLS na porte `465` a explikovaný STARTTLS na porte `587`) číta zašifrovane uložené certifikáty a súkromné kľúče priamo z systemovej tabuľky `anydb.tls_cert_store`:

- Po dokončení výdaja alebo obnovy certifikátu automatizačným procesom sa najnovší certifikát zapíše do `anydb.tls_cert_store`.
- Služba e-mailu po zistení aktualizácie verzie certifikátu automaticky vykoná horúce načítanie; produkčné pripojenia sa ne prerušia a reštart procesu nie je potrebný.
- Ak je potrebné certifikát zapísať ručne alebo z externého pipeline, je možné zavolať rozhranie administrátorského portu `POST /api/v1/tls-cert/upsert` (v neskorejších verziách bude súčasne ponúkaná zašifrovaná SQL funkcia, podrobnosti pozri [Rozdelenie riadiacej roviny a tokeny](../deploy/control.md)).

## Viazanie cloudového CDN a push cez TCP

- Viazanie CDN: Pri pridaní alebo aktualizácii certifikátu vygeneruje trigger pre všetky aktivované viazania CDN nové generácie úloh; podporuje automatickú synchronizáciu certifikátov s Aliyun CDN / ESA, Cloudflare SaaS a Tencent Cloud EdgeOne ako aj denné upratovanie expirovaných cloudových certifikátov.
- Push cez TCP: Podporuje odoslanie certifikátu do konfigurovaného externého cieľového koncového bodu; pri aktivácii cieľa alebo aktualizácii certifikátu sa push proces automaticky spustí prostredníctvom triggeru `anydb.invoke('/cert/push')`.

## Upozornenia a riešenie porúch

- Po vyčerpaní skúšok úlohy výdaja, pushu alebo denného upratovania sa záznam zapíše do `ops.err_log` a prostredníctvom triggeru `anydb.invoke('/cert/alert')` sa spustí funkcia upozornenia na odoslanie notifikácie.
- Ak je funkcia dočasne nedostupná, registrovaná pravidelná skenovacia úloha `cert-scan` automaticky prevezme čakajúce úlohy po obnovení dostupnosti funkcie.
- Zápisy o zlyhaniach súvisiacich s samotným doručením prostredníctvom triggerov alebo o vybití poistky proti slučkám sa dajú skontrolovať podľa [Vyvolanie funkcie triggerom](../fn/trigger.md) v `anydb.trigger_error`.

## Ďalšie kroky

- [Aktivácia a nasadenie](./provision.md): Preskúste kroky nasadenia tabuľky stavu certifikátov, triggerov a pravidelných úloh.
- [Aktivácia e-mailu a overenie domény](../mail/provision.md): Použite automaticky pripravené certifikáty domény na aktiváciu šifrovaného odosielania a prijímania e-mailov.
