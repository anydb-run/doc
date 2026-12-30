# Livello del database relazionale

Sul livello di object storage, costruisce un database relazionale distribuito nativamente compatibile con PostgreSQL, bilancando la leggerezza del singolo nodo e la capacità di scaling orizzontale.

## Compatibilità con PostgreSQL

- Compatibilità nativa di protocollo ed ecosistema:

  Compatibile direttamente con il protocollo di rete PostgreSQL: si connette senza interruzione tramite `psql` e i driver esistenti di tutti i linguaggi, senza dover riscrivere il codice di business.

  Supporta transazioni complete, ottimizzazione delle query, alterazioni di tabella online e replica logica; oltre a funzionare come primary autonomo, può iscriversi a flussi di replica logica PostgreSQL già esistenti per backup, smistamento in sola lettura o migrazione graduale.

- Plugin integrati pronti all'uso:

  Abbiamo riscritto in Rust i seguenti plugin PostgreSQL più utilizzati, integrandoli direttamente nel motore: non è necessario installare librerie dinamiche esterne; basta eseguire `CREATE EXTENSION` per attivarli:

  - [pgvector](https://github.com/pgvector/pgvector): archiviazione vettoriale e ricerca per similarità, utilizzata per la memoria degli agenti e la ricerca semantica.
  - [pg_cron](https://github.com/citusdata/pg_cron): task schedulati integrati nel database, con esecuzione periodica di SQL tramite sintassi Cron standard.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): corrispondenza approssimativa e ricerca per similarità del testo basata su trigrammi.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funzioni di crittografia e decrittografia comunemente utilizzate, tra cui hash, cifratura e digest delle password.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generazione di UUID globalmente univoci in vari formati standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo di stringa insensibile a maiuscole e minuscole, comunemente utilizzato per indirizzi e-mail e nomi utente.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): rimozione dei segni diacritici dai caratteri multilingua, per facilitare una ricerca uniforme.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): calcola la distanza di modifica e l'approssimazione fonetica tra stringhe.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): archivia insiemi di coppie chiave-valore leggere all'interno di una singola colonna.

  Inoltre, il motore supporta nativamente la ricerca full-text in cinese e in altre lingue e offre un livello di compatibilità per estensioni C che consente di caricare plugin PostgreSQL esterni su richiesta.

## Motore key-value su object storage

- Motore distribuito orientato all'object storage (riferimento: [SlateDB](https://github.com/slatedb/slatedb)):

  I database tradizionali scrivono tabelle e indici direttamente come una serie di file locali, con limiti legati alla capacità del singolo nodo e al numero di file handle disponibili.

  AnyDB, seguendo l'approccio di [SlateDB](https://github.com/slatedb/slatedb), costruisce un motore LSM distribuito direttamente sopra il livello di object storage: le scritture passano prima per il write-ahead log; dopo il flush a disco vengono generati file di dati immutabili ed ordinati insieme a un manifest di versioni, tutti depositati nell'object storage.

  Rispetto ai database distribuiti tradizionali a triplice replica (tre copie del dato, ciascuna soggetta a compattazione ridondante), la scrittura diretta su object storage eredita nativamente i vantaggi di erasure coding e compressione trasparente: l'occupazione del disco si riduce di oltre la metà e vengono eliminati i costi di I/O e CPU derivanti dalla compattazione multipla delle repliche.

  La compattazione e la garbage collection dei file di dati avvengono una sola volta e possono essere delegate a un processo autonomo `anydb-compactd`, distribuito su hardware a basso costo e in grado di completare le operazioni in asincrono senza contendere CPU e banda di storage alle query online.

- Fusione tra object storage e motore del database, eliminando l'overhead delle chiamate remote:

  Le soluzioni diffuse sul mercato basate su «database + object storage cloud» richiedono, per ogni flush dei log o reperimento di dati freddi, una chiamata HTTPS a un servizio S3 esterno, attraversando risoluzione DNS, handshake di cifratura, autenticazione a firma e instradamento via gateway: una singola richiesta impiega tipicamente 10-50 ms, con tail latency che può superare i 150 ms; le scritture ad alta frequenza generano inoltre costi non trascurabili per il volume di chiamate API.

  AnyDB integra object storage e motore del database in un unico sistema, eludendo completamente il percorso del gateway S3 esterno:

  Su nodi single-node o con storage e calcolo condivisi, il motore del database chiama direttamente il livello di object storage all'interno dello stesso processo, senza alcun overhead di serializzazione di rete: letture e scritture avvengono direttamente su NVMe locale, con tempi di andata e ritorno nell'ordine di 0,1-0,5 ms.

  In un cluster multi-nodo, anche per letture e scritture tra macchine diverse, i nodi comunicano tramite connessioni long-lived binarie basate su QUIC a basso overhead (in LAN la crittografia è omessa di default con verifica CRC32C; sulla rete pubblica è possibile attivare su richiesta autenticazione e cifratura TLS reciproca): i tempi di andata e ritorno in LAN si aggirano tipicamente su 0,5-2 ms.

  Stime complessive indicano che, rispetto a un'architettura con object storage cloud esterno, AnyDB riduce la latenza di 10-50 volte lungo i due percorsi critici – flush sincrono del WAL e reperimento di dati freddi – portandola da decine di millisecondi a valori sub-millisecond o 1-2 ms, eliminando del tutto i costi per chiamata dell'object storage esterno.

  In benchmark YCSB su 8 core, la latenza mediana di una point query SQL end-to-end è circa 0,13 ms; per un carico misto di letture e scritture è circa 0,86 ms. Le prestazioni complessive si avvicinano a quelle di un database locale.

## Caching ibrido a due livelli e lettura on-demand dei dati freddi

- Caching ibrido a due livelli – RAM + disco locale (riferimento: [foyer](https://github.com/foyer-rs/foyer)):

  Per unire il basso costo e la capacità illimitata dell'object storage alla bassa latenza tipica di un database locale, il motore si ispira a [foyer](https://github.com/foyer-rs/foyer) e implementa una cache ibrida a due livelli lock-free su ogni core.

  Il primo livello sfrutta una cache in RAM con politica `S3-FIFO`; il secondo livello si appoggia a una cache su disco NVMe locale. Un filtro di frequenza consente di scrivere su disco solo i block hot accessati ripetutamente, evitando che scansioni occasionali di tabelle ampie svuotino la cache calda.

  Le richieste concorrenti di back-end per lo stesso block di dati vengono automaticamente aggregate e deduplicate, prevenendo il cache breakdown dovuto all'invalidazione di elementi hot.

- Lettura on-demand fine-grain dei dati freddi:

  In caso di miss su dati freddi, non è necessario scaricare l'intero file di dati.

  Le point query recuperano il range esatto con block di default da 16 KB (configurabili da 4 a 64 KB); alla prima lettura della coda di un file freddo, indici e filtri vengono recuperati in un'unica operazione da 64 KB.

  Le range scan fondono automaticamente i block adiacenti in letture sequenziali di massimo 1 MB, bilanciando latenza di cold start e throughput sequenziale.

## Calcolo stateless e garanzie di persistenza

- Lo strato di calcolo è stateless: scalabile su e giù in qualsiasi momento, nessun onere in caso di guasto:

  Il gateway SQL, responsabile della gestione delle connessioni e dell'esecuzione delle query, è completamente stateless: non conserva alcun dato persistente in locale e i nodi possono essere aggiunti o rimossi in base al traffico.

  Anche i nodi di calcolo key-value che gestiscono le letture e le scritture su shard non dipendono dal disco locale per conservare i dati autorevoli: i buffer di scrittura in memoria e le cache a due livelli sono solo strati di accelerazione che possono essere scartati in qualsiasi momento; i nodi servono gli shard esclusivamente tramite diritti esclusivi con lease.

  Qualsiasi interruzione di alimentazione imprevista di un nodo di calcolo, terminazione forzata o rimozione dalla rete non richiede interventi manuali di salvataggio né la copia del disco locale.

  Dopo la scadenza del lease del nodo precedente (15 secondi di default, configurabile) o la sua disattivazione attiva con passaggio di consegna, gli altri nodi del cluster assumono automaticamente la gestione dello shard: prima incrementano in modo atomico il numero di epoch nello strato di object storage per erigere una barriera, rifiutando direttamente eventuali scritture ritardate residue del nodo vecchio per prevenire il brain split; quindi leggono l'elenco più recente dall'object storage e rieseguono i log non ancora persistiti su disco, ripristinando rapidamente il servizio.

- Garanzia di persistenza (zero perdita per le transazioni già confermate):

  Tutte le conferme di transazione del database relazionale, sia su singolo shard che su più shard, devono obbligatoriamente seguire il percorso di commit sincronizzato di gruppo: i pre-write log di più transazioni concorrenti vengono raggruppati in batch e solo dopo aver atteso la persistenza sullo strato di object storage e averne ricevuto la conferma si restituisce al client l'esito positivo del commit.

  In un cluster multi-nodo, i log vengono scritti in ridondanza su più macchine a livello sottostante; finché il client riceve un `COMMIT` riuscito, anche se il nodo di calcolo va in down un millisecondo dopo, i dati già confermati non andranno mai persi (zero data loss), mentre le transazioni non confermate vengono automaticamente rollback al ripristino del guasto.

  Il motore key-value sottostante offre anche una modalità opzionale di scrittura batch asincrona, riservata a scenari di tipo cache che tollerano la perdita di dati in finestre brevissime e puntano al throughput massimo; le transazioni SQL standard garantiscono per default una scrittura sincronizzata e rigorosa.

## Implementazione delle transazioni distribuite

- Assenza di server di timestamp centrale e snapshot multi-versione:

  AnyDB non dipende da un server centrale dedicato alla sincronizzazione temporale, eliminando il collo di bottiglia del singolo punto centrale e i round-trip aggiuntivi per l'acquisizione di timestamp tra nodi.

  Ogni nodo genera timestamp di versione globalmente monotoni tramite un Hybrid Logical Clock (HLC); tutti i dati sono conservati in più versioni con chiave e timestamp, e le richieste di lettura accedono direttamente alla versione snapshot corrispondente, senza che letture e scritture si blocchino a vicenda.

- Buffer di scrittura locale e savepoint leggeri:

  Le modifiche apportate durante l'esecuzione della transazione vengono prima bufferizzate in uno strato di sovrascrittura locale, senza contaminare lo storage sottostante fino al commit.

  I `SAVEPOINT` annidati e il rollback parziale revocano solo le chiavi modificate dalla sotto-transazione stessa; il costo è proporzionale all'entità delle modifiche della sotto-transazione, rendendoli adatti a logiche di business complesse e alla gestione delle eccezioni.

- Percorso rapido a coordinamento zero per singolo shard:

  La stragrande maggioranza delle transazioni su singolo database o singolo shard non richiede l'avvio di un commit a due fasi.

  Al momento del commit, se tutte le modifiche cadono nello stesso shard, il motore verifica in sequenza all'interno dello shard i conflitti di scrittura e i precondizionali, e con una singola scrittura di gruppo sincronizzata nel log l'effetto diventa atomico, senza registrazioni aggiuntive dello stato della transazione né costi di coordinamento tra nodi.

- Commit a due fasi on-demand per più shard:

  Quando una transazione modifica contemporaneamente più shard, viene automaticamente promosso a un commit a due fasi con la chiave primaria come unico punto di commit atomico:

  Prima fase (preparazione): in parallelo, su tutti gli shard partecipanti vengono scritti persistentemente lock di intenzione (che registrano la posizione della chiave primaria e il tempo di scadenza) e record in sospeso, con flush sincrono su disco; se uno qualsiasi shard rileva un conflitto, l'operazione viene interrotta immediatamente e i lock di intenzione vengono rimossi.

  Seconda fase (commit atomico sulla chiave primaria): nello shard contenente la chiave primaria vengono scritti lo stato di commit e il timestamp, con flush sincrono su disco. Una volta completata con successo questa fase, l'intera transazione distribuita è dichiarata atomicamente efficace; anche se il nodo di coordinamento dovesse crashare in quel momento, le richieste successive che rilevano lock di intenzione residui interrogheranno automaticamente lo stato della chiave primaria per completare il commit o rimuovere i lock scaduti.

  Terza fase (attivazione sugli shard secondari): in parallelo, i lock di intenzione sugli altri shard partecipanti vengono convertiti in versioni di dati effettive e i record di lock vengono rimossi.

- Completi livelli di isolamento e lock pessimistici a livello di riga:

  Supporto nativo ai livelli di isolamento standard PostgreSQL `READ COMMITTED` (default, ogni istruzione legge lo snapshot più recente dei dati confermati), `REPEATABLE READ` (isolamento a snapshot a livello di transazione) e `SERIALIZABLE` distribuito (verifica al commit dell'insieme letto e degli epoch dei predicati, per prevenire write skew).

  Supporta inoltre i lock pessimistici a livello di riga con `SELECT ... FOR UPDATE` e `FOR SHARE`: gli aggiornamenti su righe calde ad alta contesa vengono semplicemente messi in coda per l'acquisizione del lock, evitando il loop di retry ottimistici a vuoto.

## Database e tabelle illimitati

Nel PostgreSQL nativo, ogni creazione di un database o di una tabella richiede nuove directory nel file system, più file fisici e la copia delle system catalog, occupando diversi MB di disco e una quantità considerevole di memoria residente e descrittori di file; creando decine di migliaia di database o tabelle si rischia di compromettere il nodo.

In AnyDB, ogni organizzazione, database e tabella è semplicemente un leggero prefisso numerato all'interno di uno spazio di chiavi unificato e ordinato; tutti i dati delle righe, gli indici e le system catalog sono archiviati con una codifica key-value unificata.

La creazione di database e tabelle non genera file fisici né assegna processi indipendenti o pool di memoria fissi: creare un'organizzazione o un database vuoto aggiunge su disco circa 1 KB di metadati; creare una tabella vuota aggiunge solo poche centinaia di byte di metadati sulla struttura.

Metadati e blocchi di dati vengono caricati on-demand in runtime ed eliminati automaticamente quando inattivi. Anche se nel cluster risiedono milioni di database e tabelle creati da agenti e rimasti a lungo inattivi, in assenza di richieste l'overhead di memoria è pressoché nullo; alla ricezione di una richiesta la risposta è immediata e, in caso di picchi di traffico, lo stesso meccanismo di shard sottostante esegue lo scaling orizzontale automaticamente.

## Pianificazione a lungo termine

In futuro verranno estese le supportazioni per i protocolli Valkey, MariaDB e Oracle sulla stessa base.

Non si tratta semplicemente di far convivere più database nello stesso processo, ma è il risultato di un design sottostante decoppiato:

- Decoppiamento tra protocollo e esecuzione dello storage:

  Object storage, key-value per transazioni distribuite, indici, full-text search e il generico planner ed executor delle query SQL sono tutti decoppiati dal wire protocol specifico di ciascun database.

  Per integrare un nuovo protocollo di database è sufficiente implementare l'adattamento del protocollo di rete e del dialetto sintattico, riutilizzando direttamente il nucleo di storage ed esecuzione già validato.

- Isolamento unificato multi-tenant e dello spazio di chiavi:

  L'ascolto di rete, l'isolamento tra organizzazioni, la verifica dei permessi e la misurazione del consumo in tempo reale sono stati astratti fin dalla progettazione per tipo di motore; i diversi protocolli archiviano i dati con prefissi di spazio di chiavi indipendenti, senza interferire tra loro.

  Quando in futuro verranno abilitati più protocolli di database, si potrà comunque mantenere un unico cluster di storage e un unico sistema di operazioni, senza dover effettuare deployment e backup separati per ciascun database.

## Prossimi passi

- [Runtime delle funzioni e servizi di estensione](./runtime.md): scopri le funzioni serverless nello stesso processo, i task programmati e l'infrastruttura backend per siti web.
- [Provisioning e permessi di PostgreSQL](../pg/provision.md): crea organizzazioni, database, ruoli e abilita le estensioni integrate.
- [Connessione e utilizzo quotidiano](../pg/usage.md): utilizzo di `psql`, driver per i linguaggi, ricerca vettoriale, task programmati e consultazione delle fatture.
- [Cluster in produzione](../deploy/cluster.md): deployment di un cluster ad alta disponibilità a tre nodi o di un cluster con separazione tra calcolo e storage.
