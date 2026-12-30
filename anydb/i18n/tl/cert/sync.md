# Hot reload at multi-endpoint push

Pagkatapos ma-issue o ma-renew ang sertipiko, awtomatikong ididistrib ng AnyDB ang sertipiko sa mga internal na serbisyo at external edge node, upang maiwasan ang manual na pagcopy ng private key o pag-restart ng mga live na proseso.

## Zero-restart na pagkakabit sa email service

Ang email service ng AnyDB (implicit TLS sa `465` at explicit STARTTLS sa `587`) ay direktang bumabasa mula sa system table na `anydb.tls_cert_store` ang encrypted at na-imbak na sertipiko at private key:

- Pagkatapos matapos ang sertipiko automation flow sa pag-issue o pag-renew, isinusulat ang pinakabagong sertipiko sa `anydb.tls_cert_store`.
- Kapag nakikilala ng email service na may bagong bersyon ng sertipiko, awtomatikong nagtataguyod ng hot reload—hindi kailangang huwagin ang live na koneksyon, at hindi kailangang i-restart ang proseso.
- Kung kailangang manual o sa pamagitan ng external pipeline ang pag-write ng sertipiko, maaaring tawagin ang admin port interface na `POST /api/v1/tls-cert/upsert` (sa mga susunod na bersyon, mag-aalok din ng encrypted SQL function; tingnan ang [Paghihiwalay ng control plane at token](../deploy/control.md)).

## CDN binding at TCP push sa cloud

- CDN binding: Kapag may bagong sertipiko o update, ang trigger ay gumagawa ng bagong task sa lahat ng naka-enable na CDN binding, na sumusuporta sa awtomatikong pag-sync ng sertipiko at pang-araw-araw na paglilinis ng expired na cloud sertipiko sa Alibaba Cloud CDN / ESA, Cloudflare SaaS, at Tencent Cloud EdgeOne.
- TCP push: Sinusuportahan ang pag-push ng sertipiko sa configured external target endpoint; kapag naka-enable ang target o may update ng sertipiko, awtomatikong nililipat ang push flow gamit ang trigger na `anydb.invoke('/cert/push')`.

## Mga alert at troubleshooting

- Pagkatapos maubos ang mga retry sa mga issue, push, o pang-araw-araw na cleanup task, isinagsulat sa `ops.err_log` at tinitipon ang alert function gamit ang trigger na `anydb.invoke('/cert/alert')` upang magpadala ng abiso.
- Kung panandaliang hindi available ang function, ang narehistro na scheduled scan task na `cert-scan` ay awtomatikong magtutugon bilang fallback para sa mga pending na task pagkatapos mibalik ang function.
- Ang mga pagkabigo o circuit breaker log na may kaugnayan sa trigger delivery mismo ay maaaring suriin sa `anydb.trigger_error` batay sa [Trigger function calls](../fn/trigger.md).

## Susunod na hakbang

- [Pagbukas at deploy](./provision.md): Balikan ang mga hakbang sa pag-deploy ng certificate status table, trigger, at scheduled task.
- [Pagbukas ng email at domain verification](../mail/provision.md): Gumamit ng auto-ready na domain sertipiko upang i-enable ang encrypted na pagpadala at pagresibe ng email.
