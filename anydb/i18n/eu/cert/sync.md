# Karga bera eta zenbait muturrera bultzaketa

Zertifikatuak emititu edo berritzen amaitu ondoren, AnyDBk zertifikatuak automatikoki banatzen ditu barne-zerbitzuetara eta kanpoko ertz-nodoetara, giltza pribatuak eskuz kopiatzea edo lineako prozesuak berrabiaraztea saihesteko.

## Posta zerbitzuarekin berrabiarazkerik gabeko lotura

AnyDB posta zerbitzuak (`465` TLS inplizitua eta `587` STARTTLS esplizitua) zuzenean irakurtzen ditu zifratuta gordetako zertifikatuak eta giltza pribatuak sistemako taulatik (`anydb.tls_cert_store`):

- Zertifikatu automatizazio-erroelek emititzea edo berritzea amaitu ondoren, azkeneko zertifikatua `anydb.tls_cert_store`-ra idazten du.
- Posta zerbitzuek zertifikatu-bertsioa eguneratuta detektatu ondoren, automatikoki karga bera egiten dute; lineako konektuen etena ez da beharrezkoa, ezta prozesuak berrabiaraztea ere.
- Zertifikatuak eskuz edo kanpoko pipeline bidez idazteko, kudeaketa-portuko interfazera deitu dezakezu `POST /api/v1/tls-cert/upsert` (hurrengo bertsioetan zifratu SQL funtzioa ere eskainiko da; xehaztasunez, ikusi [Kudeaketa-planoaren banaketa eta tokenak](../deploy/control.md)).

## Hodeiko CDN lotura eta TCP bultzaketa

- CDN lotura: Zertifikatu berri bat gehituta edo eguneratuta denean, trigger-ak gaitutako CDN lotura guztientzat belaunaldi berriko zereginak sortzen ditu; Aliyun CDN / ESA, Cloudflare SaaS eta Tencent Cloud EdgeOne zertifikatuak automatikoki sinkronizatu eta egunero hodeiko zertifikatu agortuak garbitzen ditu.
- TCP bultzaketa: Zertifikatuak konfiguratutako kanpoko helburu-puntutara bultzatzea onartzen du; helburu bat gaituta edo zertifikatua eguneratuta denean, `anydb.invoke('/cert/push')` trigger bidez automatikoki habiarazten da bultzaketa-prozesua.

## Alertak eta arazoak diagnostikatzea

- Emititzea, bultzaketa edo eguneko garbiketa zereginen berriro-saioak agortu ondoren, `ops.err_log`-ra idazten du eta `anydb.invoke('/cert/alert')` trigger bidez alerta-funtzioa habiarazten du jakinarazpenak bidaltzeko.
- Funtzioa behin-behinez erabilgarri gabe badago, aurrez erregistratutako `cert-scan` mihisein zereginak funtzioa berreskuratu ondoren automatikoki hartuko ditu itxaron-egonda zereginak, berretze gisa.
- Trigger-enbiduraren berarekin lotutako hutsak edo antizirkulu fusuen erregistroak, [Triggerrek funtzioak deitzea](../fn/trigger.md) jarraian `anydb.trigger_error` taulan biltau daitezke.

## Hurrengo urratsak

- [Aktibazioa eta hedapena](./provision.md): Zertifikatu-egoera taulen, triggeren eta ordenatutako zereginen hedapen-urratsak berrikusi.
- [Posta aktibazioa eta domeinu-berrikuspena](../mail/provision.md): Automatiko gela prest dauden domeinu-zertifikatuak erabil zifratu mezu-bidalketak eta mezu-jasoak gaitu.
