# Livello di archiviazione di oggetti

Il livello di archiviazione di oggetti è il fondamento di persistenza dell'intero sistema. Adotta un design a nodi peer-to-peer e raggiunge il consenso senza dipendere da servizi esterni. I dati sono memorizzati tramite erasure coding e compressione trasparente a livelli, con espansione online hot senza interruzioni.

## Compatibilità con il protocollo S3

- Interfacce standard pronte all'uso:

  Compatibilità nativa con il protocollo S3: autenticazione con firma, upload multipart, controllo delle versioni, crittografia lato server, policy di accesso, configurazione CORS e pulizia automatica per scadenza del ciclo di vita.

  Client e tool S3 esistenti in qualsiasi linguaggio possono connettersi direttamente senza modifiche.

- Ottimizzazione unificata per oggetti di grandi e piccole dimensioni:

  Gli oggetti piccoli vengono automaticamente raggruppati e aggregati prima della scrittura per evitare che un numero enorme di file piccoli saturi l'indice; gli oggetti grandi utilizzano I/O a streaming senza caricare l'intero file in memoria.

  I metadati di bucket e oggetti riusano il livello key-value distribuito; i blocchi di dati effettivi vengono scritti direttamente sul livello di archiviazione di oggetti.

## Archiviazione con erasure coding

- Configurazione flessibile in base alla dimensione del cluster:

  L'erasure coding suddivide un dato in `K` blocchi di dati e calcola `M` blocchi di parità, per un totale di `K+M` shard distribuiti su nodi o dischi diversi.

  Che siano danneggiati blocchi di dati o di parità, purché i guasti simultanei non superino `M`, qualsiasi combinazione di `K` shard rimanenti permette di ricostruire integralmente il dato originale.

  Ad esempio, con `2+1` si hanno 3 shard in totale: basta che ne vadano a male 1 per poterli recuperare con i restanti 2; con `4+2` si hanno 6 shard: anche se ne vanno a male 2 simultaneamente, il recupero resta completo.

  Su un singolo nodo la modalità predefinita è la scrittura diretta (`1+0`), senza ridondanza aggiuntiva.

  Più nodi compongono il cluster, più i blocchi di parità si distribuiscono su un numero maggiore di blocchi di dati, riducendo il costo per unità di storage effettivo.

  Un piccolo cluster a 3 nodi può usare `2+1`: richiede solo 1,5x spazio, con un risparmio del 50% rispetto a tre repliche. Con 6 o più dischi è possibile impostare `4+2`: a parità di 1,5x spazio si tollerano simultaneamente 2 guasti. Su cluster grandi con 10 o più dischi, `8+2` o `16+4` richiedono solo 1,25x spazio, con un risparmio di oltre il 58% rispetto a tre repliche.

- Bypass dei dischi lenti e lettura concorrente:

  Il sistema monitora in tempo reale lo stato di salute di ogni disco e li bypassa automaticamente se lenti o guasti.

  In lettura, i dati vengono recuperati in parallelo da più dischi: appena sono disponibili `K` shard, il dato viene riassemblato immediatamente, senza che un disco lento rallenti la risposta complessiva.

- Auto-repair in background e yield automatico:

  Un processo in background esegue periodicamente ispezioni e ripara gli shard di dati danneggiati o mancanti.

  Quando vengono rilevati carichi di I/O elevati, i task di auto-repair riducono automaticamente la velocità per non sottrarre banda al traffico di business.

## Compressione trasparente a livelli

- Compressione gerarchica per dati caldi/freddi:

  A livello sottostante sono integrati `mzstd` (Zstandard) e LZ4, entrambi implementati in Rust puro.

  I dati caldi utilizzano compressione ultraveloce per mantenere le latenze basse; i dati tiepidi/freddi sfruttano `mzstd` ad alto rapporto con dizionari condivisi. Per dati comuni come record di database, JSON, log e testo, è tipico un ulteriore risparmio del 50–75% dello spazio.

- Salto automatico dei dati incompressibili:

  Riconosce automaticamente formati già compressi (JPEG, PNG, WebP, MP4, GZIP, ecc.) e dati crittografati ad alta entropia: se la compressione non porta vantaggi, i dati vengono scritti invariati a disco senza sprecare CPU. Anche quando il beneficio è trascurabile, si salva automaticamente l'originale.

- Riduzione combinata dei costi:

  Erasure coding e compressione trasparente combinati riducono l'occupazione su disco per dati testuali e strutturati comuni a 1/4–1/8 rispetto allo schema tradizionale a tre repliche non compresse.

## Espansione online hot e dismissione graduale

- Aggiornamento online dei pool (es. da `2+1` a `8+2`):

  La disposizione `K+M` dei pool esistenti è bloccata su disco: l'espansione non richiede di riformattare i vecchi dischi o ricalcolare i dati.

  Dopo l'ampliamento del cluster, basta organizzare le nuove macchine in un nuovo pool con un rapporto più ampio ed efficiente (es. `8+2`). Una volta superati i pre-check (tutti i nuovi nodi online, numero di dischi corrispondente, nessun conflitto di indirizzi), il pool va in produzione in modo atomico, senza alcuna interruzione del servizio.

  Ogni nodo monitora in background le variazioni della topologia del cluster: in caso di aggiunta/rimozione di nodi o cambio di indirizzo, le connessioni vengono aggiornate in hot-refresh senza bisogno di riavviare il servizio.

- Inoltramento del traffico in base ai pesi:

  Il peso di scrittura di ogni pool è regolabile in modo indipendente. Dopo l'attivazione di un nuovo pool, alzando il suo peso i nuovi dati fluiscono automaticamente verso il pool più efficiente; i dati preesistenti restano nel pool originale e continuano a essere letti normalmente.

- Svuotamento rate-limited e dismissione sicura dei pool obsoleti:

  Per dismettere un vecchio pool `2+1` o riciclare macchine obsolete, impostare il peso del pool a 0 per entrare in modalità di svuotamento.

  In background, i dati preesistenti vengono migrati al nuovo pool con limitazione di velocità, con supporto a ripresa da interruzione e verifica di contenuto; i dati vecchi vengono eliminati solo dopo lo switch dell'indice. Le scritture concorrenti vengono automaticamente evitate: una volta completata la migrazione, il pool obsoleto può essere dismesso in sicurezza o le vecchie macchine recuperate.

## Protocollo di consenso e routing coerente

- Consenso a testimoni QuePaxa:

  Sulla base del modulo in-house [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), gestisce membership del cluster, assegnazione degli shard e failover primario/standby, senza dipendere da un cluster di metadati separato.

  Nelle condizioni normali un singolo round-trip di rete è sufficiente per confermare un commit; in caso di instabilità di rete o guasto di un nodo, il sistema converge automaticamente su un nuovo stato, evitando lo split-brain.

- Routing coerente MementoHash:

  Sulla base di [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), gli shard vengono mappati uniformemente sui vari nodi senza la necessità di mantenere un ingombrante anello di nodi virtuali.

  All'aggiunta o rimozione di un nodo viene migrata solo la piccola porzione di dati interessata, evitando che un'espansione causi uno spostamento massiccio di dati su tutta la rete.

## Directory locale e scrittura diretta su disco raw Linux

Per sviluppo e deployment leggeri, lettura e scrittura dirette su directory locali, pronte all'uso.

I cluster Linux di produzione possono prendere in carico direttamente i dischi raw, bypassando il filesystem per ridurre l'overhead.

## Prossimi passi

- [Livello di database relazionale](./db.md): motore key-value distribuito costruito sull'archiviazione di oggetti, cache a due livelli e implementazione compatibile con PostgreSQL.
- [Provisioning e deployment dell'archiviazione di oggetti](../storage/provision.md): configurazione dei pool di storage e delle chiavi di accesso.
- [Lettura/scrittura e integrazione client](../storage/usage.md): lettura e scrittura di oggetti tramite AWS CLI e SDK.
- [Espansione online e operatività](../storage/ops.md): pre-check, montaggio di nuovi pool, indirizzamento del traffico per pesi e svuotamento dei pool obsoleti.
- [Riferimento dei file di configurazione](../deploy/config.md): descrizione completa delle opzioni di configurazione di `obj.nt` e `s3.nt`.
