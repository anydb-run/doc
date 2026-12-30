# Varma ŝargado kaj plurfinara sendado

Post la eldono aŭ renovado de certifikato, AnyDB aŭtomate distribuas ĝin al internaj servoj kaj eksteraj randonodoj, evitante manan kopiadon de privataj ŝlosiloj aŭ relanĉon de produktaj procezoj.

## Kuniago kun la poŝtservo sen relanĉo

La poŝtservo de AnyDB (`465` implika TLS kaj `587` eksplicita STARTTLS) rekte legas la ĉifre storigitajn certifikatojn kaj privatajn ŝlosilojn el la sistematabelo `anydb.tls_cert_store`:

- Post kiam la aŭtomatiga certifikatfluo finis la eldonon aŭ renovadon, la plejnova certifikato estas skribita en `anydb.tls_cert_store`.
- La poŝtservo, detektante ĝisdatigon de la certifikata versio, aŭtomate varme ŝargas; produktaj konektoj bezonas nenan interrompon, kaj procezoj ne bezonas relanĉon.
- Se certifikatoj devas esti skribitaj mane aŭ per eksteraj procezuraj linioj, oni ankaŭ povas voki la admininterfacon `POST /api/v1/tls-cert/upsert` (pliaj versioj samtempe provos ĉifritajn SQL-funkciojn, vidu [Kontrolplana divido kaj tokenoj](../deploy/control.md)).

## Nuba CDN-ligado kaj TCP-sendado

- CDN-ligado: Ĉe nova aŭ ĝisdatigita certifikato, ekigilo generas novgeneraciajn taskojn por ĉiuj aktivaj CDN-ligadoj, apogante aŭtomatan sinkronigon de certifikatoj kaj ĉiutagan purigon de eksvalidaj nubaj certifikatoj por Aliyun CDN / ESA, Cloudflare SaaS kaj Tengxun EdgeOne.
- TCP-sendado: Subtenatas sendado de certifikatoj al konfiguritaj eksteraj celaj finpunktoj; ĉe aktivigo de celo aŭ ĝisdatigo de certifikato, la ekigilo `anydb.invoke('/cert/push')` aŭtomate vekas la sendofluon.

## Alertoj kaj defekta esploro

- Post eluzo de ĉiuj ripetprovoj por la eldono, sendado aŭ la ĉiutaga purigtasko, la eraro skribiĝas en `ops.err_log` kaj la ekigilo `anydb.invoke('/cert/alert')` vekas la avertan funkcion por sendi sciigon.
- Se la funkcio estas provizore nehavebla, la registrita regula skanta tasko `cert-scan` aŭtomate rezerve prenos la atendantajn taskojn post la resaniĝo de la funkcio.
- Fiaskoj aŭ anticeklaj fuŝaŭtaj registroj, rilataj al la ekigila sendado mem, povas esti konsultataj laŭ [Ekigilo vokanta funkcion](../fn/trigger.md) en `anydb.trigger_error`.

## Sekvanta paŝo

- [Disponigo kaj instalo](./provision.md): Revidu la etabajn paŝojn por la certifikata statatabelo, ekigiloj kaj planitaj taskoj.
- [Poŝta disponigo kaj domajna verifiko](../mail/provision.md): Uzu la aŭtomate pretan domajan certifikaton por aktivigi ĉifritan sendadon kaj ricevadon.
