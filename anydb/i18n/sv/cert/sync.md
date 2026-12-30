# Hett laddning och push till flera änder

När utfärdande eller förlängning av ett certifikat är slutfört distribuerar AnyDB automatiskt certifikatet till interna tjänster och externa kantenod, vilket undviker manuell kopiering av privata nycklar eller omstart av produktionsprocesser.

## Noll omstart i samverkan med e-posttjänsten

AnyDBs e-posttjänst ( `465` implicit TLS och `587` explicit STARTTLS) läser direkt de krypterat lagrade certifikaten och privata nycklarna från systemtabellen `anydb.tls_cert_store`:

- När den automatiserade certifikatflödet har slutfört utfärdande eller förlängning skrivs det senaste certifikatet till `anydb.tls_cert_store`.
- E-posttjänsten upptäcker versionuppdatering av certifikatet och laddar den automatiskt in på nytt, utan att produktionsanslutningar behöver avbrytas eller att processen behöver startas om.
- För att manuellt eller via en extern pipeline skriva ett certifikat kan man även anropa administrationsgränssnittet `POST /api/v1/tls-cert/upsert` (framtida versioner kommer att tillhandahålla krypterade SQL-funktioner, se [Kontrollytans uppdelning och token](../deploy/control.md)).

## Cloud CDN-bindning och TCP-push

- CDN-bindning: När ett certifikat läggs till eller uppdateras genererar utlösaren nya uppgifter för alla aktiverade CDN-bindningar, med stöd för automatisk certifikatsynkronisering och daglig rensning av utgångna molncertifikat hos Alibaba Cloud CDN / ESA, Cloudflare SaaS och Tencent Cloud EdgeOne.
- TCP-push: Möjliggör push av certifikat till konfigurerade externa målendpunkter; när ett mål aktiveras eller ett certifikat uppdateras vaknar push-flödet automatiskt via utlösaren `anydb.invoke('/cert/push')`.

## Alertning och felsökning

- När retries för utfärdande, push eller daglig städning är uttömda skrivs en post till `ops.err_log` och utlösaren `anydb.invoke('/cert/alert')` vaknar för att sända en notifikation via alertfunktionen.
- Om funktionen tillfälligt är otillgänglig tar den registrerade schemalagda scanuppgiften `cert-scan` automatiskt över kvarvarande uppgifter som back-up när funktionen återställts.
- Fel eller ringförhindrande säkringsposteringar relaterade till själva utlösarens leverans kan slås upp i `anydb.trigger_error` enligt [Utlösare anropar funktion](../fn/trigger.md).

## Nästa steg

- [Påverknings- och implementeringsguide](./provision.md): Gå igenom stegen för att implementera certifikatstatustabellen, utlösare och schemalagda uppgifter.
- [E-postaktivering och domänverifiering](../mail/provision.md): Aktivera krypterad ut- och inkommande e-post med det automatiskt inställade domän-certifikatet.
