# Panoramica dell'architettura

AnyDB integra l'accesso ai protocolli, il runtime delle funzioni, il database relazionale e lo storage di oggetti con codici di eliminazione in una singola base di processo, suddivisibile on demand in nodi di ruolo scalabili indipendentemente.

```mermaid
flowchart TD
  subgraph app["Runtime delle funzioni e servizi di estensione"]
    direction LR
    WEB["DNS / Certificati / Email<br>Attivazione on demand"]
    WK["Runtime delle funzioni<br>workerd integrato"]
    CRON["Compiti programmati<br>pg_cron / Trigger"]
  end

  subgraph db["Strato database e interfacce"]
    direction LR
    PG["Protocollo PostgreSQL<br>pgvector / Ricerca full-text"]
    KV["Key-value distribuito e transazioni<br>LSM / Cache ibrida a due livelli"]
    S3["Gateway di oggetti S3<br>9000"]
  end

  subgraph obj["Strato di storage di oggetti"]
    direction LR
    OBJ[("Storage di oggetti con codici di eliminazione<br>Compressione a strati / Hot scaling online")]
    CON["Consenso QuePaxa<br>Routing MementoHash"]
  end

  subgraph base["Engine sottostante"]
    direction LR
    HIO["Runtime asincrono hio<br>io_uring / CPU pinning / Sospensione connessioni"]
    DISK["Medio di storage<br>Directory locale / NVMe nudo Linux"]
  end

  WEB --> WK
  CRON -. Risveglio .-> WK
  WK ==>|Lettura/scrittura SQL| PG
  WK ==>|Lettura/scrittura oggetti| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Membri topologia .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigazione documentale per strati

- [Strato di storage di oggetti](./storage.md): protocollo S3 compatibile, codici di eliminazione, compressione a strati, hot scaling, routing del consenso e scrittura diretta su disco nudo.
- [Strato database relazionale](./db.md): compatibile con PostgreSQL, motore key-value orientato al storage di oggetti, cache a due livelli, calcolo stateless e transazioni distribuite.
- [Runtime delle funzioni e servizi di estensione](./runtime.md): runtime delle funzioni `workerd` integrato, compiti programmati distribuiti, email, certificati e risoluzione dei nomi di dominio.

## Come si integrano i vari strati

La suddivisione in strati non implica molteplici microservizi che si inoltrano a vicenda. AnyDB integra tutte le capacità in un'unica entità tramite due meccanismi.

- Chiamata diretta in-process e commutazione trasparente inter-nodo:

  In un deployment single-node, gli strati si chiamano direttamente all'interno dello stesso processo, senza costi di serializzazione di rete.

  Dopo la suddivisione su più macchine, la stessa interfaccia passa automaticamente a chiamate QUIC inter-nodo (rete interna senza crittografia di default + verifica CRC32C per ridurre l'overhead, rete pubblica con autenticazione TLS bidirezionale crittografata); la logica superiore resta invariata.

- Riduzione on demand e orchestrazione dei ruoli tramite directory:

  Il server supporta il trimming dei moduli a tempo di compilazione; a tempo di esecuzione basta inserire il file `.nt` corrispondente nella directory di configurazione per determinare il ruolo locale.

  La stessa immagine può avviare un nodo singolo onnisciente oppure essere suddivisa in un nodo di solo storage, un nodo di testimonianza del consenso, un nodo di merge in background o un gateway di protocollo stateless.

## Governance multi-tenant

Un meccanismo multi-tenant unificato attraversa tutti i protocolli, consentendo a un gran numero di organizzazioni di condividere in sicurezza lo stesso cluster.

- Isolamento leggero: separazione dello spazio dati e delle autorizzazioni per organizzazione e database; le organizzazioni inattive occupano praticamente nessun thread residente né memoria.
- Timeout e quote: supporto a limitazioni di timeout a quattro livelli (organizzazione, database, ruolo, sessione), con vincoli uniformi sulle quote di risorse PostgreSQL e S3.
- Misurazione in tempo reale: statistica continua per organizzazione dei consumi di calcolo, lettura/scrittura e storage, per facilitare la riconciliazione diretta con la fatturazione e l'allocazione dei costi.

## Prossimi passi

- [Strato di storage di oggetti](./storage.md): approfondimento della progettazione della base di persistenza.
- [Strato database relazionale](./db.md): approfondimento di transazioni distribuite e meccanismi di cache.
- [Runtime delle funzioni e servizi di estensione](./runtime.md): approfondimento di runtime delle funzioni e compiti programmati.
- [Ambiente di sviluppo](../deploy/dev.md): avvio rapido di un'istanza single-node locale con Docker.
