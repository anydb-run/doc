# Reîncărcare fierbinte și push către multiple destinații

După finalizarea emiterii sau a reînnoirii certificatului, AnyDB distribuie automat certificatul către serviciile interne și nodurile de margine externe, evitând copierea manuală a cheii private sau repornirea proceselor din mediul de producție.

## Integrare cu serviciul de poștă, fără repornire

Serviciul de poștă AnyDB (`465` TLS implicit și `587` STARTTLS explicit) citește direct din tabelul de sistem `anydb.tls_cert_store` certificatul și cheia privată, stocate în mod criptat:

- După finalizarea emiterii sau a reînnoirii de către fluxul automatizat de certificate, certificatul cel mai recent este scris în `anydb.tls_cert_store`.
- Serviciul de poștă detectează actualizarea versiunii certificatului și efectuează automat o reîncărcare fierbinte; conexiunile din mediul de producție nu sunt întrerupte și nu este necesară repornirea procesului.
- Pentru a scrie manual sau prin un pipeline extern certificate, se poate folosi interfața de pe portul de administrare `POST /api/v1/tls-cert/upsert` (în versiunile ulterioare se va oferi, în mod concomitent, o funcție SQL criptată; pentru detalii, vezi [Responsabilitățile planului de control și jetonele](../deploy/control.md)).

## Asocierea cu CDN-uri în cloud și push prin TCP

- Asociere CDN: la adăugarea sau actualizarea unui certificat, declanșatorul generează sarcini noi pentru toate asocierile CDN activate, permițând sincronizarea automată a certificatelor pentru Alibaba Cloud CDN / ESA, Cloudflare SaaS și Tencent Cloud EdgeOne, cu curățare zilnică a certificatelor expirate din cloud.
- Push TCP: se suportă trimiterea certificatelor către destinații externe configurate; la activarea unei destinații sau la actualizarea certificatului, procesul de push este pornit automat prin declanșatorul `anydb.invoke('/cert/push')`.

## Alarme și depanare

- În caz de epuizare a încercărilor pentru sarcinile de emitere, de push sau de curățare zilnică, se înregistrează în `ops.err_log` și se activează, prin declanșatorul `anydb.invoke('/cert/alert')`, funcția de alarmare pentru a trimite o notificare.
- Dacă funcția este temporar indisponibilă, sarcina de scanare planificată `cert-scan` preia automat, ca mecanism de rezervă, sarcinile aflate în așteptare după recuperarea funcției.
- Eșecurile sau înregistrările de protecție anti-bucloare și de circuit de siguranță asociate cu livrarea declanșatorului însuși pot fi consultate în `anydb.trigger_error`, așa cum este descris în [Funcții apelate de declanșatori](../fn/trigger.md).

## Următorii pași

- [Activare și implementare](./provision.md): revizuiește pașii de implementare ai tabelului de stare a certificatelor, a declanșatorilor și a sarcinilor planificate.
- [Activare poștă și verificare a domeniului](../mail/provision.md): activează trimiterea și primirea criptată a e-mailurilor utilizând certificatul de domeniu deja pregătit automat.
