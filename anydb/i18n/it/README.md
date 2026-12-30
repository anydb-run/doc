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

  Di fronte a una miriade di microdatabase creati all'istante e poi lasciati in dormienza per lunghi periodi, l'hardware si trova al limite delle sue capacità e non resta che stupore impotente.

- Alta complessità operativa:

  Con i costi di sviluppo in continuo calo, «costruire un sito in una frase» diventa la norma.

  Preparare ambienti e configurare chiavi per gli agenti sta diventando un nuovo costo operativo.

  Database, object storage, domini, certificati, email, task pianificati, e via dicendo.

  Più servizi che operano ciascuno per conto proprio, costo di manutenzione elevato.

- Scalabilità limitata:

  Soluzioni come [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) si basano su SQLite e object storage: partenza leggera, ma il limite di capacità per database è di soli 10 GB e le scritture restano confinate alla serialità del singolo punto.

  Appena un'app creata al volo vede esplodere traffico e dati, si scontra in fretta con il tetto architetturale di capacità e throughput.

Una nuova epoca richiede una nuova architettura.

AnyDB nasce proprio per questo: costruita da zero in Rust, è la piattaforma full-stack progettata per l'era dell'intelligenza artificiale, in grado di supportare un numero illimitato di database.

AnyDB = object storage + database + runtime per funzioni serverless + task pianificati + server email + richiesta automatica di certificati + risoluzione del dominio + …

## Vantaggi dell'architettura

### Supporto per database e tabelle illimitati

Nei database tradizionali, ogni creazione di un database o di una tabella richiede nuovi directory e più file fisici nel filesystem, oltre alla duplicazione dei cataloghi di sistema: ne risulta un'occupazione di diversi MB di disco, di una quota consistente di memoria e di handle di file. A quota decine di migliaia, il nodo va in tilt.

In AnyDB, ogni organizzazione, database e tabella è semplicemente un prefisso numerico leggero all'interno di uno spazio delle chiavi unificato: nessun file fisico viene creato, né vengono assegnati processi indipendenti o pool di memoria fissa.

La creazione di una nuova organizzazione o di un nuovo database vuoto aggiunge al disco circa 1 KB di metadati; una nuova tabella vuota ne aggiunge poche centinaia di byte.

Dati e metadati vengono caricati on demand ed eliminati automaticamente quando inattivi: anche se nel cluster giacciono milioni di database e tabelle creati da agenti e rimasti in dormienza per lungo tempo, l'occupazione di memoria a riposo è pressoché nulla e, appena arriva una richiesta, la risposta è immediata.

### Una singola piattaforma copre l'intero stack, riducendo i costi operativi

Un'unica immagine contiene tutte le capacità richieste per il back-end di un intero sito web, attivabili in base alle esigenze:

- Database relazionale distribuito (compatibile con PostgreSQL, con ricerca vettoriale e full-text integrate)
- Lettura e scrittura di chiavi-valori in Valkey, script Lua e repliche di sola lettura (abilitate su richiesta)
- Storage di oggetti compatibile con S3
- Runtime di funzioni serverless
- Task schedulati distribuiti
- Server di posta
- Richiesta automatizzata di certificati
- Risoluzione DNS autoritativa

Non è più necessario configurare ripetutamente le chiavi tra decine di servizi cloud esterni: autorizzazione, limiti e revoca con un clic possono essere gestiti in modo unificato a livello di singola organizzazione.

Integrare il runtime serverless, il motore del database e lo storage di oggetti in un singolo processo elimina direttamente l'overhead di comunicazione tra servizi, con un netto miglioramento delle prestazioni:

- Si eliminano i costi di rete multi-hop e di gateway:

  Nell'architettura cloud tradizionale, una funzione che interroga il database deve attraversare la rete, il handshaking TLS e il proxy del connection pool (di solito 1–5 ms nello stesso data center, ma fino a 10–30 ms in zone diverse o tramite gateway HTTP); la lettura o scrittura sullo storage di oggetti cloud da parte di una funzione o del database richiede inoltre HTTPS, autenticazione firmata e instradamento tramite gateway (10–50 ms per singola chiamata, con coda di distribuzione spesso tra 50 e 150 ms).

  Un singolo richiamo di business che comprenda qualche interrogazione al database e uno o due accessi a file perde già decine, a volte centinaia, di millisecondi solo nei round-trip di rete tra servizi.

- Connessione diretta intra-processo, netta accelerazione end-to-end:

  AnyDB integra il runtime di funzioni `workerd` incorporato, il motore del database e lo storage di oggetti nello stesso processo, condividendo il medesimo event loop `hio`: le funzioni accedono al database, allo storage di oggetti e ai trigger di eventi del nodo locale tramite canali intra-processo, senza HTTP, senza ulteriori handshaking di crittografia e senza instradamento tramite gateway esterno.

  All'interno del nodo locale, una singola interrogazione al database o una lettura/scrittura di oggetti scende a 0,1–0,5 ms (anche a livello di cluster, con collegamento QUIC diretto sulla rete interna tra nodi, si resta tra 0,5 e 2 ms).

  Rispetto alle architetture multi-servizio tradizionali, la latenza di comunicazione per singola operazione di storage o interrogazione al database si riduce da 10 a 50 volte; per le interfacce tipiche e i task degli agenti in cui una singola richiesta comporta interrogazioni al database in sequenza, letture e scritture di file e attivazione di callback, la velocità di risposta end-to-end migliora tipicamente da 5 a 20 volte, e anche la latenza di coda a forte concorrenza si riduce drasticamente.

### Riduzione significativa dei costi di archiviazione

- Storage di oggetti: erasure coding e compressione trasparente a livelli

  A differenza della replicazione a tre copie, che richiede 3 volte lo spazio disco, l'erasure coding ne richiede appena 1,5 (piccoli cluster `2+1`, `4+2`) o anche 1,25 (grandi cluster `8+2`, `16+4`): bastano le sole modalità di ridondanza a risparmiare dal 50% al 58% (o più) di spazio.

  Sovrapponendo la compressione trasparente a livelli `mzstd` e LZ4 (implementate interamente in Rust), su oggetti di tipo log, JSON e testo si ottiene in genere un ulteriore risparmio del 50–75% (le risorse già compresse, come audio, video e immagini, vengono automaticamente saltate, evitando di sprecare cicli di CPU).

- Database relazionale: riduzione drastica dei costi rispetto alla tripla replica tradizionale di PostgreSQL

  Il PostgreSQL ad alta disponibilità tradizionale si basa generalmente su una topologia master + due replica (tre copie): dati delle tabelle, indici e log vengono tutti salvati in triplice copia.

  Inoltre, PostgreSQL di default applica la compressione dei singoli valori (TOAST, con `pglz` o `lz4`) solo ai campi superiori a 2 KB: nella maggior parte delle tabelle operative, righe brevi, testi corti e pagine di indici restano praticamente non compressi.

  AnyDB comprime tabelle e indici a livello di block data in modo gerarchico (il livello caldo con LZ4, i livelli tepido e freddo con `mzstd`, che offre un rapporto di compressione superiore e supporta dizionari condivisi), poi persiste il tutto con erasure coding (1,5× o 1,25×), riducendo la manutenzione in background a un'unica operazione di compattazione.

  Combinando i vantaggi della compressione e dell'erasure coding: anche in scenari dominati da testo voluminoso (dove PostgreSQL avrebbe già attivato la compressione TOAST), l'occupazione totale del disco si riduce a 1/3–1/5 rispetto alla tripla replica tradizionale; con carichi prevalentemente di righe corte e indici numerosi, lo spazio disco può scendere fino a 1/5–1/10.

### Superamento dei limiti di una singola database e scalabilità orizzontale graduale

- Avvio estremamente leggero, senza migrazione delle database in caso di crescita massiccia:

  A livello di storage, AnyDB si basa nativamente su shard distribuiti.

  I micro-database creati al volo si espandono automaticamente tra shard e nodi in caso di picchi di traffico, senza necessità di arresto per partizionamento o migrazione tra motori diversi.

- Livello di calcolo stateless:

  Tutti i dati persistenti risiedono nello strato di storage di oggetti; i nodi di calcolo conservano in locale solo cache di accelerazione liberamente scartabili.

  I nodi di calcolo possono essere aggiunti o rimossi in qualsiasi momento in base al traffico; in caso di crash imprevisto non è necessario recuperare il disco locale: alla scadenza del lease (predefinito 15 s, configurabile) altri nodi prendono il controllo automaticamente, con perdita zero delle transazioni già commit-tate.

- Supporto all'espansione a caldo:

  I nodi di storage e i pool di storage supportano l'estensione online senza interruzioni: non è necessaria alcuna fermo macchina per migrazioni o ricostruzioni di dati preesistenti.

  Ad esempio, in fase iniziale con 3 macchine è stato creato un pool di storage `2+1`; man mano che i dati crescono e si acquisiscono nuove macchine, è possibile montare direttamente un nuovo pool con il rapporto `8+2`, che richiede meno spazio: basta alzare il peso del nuovo pool affinché i nuovi dati vi fluiscano automaticamente.

  Per far scivolare un vecchio server, basta impostare a 0 il peso del pool associato: in background, con velocità limitata e senza interferire sulle letture/scritture in produzione, i dati vengono migrati al pool nuovo; una volta completato il trasferimento, il vecchio pool può essere ritirato con sicurezza.

- Compattazione in background disaccoppiata dalle query online:

  Le operazioni disk-intensive di compattazione e garbage collection possono essere delegate in modo asincrono a macchine dedicate a basso costo, senza sottrarre CPU e banda di disco alle query online, garantendo latenze stabili anche a forte concorrenza.

### Runtime di basso livello sviluppato internamente e ibernazione delle connessioni

- Runtime asincrono e libreria di rete sviluppati internamente:

  Il livello di base si fonda su [hio](https://atomgit.com/anydb/hio), sviluppato internamente, che copre in modo completo lo scheduling asincrono, l'I/O di file e lo stack di rete TCP, UDP, TLS, HTTP e QUIC; su Linux, `io_uring` è abilitato di default con fallback automatico su `epoll`.

  L'architettura a un thread per core lega ogni worker thread in modo univoco a una core CPU; ciascun core dispone di un event loop e di un pool di memoria dedicati, eliminando la contention su lock cross-core e i context switch nelle code path critiche.

  In un confronto su 11 macchine reali multi-piattaforma e 103 scenari di benchmark, ha registrato un aumento medio delle prestazioni di ×1,4 rispetto ai principali runtime asincroni Rust.

- Un gran numero di connessioni inattive non occupa quasi memoria:

  Su Linux, test reali confermano che 20.000 connessioni TCP idle occupano appena 311,2 KiB di memoria heap, ovvero 15 byte per connessione.

  Appena una connessione va inattiva, il sistema rilascia i suoi buffer di lettura/scrittura e il contesto di esecuzione, tenendo in ascolto solo un marcatore di dimensioni minime, per non sprecare memoria.

  Per le connessioni rimaste inattive a lungo, lo stato di sessione viene ulteriormente aggregato e impacchettato in modo compatto; la memoria fisica liberata viene periodicamente deframmentata e restituita all'OS.

  Appena un client invia una nuova richiesta, il sistema si risveglia istantaneamente e ripristina lo stato: l'applicazione non percepisce alcuna interruzione.

## Esperienza rapida

Avvia un'istanza mononodo con volume persistente con un singolo comando Docker (sostituisci la password con la tua):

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

Per lo sviluppo locale, i health check e l'orchestrazione con Compose, consulta [Ambiente di sviluppo](./deploy/dev.md); per l'installazione binaria su bare metal in produzione e il cluster ad alta disponibilità, consulta [Cluster in produzione](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` serve solo a impostare la password predefinita di PostgreSQL; se è necessario inizializzare contemporaneamente le chiavi di accesso per l'archiviazione oggetti S3, consultare [Inizializzazione e gestione delle credenziali](./deploy/init.md).

## Navigazione della documentazione

- [Panoramica dell'architettura](./arch/overview.md): posizionamento a livelli dello stack completo, governance multi-tenant e meccanismi di integrazione intra-processo tra i vari livelli.
- [Livello di archiviazione oggetti](./arch/storage.md): compatibilità con il protocollo S3, erasure coding, compressione a livelli, espansione a caldo, routing basato su consenso e scrittura diretta su disco nudo.
- [Livello del database relazionale](./arch/db.md): compatibilità con PostgreSQL, motore chiave-valore per archiviazione orientata agli oggetti, cache a due livelli, calcolo stateless e transazioni distribuite.
- [Runtime per funzioni e servizi estensibili](./arch/runtime.md): runtime per funzioni `workerd` integrato, task programmati distribuiti, posta elettronica, certificati e risoluzione dei nomi di dominio.
- [Ambiente di sviluppo](./deploy/dev.md): avvio rapido su singolo nodo con Docker, verifica della persistenza, gestione multi-organizzazione e orchestrazione con Compose.
- [Cluster di produzione](./deploy/cluster.md): pacchetto di installazione binario per Linux e deployment con systemd, alta disponibilità su tre nodi e cluster con separazione tra storage e calcolo.
- [Inizializzazione e gestione delle credenziali](./deploy/init.md): password per istanza singola, inizializzazione di tutti i motori (PostgreSQL e chiavi S3) e ripristino dell'amministratore root.
- [Ripartizione del piano di controllo e token](./deploy/control.md): ripartizione tra database e interfacce HTTP, autorizzazione nativa per ruoli e modello di token unificato.
- [Provisioning e autorizzazioni di PostgreSQL](./pg/provision.md): gestione multi-organizzazione e multi-database, autorizzazione dei ruoli ed estensioni integrate.
- [Attivazione e autorizzazione di Valkey](./valkey/provision.md), inclusi [connessione e lettura/scrittura](./valkey/usage.md), [esecuzione di script Lua](./valkey/lua.md), [repliche di sola lettura](./valkey/replica.md) e [consultazione dei consumi](./valkey/metering.md).
- [Provisioning e deployment dell'archiviazione oggetti](./storage/provision.md): pool di storage, chiavi di accesso, connessione dei client ed espansione online.
- [Provisioning e deployment del runtime per funzioni](./fn/provision.md): pubblicazione di funzioni, invocazione tramite trigger e binding intra-processo.
- [Riferimento ai file di configurazione](./deploy/config.md): descrizione completa del file `node.nt`, dei file `.nt` per i vari ruoli opzionali e delle variabili d'ambiente.
- [Risoluzione dei nomi di dominio](./dns/provision.md): zone e record autorevoli, generazione dinamica di record per la posta elettronica.
- [Automazione dei certificati](./cert/provision.md): emissione e rinnovo automatici tramite ACME, caricamento a caldo e distribuzione multi-endpoint.
- [Servizio di posta elettronica](./mail/provision.md): attivazione del dominio per la posta elettronica, DKIM, instradamento e inoltramento, nonché account per l'invio di messaggi.

## Compilazione dal codice sorgente

Se è necessario ridurre le dimensioni del binario in base al ruolo o partecipare allo sviluppo del kernel, è possibile clonare direttamente il repository open source `anydb` per la compilazione (installare in anticipo la toolchain di Rust e [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Scaricare la versione bloccata di workerd standalone (necessaria per risolvere le dipendenze dell'area di lavoro dell'applicazione)
./sync.js

# Compilare il server (anydbd) e lo strumento da riga di comando (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

La compilazione predefinita include già PostgreSQL, S3, archiviazione oggetti, chiave-valore distribuita, consenso, task programmati, risoluzione dei nomi di dominio e funzionalità di posta elettronica; non è necessario installare Bazel. Se si desidera includere anche il runtime per funzioni serverless (`workerd`), installare Bazel e abilitare la feature `worker_workerd`.

Esempio di compilazione indipendente combinando i ruoli:

```sh
# Compilare solo la base di storage (oggetti, chiave-valore, consenso e compattazione)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Compilare solo il gateway PostgreSQL e S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Per partecipare allo sviluppo ed eseguire la suite di test, eseguire `./init.sh` per installare gli script di sviluppo condivisi, quindi eseguire `./test.sh`; prima della compilazione è inoltre possibile utilizzare `./sync.js --dry-run` per una verifica preliminare della directory dell'area di lavoro. Per ulteriori informazioni sulla validazione dell'area di lavoro, sui test per modulo e sulla compilazione offline, consultare [Compilazione e test in un unico repository](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repository correlati e letture consigliate

- [Immagine ufficiale su Docker Hub](https://hub.docker.com/r/anydb/anydb): immagini precompilate per le architetture Linux AMD64 e ARM64.
- [Orchestrazione container e ambiente di sviluppo con un clic](https://github.com/anydb-run/docker): orchestrazione per lo sviluppo su singola macchina e con due repository, ambiente di confronto con PostgreSQL nativo e console web.
- [Suite di test di compatibilità](https://atomgit.com/anydb/compat): validazione end-to-end della compatibilità con driver reali e applicazioni open source.
- [Area di lavoro per la valutazione delle prestazioni](https://atomgit.com/anydb/bench): test di benchmark con carichi di lavoro misti YCSB, TPC-H e storage a oggetti.
