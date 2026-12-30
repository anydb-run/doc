# Càrrega en calent i enviament a múltiples destinacions

Un cop completada la signatura o renovació del certificat, AnyDB distribueix automàticament el certificat als serveis interns i als nodes de vora externs, evitant la còpia manual de claus privades o la reiniciació de processos en producció.

## Integració sense reinici amb el servei de correu electrònic

El servei de correu electrònic d'AnyDB (`465` TLS implícit i `587` STARTTLS explícit) llegeix directament de la taula de sistema `anydb.tls_cert_store` els certificats i claus privades emmagatzemats de forma xifrada:

- Un cop el flux d'automatització de certificats completa la signatura o renovació, s'escriu el certificat més recent a `anydb.tls_cert_store`.
- Quan el servei de correu electrònic detecta una actualització de la versió del certificat, realitza una càrrega en calent automàtica; les connexions en producció no s'interrumpeixen ni cal reiniciar el procés.
- Si cal escriure certificats manualment o des d'un flux de treball extern, també es pot cridar la interfície del port d'administració `POST /api/v1/tls-cert/upsert` (les versions futures proporcionaran també una funció SQL xifrada, vegeu [Divisió de responsabilitats del pla de control i tokens](../deploy/control.md)).

## Vincle amb CDN en el núvol i enviament per TCP

- Vincle amb CDN: quan s'afegeix o s'actualitza un certificat, el disparador genera tasques de nova generació per a tots els vincles CDN activats, amb suport per a la sincronització automàtica de certificats i la neteja diària de certificats caducats al núvol en Alibaba Cloud CDN / ESA, Cloudflare SaaS i Tencent Cloud EdgeOne.
- Enviament per TCP: es pot enviar el certificat als punts finals externs configurats; en activar un punt final o en actualitzar el certificat, el disparador `anydb.invoke('/cert/push')` desperta automàticament el flux d'enviament.

## Alertes i resolució d'incidències

- Quan s'agota el nombre de reintents en les tasques de signatura, enviament o neteja diària, s'escriu a `ops.err_log` i el disparador `anydb.invoke('/cert/alert')` desperta la funció d'alertes per enviar la notificació.
- Si la funció no és temporalment disponible, la tasca de escaneig programat ja registrada `cert-scan` assumirà automàticament com a recobrament les tasques pendents un cop la funció es recuperi.
- Els fallits relacionats amb el propi lliurament del disparador o les entrades de fusible contra bucles es poden consultar a `anydb.trigger_error` segons [Funcions cridades per disparadors](../fn/trigger.md).

## Següents passos

- [Activació i desplegament](./provision.md): repasseu els passos de desplegament de la taula d'estat dels certificats, els disparadors i les tasques programades.
- [Activació del correu i verificació del domini](../mail/provision.md): utilitzeu el certificat de domini ja preparat automàticament per activar l'enviament i la rebuda de correu xifrat.
