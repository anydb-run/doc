# Aktiveerimine ja rakendamine

AnyDB sertifikaatide automatsiooni moodul põhineb «andmebaasi olekuteabel + SQL triglid + perioodiline skaneerimine + funktsioonide ajutiitaja» ning võimaldab sertifikaatide automaatset väljastamist ja uuendamist kogu voolu vältel, kirjutades sertifikaadid tabelisse `anydb.tls_cert_store`, et meilisande teenus ja andmebaas saaksid neid taaselustuseta kuumlaadida.

Mooduli allikas asub kausta `proto/cert/` all; protsessi olek salvestatakse täielikult andmebaasi tabelitesse ning ei sõltu mälust ülesannete oleku hoidmiseks — pärast protsessi taasalustamist taastub see automaatselt.

## Koostis ja sõltuvused

- `pg_cron`: `cron.nt` lubamisel käivitatud perioodilised ülesanded ärkavad regulaarselt täisskaneerimise (`worker:///cert/scan`) äratamiseks.
- Funktsioonide ajutiitaja: lubage `worker.nt` ja rakendage sertifikaatide automatsiooni funktsioonid, sidudes need andmebaasiga.
- Domeeni DNS liides: toetab pilve-DNS API-d (Alibaba Cloud, Huawei Cloud, Tencent Cloud) kaudu ACME `DNS-01` kontrolli `TXT` salvestiste automaatset lugemist, kirjutamist ja puhastamist.

## Rakendamise sammud

1. Importige sihtrandmebaasi `proto/cert/sql/` asuvad algusskriptid (tabelite loomine, olekufunktsioonid, triglid ja perioodilise skaneerimise ülesanded).
   - Triglid ärkavad funktsioone kutsude `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` ja `anydb.invoke('/cert/alert')` kaudu; üksikasjalisemalt vt [Triglite funktsioonide kutsumine](../fn/trigger.md).
   - Perioodilise ülesande skript `50_cron.sql` registreerib igaminutilise skaneerimise ülesande:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Rakendage sertifikaatide automatsiooni funktsioonid (kaustas `proto/cert/package/worker/`), veenduge, et `anydb.invoke` kasutatav tee viib samale funktsiooni sissepääsule, ja konfigureerige funktsioonide võtmed vastavalt [Aktiveerimine ja rakendamine](../fn/provision.md) (pilve-DNS usaldusandmed ja ACME konto võtmed salvestatakse kübarakrüptsüütemaga ning ei kirjuta koodipakki).
3. Registreerige `cert.*` olekuteabel domeenid, mille sertifikaate tuleb automaatselt hallata, ning nendega seotud DNS kontod.

`proto/cert/deploy.js` sisaldab juba mainitud SQL importi ja funktsioonide rakendamise protsessi ning saab kasutada otse automaatse rakendamise sissepääsuna.

## Sertifikaadi väljastamise ja puhastuse olekumasin

- Sertifikaadi väljastamine: käib läbi uue tellimuse loomise, ootamise kuni DNS väljakutse jõustub, ACME tellimuse jälgimise, CSR esitamise ja sertifikaadi salvestamise; ebaõnnestumisel rakendatakse eksponentsiaalset tagasitõmbumist ning pärast korduste ammendamist kirjutatakse sisse `ops.err_log` ja käivitatakse hoiatuse funktsioon.
- DNS väljakutse puhastamine: kontrollimissalvestised lähevad automaatselt puhastusjärjekorda, kui nende kehtivusaeg on möödas; enne DNS muutmist kinnitage esmalt omandussalvestisi, et vältida `TXT` salvestiste valesti kustutamist, mida see süsteem ei halle.

## Järgmised sammud

- [Kuumlaadimine ja mitme sihtadele edastamine](./sync.md): õppige, kuidas sertifikaate kuumlaaditakse meilisande teenusesse ja edastatakse pilve CDN-ile või TCP sihtadele.
- [Meilisande aktiveerimine ja domeeni kinnitamine](../mail/provision.md): kasutage meilisande teenuses juba automaatselt väljastatud TLS sertifikaate taaskasutamiseks.
