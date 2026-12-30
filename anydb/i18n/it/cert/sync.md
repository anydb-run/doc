# Caricamento a caldo e invio multi-nodo

Dopo l'emissione o il rinnovo del certificato, AnyDB distribuisce automaticamente il certificato ai servizi interni e ai nodi edge esterni, evitando il copia manuale della chiave privata o il riavvio dei processi in produzione.

## Interazione a zero riavvii con il servizio email

Il servizio email di AnyDB (TLS implicito su `465` e STARTTLS esplicito su `587`) legge direttamente dalla tabella di sistema `anydb.tls_cert_store` i certificati e le chiavi private archiviati in forma cifrata:

- Dopo che il flusso automatizzato dei certificati completa l'emissione o il rinnovo, il certificato più recente viene scritto in `anydb.tls_cert_store`.
- Rilevato l'aggiornamento della versione del certificato, il servizio email esegue automaticamente il caricamento a caldo: le connessioni in produzione non vengono interrotte e non è necessario riavviare i processi.
- Per scrivere i certificati manualmente o tramite pipeline esterne, è possibile chiamare l'endpoint di gestione `POST /api/v1/tls-cert/upsert` (nelle versioni successive verranno messi a disposizione anche funzioni SQL cifrate, cfr. [Divisione del piano di controllo e token](../deploy/control.md)).

## Binding CDN cloud e invio TCP

- Binding CDN: all'aggiunta o all'aggiornamento di un certificato, il trigger genera attività di nuova generazione per tutti i binding CDN attivi, consentendo la sincronizzazione automatica dei certificati su Alibaba Cloud CDN / ESA, Cloudflare SaaS e Tencent EdgeOne, con pulizia giornaliera dei certificati cloud scaduti.
- Invio TCP: è possibile spingere i certificati verso endpoint esterni configurati; all'abilitazione di un obiettivo o all'aggiornamento di un certificato, il trigger `anydb.invoke('/cert/push')` avvia automaticamente il flusso di invio.

## Allerte e diagnostica

- Quando le retry delle attività di emissione, invio o pulizia giornaliera vengono esauste, l'evento viene registrato in `ops.err_log` e il trigger `anydb.invoke('/cert/alert')` attiva la funzione di allerta per inviare una notifica.
- Se la funzione è temporaneamente non disponibile, il task periodico registrato `cert-scan` rileverà automaticamente le attività pendenti una volta ripristinata la funzione.
- I record di errore o di interruzione anti-loop relativi alla consegna del trigger stesso sono consultabili in `anydb.trigger_error` come descritto in [Funzioni richiamate da trigger](../fn/trigger.md).

## Prossimi passi

- [Attivazione e deployment](./provision.md): rivedere i passaggi di deployment della tabella di stato dei certificati, dei trigger e dei task periodici.
- [Attivazione email e verifica dominio](../mail/provision.md): utilizzare il certificato del dominio già pronto per abilitare l'invio e la ricezione cifrati.
