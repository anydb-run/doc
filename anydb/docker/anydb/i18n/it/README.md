# Distribuzione containerizzata e pubblicazione immagini di AnyDB

Fornisce immagini container multi-architettura per AnyDB, un cluster di orchestrazione di dimostrazione locale e strumenti di pubblicazione su rete pubblica.

Le immagini si basano su un runtime dinamico minimale, bilanciando dimensioni compatte e capacità di estensione esterna: pronte all'uso per connettersi a un cluster TiKV e sperimentare i servizi di protocollo PostgreSQL, MariaDB e Valkey.

## Descrizione della directory

- `.dockerignore`: whitelist del contesto di build, consente solo i prodotti di compilazione e la directory di configurazione predefinita
- `.env`: variabili d'ambiente per i tag immagine predefiniti e le porte mappate sull'host utilizzati dall'orchestrazione di dimostrazione
- `Dockerfile`: definizione dell'immagine runtime leggera per il packaging di artefatti multi-architettura
- `Dockerfile.source`: definizione di build multi-fase indipendente da sorgente per ambienti senza compilatore cross
- `dist.js`: script basato su Bun per la compilazione multi-architettura e il push al repository pubblico
- `docker-compose.yml`: file di orchestrazione del cluster di dimostrazione a singolo nodo, con montaggio esplicito della directory dati persistente
- `conf/anydb.nt`: modello di configurazione del servizio principale all'interno del container, connesso di default al nodo PD nella stessa rete
- `conf/pd.toml`: configurazione del servizio PD a singolo replico
- `conf/tikv.toml`: configurazione di storage TiKV con abilitazione dell'interfaccia di seconda generazione e TTL

## Scelta dell'immagine e strategia di build

- La base di esecuzione adotta la variante non privilegiata di [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), mantenendo solo le librerie dinamiche runtime minime e i certificati, rimuovendo l'interprete di comandi e il gestore pacchetti: riduce la dimensione pur preservando la capacità di caricare dinamicamente estensioni PostgreSQL esterne
- In fase di compilazione vengono abilitati l'ottimizzazione completa al link-time, un singolo unit di compilazione, la strategia di abort diretto per le eccezioni e il trimming dei simboli; dopo la cross-compilazione sull'host che produce eseguibili dual-architettura, questi vengono inseriti direttamente nell'immagine base
- Per la baseline delle istruzioni processore, le piattaforme desktop e server richiedono il supporto di AVX2 e AES, mentre le piattaforme embedded e server ad alta densità richiedono il supporto di istruzioni di crittografia estese e vettoriali

## Avvio del cluster di dimostrazione

L'orchestrazione seguente avvia simultaneamente il nodo di scheduling metadati, il nodo di storage key-value distribuito e il servizio principale, montando direttamente la directory dati persistente nella directory di lavoro dell'host, per facilitare l'osservazione delle scritture su disco e la preservazione dello stato dopo la ricostruzione dei container.

1. Creare la directory di montaggio persistente sull'host e avviare il cluster in background:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Il mapping tra i volumi dati dell'host e del container è il seguente:

- `./data/pd` viene montato sul nodo scheduler in `/pd-data`, per la persistenza della topologia del cluster e dello stato di assegnazione dei timestamp
- `./data/tikv` viene montato sul nodo storage in `/tikv-data`, per la persistenza dei dati key-value sottostanti e dei log

3. Verificare lo stato di salute del cluster e i probe integrati:

```bash
# Verificare lo stato di esecuzione e i health check dei container
docker compose ps

# Esecuzione dello strumento diagnostico integrato per la verifica della connettività del nodo metadati, dello storage engine e dell'ascolto protocolli
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Accesso ai probe di health e liveness lato amministrativo
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Connettersi alle porte di ascolto protocolli per sperimentare operazioni di lettura e scrittura:

```bash
# Connessione alla porta protocollo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Connessione alla porta protocollo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Connessione alla porta protocollo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Visualizzare la directory persistente, arrestare e azzerare i dati:

```bash
# Ispezionare i file di dati persistenti nella directory montata sull'host
ls -lh data/tikv data/pd

# Arrestare e rimuovere solo i container, preservando i dati su disco dell'host per il ripristino successivo
docker compose down

# Pulire la directory dati locale per inizializzare un nuovo cluster
rm -rf data/pd data/tikv
```

Se sull'host è attivo un contesto di daemon con denominazione personalizzata, aggiungere il parametro `--context` o esportare la variabile d'ambiente corrispondente prima di eseguire i comandi di orchestrazione.

## Compilazione e pubblicazione su rete pubblica

### Requisiti di ambiente

- Runtime Bun necessario per l'esecuzione dello script di pubblicazione
- La toolchain deve configurare il compilatore Rust nightly della versione specificata insieme ai componenti sorgente della standard library
- Zig e il builder di wrapping per la cross-compilazione multi-architettura
- Ambiente di engine container con autenticazione già completata sul repository di immagini pubblico di destinazione

### Flusso di pubblicazione in un solo comando

Dalla directory dei container, è possibile eseguire la preview, il push formale su rete pubblica o la verifica locale single-architettura:

```bash
cd anydb/docker/anydb

# Anteprima del contesto rilevato, del nome repository, del numero di versione e della sequenza di comandi da eseguire
./dist.js --dry-run

# Cross-compilazione di artefatti dual-architettura, creazione dell'immagine con manifest misto e push al repository pubblico
./dist.js

# Build locale dell'immagine per l'architettura corrente solo per verifica, senza push su rete pubblica
./dist.js --no-push --platforms linux/arm64
```

Descrizione delle opzioni script più utilizzate:

- `--image`: sovrascrive il nome del repository di destinazione; se non specificato, legge preferenzialmente la variabile d'ambiente o il repository predefinito dell'account attualmente autenticato
- `--tag`: aggiunge un tag immagine per la specifica release; in assenza, pubblica contemporaneamente il tag di versione, il tag versione+riepilogo commit e il tag latest predefinito
- `--platforms`: sovrascrive l'elenco delle piattaforme di build di destinazione; di default copre le architetture processore comuni di PC personali e istanze cloud
- `--glibc`: sovrascrive il suffisso della versione minima di compatibilità della libreria di base di destinazione
- `--context`: specifica esplicitamente il nome del contesto engine container; se non fornito, esplora automaticamente i nodi attivi uno per uno
- `--builder`: sovrascrive il nome dell'istanza del builder multi-architettura
- `--skip-build`: salta il passaggio di build del compilatore, riutilizzando direttamente gli artefatti di release esistenti nella directory locale di destinazione per il ri-packaging
- `--no-push`: disabilita il push su rete pubblica; in build single-platform carica direttamente l'immagine nel repository locale
- `--dry-run`: stampa solo i risultati di parsing e il piano dei comandi, senza avviare la compilazione effettiva né il push delle immagini

### Build multi-fase indipendente da sorgente

In ambienti CI senza cross-compilatore preinstallato, è possibile eseguire il file di descrizione multi-fase standard dalla radice dello workspace del codice per completare il packaging e il push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
