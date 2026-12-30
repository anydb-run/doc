# anydb_usage

Le variazioni di tempo CPU e storage delle diverse organizzazioni vengono scritte in batch in TiKV. Le richieste front-end passano solo gli incrementi alla coda locale. I servizi PostgreSQL e Valkey utilizzano `UsageReceiver::into_metered`, scrivendo esclusivamente le voci di fatturazione e l'avanzamento dei commit. Le metriche diagnostiche quali ruoli di accesso, traffico di rete e conteggi di letture/scritture restano nella vista in memoria sul side di amministrazione.

## Riepilogo CPU per utente

Cumula i nanosecondi effettivi di CPU di thread per organizzazione, engine, istanza di database, ora UTC e numero di utente del database. Più connessioni, ruoli e nodi che utilizzano lo stesso numero di utente vengono aggregati. Organizzazioni, engine o istanze di database diverse con lo stesso numero rimangono indipendenti. Le richieste prive di un numero di utente associato sono riportate separatamente. Le richieste di sistema e i database di gestione dedicati non sono fatturati.

`TiKvUsageStore::cpu_usage` legge per `UsagePeriod` l'intervallo orario completo di un database, incluso il punto iniziale ed escluso il punto finale. In una singola lettura con paginazione per intervallo di chiavi vengono recuperati i nanosecondi cumulati di tutti gli utenti; `None` nel valore restituito indica utilizzo non attribuito. Il totale complessivo del database è la somma di tutti i dettagli, senza ulteriore memorizzazione né addebito a livello di database. La conversione delle unità avviene solo in fase di output: due istruzioni da 500 nanosecondi ciascuna equivalgono a 1 microsecondo.

`cpu_usage`, `storage_usage` e `database_usage` sono interfacce di riconciliazione a basso livello che utilizzano l'intervallo fornito dal chiamante. La pubblicazione delle fatture utilizza `confirmed_usage`, verificando al contempo l'avanzamento persistente.

## Riconciliazione dell'intero database

`TiKvUsageStore::database_usage` legge CPU e capacità dallo stesso snapshot di TiKV. La CPU legge solo l'intervallo specificato. La capacità legge la cronologia delle variazioni del database con paginazione per detentore e ora, e usa la variazione netta antecedente all'inizio del periodo per ricostruire il saldo. Tra una pagina e l'altra si conserva solo lo stato di calcolo del detentore corrente e le letture utente già aggregate.

Ad esempio, se il mese scorso sono stati scritti 24 byte e il primo giorno del mese corrente non vi sono state operazioni, l'occupazione giornaliera resta di 24 byte·giorno. La lettura in background calcola retroattivamente questo intervallo, senza necessità di scrivere registrazioni orarie per i database inattivi. Le variazioni storiche vengono inoltre utilizzate per ripristinare il saldo di inizio periodo e devono essere conservate integralmente fino all'introduzione delle registrazioni di trasferimento.

Il valore restituito distingue le voci di `Share` per numero di utente. La CPU è attribuita all'esecutore, la capacità al detentore. Le voci non attribuite sono riportate separatamente. Le letture di utilizzo non vengono scritte in TiKV: maggiore è il numero di variazioni storiche, maggiore è il numero di letture necessarie per il ricalcolo.

## Aggiornamento

- `UsageCollector::flush_in` restituisce il tempo residuo fino al prossimo commit. Un writer registrato in stato di inattività attende semplicemente il successivo orario UTC esatto, senza avviare timer separati per ciascuna organizzazione. Tutte le organizzazioni dello stesso collettore condividono una scadenza comune.
- I dettagli e l'avanzamento delle scritture di PostgreSQL si trovano in `<prefix>_pg`, quelli di Valkey in `<prefix>_valkey`. Le variazioni di ogni spazio di chiavi di destinazione sono ordinate per chiave e commit in blocchi. Al nuovo tentativo di un batch già commitato, i blocchi già completati vengono saltati. L'intervallo tra i tentativi è il minore tra il periodo configurato e 5 secondi; non è necessario attendere nuove richieste.
- In un deploy misto, PostgreSQL e Valkey aggregano separatamente l'utilizzo di tutti i worker. Entrambi condividono la vista di amministrazione ma registrano in modo indipendente l'avanzamento dei commit. La vista di amministrazione è esclusivamente a scopo di osservazione e non può essere riutilizzata per un nuovo addebito.

Quando la coda è piena, PostgreSQL ritenta prima della successiva misurazione. Se anche al nuovo tentativo la coda è ancora piena, le nuove istruzioni vengono rifiutate per evitare che un chiamante embedded aspetti all'interno dello stesso task che la coda si liberi. Quando Valkey cambia identità o database, la vecchia attribuzione viene mantenuta e la consegna avviene non appena la coda ha spazio disponibile. Il tempo di attesa non viene addebitato alla CPU. In caso di fallimento della persistenza e con i dettagli CPU in attesa di scrittura che raggiungono la soglia, il collettore sospende l'acquisizione di nuovi dati dalla coda e ri-commit seguendo il batch originale. Durante l'arresto di PostgreSQL, `finish_input` scarica i dati residui dalla coda prima del commit dell'ultimo batch. I tentativi di batch possono recuperare solo le record ancora ripristinabili; non è possibile recuperare dati in memoria non commitati prima di un'anomalia del processo.

## Scrittura solo delle variazioni di utilizzo dello storage

Ogni processo accumula in modo indipendente le variazioni locali di capacità. La CPU viene commit in batch ogni minuto per impostazione predefinita. Quando la variazione netta dello storage raggiunge 128 MB, il commit avviene al confine di minuto. Le altre variazioni attendono il successivo orario UTC esatto. I database senza variazioni non generano record. Un arresto normale, un aggiornamento esplicito o una pressione sulla capacità possono anticipare il commit.

## Deduplica multi-nodo

La deduplica vale solo per i tentativi dello stesso batch. Se due nodi consumano ciascuno 5 millisecondi, anche a parità di valore la somma è 10 millisecondi. Se due nodi aumentano ciascuno di 80 MB, le variazioni restano localmente sul rispettivo nodo e vengono commit al prossimo orario esatto, senza avviare interrogazioni tra nodi per verificare se la soglia di 128 MB è stata superata.

Se due nodi aumentano ciascuno di 128 MB, l'incremento complessivo è 256 MB. TiKV legge in batch, all'interno della stessa transazione, l'avanzamento dei commit e le righe di variazione, poi scrive in modo atomico dopo la fusione. In caso di timeout il tentativo riutilizza il numero di batch originale. I blocchi già commit vengono saltati; i blocchi in conflitto vengono riletti. Ogni writer deve avere un numero di nodo indipendente e una singola variazione di business viene affidata a un solo writer.

- La stima locale riprende la variazione netta riportata dalla sessione e la colloca nell'ora di raccolta. PostgreSQL stima temporaneamente i dati di riga; la cancellazione di un indice non dispone della dimensione completa dei valori originali. Per Valkey, la sovrascrittura di una stringa calcola la differenza netta in base alla lunghezza letta dalla transazione di scrittura; in un'impostazione batch di chiavi omonime viene conteggiato solo l'ultimo valore. La capacità di attribuzione incerta è riportata separatamente. Le variazioni già compensate prima del report della sessione non sono recuperabili.
- Quando è possibile acquisire ciascuna variazione, si usa `StorageBatch::record` per fornire il detentore, l'orario di commit e i byte prima e dopo la variazione. A conferma dell'ora derivata dalla sorgente si chiama `advance`, poi si chiama `flush` del collettore. Per un insieme di variazioni si seleziona una sola sorgente.
- `TiKvUsageStore::storage_usage` restituisce la capacità a fine periodo e i byte·ms cumulati sulla base della capacità di inizio periodo e degli intervalli orari completi confermati. L'interrogazione salta i periodi di inattività e calcola direttamente in base al saldo e all'intervallo. Se dopo un aumento di 100 MB la capacità viene azzerata dopo mezz'ora e entrambe le variazioni sono state riportate, il conteggio è 50 MB·ora.

## Verifica della completezza dei report

Ogni nodo di ogni engine riutilizza una riga di avanzamento dei commit. All'avvio del servizio si chiama `register_writer` per registrare in TiKV il timestamp del processo corrente. I worker ricevono richieste di business solo dopo il completamento della registrazione. I numeri di batch incrementano separatamente per spazio di chiavi di destinazione; in caso di riavvio non dipende dall'ordine di elaborazione di altri engine. Durante una rolling release, ogni writer concorrente deve avere un numero di nodo indipendente.

A ogni ora esatta, `flush_metered` elabora prima i dati già in coda; l'avanzamento viene aggiornato solo dopo il commit di tutti i blocchi. Anche se il nodo non ha consumo, si aggiorna comunque questa riga. Il collettore conferma in base agli incrementi consegnati. La CPU consegnata dopo la chiusura di un periodo viene attribuita all'ora non ancora chiusa; la stima della capacità viene contabilizzata al momento della raccolta. Non è possibile ripristinare variazioni non ancora consegnate o già compensate.

`source_progress` restituisce il numero di nodo e lo stato. L'ora è il valore di fine che non è incluso nell'intervallo già confermato.

- `Starting` indica che il numero di nodo è stato registrato e si sta verificando l'orario di conferma di ciascun nodo dell'engine. In questa fase non è possibile scrivere l'utilizzo. In caso di verifica non riuscita si può riprovare con lo stesso numero di nodo; non si creano lacune.
- `Active` indica che la scrittura è consentita. Dopo la disconnessione del nodo, l'avanzamento resta fermo all'ultima posizione confermata.
- `Closed` indica che l'arresto e l'invio del commit sono stati completati. In presenza di write-end attivi, non attendere i nodi già chiusi. Quando tutti i nodi sono chiusi, si legge al massimo l'ultimo confine orario confermato.
- `Gap` indica un passaggio anomalo del controllo, uno spegnimento senza drenaggio o la perdita di record di capacità. L'acquisizione può proseguire; un riavvio non elimina automaticamente il gap.
- `Unknown` indica la presenza di scritture non registrate. In assenza di qualsiasi record di registrazione o in presenza di una fonte sconosciuta, la conferma viene rifiutata.

`confirmed_usage` legge, all'interno dello stesso snapshot TiKV, l'intero insieme di nodi e l'uso per singolo database di tale motore. L'ora di conferma è il minimo tra i nodi attivi e quelli con mancata segnalazione. I nodi registrati possono solo vincolare tale ora, non dimostrare da soli un uso pari a zero. Un gap su un nodo impedisce a tutte le organizzazioni dello stesso motore di pubblicare i periodi successivi. In fase di verifica, controllare prima i numeri di nodo, i timestamp e i dettagli grezzi, preservare l'avanzamento degli invii, sospendere il calcolo dei periodi interessati. La riparazione del gap e la riconferma non sono ancora operative.

In questa revisione è stato modificato il formato binario dell'avanzamento degli invii. L'integrazione del prototipo utilizza uno spazio di chiavi di test vuoto. La lettura nel formato precedente genera un errore; non è possibile eliminare le righe di avanzamento e riavviare le vecchie batch.

I dati in memoria non ancora inviati, la raccolta duplicata dello stesso evento da parte di più nodi e il riavvio con numero di batch cambiato richiedono tutti la calibrazione upstream. I dati stimati non sono oggetto di calcolo diretto.

## Esempio di lettura

`examples/read_cpu.rs` illustra una lettura in background affidabile di un intervallo confermato. L'esempio legge solo spazi di chiavi esistenti e non crea risorse. Gli utenti a valle dovrebbero interrogare tramite l'interfaccia di fatturazione in sola lettura autorizzata, senza distribuire le credenziali TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

L'output elenca prima l'avanzamento dei nodi che iniziano con `source`, quindi ogni riga riporta in successione il numero di utente del database e i nanosecondi di CPU. Il numero di utente zero indica non attribuito. I numeri di ora partono dall'epoch Unix; il tempo di conferma nell'esempio deve essere sostituito con l'effettivo termine di segnalazione completa della fonte.
