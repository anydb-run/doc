# Attivazione e deployment

Il modulo di automazione dei certificati di AnyDB si basa su «tabella di stato del database + trigger SQL + scansione periodica + runtime delle funzioni» per implementare l'emissione e il rinnovo automatici dell'intero flusso, scrivendo i certificati in `anydb.tls_cert_store` per il hot loading senza riavvio del servizio email e del database.

Il codice sorgente del modulo si trova in `proto/cert/`; lo stato del flusso è interamente persistito nelle tabelle del database, senza dipendenza dalla memoria per lo stato dei task: dopo il riavvio del processo il sistema si ripristina automaticamente.

## Componenti e dipendenze

- `pg_cron`: dopo aver abilitato `cron.nt`, si utilizzano task pianificati per sollecitare periodicamente la scansione completa (`worker:///cert/scan`).
- Runtime delle funzioni: abilitare `worker.nt`, distribuire la funzione di automazione dei certificati e associarla al database.
- Interfaccia DNS del dominio: supporta la lettura, scrittura e pulizia automatiche dei record `TXT` di verifica ACME `DNS-01` tramite le API DNS di Alibaba Cloud, Huawei Cloud e Tencent Cloud.

## Procedure di deployment

1. Importare nel database di destinazione gli script di inizializzazione sotto `proto/cert/sql/` (creazione tabelle, funzioni di stato, trigger e task di scansione periodica).
   - I trigger invocano le funzioni tramite `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`; per i dettagli consultare [Trigger che invocano funzioni](../fn/trigger.md).
   - Lo script di pianificazione `50_cron.sql` registra il task di scansione ogni minuto:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Distribuire la funzione di automazione dei certificati (`proto/cert/package/worker/`), assicurarsi che il percorso utilizzato da `anydb.invoke` sia mappato allo stesso entry point della funzione e configurare le chiavi della funzione secondo [Attivazione e deployment](../fn/provision.md) (le credenziali del cloud DNS e la chiave dell'account ACME sono archiviate con crittografia a inviluppo, non inserite nel pacchetto di codice).
3. Registrare nella tabella di stato `cert.*` i domini che richiedono gestione automatica dei certificati e i corrispondenti account DNS.

`proto/cert/deploy.js` incapsula le procedure di import SQL e distribuzione delle funzioni descritte sopra e può essere utilizzato direttamente come punto di ingresso per il deployment automatico.

## State machine di emissione e pulizia

- Emissione del certificato: procede in sequenza con la creazione dell'ordine, l'attesa dell'effettivazione della sfida DNS, il polling dell'ordine ACME, l'invio del CSR e il salvataggio del certificato; in caso di errore si attiva un backoff esponenziale e, esauriti i tentativi, viene scritto su `ops.err_log` e scattata la funzione di allarme.
- Pulizia delle sfide DNS: alla scadenza del record di verifica, questo entra automaticamente nella coda di pulizia; prima di modificare il DNS si verifica il record di appartenenza per evitare la rimozione accidentale di record `TXT` non gestiti da questo sistema.

## Passaggi successivi

- [Hot loading e push multi-target](./sync.md): scoprire come i certificati vengono caricati a caldo nel servizio email e spinti a CDN cloud o destinazioni TCP.
- [Attivazione email e verifica del dominio](../mail/provision.md): riutilizzare nel servizio email i certificati TLS già emessi automaticamente.
