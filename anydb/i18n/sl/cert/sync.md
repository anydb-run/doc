# Vroče nalaganje in potiskanje na več končnih točk

Ko se izdajanje ali podaljšanje certifikata konča, AnyDB samodejno razpolni certifikat med notranjimi storitvami in zunanjimi robnimi vozli, s čimer se izogiba ročnemu kopiranju zasebnih ključev ali ponovnemu zagonu produkcijskih procesov.

## Koordinacija z e-poštno storitvijo brez ponovnega zagona

Storitev e-pošte v AnyDB (implicitni TLS na `465` in eksplicitni STARTTLS na `587`) neposredno bere šifrirano shranjene certifikate in zasebne ključe iz sistemske tabele `anydb.tls_cert_store`:

- Ko postopek samodejnega upravljanja certifikatov zaključi izdajanje ali podaljšanje, v tabelo `anydb.tls_cert_store` zapiše najnovejši certifikat.
- Poštovalna storitev ob zaznavi posodobitve različice certifikata samodejno izvede vroče nalaganje – povezave v živo se ne prekinjajo in ponovni zagon procesa ni potreben.
- Če je treba certifikate ročno ali prek zunanje cevovodne cevi zapisati, lahko pokličete upravljanjski vmesnik `POST /api/v1/tls-cert/upsert` (v prihodnjih različicah bo na voljo tudi šifrirana SQL funkcija, podrobnosti glejte v [Razdelitev nadzorskega ravnja in žetoni](../deploy/control.md)).

## Povezovanje s CDN v oblaku in TCP potisk

- Povezovanje s CDN: ko se certifikat doda ali posodobi, sprožilec za vse omogočene povezave s CDN ustvari naloge nove generacije; podprta je samodejna sinhronizacija certifikatov za Alibabo Cloud CDN / ESA, Cloudflare SaaS in Tencent Cloud EdgeOne ter dnevno čiščenje poteklih certifikatov v oblaku.
- TCP potisk: podprto potiskanje certifikatov v konfigurirane zunanje ciljne končne točke; ob omogočitvi cilja ali posodobitvi certifikata sprožilec `anydb.invoke('/cert/push')` samodejno zbudi tok potiskanja.

## Opozorila in odprava napak

- Ko se izčrpajo ponovni poskusi nalog za izdajo, potisk ali dnevno čiščenje, se zapis vnesе v `ops.err_log`, prek sprožilca `anydb.invoke('/cert/alert')` pa se zbudi funkcija opozorila za pošiljanje obvestila.
- Če funkcija začasno ni na voljo, se registrirana redna naloga za preskanje `cert-scan` po obnovi funkcije samodejno prevzame naloge v čakanju kot rezerva.
- Napaki ali zapisi zavarovanja pred zanko, povezani s samim dostavjanjem sprožilca, so na voljo za vpraševanje v `anydb.trigger_error` po postopku iz [Klic funkcije s sprožilcem](../fn/trigger.md).

## Naslednji koraki

- [Aktivacija in razporejanje](./provision.md): Ponovno preglejte korake razporejanja tabele stanja certifikatov, sprožilcev in rednih nalog.
- [Aktivacija pošte in preverjanje domene](../mail/provision.md): Z uporabo že samodejno pripravljenega certifikata domene omogočite šifrirano pošiljanje in sprejemanje sporočil.
