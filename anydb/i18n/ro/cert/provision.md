# Activare și implementare

Modulul de automatizare a certificatelor din AnyDB se bazează pe «tabele de stare ale bazei de date + declanșatoare SQL + scanare programată + runtime pentru funcții» pentru a implementa emiterea și reînnoirea automată pe întregul flux, scriind certificatele în `anydb.tls_cert_store` pentru încărcare caldă fără restart a serviciului de e-mail și a bazei de date.

Codul sursă al modulului se află în `proto/cert/`; starea întregului flux este persistată integral în tabelele bazei de date, fără a depinde de memoria pentru starea task-urilor, astfel încât restartul procesului permite recuperarea automată.

## Componente și dependențe

- `pg_cron`: după activarea `cron.nt`, un task programat trezește periodic scanarea completă (`worker:///cert/scan`).
- Runtime pentru funcții: activați `worker.nt`, deployați funcțiile de automatizare a certificatelor și le legați de baza de date.
- Interfață DNS pentru domenii: permite citirea, scrierea și curățarea automată a înregistrărilor `TXT` pentru validarea ACME `DNS-01` prin API-urile de DNS cloud de la Alibaba Cloud, Huawei Cloud și Tencent Cloud.

## Pași de implementare

1. Importați în baza de date țintă scripturile de inițializare din `proto/cert/sql/` (crearea tabelor, funcții de stare, declanșatoare și task-uri de scanare programată).
   - Declanșatoarele trezesc funcțiile prin `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; pentru detalii, vezi [Declanșatoarele invocă funcții](../fn/trigger.md).
   - Scriptul de task programat `50_cron.sql` înregistrează un task de scanare pe minut:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Deployați funcțiile de automatizare a certificatelor (`proto/cert/package/worker/`), asigurați-vă că ruta folosită de `anydb.invoke` este mapată la aceeași intrare de funcție, și configurați cheile de funcție conform [Activare și implementare](../fn/provision.md) (credentialele de DNS cloud și cheile de cont ACME sunt stocate prin criptare cu anvelopă, nu sunt incluse în pachetul de cod).
3. Înregistrați în tabelele de stare `cert.*` domeniile pentru care certificatele trebuie administrate automat și conturile DNS corespunzătoare.

`proto/cert/deploy.js` încapsulează deja fluxul de import SQL și deployare a funcțiilor descris mai sus și poate fi folosit direct ca punct de intrare pentru implementarea automatizată.

## Mașină de stare pentru emitere și curățare

- Emiterea certificatelor: fluxul parcurse în secvență crearea comenzii, așteptarea intrării în vigoare a provocării DNS, interogarea periodică a comenzii ACME, trimiterea CSR-ului și salvarea certificatului; în caz de eșec, se activează retragerea exponențială, iar după epuizarea încercărilor se scrie în `ops.err_log` și se declanșează funcția de alertă.
- Curățarea provocărilor DNS: înregistrările de validare expirate intră automat în coada de curățare; înainte de a modifica DNS, se verifică înregistrarea de apartenență pentru a evita ștergerea accidentală a înregistrărilor `TXT` neadministrate de acest sistem.

## Pași următori

- [Reîncărcare dinamică și push multi-dispozitive](./sync.md): Aflați cum certificatele sunt reîncărcate dinamic în serviciul de e-mail și distribuite pe CDN-uri cloud sau pe ținte TCP.
- [Activare e-mail și validare domeniu](../mail/provision.md): Reutilizați în serviciul de e-mail certificatele TLS deja emise automat.
