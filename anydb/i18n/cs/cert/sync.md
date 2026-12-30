# Horké načítání a distribuce na více cílů

Po dokončení vydaní či obnovení certifikátu AnyDB automaticky distribuе certifikáty do vnitřních služeb i externích edge uzlů, čímž předejde ručnímu kopírování privátního klíče nebo restartu produkčních procesů.

## Koordinace se službou e-mailu bez restartu

Služba e-mailu AnyDB (implizitní TLS na `465` a explicitní STARTTLS na `587`) čte šifrovaně uložené certifikáty a privátní klíče přímo z systémové tabulky `anydb.tls_cert_store`:

- Automatizovaný proces certifikátů po dokončení vydaní či obnovení zapíše nejnovější certifikát do `anydb.tls_cert_store`.
- Služba e-mailu po zjištění aktualizace verze certifikátu automaticky provede horké načítání – produkční spojení se neperušuje a restart procesu není potřeba.
- Pokud je třeba certifikát zapsat ručně nebo z externího pipeline, lze také volat rozhraní na správcovém portu `POST /api/v1/tls-cert/upsert` (v pozdějších verzích bude rovněž k dispozici šifrovaná SQL funkce, podrobněji viz [Rozdělení kontrolní roviny a tokény](../deploy/control.md)).

## Propojení cloudového CDN a push přes TCP

- Propojení CDN: Při novém přidání nebo aktualizaci certifikátu generuje trigger pro všechny aktivní CDN propojení úlohy nové generace; podporuje automatickou synchronizaci certifikátů pro Alibaba Cloud CDN / ESA, Cloudflare SaaS a Tencent Cloud EdgeOne a denní úklid expirovaných cloudových certifikátů.
- Push přes TCP: Podporuje push certifikátů do nakonfigurovaných externích cílových endpointů; při aktivaci cíle nebo aktualizaci certifikátu trigger `anydb.invoke('/cert/push')` automaticky spustí push proces.

## Výstrahy a diagnostika

- Po vyčerpání opakování při vydaní, pushu nebo denní úklidové úloze se záznam zapíše do `ops.err_log` a přes trigger `anydb.invoke('/cert/alert')` se spustí funkce pro výstrahu, která odešle upozornění.
- Pokud je funkce dočasně nedostupná, registrovaná pravidelná skenovací úloha `cert-scan` automaticky převezme jako záložní mechanismus zpracování čekajících úloh po obnovení funkce.
- Selhání související samotným doručováním triggeru nebo záznamy o spuštění pojistky proti smyčkám lze dohledat podle [Vyvolání funkcí triggerem](../fn/trigger.md) v tabulce `anydb.trigger_error`.

## Další kroky

- [Zapojení a nasazení](./provision.md): Přehled kroků nasazení tabulky stavu certifikátů, triggerů a pravidelných úloh.
- [Zapojení e-mailu a ověření domény](../mail/provision.md): Aktivace šifrovaného odesílání a přijímání pošty pomocí automaticky připraveného certifikátu domény.
