# Karštas kraunimas ir stūmimas į kelis galus

Užbaigus liukšto išdavimą ar atnaujinimą, AnyDB automatiškai paskirsto liukštus į vidines tarnybas ir išorinius periferinius mazgus, išvengiant rankinio privatų raktų kopijavimo ar gamybos procesų perkrovimo.

## Nulinio perkrovimo sąveika su el. pašto tarnyba

AnyDB el. pašto tarnyba (`465` neeksplizitas TLS ir `587` eksplizitas STARTTLS) tiesiogiai skaito šifruotai saugomus liukštus ir privačius raktus iš sistemos lentelės `anydb.tls_cert_store`:

- Liukštų automatizavimo procesui užbaigus išdavimą ar atnaujinimą, naujausias liukštas užrašomas į `anydb.tls_cert_store`.
- El. pašto tarnyba, aptikusi liukšto versijos atnaujinimą, automatiškai atlieka karštąjį kraunimą – gamybos ryšiai nenukertami ir proceso perkrovimo nereikia.
- Jei reikia rankiniu būdu arba iš išorinės surinkimo linijos užrašyti liukštą, galima iškviekti valdymo prievado API `POST /api/v1/tls-cert/upsert` (vėlesniuose versijose bus pateikta ir šifruota SQL funkcija, žr. [Valdymo plokštelės funkcijos ir žetonai](../deploy/control.md)).

## Sklandžiosios CDN siejimas ir TCP stūmimas

- CDN siejimas: naujam ar atnaujintam liukštui triggeris visoms įjungtiems CDN siejimams generuoja naujos kartos uždavinį, palaikomas „Alibaba Cloud CDN / ESA", „Cloudflare SaaS" ir „Tencent Cloud EdgeOne" automatinis liukštų sinchronizavimas bei kasdienis pasenusių sklandžiosiose aplinkose esančių liukštų valymas.
- TCP stūmimas: palaikomas liukštų stūmimas į konfigūruotą išorinį tikslinį galą; įjungus tikslą ar atnaujinus liukštą, stūmimo procesas automatiškai paleidžiamas per triggerį `anydb.invoke('/cert/push')`.

## Įspėjimai ir gedimų diagnostika

- Išdavimo, stūmimo ar kasdienio valymo uždaviui išsekus pakartojimams, įrašoma į `ops.err_log` ir per triggerį `anydb.invoke('/cert/alert')` paleidžiama įspėjimo funkcija, kuri siunčia pranešimą.
- Jei funkcija laikinai nepasiekiama, registruotas planinis skenavimo uždavys `cert-scan` po funkcijos atkūrimo automatiškai perima laukiančius uždavinius.
- Su paties triggerio pristatymu susijusius gedimo ar cirklinės kilpos apsaugos užrašus galima peržiūrėti pagal [Triggerio funkcijos paleidimas](../fn/trigger.md) – `anydb.trigger_error`.

## Kitas žingsnis

- [Įkūrimas ir diegimas](./provision.md): peržiūrėti liukštų būsenos lentelės, triggerio ir planinių uždavinių diegimo žingsnius.
- [El. pašto įkūrimas ir domenų patikrinimas](../mail/provision.md): naudoti jau automatiškai paruoštus domenų liukštus ir įjungti šifruotą el. laiškų siuntimą bei gavimą.
