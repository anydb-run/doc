# Runtime delle funzioni e servizi di estensione

Sopra la base di archiviazione di oggetti e database relazionali, AnyDB integra nello stesso processo un runtime per funzioni serverless, attività programmate distribuite, nonché le infrastrutture di comunicazione e dominio tipiche del backend dei siti web.

## Livello del runtime per funzioni serverless

Integra il motore open source di Cloudflare [workerd](https://github.com/cloudflare/workerd) come runtime per funzioni serverless, supportando l'esecuzione diretta di codice JavaScript e WebAssembly, consentendo a agenti e sviluppatori di distribuire la logica di business direttamente accanto ai dati.

- Connessione diretta nello stesso processo a database, archiviazione di oggetti e email:

  Le funzioni operano all'interno dello stesso sistema di servizio di AnyDB e, tramite binding integrati, consentono l'accesso diretto ai database dell'organizzazione (sola lettura o lettura/scrittura), ai bucket di archiviazione di oggetti e alle capacità di invio email.

  Il codice di business non deve più assemblare stringhe di connessione esterne e una serie di chiavi API di terze parti, eliminando inoltre il ritardo aggiuntivo legato al transito attraverso gateway di rete esterni.

  Fornisce inoltre gestione delle chiavi di crittografia, richieste `fetch` standard e controllo delle policy di rete in uscita.

- Pubblicazione atomica e attivazione di eventi transazionali:

  I pacchetti di codice vengono pubblicati e commutati atomicamente tramite manifesti di versione; al momento del deploy vengono sincronizzate automaticamente le configurazioni delle attività programmate collegate.

  Meccanismo di attivazione degli eventi basato su outbox transazionale del database: durante la scrittura dei dati, gli eventi di attivazione vengono registrati nella stessa transazione, garantendo la stretta coerenza tra commit dei dati e attivazione della funzione; in caso di fallimento della consegna, il retry avviene automaticamente con backoff esponenziale.

- Isolamento multi-tenant e salvaguardie delle risorse:

  Esecuzione in sandbox isolate V8, con controllo del numero di istanze concorrenti per core e limiti di memoria per singola istanza (predefinito 64 MB) e di timeout per esecuzione (predefinito 30 secondi), per impedire a script anomali di saturare il nodo.

## Livello delle attività programmate

Livello di scheduling unificato basato su un'infrastruttura key-value distribuita: un singolo motore copre simultaneamente le attività periodiche del database e il risveglio programmato delle funzioni serverless, senza necessità di deploy separato di un sistema di scheduling esterno.

- Compatibilità con `pg_cron` e scheduling cross-servizio:

  Compatibilità nativa con `pg_cron` 1.6 a livello di database: gestione di attività periodiche e programmazioni one-shot tramite SQL standard, con possibilità di consultare lo storico delle esecuzioni.

  Lo stesso motore di scheduling può attivare direttamente, secondo piano, funzioni serverless o flussi di eventi, ideale per la pulizia periodica dei dati, la generazione programmata di report aggregati e il risveglio schedulato degli agenti.

- Prevenzione distribuita di esecuzioni duplicate e auto-ripristino:

  Lo stato di scheduling viene persistito in uno storage key-value distribuito sharded; il riconoscimento delle esecuzioni avviene tramite fence di epoca dello shard e lease del task (predefinito 30 secondi).

  Ogni task scaduto viene reclamato una sola volta dal nodo primario legittimo nel medesimo istante; se il nodo in esecuzione va down a metà ciclo, al rilascio del lease un altro nodo assume automaticamente il controllo, garantendo né esecuzioni omesse né duplicazioni.

- Risveglio event-driven e controllo della concorrenza:

  Il loop di scheduling si addormenta e si risveglia con precisione sull'ora di scadenza più prossima, rispondendo immediatamente alla scrittura di nuovi task o al failover dello shard, evitando il consumo di CPU da polling vuoto ad alta frequenza; contemporaneamente è limitato il numero massimo di operazioni concorrenti per nodo, per impedire che una raffica di trigger saturi i servizi a valle.

## Email, certificati e risoluzione dei domini

Per lo scenario di «portare online un sito web completo con un solo comando», è possibile attivare on-demand le infrastrutture di rete e comunicazione tipiche del backend di un sito, condividendo lo stesso sistema di archiviazione e di autorizzazioni multi-tenant:

- Servizio email: attivazione on-demand delle funzionalità di ricezione in ingresso e invio in uscita, con integrazione per l'elaborazione delle email tramite funzioni serverless.
- Automazione dei certificati: validazione centralizzata, archiviazione e distribuzione dei certificati TLS dei domini, semplificando la gestione HTTPS multi-dominio.
- Risoluzione autoritativa dei domini: servizio DNS autoritativo UDP/TCP integrato, che insieme a database e object storage consente l'hosting completo del sito in un'unica soluzione.

## Prossimi passi

- [Panoramica dell'architettura](./overview.md): revisione della struttura a livelli, della governance multi-tenant e dei meccanismi di integrazione tra i livelli.
- [Ambiente di sviluppo](../deploy/dev.md): avvio rapido di un nodo singolo con Docker.
- [Riferimento configurazioni](../deploy/config.md): istruzioni di configurazione per `worker.nt`, `cron.nt`, `mail.nt` e `dns.nt`.
- [Attivazione e deploy del runtime delle funzioni](../fn/provision.md): pubblicazione delle funzioni, configurazione delle espressioni di scheduling e gestione delle chiavi.
- [Risoluzione dei domini](../dns/provision.md): zone autoritative, record e record di sintesi dinamica.
- [Automazione dei certificati](../cert/provision.md): emissione e rinnovo automatici con hot-reload senza riavvio.
- [Servizio email](../mail/provision.md): attivazione del servizio email, verifica del dominio e configurazione degli account di routing.
