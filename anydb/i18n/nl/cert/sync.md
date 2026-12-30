# Hotreload en push naar meerdere eindpunten

Nadat certificaten zijn uitgereikt of verlengd, distribueert AnyDB deze automatisch naar interne services en externe edge-knooppunten, zodat handmatig kopiëren van privésleutels of herstarten van productielopen wordt vermeden.

## Naadloze integratie met de mailservice, zonder herstart

De mailservice van AnyDB (`465` impliciete TLS en `587` expliciete STARTTLS) leest de versleuteld opgeslagen certificaten en privésleutels rechtstreeks uit de systabel `anydb.tls_cert_store`:

- Nadat de certificeringsautomatisering de uitreiking of verlenging heeft voltooid, wordt het nieuwste certificaat in `anydb.tls_cert_store` geschreven.
- De mailservice detecteert een certificaatversie-update en laadt automatisch op, zodat live-verbindingen niet worden onderbroken en geen herstart nodig is.
- Indien certificaten handmatig of via een externe pipeline moeten worden geschreven, kan de beheerport-interface `POST /api/v1/tls-cert/upsert` worden aangeroepen (in een latere versie wordt een versleutelde SQL-functie gelijktijdig aangeboden, zie [Taakverdeling en tokens van het control plane](../deploy/control.md)).

## Koppeling aan cloud-CDN en TCP-push

- CDN-koppeling: bij toevoeging of update van certificaten genereert de trigger voor alle actieve CDN-koppelingen nieuwe generatie-taken, met ondersteuning voor automatische certificatiesynchronisatie via Alibaba Cloud CDN / ESA, Cloudflare SaaS en Tencent Cloud EdgeOne, alsook dagelijkse opruiming van
- TCP-pusher: ondersteunt het doorsturen van certificaten naar geconfigureerde externe doelendpunten; bij het activeren van een doel of bij certificaatupdates wordt het pushproces automatisch geactiveerd via de trigger `anydb.invoke('/cert/push')`.

## Alerts en storingsdiagnose

- Wanneer de herpogingen voor uitgifte, push of dagelijkse opruimtaken zijn opgebruikt, wordt er een entry in `ops.err_log` geschreven en wordt de alertfunctie geactiveerd via de trigger `anydb.invoke('/cert/alert')` om een melding te versturen.
- Als de functie tijdelijk niet beschikbaar is, neemt de geregistreerde geplande scantak `cert-scan` automatisch de nog te verwerken taken over nadat de functie weer beschikbaar is.
- Fouten of circuit-breaker-records gerelateerd aan de triggerbezorging zelf kunnen worden opgevroeden in `anydb.trigger_error`, zoals beschreven in [Functies aangeroepen door triggers](../fn/trigger.md).

## Volgende stappen

- [Inrichting en implementatie](./provision.md): bekijk de implementatiestappen voor de certificaatstatus-tabel, triggers en geplande taken.
- [E-mailinrichting en domeinverificatie](../mail/provision.md): gebruik de automatisch gereedstaande domeincertificaten om versleutelde verzending en ontvangst te activeren.
