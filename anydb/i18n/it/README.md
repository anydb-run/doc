<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Fai clic per provare il database distribuito AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Nell'era dell'intelligenza artificiale, il principale utilizzatore dei database sta passando dall'essere umano all'agente.

Una conversazione, un task, una generazione di app: i database si creano ovunque e in ogni momento, crescendo senza sosta.

Questo nuovo modello di database illimitati rompe frontalmente l'architettura tradizionale:

- Micro-database in volumi massivi che non reggono:

  I database tradizionali assegnano processi, memoria condivisa e pool di connessioni per istanza; anche a vuoto occupano una quantità enorme di memoria.

  Di fronte a micro-database illimitati creati al volo e a lungo ibernati, né hardware né bollette fanno i conti.

- Alta complessità operativa:

  Con i costi di sviluppo in continuo calo, «costruire un sito in una frase» diventa la norma.

  Preparare ambienti e configurare chiavi per gli agenti sta diventando un nuovo costo operativo.

  Database, object storage, domini, certificati, email, task pianificati, e via dicendo.

  Più servizi che operano ciascuno per conto proprio, costo di manutenzione elevato.

- Scalabilità limitata:

  Soluzioni come [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) si basano su SQLite e object storage: partenza leggera, ma il limite di capacità per database è di soli 10 GB e le scritture restano confinate alla serialità del singolo punto.

  Appena un'app creata al volo vede esplodere traffico e dati, si scontra in fretta con il tetto architetturale di capacità e throughput.

Una nuova epoca richiede una nuova architettura.

AnyDB è nato per questo: costruito da zero in Rust.

## Architettura tecnica

AnyDB = object storage + database + runtime per funzioni serverless + task pianificati + server email + richiesta automatica di certificati + risoluzione del dominio + …

### Livello di object storage

Il livello di object storage è la base di persistenza dell'intero sistema: progettazione a nodi paritari, consenso senza dipendenze esterne, archiviazione basata su erasure coding e compressione trasparente stratificata, con espansione online a caldo senza interruzioni.

#### Compatibilità con il protocollo S3

- Interfaccia standard pronta all'uso:

  Compatibilità nativa con il protocollo S3: autenticazione firmata, upload multipart, versioning, cifratura lato server, policy di accesso, configurazione CORS e pulizia automatica a fine vita.

  Client e tool S3 esistenti in qualsiasi linguaggio si collegano direttamente, senza modifiche.

- Ottimizzazione unificata per oggetti grandi e piccoli:

  Piccoli oggetti vengono automaticamente impacchettati e consolidati prima della scrittura, evitando che un'elevatissima mole di file piccoli faccia esplodere l'indice; grandi oggetti usano I/O in streaming, senza caricare l'intero file in memoria.

  Metadati di bucket e oggetti riusano il livello key-value distribuito; i blocchi di dati effettivi vanno direttamente nel livello di object storage.

#### Archiviazione con erasure coding

- Configurazione flessibile in base alla dimensione del cluster:

  L'erasure coding suddivide un'unità di dati in `K` blocchi dati e calcola `M` blocchi di parità: in totale `K+M` frammenti, distribuiti su nodi o dischi diversi.

  Che a danneggiarsi siano blocchi dati o di parità, basta che i guasti simultanei non superino `M`: con qualsiasi `K` frammenti rimanenti si ricostuiscono integralmente i dati originali.

  Ad esempio `2+1` fa 3 copie: guasto di 1, le restanti 2 bastano a recuperare; `4+2` fa 6 copie: anche con 2 guasti simultanei si recupera integralmente.

  Su singolo nodo la predefinita è la scrittura diretta (`1+0`), zero ridondanza aggiuntiva.

  Più nodi nel cluster, più i blocchi di parità si distribuiscono su un numero maggiore di blocchi dati: il costo per unità di storage effettivo cala.

  Un piccolo cluster a 3 nodi può usare `2+1`, con appena 1,5× lo spazio, risparmiando il 50% di dischi rispetto a tre repliche; con 6 o più dischi si può usare `4+2`, che con lo stesso 1,5× tollera simultaneamente due dischi in guasto; un grande cluster a 10 o più dischi può usare `8+2` o `16+4`, con appena 1,25× lo spazio, risparmiando oltre il 58% di dischi rispetto a tre repliche.

- Scarto di dischi lenti e letture in parallelo:

  Il sistema monitora in tempo reale lo stato di salute di ogni disco e, nel caso di dischi lenti o in guasto, li bypassa automaticamente.

  In lettura, più dischi pullano in parallelo: appena si raccolgono `K` frammenti, i dati completi vengono ricostruiti all'istante, senza che un singolo disco lento rallenti la risposta complessiva.

- Auto-guarigione in background e resa automatica della banda:

  In background, ispezioni periodiche e riparazione dei frammenti di dati danneggiati o mancanti.

  Quando rileva traffico intenso di lettura/scrittura in produzione, i task di auto-guarigione riducono automaticamente il ritmo e lasciano la banda al business.

#### Compressione trasparente stratificata

- Compressione a gradiente caldo/freddo:

  A livello base integra implementazioni pure in Rust di `mzstd` (Zstandard) e LZ4.

  Dati caldi: compressione ultraveloce per preservare la latenza; dati tiepidi/freddi: `mzstd` ad alto rapporto di compressione con dizionario condiviso. Su dati comuni come record di database, JSON, log e testo si risparmia ulteriormente dal 50% al 75% di spazio.

- Scarto automatico dei dati incompressibili:

  Riconosce automaticamente formati già compressi come JPEG, PNG, WebP, MP4, GZIP e dati crittografati ad alta entropia: se non si può comprimere, si scrive così com'è senza sprecare CPU; se il beneficio della compressione è minimo, si salva comunque l'originale.

- Riduzione dei costi per sovrapposizione:

  Erasure coding combinato con compressione trasparente: rispetto a un tradizionale schema a tre repliche non compresse, l'occupazione di disco per testo e dati strutturati comuni scende tipicamente a un quarto o un ottavo.

#### Espansione online a caldo e dismissione graduale

- Aggiornamento online dei pool (es. da `2+1` a `8+2`):

  Il `K+M` dei pool esistenti è bloccato a disco: l'espansione non richiede di riscrivere o ricomputare i dati sui vecchi dischi.

  Dopo aver ampliato il cluster da scala ridotta, basta aggregare i nuovi server come nuovo pool con un rapporto più ampio e frugale (es. `8+2`): una volta verificato che tutti i nuovi nodi sono online, il numero di dischi è coerente e non ci sono conflitti di indirizzo, l'attivazione è atomica, senza alcuna interruzione.

  Ogni nodo monitora in background le variazioni della topologia del cluster: aggiunta, rimozione o cambio indirizzo di un nodo innesca un hot-refresh delle connessioni, senza restart del servizio.

- Steering del traffico per i nuovi dati su base di pesi:

  Ogni pool può avere un peso di scrittura indipendente. Dopo l'attivazione di un nuovo pool, se ne alzano i pesi: i nuovi dati fluiscono automaticamente verso il pool più frugale, mentre i dati pregressi restano nel pool originale e continuano a essere letti normalmente.

- Svuotamento con limite di banda e dismissione sicura dei pool vecchi:

  Per dismettere un vecchio pool `2+1` o ritirare server obsoleti, si porta il peso del pool a 0, entrando in stato di svuotamento.

  In background, i dati legacy vengono migrati al nuovo pool con limite di banda, con supporto alla ripresa da punto di interruzione e verifica dei contenuti; dopo il switch dell'indice, i vecchi dati vengono eliminati. In caso di scritture concorrenti, il sistema evita automaticamente conflitti: una volta svuotato, il pool può essere ritirato con sicurezza o i server ricuperati.

#### Protocollo di consenso e routing coerente

- Consenso a testimoni QuePaxa:

  Basato su [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) sviluppato internamente, gestisce membership del cluster, affiliazione dei frammenti e failover primario/replica, senza dipendere da un cluster di metadati separato.

  In condizioni normali, una singola round-trip di rete basta a confermare il commit; in caso di instabilità di rete o guasto di un nodo, la convergenza avviene automaticamente, evitando il partizionamento (brain-split).

- Routing coerente MementoHash:

  Basato su [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), mappa i frammenti in modo uniforme su tutti i nodi, senza dover mantenere un anello di nodi virtuali ingombrante.

  All'aggiunta o rimozione di un nodo si migra solo la piccola porzione di dati interessata, evitando che l'espansione inneschi un grosso spostamento di dati su tutta la rete.

#### Directory locali e scrittura diretta su disco raw Linux

Sviluppo e deployment leggeri leggono e scrivono direttamente da directory locali, pronti all'uso immediato.

I cluster di produzione Linux possono prendere in carico direttamente i dischi nudi, aggirando il file system e riducendo l'overhead aggiuntivo.

### Livello del database relazionale

Al di sopra del livello di storage a oggetti, viene costruito un database relazionale distribuito nativamente compatibile con PostgreSQL, che bilancia leggerezza su singola macchina e capacità di scalabilità orizzontale.

#### Compatibilità con PostgreSQL

- Compatibilità nativa con protocolli ed ecosistema:

  Compatibilità diretta con il protocollo lineare di PostgreSQL: è possibile connettersi senza problemi tramite `psql` e i driver esistenti per i vari linguaggi, senza dover modificare il codice applicativo.

  Supporta transazioni complete, ottimizzazione delle query, modifiche online alla struttura delle tabelle e replica logica; oltre a funzionare come master autonomo, può anche iscriversi a un flusso di replica logica PostgreSQL esistente per backup, bilanciamento del carico in sola lettura o migrazioni progressive.

- Plugin integrati pronti all'uso:

  Abbiamo riscritto in Rust i seguenti plugin PostgreSQL di uso comune, integrandoli direttamente nel motore: non è necessario installare librerie dinamiche esterne, basta eseguire `CREATE EXTENSION` per abilitarli:

  - [pgvector](https://github.com/pgvector/pgvector): archiviazione di vettori e ricerca per similarità, utilizzata per la memoria degli agenti intelligenti e la ricerca semantica.
  - [pg_cron](https://github.com/citusdata/pg_cron): task programmati integrati nel database, che eseguono SQL periodicamente tramite la sintassi standard di Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Matching testuale fuzzy e ricerca per similarità basati su trigrammi.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Funzioni comuni di crittografia e decrittografia, quali hashing, cifratura e digest crittografici.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generazione di UUID globalmente univoci in vari formati standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tipo di stringa insensibile al maiuscolo/minuscolo, comunemente usato per indirizzi e-mail e nomi utente.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Rimozione dei segni diacritici da caratteri multilingue, per facilitare una ricerca unificata.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Calcolo della distanza di modifica tra stringhe e del grado di somiglianza fonetica.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Memorizzazione in una singola colonna di insiemi leggeri di coppie chiave-valore.

  Inoltre, il motore supporta nativamente la ricerca full-text in cinese e in più lingue e fornisce uno strato di compatibilità nativo per le estensioni C, consentendo il caricamento su richiesta di plugin PostgreSQL esterni.

#### Motore a chiavi-valori costruito su storage a oggetti

- Motore distribuito per storage a oggetti (si veda [SlateDB](https://github.com/slatedb/slatedb)):

  I database tradizionali scrivono tabelle e indici direttamente come una serie di file locali, rimasti limitati dalla capacità di una singola macchina e dal numero di descrittori di file.

  Ispirandosi all'approccio di [SlateDB](https://github.com/slatedb/slatedb), AnyDB costruisce un motore LSM distribuito direttamente sopra lo strato di storage a oggetti: le scritture vengono prima registrate nel log di pre-scrittura; una volta scaricati su disco, i dati formano file di dati immutabili e ordinati insieme a un elenco delle versioni, tutti archiviati nello strato di storage a oggetti.

  Rispetto ai tradizionali database distribuiti a tre repliche (dati archiviati in tre copie, ciascuna delle quali esegue la fusione in modo ridondante), l'implementazione diretta su storage a oggetti eredita nativamente i vantaggi dell'erasure code e della compressione trasparente, riducendo l'occupazione del disco di oltre la metà ed eliminando lo spreco di

  L'attività di compattazione dei file di dati in background e la garbage collection devono essere eseguite una sola volta e possono essere delegate al processo indipendente `anydb-compactd`, distribuito su macchine a basso costo e completato in modalità asincrona, senza sottrarre CPU e larghezza di banda del disco alle query online.

- La fusione tra object storage e motore di database elimina l'overhead delle chiamate remote:

  Le soluzioni «database + object storage cloud» diffuse sul mercato richiedono, per ogni scrittura del log su disco o recupero di dati freddi dalla sorgente, una chiamata HTTPS a un servizio S3 esterno, passando attraverso la risoluzione del nome dominio, la handshake crittografica, l'autenticazione firmata e l'inoltro tramite gateway: una singola richiesta richiede tipicamente da 10 a 50 millisecondi, con una coda lunga che può superare 50–150 millisecondi. Le scritture ad alta frequenza generano inoltre costi di chiamata API non trascurabili.

  AnyDB integra object storage e motore di database in un unico sistema, eliminando completamente la catena di gateway S3 esterni:

  Su nodi single-host o con storage e compute co-locati, il motore di database chiama direttamente lo strato di object storage all'interno dello stesso processo, con zero overhead di serializzazione di rete e I/O diretta su NVMe locale: il singolo round trip si colloca nell'ordine di 0,1–0,5 millisecondi.

  In un cluster multi-nodo, anche per letture e scritture tra macchine, i nodi comunicano tramite connessioni persistenti binarie QUIC leggere (in rete interna, trasmissione diretta senza crittografia con verifica CRC32C; sulla rete pubblica, autenticazione TLS bidirezionale su richiesta): il round trip in LAN si colloca tipicamente tra 0,5 e 2 millisecondi.

  Stime complessive indicano che, rispetto alle architetture con object storage cloud esterno, AnyDB riduce la latenza di 10–50 volte lungo i due percorsi critici della scrittura sincrona del log transazionale e del recupero per query fredde (da decine di millisecondi a sub-millisecondi o 1–2 millisecondi), eliminando del tutto i costi a chiamata dell'object storage esterno.

  Nel benchmark YCSB su 8 core, la latenza mediana della point query SQL end-to-end è circa 0,13 ms e quella del carico misto read/write è circa 0,86 ms: la risposta complessiva è paragonabile a quella di un database locale.

#### Cache ibrida a due livelli e cold read on demand

- Cache ibrida a due livelli (memoria + disco locale) (riferimento: [foyer](https://github.com/foyer-rs/foyer)):

  Per ottenere simultaneamente il basso costo e la capacità illimitata dell'object storage e la bassa latenza tipica di un database locale, il motore implementa una cache ibrida a due livelli lock-free per core, facendo riferimento a [foyer](https://github.com/foyer-rs/foyer).

  Il primo livello sfrutta una cache in-memory `S3-FIFO`, il secondo una cache su disco NVMe locale a zone; un frequency filter consente l'ingresso su disco solo dei data block hotspot accessati ripetutamente, evitando che scansioni occasionali di tabelle ampie svuotino la cache calda.

  Le richieste concorrenti di recupero per lo stesso data block vengono automaticamente aggregate e deduplicate, per impedire che la scadenza di un hotspot provochi un cache stampede.

- Cold read on demand a granularità fine:

  Quando una query fredda non trova il dato in cache, non è necessario scaricare l'intero file di dati.

  Le point query recuperano il range esatto con data block da 16 KB (configurabile da 4 a 64 KB); alla prima lettura della coda di un file freddo, indice e filtri vengono recuperati in un singolo batch di 64 KB.

  La scansione a intervalli unisce automaticamente i blocchi adiacenti in letture continue di massimo 1 MB, bilanciando la latenza di avvio a freddo e il throughput sequenziale.

#### Calcolo senza stato e garanzie di persistenza

- Lo strato di calcolo è senza stato, scalabile in qualsiasi momento, senza alcun onere in caso di guasto:

  Il gateway SQL, responsabile delle connessioni e dell'esecuzione delle query, è completamente senza stato, non conserva alcun dato persistente in locale e consente di aumentare o ridurre i nodi in base al traffico.

  I nodi di calcolo key-value che gestiscono letture e scritture sugli shard non dipendono da dischi locali per conservare i dati autorevoli: i buffer di scrittura in memoria e le cache a due livelli sono solo strati di accelerazione che possono essere scartati in qualsiasi momento; i nodi servono gli shard esclusivamente tramite diritti di esclusione con lease.

  Qualsiasi interruzione di alimentazione accidentale, terminazione forzata o disconnessione diretta di un nodo di calcolo non richiede intervento manuale né copia del disco locale.

  Una volta scaduto il lease del nodo precedente (15 secondi per impostazione predefinita, configurabile in base alle esigenze) o completata la consegna durante lo spegnimento volontario, gli altri nodi del cluster assumono automaticamente la gestione dello shard: prima incrementano in modo atomico il numero di epoca a livello di storage degli oggetti per stabilire una barriera, rifiutando direttamente eventuali scritture ritardate residue del nodo vecchio per prevenire le fratture cerebrali; quindi leggono l'elenco più recente dallo storage degli oggetti e rieseguono i log non ancora scritti su disco, ripristinando rapidamente il servizio.

- Garanzie di persistenza (zero perdita per le transazioni già confermate):

  Tutti i commit di transazione del database relazionale — che si tratti di singoli shard o di più shard — seguono obbligatoriamente il percorso di commit sincronizzato di gruppo: i log di pre-scrittura di più transazioni concorrenti vengono raggruppati in batch e, solo dopo aver atteso la scrittura persistente nello storage degli oggetti e ricevuto la conferma, si restituisce al client il successo del commit.

  In un cluster multi-nodo, i log vengono scritti in ridondanza su più macchine a livello sottostante; finché il client riceve un `COMMIT` riuscito, anche se il nodo di calcolo subisce un'interruzione di alimentazione un millisecondo dopo, i dati già confermati non andranno mai persi (zero perdita di dati), mentre le transazioni non confermate vengono automaticamente annullate al ripristino del guasto.

  Il motore key-value sottostante mantiene anche una modalità opzionale di scrittura batch asincrona, da utilizzare a seconda delle esigenze in scenari di tipo cache che possono tollerare una perdita di dati in finestre temporali molto brevi e mirano al massimo throughput; le transazioni SQL standard, invece, garantiscono per impostazione predefinita una scrittura sincronizzata rigorosa.

#### Implementazione delle transazioni distribuite

- Assenza di sincronizzazione centrale e snapshot multi-versione:

  AnyDB non dipende da un server di sincronizzazione centrale indipendente, evitando il collo di bottiglia a punto singolo e i round-trip aggiuntivi necessari per ottenere i timestamp tra nodi diversi.

  Ogni nodo utilizza un clock logico ibrido (HLC) per generare timestamp di versione globalmente monotonicamente crescenti; tutti i dati vengono conservati in più versioni tramite chiave più timestamp, e le richieste di lettura accedono direttamente alla versione snapshot corrispondente, senza che lettura e scrittura si ostacolino a vicenda.

- Buffer di scrittura locale e punti di salvataggio leggeri:

  Le modifiche apportate durante l'esecuzione di una transazione vengono prima bufferizzate in uno strato di copertura locale, senza contaminare lo storage sottostante prima del commit.

  I `SAVEPOINT` annidati e il rollback parziale annullano solo le chiavi modificate dalla sottotransazione stessa; il costo è proporzionale all'entità delle modifiche della sottotransazione, rendendoli adatti a logiche di business complesse e alla gestione delle eccezioni.

- Percorso rapido senza coordinamento per singolo shard:

  La stragrande maggioranza delle transazioni su singolo database o singolo shard non richiede l'avvio di un complesso commit a due fasi.

  Se al momento del commit tutte le modifiche rientrano nello stesso shard, il motore verifica in sequenza all'interno dello shard conflitti di scrittura e prerequisiti, applicando l'effetto in modo atomico tramite una singola scrittura sincronizzata di gruppo nel log, senza registrazioni aggiuntive dello stato della transazione né costi di coordinamento tra nodi.

- Commit a due fasi su richiesta per più shard:

  Quando una transazione modifica contemporaneamente più shard, viene automaticamente elevato a un commit a due fasi che utilizza la chiave primaria come unico punto di commit atomico:

  Prima fase (preparazione): vengono scritte in parallelo su tutti gli shard partecipanti delle chiusure d'intento persistenti (che registrano la posizione della chiave primaria e la sua scadenza) e delle voci in sospeso, sincronizzandole su disco; se uno qualsiasi degli shard rileva un conflitto, interrompe immediatamente l'operazione e pulisce le chiusure d'intento.

  Seconda fase (commit atomico sulla chiave primaria): vengono scritti lo stato confermato e il timestamp del commit sullo shard che ospita la chiave primaria, sincronizzandoli su disco. Una volta completata con successo questa fase, l'intera transazione distribuita si considera applicata in modo atomico; anche se il nodo di coordinamento dovesse crashare in quel momento, le richieste successive che rilevano chiusure d'intento residue controlleranno automaticamente lo stato della chiave primaria, portando avanti il commit o eliminando le chiusure scadute.

  Terza fase (applicazione sugli shard secondari): le chiusure d'intento sugli altri shard partecipanti vengono convertite in versioni di dati effettive e le relative registrazioni di chiusura vengono eliminate.

- Livelli di isolamento completi e blocchi pessimistici a livello di riga:

  Supporto nativo per gli standard PostgreSQL `READ COMMITTED` (predefinito, ogni istruzione legge lo snapshot più recente dei dati già confermati), `REPEATABLE READ` (isolamento a snapshot a livello di transazione) e `SERIALIZABLE` distribuito (verifica al momento del commit dell'insieme di lettura e del timestamp del predicato per prevenire deviazioni di scrittura).

  Supporta inoltre i blocchi pessimistici a livello di riga con `SELECT ... FOR UPDATE` e `FOR SHARE`; per gli aggiornamenti su righe calde ad alta contesa, le richieste vengono messe in coda per l'acquisizione del blocco, evitando cicli inutili di riprova ottimistica.

#### Database e tabelle illimitati

Nel PostgreSQL nativo, la creazione di ogni database o tabella richiede l'apertura di nuove directory nel file system, di diversi file fisici e la copia delle directory di sistema, occupando diversi MB di disco, una quantità considerevole di memoria residente e descrittori di file; crearne decine di migliaia può compromettere il nodo.

In AnyDB, ogni organizzazione, database e tabella è solo un leggero prefisso numerato all'interno di uno spazio di chiavi unificato e ordinato; tutti i dati delle righe, gli indici e le directory di sistema sono archiviati tramite una codifica key-value unificata.

La creazione di database e tabelle non genera file fisici, né assegna processi indipendenti o pool di memoria fissi: creare un'organizzazione o un database vuoto aggiunge solo circa 1 KB di metadati su disco; creare una tabella vuota aggiunge solo poche centinaia di byte di metadati strutturali.

Metadati e blocchi di dati vengono caricati on-demand durante l'esecuzione ed eliminati automaticamente quando non sono più in uso. Anche se nel cluster sono presenti milioni di database e tabelle creati da agenti intelligenti e rimasti inattivi per lungo tempo, il consumo di memoria in assenza di richieste è quasi nullo; al sorgere di una richiesta, la risposta è immediata e, in caso di picchi di traffico, lo stesso meccanismo di shard sottostante si espande automaticamente in orizzontale.

#### Pianificazione a lungo termine

Successivamente si estenderà il supporto ai protocolli Valkey, MariaDB e Oracle sulla stessa base.

Non si tratta semplicemente di inserire più database nello stesso processo, ma del risultato di un design sottostante disaccoppiato:

- Disaccoppiamento tra protocollo ed esecuzione dello storage:

  Lo storage degli oggetti, il key-value per le transazioni distribuite, gli indici, la ricerca full-text, nonché i piani di query SQL e gli esecutori generici, sono tutti disaccoppiati dal protocollo wire specifico del database.

  Per integrare un nuovo protocollo di database, è sufficiente implementare l'adattamento del protocollo di rete e del dialetto sintattico corrispondente, riutilizzando direttamente il nucleo di storage ed esecuzione già validato.

- Isolamento unificato multi-tenant e dello spazio delle chiavi:

  Il listening di rete, l'isolamento tra organizzazioni, la verifica dei permessi e la misurazione del consumo in tempo reale sono stati astratti fin dalla progettazione in base al tipo di motore; protocolli diversi archiviano i dati utilizzando prefissi di spazio delle chiavi indipendenti, senza interferire tra loro.

  In futuro, quando verranno abilitati più protocolli di database, sarà comunque necessario mantenere un unico cluster di storage e un unico sistema di gestione operativa, senza dover distribuire ed eseguire backup separati per ogni database.

### Strato di runtime per funzioni serverless

Integrazione del motore open source di Cloudflare [workerd](https://github.com/cloudflare/workerd) come runtime per funzioni serverless, per eseguire direttamente codice JavaScript e WebAssembly e consentire ad agenti intelligenti e sviluppatori di distribuire la logica di business direttamente accanto ai dati.

- Connessione diretta in-process a database, storage degli oggetti e posta elettronica:

  Le funzioni vengono eseguite all'interno dello stesso ecosistema di AnyDB e, tramite binding integrati, possono accedere direttamente al database della propria organizzazione (in sola lettura o lettura/scrittura), ai bucket di storage degli oggetti e alle capacità di invio email.

  Il codice di business non deve più assemblare stringhe di connessione esterne e una marea di chiavi API di terze parti, eliminando anche la latenza aggiuntiva dovuta al passaggio attraverso gateway di rete esterni.

  Fornisce inoltre gestione delle chiavi di crittografia, richieste `fetch` standard e controllo delle policy di rete in uscita.

- Pubblicazione atomica e attivazione di eventi tramite transazioni:

  I pacchetti di codice vengono pubblicati e sostituiti in modo atomico tramite un elenco di versioni; durante la distribuzione, le configurazioni delle attività pianificate associate vengono sincronizzate automaticamente.

  Meccanismo integrato di attivazione di eventi basato sulla casella di uscita delle transazioni del database: le scritture di business registrano contemporaneamente, nella stessa transazione, gli eventi da attivare, garantendo una coerenza rigorosa tra il commit dei dati e l'attivazione della funzione; in caso di fallimento della consegna, vengono eseguiti tentativi automatici con backoff esponenziale.

- Isolamento multi-tenant e protezioni delle risorse:

  Esegue all'interno di una sandbox isolata basata su V8, controlla il numero di istanze concorrenti per core e impone limiti alla memoria per singola istanza (predefinita 64 MB) e al tempo di esecuzione massimo per singola chiamata (predefinito 30 secondi), per evitare che script anomali compromettano il nodo.

### Livello delle attività pianificate

Uno strato di orchestrazione unificato costruito su una base distribuita di chiavi-valore. Un unico motore gestisce sia le attività periodiche del database sia l'attivazione programmata di funzioni serverless, senza necessità di implementare separatamente un sistema di orchestrazione esterno.

- Compatibile con `pg_cron` e con l'orchestrazione tra servizi:

  Il database offre una compatibilità nativa con `pg_cron` 1.6: è possibile gestire attività periodiche e una tantum tramite SQL standard e consultare la cronologia delle esecuzioni.

  Lo stesso motore di orchestrazione può anche attivare direttamente, secondo un programma prestabilito, funzioni serverless o flussi di eventi, risultando ideale per la pulizia periodica dei dati, la generazione programmata di report e l'attivazione periodica di agenti intelligenti.

- Distribuzione anti-riesecuzione e autoripristino in caso di guasti:

  Lo stato dell'orchestrazione viene reso persistente in shard distribuiti di chiavi-valore; combinando barriere di generazione degli shard e contratti di esecuzione (predefinito 30 secondi), si assegna la presa in carico.

  Ogni attività la cui scadenza è arrivata viene assunta una sola volta, nello stesso istante, da un nodo primario autorizzato; se il nodo di esecuzione si interrompe a metà, alla scadenza del contratto un altro nodo ne subentra automaticamente, evitando sia omissioni sia esecuzioni duplicate.

- Attivazione basata su eventi e controllo della concorrenza:

  Il ciclo di orchestrazione entra in sospensione e si risveglia con precisione in base all'orario di scadenza più prossimo, rispondendo immediatamente alla scrittura di nuove attività o al cambio di shard, per evitare che frequenti polling a vuoto consumino CPU; allo stesso tempo limita il numero massimo di operazioni concorrenti per singola macchina, impedendo che attivazioni concentrate sovraccarichino i servizi a valle.

### Email, certificati e risoluzione dei nomi di dominio

Pensato per lo scenario di "avvio di un sito web completo con una sola riga di comando": attivabili su richiesta, questi servizi completano le infrastrutture di rete e comunicazione comunemente necessarie al backend di un sito, condividendo lo stesso sistema di archiviazione e di autorizzazione multi-tenant:

- Servizio email: su richiesta abilita la ricezione e l'invio di messaggi e supporta l'integrazione con funzioni serverless per l'elaborazione delle email.
- Richiesta automatizzata di certificati: centralizza la convalida, l'archiviazione e la distribuzione dei certificati TLS per i nomi di dominio, semplificando la gestione operativa dell'HTTPS per più domini.
- Risoluzione autoritativa dei nomi di dominio: integra un servizio di risoluzione autoritativa UDP/TCP che, abbinato al database e all'archiviazione oggetti, consente di completare l'hosting del sito in un'unica soluzione.

### Livello di governance multi-tenant

Un meccanismo multi-tenant unificato attraversa tutti i protocolli, consentendo a un gran numero di organizzazioni di condividere in sicurezza lo stesso cluster.

- Isolamento leggero:

  Isola lo spazio dei dati e le autorizzazioni per organizzazione e database; le organizzazioni inattive non occupano quasi mai thread o memoria residenti.

- Timeout e quote:

  Supporta limiti di timeout a quattro livelli — organizzazione, database, ruolo e sessione — e applica in modo unificato le quote di risorse per PostgreSQL e S3.

- Misurazione in tempo reale:

  Calcola continuamente per ogni organizzazione il consumo di calcolo, lettura, scrittura e archiviazione, facilitando l'integrazione diretta con la fatturazione e l'allocazione dei costi.

### Come si integrano i vari livelli

La stratificazione non implica il passaggio di dati avanti e indietro tra più microservizi. AnyDB integra tutte le funzionalità in un'unica entità grazie a due meccanismi.

- Connessione diretta nello stesso processo e passaggio trasparente tra nodi:

  Nelle implementazioni su una singola macchina, i vari livelli si chiamano direttamente all'interno dello stesso processo, senza costi di serializzazione di rete.

  Una volta distribuita su più macchine, la stessa interfaccia passa automaticamente a chiamate di rete QUIC tra nodi (in rete interna, di default senza crittografia + CRC32C per ridurre l'overhead; su rete pubblica abilitata autenticazione con crittografia TLS bidirezionale), la logica di livello superiore non cambia.

- Riduzione su richiesta e orchestrazione dei ruoli tramite directory:

  Il server supporta la riduzione dei moduli in fase di compilazione; in fase di esecuzione basta inserire nel directory di configurazione il file `.nt` corrispondente per determinare il ruolo della macchina.

  Con la stessa immagine è possibile avviare un nodo singolo completo oppure suddividere il sistema in nodi di sola archiviazione, nodi di consenso, nodi di compattazione in background o gateway di protocollo senza stato.

## Vantaggi dell'architettura

### Microdatabase ad alta densità e costi di inattività estremamente bassi

- Basso rumore di fondo per singolo core:

  Il livello inferiore si basa su un runtime monofilo per core sviluppato internamente, [hio](https://atomgit.com/anydb/hio); la memoria residente per core è inferiore a 64 KB e l'orchestrazione intra-core è priva di lock.

  In un confronto su 11 macchine reali multi-piattaforma e 103 scenari di benchmark, ha registrato un aumento medio delle prestazioni di ×1,4 rispetto ai principali runtime asincroni Rust.

- Un gran numero di connessioni inattive non occupa quasi memoria:

  Su Linux, 20.000 connessioni TCP inattive hanno occupato in prova solo 311,2 KiB di memoria heap, pari a 15 byte per connessione (vedere [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Le sessioni inattive per lungo periodo vengono automaticamente disidratate e messe in sospensione, restituendo la memoria fisica libera al sistema operativo.

- Le microdatabase inattive non lasciano processi residenti:

  Le organizzazioni e i database sono isolati in modo leggero all'interno dello stesso spazio di chiavi; per le database inattive non vengono allocati processi indipendenti né pool di memoria fissi, consentendo a una singola macchina di ospitare un gran numero di database in sospensione.

### Riduzione significativa dei costi di archiviazione

- Codice di erasure combinato con compressione trasparente:

  Il codice di erasure riduce già lo spazio su disco del 50%-58% rispetto alle tradizionali tre repliche; aggiungendo la compressione trasparente a livelli `mzstd` e LZ4, l'occupazione effettiva su disco per dati strutturati e testuali può scendere a un quarto o un ottavo di quella delle tre repliche tradizionali non compresse.

- Eliminazione delle fatture per l'archiviazione oggetti esterna:

  I dati risiedono direttamente sui dischi propri, eliminando le tariffe per le richieste e il traffico in uscita tipiche dei servizi cloud di archiviazione oggetti acquistati esternamente.

### Superamento dei limiti di una singola database e scalabilità orizzontale graduale

- Avvio estremamente leggero, senza migrazione delle database in caso di crescita massiccia:

  A differenza delle soluzioni basate su una singola database, limitata a 10 GB e soggetta a un unico punto di scrittura, AnyDB si basa nativamente su un'archiviazione distribuita a shard.

  I micro-database creati al volo si espandono automaticamente tra shard e nodi in caso di picchi di traffico, senza necessità di arresto per partizionamento o migrazione tra motori diversi.

- Compattazione in background disaccoppiata dalle query online:

  La fusione e il recupero dei dati ad alta intensità di I/O su disco possono essere trasferiti a macchine indipendenti a basso costo, garantendo una latenza di query stabile in condizioni di alta concorrenza.

### Una singola piattaforma copre l'intero stack, riducendo i costi operativi

- Addio all'integrazione di molteplici servizi esterni:

  Un'unica immagine gestisce in modo unificato il database (inclusi vettori e ricerca full-text), l'archiviazione oggetti S3, nonché la risoluzione DNS, la richiesta automatizzata di certificati, le e-mail, i task programmati e i runtime per funzioni serverless, attivabili su richiesta.

  Non è più necessario configurare ripetutamente le chiavi tra decine di servizi cloud esterni: autorizzazione, limiti e revoca con un clic possono essere gestiti in modo unificato a livello di singola organizzazione.

- Protezione nativa e fatturazione a consumo:

  Il controllo dei timeout a quattro livelli, le quote di risorse e la misurazione del consumo in tempo reale coprono tutti i protocolli: sia per bloccare i task fuori controllo, sia per fatturare direttamente in base al consumo effettivo.

## Tutorial per lo sviluppo su una singola macchina

L'immagine ufficiale è pubblicata su [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), disponibile per le architetture Linux AMD64 e ARM64, costruita su `distroless` non privilegiata.

L'immagine include il server `anydbd`, il client `anydb` e una configurazione predefinita a nodo singolo; all'avvio vengono attivati l'archiviazione oggetti, PostgreSQL, il gateway S3 e le interfacce di gestione e monitoraggio.

### Avvio con un solo comando

Scarica l'immagine e avvia un'istanza a nodo singolo con volume persistente, sostituendo la password con la tua:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Le porte locali esposte per impostazione predefinita sono le seguenti:

- `127.0.0.1:5432`: punto di accesso al protocollo PostgreSQL; per impostazione predefinita, sia il nome utente che il nome del database sono `anydb`.
- `127.0.0.1:9000`: punto di accesso all'archiviazione oggetti S3; per impostazione predefinita è abilitata la verifica della firma SigV4.
- `127.0.0.1:9187`: punto di accesso alla gestione operativa, che fornisce `/livez` per il controllo di liveness, `/healthz` per il controllo di readiness e `/metrics` per le metriche di monitoraggio.

Se si desidera montare direttamente i dati in una directory della macchina host, si consiglia di passare lo stesso `--user` dell'utente corrente, per evitare problemi di permessi di scrittura nei container senza privilegi (UID predefinito `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Verifica dello stato di salute dei nodi

Verificare che i nodi siano pronti e controllare l'output delle metriche:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

È anche possibile eseguire direttamente il comando di diagnostica integrato nell'immagine per verificare lo stack del protocollo PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Connettersi al database e verificare la persistenza

L'immagine include il client `anydb`, che consente di creare tabelle ed eseguire query direttamente, anche se l'host non ha `psql` installato:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Se sull'host sono installati `psql` o un driver PostgreSQL per qualsiasi linguaggio, connettersi direttamente in modo standard:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Riavviare il contenitore e verificare che i dati siano stati persistiti nello storage a oggetti sottostante:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Esplorare la gestione multi-organizzazione e il gateway S3

Creare un'organizzazione tramite il client integrato e visualizzare l'elenco delle organizzazioni:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Verificare la porta del gateway S3 sullo stesso nodo. L'accesso anonimo al percorso radice restituirà `403 AccessDenied` secondo lo standard S3, indicando che il meccanismo di autenticazione è attivo:

```sh
curl -i http://127.0.0.1:9000/
```

Dopo aver generato le chiavi di accesso per l'organizzazione, è possibile puntare l'endpoint di qualsiasi SDK o strumento a riga di comando compatibile con S3 a `http://127.0.0.1:9000` per leggere e scrivere oggetti all'interno della stessa istanza.

### Orchestrazione dell'ambiente di sviluppo locale con Compose

Per lo sviluppo locale a lungo termine, si consiglia di utilizzare `compose.yaml` per gestire password, volumi di dati e controlli di integrità:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Avviare e attendere che il controllo di integrità superi la verifica:

```sh
docker compose up -d --wait
docker compose ps
```

Se si desidera un'orchestrazione con un clic che includa una console web senza password (pgAdmin 4, DbGate, ecc.) o un ambiente di riferimento PostgreSQL nativo, è possibile utilizzare direttamente il repository separato per la distribuzione in contenitore [container deployment repository](https://github.com/anydb-run/docker) (mirror nazionale: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutorial per la distribuzione in cluster

Passare da una singola istanza a un cluster non richiede di cambiare l'immagine né di introdurre componenti di coordinamento esterni.

È sufficiente preparare per ogni host una directory di configurazione [NestedText](https://nestedtext.org/) e montarla in `/etc/anydb` per avviare un cluster ad alta disponibilità a tre nodi, oppure suddividerlo ulteriormente in un'architettura con separazione tra storage e calcolo.

### Pianificazione delle porte e della rete

Oltre alle porte esposte esternamente (`5432`, `9000`, `9187`), la comunicazione QUIC tra nodi occuperà tre porte UDP consecutive a partire da `peer_listen` (di default da `9200` a `9202`).

Prima della distribuzione, consentire l'accesso a questo gruppo di porte UDP nel firewall interno del cluster.

### Scenario 1: Cluster simmetrico ad alta disponibilità a tre nodi

Supponiamo che i tre host interni siano `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2) e `10.0.0.3` (nodo 3), che formano insieme un pool di oggetti con quorum a tre repliche e codice di erasure `2+1`, in grado di tollerare il guasto di un singolo nodo senza perdita di dati né interruzioni del servizio.

Sul nodo 1, creare la directory di configurazione `./conf` e scrivere i seguenti quattro file:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Sul nodo 2 e sul nodo 3, utilizzare la stessa directory, modificando solo `node.nt` per cambiare `node_id` e `peer_listen` rispettivamente in `2` / `10.0.0.2:9200` e `3` / `10.0.0.3:9200`.

Su ciascuno dei tre host, montare le directory locali di configurazione e dati e avviare i contenitori in modalità rete dell'host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Una volta avviati tutti e tre i nodi, verificare lo stato di prontezza dei nodi e i membri del consenso:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

A questo punto, qualsiasi dato scritto sulla porta `5432` o `9000` di un nodo qualsiasi verrà automaticamente persistito tra i nodi tramite il routing a shard e lo strato oggetti; il lato applicativo può collegare un normale bilanciatore di carico di livello 4 per fornire un unico punto di accesso esterno.

### Scenario 2: Suddivisione in cluster con separazione tra storage e calcolo in base al ruolo

Quando il throughput del servizio continua ad aumentare, è possibile separare lo storage con stato (stateful) dall'accesso al calcolo senza stato (stateless), consentendo a ciascun livello di scalare indipendentemente.

- Gateway di protocollo stateless indipendente (ad esempio nodo 4 `10.0.0.4`):

  In `node.nt`, disattivare lo storage locale e il consenso, mantenendo solo l'elenco di routing verso il cluster sottostante, e inserire nella directory di configurazione esclusivamente `pg.nt` o `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nodo di compattazione asincrona indipendente:

  Su una macchina a basso costo, configurare `compact.nt` ed eseguire `anydbd --roles compact` o il daemon separato `anydb-compactd`.

  Spostare la fusione LSM e la garbage collection lontano dai nodi di query online.

- Rafforzamento TLS bidirezionale tra data center:

  Quando i nodi comunicano attraverso reti pubbliche, è obbligatorio configurare nel segmento `tls` di `node.nt` i certificati completi `peer_ca_cert`, `peer_cert` e `peer_key` per abilitare l'autenticazione e la crittografia bidirezionali QUIC tra nodi.

- Scrittura diretta su NVMe nudo in Linux:

  I nodi di storage di produzione possono dichiarare il percorso del dispositivo a blocchi nudo in `nvme_li` all'interno di `obj.nt`.

  Per inizializzare per la prima volta un disco nudo vuoto, è necessario approvare esplicitamente l'identità del dispositivo tramite `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, per evitare di scrivere accidentalmente su dischi di sistema.

### Riferimento rapido alle opzioni di configurazione

Descrizione dei campi più comuni in `node.nt`:

- `node_id`: numero univoco del nodo all'interno del cluster.
- `worker_core_cnt`: numero di core di lavoro; il sistema associa un event loop indipendente a ciascun core di lavoro e riserva ulteriori core infrastrutturali per la gestione del riciclo in background e dei flussi di modifica.
- `pin_cpu_li`: elenco opzionale di core CPU a cui vincolare i processi (ad esempio `1,2,3,4`), utilizzato per l'isolamento tra core in ambienti di produzione.
- `keyspace_prefix`: prefisso logico condiviso per lo spazio delle chiavi di ciascun motore.
- `data_dir`: percorso locale su disco per gli oggetti e i metadati delle directory.
- `admin_listen`: indirizzo di ascolto per i controlli di integrità, le metriche di monitoraggio e le interfacce di gestione.
- `peer_listen`: indirizzo di ascolto per il canale interno QUIC tra nodi.
- `consensus`: identificatore del cluster `cluster_id`, elenco dei membri del consenso `consensus_peer_li`, elenco degli indirizzi seed `seed_li`, elenco dei witness `witness_li` e numero iniziale di shard `shard_count`.
- `tls`: configurazione di sicurezza per le trasmissioni tra client e nodi, che include `mode` (`disabled`, `allow`, `require`), `cert`, `key` e, per l'autenticazione bidirezionale tra nodi, `peer_ca_cert`, `peer_cert` e `peer_key`.
- File di ruolo opzionali: nella stessa directory è possibile aggiungere o rimuovere, a seconda delle necessità, `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` e `mail.nt`.

## Compilazione dal codice sorgente

Se si desidera ridurre le dimensioni del binario in base al ruolo o partecipare allo sviluppo del kernel, è possibile inizializzare e compilare nella directory radice del repository principale:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Esempio di compilazione indipendente combinando i ruoli:

```sh
# Compilare solo la base di storage (oggetti, chiave-valore, consenso e compattazione)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Compilare solo il gateway PostgreSQL e S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Per la verifica dell'area di lavoro a repository singolo, l'esecuzione dei test per modulo e le istruzioni per la build offline, consultare [Build e test con repository singolo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repository correlati e letture consigliate

- [Immagine ufficiale su Docker Hub](https://hub.docker.com/r/anydb/anydb): immagini precompilate per le architetture Linux AMD64 e ARM64.
- [Orchestrazione container e ambiente di sviluppo con un clic](https://github.com/anydb-run/docker): orchestrazione per lo sviluppo su singola macchina e con due repository, ambiente di confronto con PostgreSQL nativo e console web.
- [Suite di test di compatibilità](https://atomgit.com/anydb/compat): validazione end-to-end della compatibilità con driver reali e applicazioni open source.
- [Area di lavoro per la valutazione delle prestazioni](https://atomgit.com/anydb/bench): test di benchmark con carichi di lavoro misti YCSB, TPC-H e storage a oggetti.
