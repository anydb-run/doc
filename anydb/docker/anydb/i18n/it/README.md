# Creazione di immagini container per AnyDB e pubblicazione su rete pubblica

Fornisce definizioni di immagini container multi-architettura per AnyDB, configurazioni di servizi di base e strumenti per la compilazione e il push automatizzati.

L'immagine è basata su un runtime dinamico minimale che, pur riducendo le dimensioni, mantiene la capacità di caricare dinamicamente moduli di estensione esterni. È pronta all'uso per connettersi a cluster di archiviazione chiave-valore distribuiti e fornire servizi con protocolli compatibili.

## Descrizione della directory

- `.dockerignore`: whitelist del contesto di build, che consente solo i prodotti della compilazione incrociata e le directory di configurazione predefinite
- `Dockerfile`: definizione dell'immagine runtime leggera per il packaging di artefatti multi-architettura
- `Dockerfile.source`: definizione di build multi-fase indipendente da sorgente per ambienti senza compilatore cross
- `dist.js`: script basato su Bun per la compilazione multi-architettura, il push su repository pubblici e la sincronizzazione della pagina di introduzione
- `conf/anydb.nt`: template di configurazione predefinito del server incluso nell'immagine

## Avvio rapido di un cluster di container

L'ambiente di sviluppo locale con un solo clic, destinato a utilizzo quotidiano, orchestrazione di dimostrazioni e console di gestione, è stato separato in un repository subordinato indipendente. Clonare direttamente tale repository di deployment per avviare il sistema:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Avvia un cluster dimostrativo leggero (monta automaticamente ./data/pd e ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Oppure utilizza lo script di sviluppo e debug con un solo clic per avviare un ambiente locale completo con console integrata
cd dev && ./up.js
```

In caso di impossibilità di accedere a GitHub, è possibile clonare tramite l'indirizzo AtomGit: `https://atomgit.com/anydb/docker.git`. Per ulteriori informazioni su directory e opzioni, consultare il [repository di deployment container](https://github.com/anydb-run/docker).

## Scelta dell'immagine e strategia di build

- La base di esecuzione utilizza la variante non privilegiata di [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), che conserva solo le librerie dinamiche e i certificati minimi necessari per il runtime, eliminando interpreti di comandi e gestori di pacchetti, ma mantenendo la capacità di caricare dinamicamente moduli di estensione esterni
- In fase di compilazione vengono abilitati l'ottimizzazione completa al link-time, un singolo unit di compilazione, la strategia di abort diretto per le eccezioni e il trimming dei simboli; dopo la cross-compilazione sull'host che produce eseguibili dual-architettura, questi vengono inseriti direttamente nell'immagine base
- Per la baseline delle istruzioni processore, le piattaforme desktop e server richiedono il supporto di AVX2 e AES, mentre le piattaforme embedded e server ad alta densità richiedono il supporto di istruzioni di crittografia estese e vettoriali

## Compilazione e pubblicazione su rete pubblica

### Requisiti di ambiente

- Runtime Bun necessario per l'esecuzione dello script di pubblicazione
- La toolchain deve configurare il compilatore Rust nightly della versione specificata insieme ai componenti sorgente della standard library
- Zig e il builder di wrapping per la cross-compilazione multi-architettura
- Ambiente di engine container con autenticazione già completata sul repository di immagini pubblico di destinazione

### Flusso di pubblicazione in un solo comando

Una volta entrati nella directory di packaging dell'immagine, è possibile eseguire, a seconda delle necessità, l'anteprima, il push ufficiale su rete pubblica, l'aggiornamento esclusivo della pagina di introduzione o la verifica locale per una singola architettura:

```bash
cd anydb/docker/anydb

# Anteprima del contesto rilevato, del nome repository, del numero di versione e della sequenza di comandi da eseguire
./dist.js --dry-run

# Compila incrociatamente i prodotti per due architetture, crea un'immagine con manifest misto, spingila su un repository pubblico e sincronizza la pagina di introduzione in inglese
./dist.js

# Sincronizza solo la pagina di introduzione in inglese del repository su Docker Hub, senza avviare la compilazione né il push dell'immagine
./dist.js --readme-only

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
- `--readme`: specifica esplicitamente il percorso del documento da utilizzare per aggiornare la pagina di introduzione del repository Docker Hub (per impostazione predefinita viene data priorità al documento radice del repository di deployment; in caso di superamento del limite, si ricorre al documento sorgente integrato in inglese)
- `--readme-only`: sincronizza e aggiorna solo la pagina di introduzione del repository Docker Hub, saltando la compilazione e il push dell'immagine
- `--no-readme`: dopo il push dell'immagine, salta la sincronizzazione della pagina di introduzione del repository Docker Hub
- `--dry-run`: stampa solo i risultati di parsing e il piano dei comandi, senza avviare la compilazione effettiva né il push delle immagini

### Build multi-fase indipendente da sorgente

In ambienti di integrazione continua privi di compilatori incrociati preinstallati, è possibile eseguire il file di descrizione standard a più fasi nella directory radice dell'area di lavoro del codice principale per completare il packaging e il push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
