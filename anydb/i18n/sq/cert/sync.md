# Ngarkim i nxehtë dhe shtyerje te shumë sketa

Pas përfundimit të lëshimit ose rinovimit të certifikatës, AnyDB e përhap automatikisht certifikatën te shërbimet e brendshme dhe te nyjet e jashtme të sketit, duke evituar kopjimin manual të çelësit privat ose riinisimin e proceseve në prodhim.

## Bashkëpunim me shërbimin e postës pa riinisim

Shërbimi i postës elektronike AnyDB (TLS implicit `465` dhe STARTTLS eksplisit `587`) lexon direkt certifikatat dhe çelësit privatë të ruajtur me enkrimim nga tabela e sistemit `anydb.tls_cert_store`:

- Pas përfundimit të shënimit ose rinovimit nga rrjedha automatike e certifikatave, certifikata më e fundit shkruhet në `anydb.tls_cert_store`.
- Kur shërbimi i postës elektronike detekton përditësimin e versionit të certifikatës, e ngarkon automatikisht (hot-load), pa ndërprerje të lidhjeve aktive dhe pa riniizim të procesit.
- Nëse dëshironi të shkruani certifikata manualisht ose nga një pipeline i jashtëm, mund të thërrasni edhe ndërfaqen e portit administrator `POST /api/v1/tls-cert/upsert` (versionet e ardhshme do të ofrojnë paralelisht funksione SQL me enkrimim, shihni [Ndarja e detyrave në planin e kontrollit dhe letakat](../deploy/control.md)).

## Lidhja me CDN në cloud dhe shtyrja TCP

- Lidhja CDN: kur shtohet ose përditësohet një certifikatë, trigger-et generojnë detyra të reja për të gjitha lidhjet CDN aktive, duke mbështetur sinkronizimin automatik të certifikatave dhe pastrimin ditor të certifikatave të skaduara në cloud për Alibaba Cloud CDN / ESA, Cloudflare SaaS dhe Tencent Cloud EdgeOne.
- Shtyrja TCP: mbështetet shtyrja e certifikatave te endpoint-et e jashtme të konfiguruar; kur aktivizohet një objektiv ose përditësohet certifikata, procesi i shtyrjes ngritet automatikisht përmes trigger-it `anydb.invoke('/cert/push')`.

## Alarmet dhe diagnostikimi i gabimeve

- Pas mbarimit të përsëritjeve (retries) të detyrave të shënimit, shtyrjes ose pastrimit ditor, regjistrohen në `ops.err_log` dhe përmes trigger-it `anydb.invoke('/cert/alert')` ngritet funksioni i alarmit për të dërguar njoftimet.
- Nëse funksioni është përkohësisht i padisponueshëm, detyra e skanimit të programuar `cert-scan` do të marrë automatikisht përsipër detyrat e papërpunuara si fallback pasi funksioni të rikthehet.
- Dështimet ose regjistrimet e circuit breaker të lidhura me vetë dorëzimin e trigger-eve mund të kërkohen në `anydb.trigger_error` sipas [Thirrja e funksioneve nga trigger-et](../fn/trigger.md).

## Hapat tjetër

- [Aktivizimi dhe deployment-i](./provision.md): riktheni hapat e deployment-it për tabelën e gjendjes së certifikatave, trigger-et dhe detyrat e programuara.
- [Aktivizimi i postës dhe verifikimi i domenit](../mail/provision.md): përdorni certifikatën e domenit, e cila u aktivizua automatikisht, për të aktivizuar dërgimin dhe marrjen e enkriptuar.
