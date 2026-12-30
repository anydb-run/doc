# Uključivanje i uvođenje

Modul za automatizaciju certifikata u AnyDB-u temelji se na „tablicama stanja baze podataka + SQL okidačima + periodičkom skeniranju + prostornoj okruženju za izvedbu funkcija" kako bi omogućio potpuno automatsko izdavanje i obnavljanje certifikata, a izdane certifikate upisuje u `anydb.tls_cert_store` radi vrućeg učitavanja u usluzi pošte i bazi podataka bez ponovnog pokretanja.

Izvorni kod modula nalazi se u `proto/cert/`; stanje procesa u potpunosti je trajno pohranjeno u tablicama baze podataka, bez oslanjanja na memoriju za spremanje stanja zadataka, pa se nakon ponovnog pokretanja procesa stanje automatski obnavlja.

## Sastav i ovisnosti

- `pg_cron`: nakon omogućivanja `cron.nt`, koristi se periodični zadatak za redovito buđenje punog skeniranja (`worker:///cert/scan`).
- Prostorno okruženje za izvedbu funkcija: omogućite `worker.nt`, postavite funkciju za automatizaciju certifikata i povežite je s bazom podataka.
- DNS sučelje za domene: podržava automatsko čitanje, pisanje i čišćenje ACME `DNS-01` provjere `TXT` zapisa putem cloud DNS API-ja Alibabe, Huaweija i Tencent-a.

## Koraci uvođenja

1. U ciljno bazu podataka uvezite početne skripte iz `proto/cert/sql/` (stvaranje tablica, funkcije stanja, okidači i periodični skenirajući zadatak).
   - Okidači buđenje funkcija putem `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; detalji u [Okidači pozivaju funkcije](../fn/trigger.md).
   - Skripta periodičnog zadatka `50_cron.sql` registrira skeniranje svakih minute:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Postavite funkciju za automatizaciju certifikata (`proto/cert/package/worker/`), osigurajte da putanja koju koristi `anydb.invoke` mapira na isti ulaz funkcije i, prema [Uključivanju i uvođenju](../fn/provision.md), konfigurirajte ključeve funkcije (cloud DNS vjerodajnice i ACME ključ računa pohranjuju se enkripcijom koveratice, ne upisuju se u paket koda).
3. U tablicama stanja `cert.*` registrirajte domene za koje je potrebno automatsko upravljanje certifikatima te pripadajuće DNS račune.

`proto/cert/deploy.js` već enkapsulira navedeni postupak uvoza SQL-a i postavljanja funkcija; može se izravno koristiti kao referenc za ulaznu točku automatskog uvođenja.

## Stanje stroja za izdavanje i čišćenje

- Izdavanje certifikata: redom prolazi kroz kreiranje porudžbine, čekanje da DNS izazov stupi na snagu, upit ACME porudžbine, slanje CSR-a i spremanje certifikata; u slučaju neuspjha prelazi u eksponencijalno povlačenje, a nakon iscrpljivanja ponovnih pokušaja upisuje se u `ops.err_log` i okida se funkcija upozorenja.
- Čišćenje DNS izazova: nakon isteka rokova zapis provjere automatski ulazi u red za čišćenje; prije promjene DNS-a prvo se provjerava zapisi o vlasništvu kako bi se izbjeglo slučajno brisanje `TXT` zapisa koje ne upravlja ovaj sustav.

## Sljedeći koraci

- [Vruće učitavanje i distribucija na više odredišta](./sync.md): saznajte kako se certifikati vruće učitavaju u uslugu pošte i distribuiraju na cloud CDN ili TCP odredišta.
- [Uključivanje pošte i provjera domene](../mail/provision.md): ponovno korištenje automatski izdanih TLS certifikata u usluzi pošte.
